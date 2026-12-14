# Kubernetes Homelab

A bare-metal homelab: a 3-node k3s Kubernetes cluster on Proxmox VE, with
in-cluster CI/CD (Jenkins, a registry, ArgoCD) and remote access through
Tailscale and Cloudflare. Every part is self-hosted and built from scratch,
as a learning project.

This repo was called `k3s-data-platform` until December 2026.

The repo has two stories:

| Period | What ran | Status |
|---|---|---|
| **Before:** June to October 2026 | A Databricks-style data platform (Spark, Hive metastore, MinIO, Airflow, Jupyter) with the [Kubenex](https://github.com/AmanHogan/kubenex) web UI, plus small web apps | Finished. Saved and torn down on 2026-10-25. Can be restored. |
| **Now:** from October 2026 | The infrastructure, plus **stream-kubenex**: yt-dlp downloads streamed to a private Roku channel | Running |
| **Next** | Portfolio on Cloudflare Pages, a NAS for storage, and Jellyfin plus a private drive (OpenCloud) on the cluster, reached over Tailscale | Planned: [`docs/roadmap.md`](docs/roadmap.md) |

**Last updated:** 2026-12-04 (checked against the live cluster)

All diagrams are in [`docs/diagrams/`](docs/diagrams/). They are `.drawio.svg`
files: GitHub shows them as images, and the
[draw.io VS Code extension](https://marketplace.visualstudio.com/items?itemName=hediet.vscode-drawio)
opens them for editing.

---

## Hardware and network

![Homelab hardware and network](docs/diagrams/homelab-topology.drawio.svg)

| Proxmox host | Hardware | LAN IP | VM | VM LAN IP | VM Tailscale IP |
|---|---|---|---|---|---|
| pve1 | HP ProDesk 600 G3 Mini, i5-7500T, 16 GB | 192.168.4.210 | k3s-server (control plane) | 192.168.4.220 | 100.112.249.53 |
| pve2 | HP ProDesk 600 G3 Mini, i5-7500T, 16 GB | 192.168.4.211 | k3s-agent | 192.168.4.221 | 100.122.47.108 |
| pve3 | HP EliteDesk 800 G4 Mini, i5-8500T, 16 GB | 192.168.4.212 | k3s-agent-2 | 192.168.4.222 | 100.89.108.57 |

- **Network:** eero router (`192.168.4.1`), then a Netgear GS308E switch
  (default settings, no VLANs yet), then the 3 hosts. All of it is in a 12U
  open-frame rack with a 1U surge-protected PDU.
- **k3s:** v1.36.2+k3s1. One server with the default SQLite datastore (no etcd).
- **Storage:** `local-path` (each node's own disk). pve3 also has a 1 TB USB SSD,
  passed through to k3s-agent-2 and mounted at `/mnt/stream-media`.
- **MetalLB (L2):** pool `192.168.4.240–250`.

---

## Now: the cluster today

![The cluster now](docs/diagrams/cluster-now.drawio.svg)

| Namespace | What runs | Address |
|---|---|---|
| `stream` | stream-kubenex: nginx + FastAPI/yt-dlp app, one pod pinned to k3s-agent-2 | `http://192.168.4.247` (LAN, for the Roku) · `https://stream.amanhogan.com` |
| `cicd` | Jenkins (Helm chart 5.9.25, installed by ArgoCD) | `https://jenkins.amanhogan.com` · `http://100.112.249.53:30300` · LB `192.168.4.246` |
| `cicd` | Docker registry (plain HTTP, no password) | `192.168.4.245:5001`, open to the cluster only |
| `argocd` | ArgoCD v3.4.3. Installs everything in `argocd-apps/` from one starting file, `bootstrap/root-app.yaml` | `https://argocd.amanhogan.com` · `https://100.112.249.53:30789` |
| `cloudflare` | cloudflared tunnel | outbound only |
| `kube-system` | Headlamp (Helm chart, installed by ArgoCD), Traefik (the private `*.amanhogan.com` names, see `platform/traefik/`), CoreDNS, local-path, metrics-server | Headlamp `https://headlamp.amanhogan.com` · `http://100.112.249.53:32526` |
| `metallb-system` | MetalLB controller and speakers | pool `.240–.250` |
| `tailscale` | Tailscale operator (Helm chart, installed by ArgoCD) and one proxy pod per name | gives the `https://<name>.<tailnet>.ts.net` addresses, and Traefik its tailnet address |
| `cert-manager` | cert-manager (Helm chart, installed by ArgoCD) | the HTTPS certificate for `*.amanhogan.com` |
| `proxmox` | no pods: names for the 3 Proxmox web pages | `https://pve1.amanhogan.com`, `pve2`, `pve3` |
| `monitoring` | nothing; delete it (roadmap Phase 2, step 8) | — |

Proxmox web UIs: `https://192.168.4.210:8006`, `.211:8006`, `.212:8006`.
Credentials are in `HOMELAB-ACCESS.md` (gitignored). Each row there has the
`kubectl` command that fetches the current value.

### stream-kubenex

The app source is in the separate `stream-kubenex` repo. This repo holds only
its deploy files: [`apps/stream-kubenex/`](apps/stream-kubenex/) (`base/` plus
`overlays/prod/`, which holds the image tag) and
[`argocd-apps/stream-kubenex.yaml`](argocd-apps/stream-kubenex.yaml).

- Videos are H.264 MP4 (max 1080p), so the Roku plays them with no transcoding.
- nginx serves `/media/*` with HTTP range requests, so seeking works.
- The Roku cannot run Tailscale. It uses the LAN address `192.168.4.247`.
- Videos live on the SSD (PV `stream-media`, 900 Gi, `Retain`). If the SSD is
  not mounted, the pod does not start. This stops videos from filling the VM disk.
- A NetworkPolicy lets the pod reach DNS and the internet only. It cannot
  reach the LAN, other pods, or Tailscale.
- The API token is the `stream-api` Secret, made with `kubectl create secret`.
- nginx settings are a normal file (`base/nginx/default.conf`). Kustomize
  turns it into a ConfigMap with a hash in its name, so a change restarts the pod.

### Known loose ends

| Item | Effect | Fix |
|---|---|---|
| Cloudflare tunnel routes still point at removed apps (`amanhogan.com`, `diagram.`, `proxmox.`, `tracker.`) | Those hostnames return errors | Delete or change the routes in the Cloudflare dashboard |
| PVC `stream-data` (50 Gi), the old video volume, is out of git but still on the cluster | Uses disk on k3s-agent-2 | When you are sure you do not need it: `kubectl delete pvc stream-data -n stream` (deletes its data) |
| Kubenex `JUPYTER_URL` uses port 8000, but Jupyter listens on 8888 | Python cells fail after a restore | Change the port in the `kubenex` Deployment before you restore |

---

## CI/CD and GitOps

![CI/CD and GitOps](docs/diagrams/cicd-gitops.drawio.svg)

1. You push to the app repo on GitHub.
2. Jenkins polls GitHub every 3 minutes. GitHub cannot reach Jenkins on the
   LAN, so a webhook cannot work.
3. A build pod builds the image with kaniko (no Docker daemon) and pushes
   `<app>:<build>-<commit>` to the in-cluster registry.
4. The same pod runs `kustomize edit set image` on
   `apps/<app>/overlays/prod/kustomization.yaml` in **this** repo and
   pushes to `master`.
5. ArgoCD sees the commit and applies the manifests. The kubelet pulls the
   image over plain HTTP (`platform/k3s/registries.yaml` on every node).

Secrets never go through this flow. Only `.example` files are in git.

### How everything else is deployed

ArgoCD installs the whole cluster from git, not only the apps. You apply one
starting file by hand, `bootstrap/root-app.yaml`. It points ArgoCD at
`argocd-apps/`, where each file is one Application:

| Kind | Source | Examples |
|---|---|---|
| Other people's software | Official Helm chart, pinned version, settings in `platform/<tool>/values.yaml` | Jenkins, Headlamp, Tailscale operator, cert-manager |
| Other people's software where the chart does not fit | Kustomize over the vendor's own YAML, pinned by version | MetalLB |
| Plain YAML for a tool | `platform/<tool>/` | registry, Cloudflare tunnel |
| Your own apps | Kustomize: `apps/<app>/base/` + `apps/<app>/overlays/prod/` | stream-kubenex |

To add something, add a file to `argocd-apps/` and push. Nobody runs
`helm install`. The switch from hand installs is roadmap Phase 2.

---

## Next: the roadmap

![Homelab target after the roadmap](docs/diagrams/homelab-target.drawio.svg)

The plan is in [`docs/roadmap.md`](docs/roadmap.md): a portfolio on
Cloudflare Pages, then a NAS that only stores files (UGREEN DH4300 Plus,
2 × 4 TB mirror) with NFS shares for the cluster and VM backups. The cluster
runs the apps: Jellyfin (on the Intel GPU of k3s-agent-2) and a private drive
(OpenCloud with Keycloak, plus a Python companion service). Remote access
uses Tailscale only. Phase 2 (ArgoCD installs everything) was done on
2026-12-08, and Phase 7 (Tailscale operator) on 2026-12-14.

---

## Before: the data platform (June to October 2026)

The goal was to learn how a lakehouse platform fits together by building
one from open-source parts. **Kubenex** is its web UI, modelled on
Databricks: a SQL editor, notebooks, a data catalog with lineage, a storage
browser, and jobs. The platform was finished, then saved and torn down on
2026-10-25 to free the cluster.

![Data platform architecture](docs/diagrams/data-platform-architecture.drawio.svg)

| Part | Role | Source in this repo |
|---|---|---|
| Kubenex (Next.js) | Web UI | [`archive/manifests/kubenex/`](archive/manifests/kubenex/), [`archive/argocd-apps/kubenex.yaml`](archive/argocd-apps/kubenex.yaml) |
| SQL Gateway (FastAPI) | Turns HTTP into Thrift calls. Keeps query history and scheduled jobs | code in the `kubenex` repo (`deploy/sql-gateway`) |
| Spark Thrift Server | SQL endpoint (HiveServer2), Hive metastore client | [`archive/platform/spark-thrift/`](archive/platform/spark-thrift/) |
| Spark 3.5 master + worker | Runs the queries (worker: 2 cores) | [`archive/platform/spark/`](archive/platform/spark/) |
| PostgreSQL 16 | Hive metastore, query history, Airflow metadata | [`archive/platform/postgres/`](archive/platform/postgres/) |
| MinIO | S3 storage: `raw-data`, `processed-data` (the warehouse) | [`archive/platform/minio/`](archive/platform/minio/) (Helm values) |
| Airflow 2.10 | Runs scheduled notebooks through a factory DAG | [`archive/platform/airflow/`](archive/platform/airflow/) |
| Jupyter | PySpark kernel for Python cells | [`archive/platform/jupyterhub/`](archive/platform/jupyterhub/) |

### How a request moved

![Data platform flows](docs/diagrams/data-platform-flows.drawio.svg)

### Restore it

On the Mac, from the repo root:

```bash
scripts/apps-up.sh
```

This brings back every project app from `~/homelab-archive/apps-latest`
(made by `scripts/apps-save.sh`). Data is not saved: tables and buckets start
empty. Run `DRY_RUN=1 scripts/apps-up.sh` first to see what it would do.
Images must be rebuilt if the registry was reset.

---

## History

| Date (2026) | Milestone |
|---|---|
| Jun 10–13 | Proxmox on 3 mini PCs. k3s cluster on 3 VMs |
| Jun 16–21 | Jenkins + kaniko, registry, ArgoCD, Headlamp. Cloudflare tunnel and `amanhogan.com` |
| Jun 24–Jul 6 | Small web apps: tracker, c4-diagram, proxmox-visualizer (commitments came later). MinIO |
| Aug 3 | Network moved to a new apartment |
| Aug 10–13 | Spark, Jupyter, Postgres, Spark Thrift Server, Airflow |
| Aug 15–Sep | Kubenex, the Databricks-style UI, and the SQL Gateway |
| Oct 25 | Project apps saved and torn down (`scripts/apps-down.sh`) |
| Oct 26–27 | stream-kubenex deployed. 1 TB SSD added for videos |
| Late 2026 | Hardware moved into a 12U rack with a PDU and a GS308E switch |

Planned but never built: Kafka, Delta Lake, MLflow (its database and bucket
were created but never used), monitoring (the `monitoring` namespace is
empty), and the portfolio site. The original plan is in
[`archive/docs/PLAN.md`](archive/docs/PLAN.md).

---

## Repo layout

```
kubernetes-homelab/
├── bootstrap/
│   └── root-app.yaml              # the starting file: apply once, ArgoCD does the rest
├── argocd-apps/                   # one ArgoCD Application per tool or app
│   ├── metallb.yaml registry.yaml cloudflared.yaml traefik.yaml
│   ├── jenkins.yaml headlamp.yaml tailscale-operator.yaml cert-manager.yaml   # Helm charts, pinned versions
│   └── stream-kubenex.yaml
├── platform/                      # settings for each tool
│   ├── metallb/                   # kustomization.yaml (vendor YAML) + IP pool
│   ├── jenkins/ headlamp/         # values.yaml for the Helm charts
│   ├── tailscale-operator/        # values.yaml + ingresses.yaml (the tailnet names)
│   ├── cert-manager/              # values.yaml + the *.amanhogan.com certificate
│   ├── traefik/                   # Traefik settings + routes (the amanhogan.com names)
│   ├── registry/ cloudflare/      # plain YAML
│   └── k3s/                       # node config files, copied to the VMs by hand
├── apps/                          # your own apps, built with Kustomize
│   └── stream-kubenex/
│       ├── base/                  # the YAML, nginx/default.conf
│       └── overlays/prod/      # image tag (Jenkins sets it)
├── scripts/
│   ├── archive.sh                 # save secrets, Helm values, node config (outside git)
│   ├── apps-save.sh apps-down.sh apps-up.sh apps.conf   # save, remove, restore the project apps
├── docs/
│   ├── diagrams/                  # draw.io diagrams (.drawio.svg)
│   ├── roadmap.md                 # next: GitOps layout, portfolio, NAS, Jellyfin, OpenCloud
│   ├── rebuild.md                 # rebuild the cluster from zero
│   ├── setup-log.md               # the original step-by-step setup log
│   └── hp-node-3-thermal-fix.md   # pve3 freeze: cause and fix
└── archive/                       # no longer used: old apps, Kubenex, the data platform (see archive/README.md)
```

## Operate

All commands run **on the Mac**, from the repo root, with `kubectl` pointed at
`100.112.249.53:6443` over Tailscale.

| Task | Command or doc |
|---|---|
| Rebuild the cluster from zero | [`docs/rebuild.md`](docs/rebuild.md) |
| Save secrets, Helm values, node config | `scripts/archive.sh` (writes to `~/homelab-archive/<date>/`) |
| Save / remove / restore the project apps | `scripts/apps-save.sh`, `scripts/apps-down.sh`, `scripts/apps-up.sh` |
| Find drift between git and the cluster | The ArgoCD UI (OutOfSync), or `kubectl diff -k apps/stream-kubenex/overlays/prod` |

Lessons from outages are in [`docs/rebuild.md`](docs/rebuild.md): turn on
Start at boot for every VM, keep cloud-init network config off, set k3s
`node-ip` in one place only, and put the switch uplink in a router LAN port.

---

## What this would look like on AWS

![AWS equivalent](docs/diagrams/aws-equivalent.drawio.svg)

| Homelab part | AWS equivalent | Why |
|---|---|---|
| Proxmox + k3s | **EKS** | AWS runs the control plane and the hypervisor |
| MetalLB + Traefik | **ALB** + AWS Load Balancer Controller | Managed L7 load balancing and TLS |
| Cloudflare tunnel, DNS, WAF | **CloudFront**, **Route 53**, **AWS WAF** | Edge caching, DNS, request filtering |
| Tailscale (admin access) | **Systems Manager Session Manager** | Admin access with IAM, no open ports, every action logged |
| In-cluster registry | **ECR** | Managed, scanned images |
| Jenkins + kaniko | **CodePipeline + CodeBuild** | Pay per build |
| ArgoCD | ArgoCD on EKS | GitOps works the same |
| MinIO | **S3** | MinIO speaks the S3 API |
| Spark + Thrift Server | **EMR on EKS** or **Athena** | Managed Spark and serverless SQL |
| Hive metastore | **Glue Data Catalog** | Managed table metadata |
| Airflow | **MWAA** | Managed Airflow |
| Jupyter | **SageMaker Studio** | Managed notebooks |
| Postgres pod | **RDS for PostgreSQL** | Backups, Multi-AZ, patching |
| local-path PVCs, USB SSD | **EBS** (gp3) | Network disks that move with the pod |

### Security layers, outside in

```
User → Route 53 → CloudFront (edge, geo rules) → WAF (rate limits, bot and OWASP rules)
  → ALB (TLS, OIDC login) → security group (ALB to nodes only)
    → NACL (subnet firewall) → Ingress → pod (NetworkPolicy: default deny)
      → RDS (security group: port 5432 from the EKS nodes only)
```

- **Defense in depth:** each layer adds a check. No single layer is trusted alone.
- **Least privilege:** security groups name other security groups, not CIDRs.
  Pods cannot talk across namespaces unless a policy allows it.
  stream-kubenex already does this with its egress NetworkPolicy.
- **Public vs private subnets:** only the ALB and the NAT gateway have public
  IPs. Nodes and databases are never reachable from the internet.
- **NACLs vs security groups:** NACLs are stateless and work per subnet.
  Security groups are stateful and work per instance.
- **No SSH:** admins use Session Manager or `kubectl` with IAM. CloudTrail logs every action.
