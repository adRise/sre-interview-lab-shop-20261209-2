> **This is a temporary repository for an SRE interview.** It is deleted within 24 hours
> of the session.

# Shop

Shop is an online store at <https://shop.interview.tubi.io>.

```
browser -> Route53 -> ALB -> web -+-> api -+-> payments
                                  |        +-> recs
                                  |        +-> PostgreSQL (RDS, shop-db)
                                  +-> receipts (file server)
worker -+-> PostgreSQL (orders)
        +-> receipts (PUT each receipt)

Prometheus (scrapes every service) <- Grafana -> CloudWatch (ALB, RDS)
```

Everything runs in the EKS cluster `sre-interview-lab` (namespace `shop`), region
`us-east-2`, except the database, which is RDS.

## What you can change

You change Shop through this repo. `kubectl` in namespace `shop` also works, to
mitigate.

| Path | What it is | How it ships |
|---|---|---|
| `k8s/shop/` | Kubernetes manifests (kustomize) | `kubectl apply -k k8s/shop` |
| `terraform/shop/` | RDS `shop-db`, its security group and rules, its parameter group, and its subnet group | `terraform apply` |
| `.github/workflows/deploy.yml` | Deploys `main`: Terraform first, then the manifests | Every push to `main` |

Outside the repo:

| What | Your access |
|---|---|
| Nodes, NodePools, EC2NodeClasses | Read-only. The platform team owns them: you cannot add nodes or change their size |
| A shell on a node | Allowed: `kubectl debug node/NODE -n shop -it --image=public.ecr.aws/docker/library/busybox --profile=sysadmin`, or Session Manager (`aws ssm start-session --target i-...`) |
| Namespaces `kube-system`, `monitoring`, `default` | Read-only. Port-forward works in `monitoring` |
| AWS | Read-only. Only the `deploy` workflow applies Terraform |

## Deploys

Fork this repo, push a branch to your fork, and open a pull request.
The interviewer reviews and merges it, and the `deploy` workflow applies `main`
within about two minutes. A new commit on the pull request needs a new review. Pull
requests run no workflow. At the end of the session, delete your fork.

To preview a Terraform change with your own credentials:

```
cd terraform/shop
terraform init
terraform plan
```

## Platform

The platform team owns the nodes. Karpenter starts them from fixed instance types.

| Fact | Value |
|---|---|
| Node size | 2 vCPU, 4 GiB, arm64 (`c6g`, `c7g`, `c8g`, `c6gd`, `c7gd` `.large`) |
| Allocatable per node | About 3,100 MiB memory and 1.9 CPU |
| Largest request one pod can have | About 3,000 MiB memory and 1.7 CPU, after the DaemonSets |
| NodePool `base` | Up to 4 nodes, in `us-east-2a`, `2b`, and `2c` |
| NodePool `burst` | Adds nodes when `base` is full. Same node size and zones. Removes a node 1 minute after it is empty |

`kubectl get nodepools` and `kubectl describe node` show the live values.

## Services

Every service is the same image (`shop`), started in a different mode, and reads
its settings from environment variables. The manifests set the ones that differ
from the defaults; the database address, credentials, and pool size come from
the Secret `shop-db`. `kubectl -n shop exec deploy/api -- /shop settings` prints
every setting with its default and what it does. Every HTTP service listens on
port 8080 and serves:

- `GET /healthz`: 200 while the process runs.
- `GET /healthz/ready`: 200 once the service can serve. For `api`: its cache is
  warm and its database pool is open.
- `GET /metrics`: Prometheus metrics.

Logs are JSON lines with `level`, `msg`, and, on failures, `error`.

| Service | Kind | What it does | Endpoints |
|---|---|---|---|
| `web` | Deployment | The storefront; the ALB sends every request here | `GET /`, `GET /product/{id}`, `POST /cart`, `POST /checkout`, `GET /receipt/{order}` |
| `api` | Deployment + HPA | Products and checkouts. The shop keeps no carts on the server: the cart is in the browser, and `POST /cart` checks the product and counts the add | `GET /products/{id}`, `GET /products/{id}/recommendations`, `POST /cart`, `POST /checkout` |
| `payments` | Deployment | Payment provider | `POST /charge` |
| `recs` | Deployment | Product recommendations | `GET /recommendations?product={id}` |
| `worker` | Deployment | Makes a receipt for each new order and uploads it to `receipts` | — |
| `receipts` | StatefulSet (nginx) | Receipt file server: `PUT` stores a file, `GET` returns it | `PUT/GET /receipts/{order}.txt`, `GET /healthz` |
| `cart-cleanup` | CronJob, every 30 min | Legacy. It deletes rows older than a day from table `carts`. That table does not exist: the cart is in the browser. The job fails on every run and has no user impact. The app team removes it next sprint | — |

## Metrics

| Family | Metrics | From |
|---|---|---|
| HTTP server | `http_requests_total`, `http_request_duration_seconds`, `http_requests_in_flight` (labels `route`, `code`) | web, api, payments, recs |
| HTTP client | `http_client_requests_total`, `http_client_request_duration_seconds` (labels `target`, `code`) | web, api, worker |
| Database | `db_pool_connections` (`state`), `db_pool_max`, `db_pool_wait_seconds`, `db_query_duration_seconds` (`query`), `db_errors_total` (`error`: a SQLSTATE code, `timeout`, or `connection_lost`) | api, worker |
| Cache | `shop_cache_entries`, `shop_cache_bytes`, `shop_cache_hits_total`, `shop_cache_misses_total` | api |
| Business | `shop_product_views_total`, `shop_cart_adds_total`, `shop_checkouts_total` (`result`), `shop_orders_created_total` | api |
| Orders and receipts | `shop_orders_pending`, `shop_worker_jobs_total`, `shop_worker_job_duration_seconds`, `shop_receipt_uploads_total` (`result`) | worker |
| nginx | `nginx_up`, `nginx_http_requests_total`, `nginx_connections_active` | receipts |
| Runtime | `process_*`, `go_*`, `shop_build_info` | every service |

## Observability

Grafana and Prometheus run in namespace `monitoring`:

```
kubectl -n monitoring port-forward svc/grafana 3000:80            # http://localhost:3000/d/shop-overview
kubectl -n monitoring port-forward svc/kps-prometheus 9090:9090   # http://localhost:9090
```

Grafana has four dashboards and Explore. Its CloudWatch data source has the ALB
and RDS metrics.

| Dashboard | Shows |
|---|---|
| `Shop / 1 Overview` | What users see at the ALB, then checkouts and receipts |
| `Shop / 2 Services` | One service: requests, errors, latency, memory, and CPU |
| `Shop / 3 Database` | RDS, the connection pools, and the queries |
| `Shop / 4 Nodes and pods` | Nodes per NodePool and zone, node conditions, and pod states |

`kubectl get events -n shop --sort-by=.lastTimestamp` lists what happened to the
pods, in time order.
