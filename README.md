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
| `stream` | stream-kubenex: nginx + FastAPI/yt-dlp app, one pod pinned to k3s-agent-2 | `http://192.168.4.247` (LAN only) |
| `cicd` | Jenkins (Helm 5.9.25) | `http://100.112.249.53:30300` · LB `192.168.4.246` |
| `cicd` | Docker registry (plain HTTP) | `192.168.4.245:5001` |
| `argocd` | ArgoCD v3.4.3, one Application: `stream-kubenex` | `https://100.112.249.53:30789` |
| `cloudflare` | cloudflared tunnel | outbound only |
| `kube-system` | Headlamp, Traefik (idle), CoreDNS, local-path, metrics-server | Headlamp `http://100.112.249.53:32526` |
| `metallb-system` | MetalLB controller and speakers | pool `.240–.250` |
| `monitoring` | nothing (made by `platform/namespaces.yaml`) | — |

Proxmox web UIs: `https://192.168.4.210:8006`, `.211:8006`, `.212:8006`.
Credentials are in `HOMELAB-ACCESS.md` (gitignored). Each row there has the
`kubectl` command that fetches the current value.

### stream-kubenex

The app source is in the separate `stream-kubenex` repo. This repo holds only
its deploy files: [`manifests/stream-kubenex/`](manifests/stream-kubenex/) and
[`argocd-apps/stream-kubenex.yaml`](argocd-apps/stream-kubenex.yaml).

- Videos are H.264 MP4 (max 1080p), so the Roku plays them with no transcoding.
- nginx serves `/media/*` with HTTP range requests, so seeking works.
- The Roku cannot run Tailscale. It uses the LAN address `192.168.4.247`.
- Videos live on the SSD (PV `stream-media`, 900 Gi, `Retain`). If the SSD is
  not mounted, the pod does not start. This stops videos from filling the VM disk.
- A NetworkPolicy lets the pod reach DNS and the internet only. It cannot
  reach the LAN, other pods, or Tailscale.
- The API token is the `stream-api` Secret, made with `kubectl create secret`.

### Known loose ends

| Item | Effect | Fix |
|---|---|---|
| Cloudflare tunnel routes still point at removed apps (`amanhogan.com`, `diagram.`, `proxmox.`, `tracker.`) | Those hostnames return errors | Delete or change the routes in the Cloudflare dashboard |
| Traefik has no Ingress | Holds `192.168.4.240` and does nothing | Leave it, or disable it in k3s |
| PVC `stream-data` (50 Gi) is not mounted | Uses disk on k3s-agent-2 | Remove it from `kustomization.yaml`, then `kubectl delete pvc stream-data -n stream` |
| Kubenex `JUPYTER_URL` uses port 8000, but Jupyter listens on 8888 | Python cells fail after a restore | Change the port in the `kubenex` Deployment before you restore |

---

## CI/CD and GitOps

![CI/CD and GitOps](docs/diagrams/cicd-gitops.drawio.svg)

1. You push to the app repo on GitHub.
2. Jenkins polls GitHub every 3 minutes. GitHub cannot reach Jenkins on the
   LAN, so a webhook cannot work.
3. A build pod builds the image with kaniko (no Docker daemon) and pushes
   `<app>:<build>-<commit>` to the in-cluster registry.
4. The same pod changes the image tag in `manifests/<app>/deployment.yaml` in
   **this** repo and pushes to `master`.
5. ArgoCD sees the commit and applies the manifests. The kubelet pulls the
   image over plain HTTP (`platform/k3s/registries.yaml` on every node).

Secrets never go through this flow. Only `.example` files are in git.

---

## Next: the roadmap

![Homelab target after the roadmap](docs/diagrams/homelab-target.drawio.svg)

The plan is in [`docs/roadmap.md`](docs/roadmap.md): a portfolio on
Cloudflare Pages, then a NAS that only stores files (UGREEN DH4300 Plus,
2 × 4 TB mirror) with NFS shares for the cluster and VM backups. The cluster
runs the apps: Jellyfin (on the Intel GPU of k3s-agent-2) and a private drive
(OpenCloud with Keycloak, plus a Python companion service). Remote access
uses Tailscale only. Nothing in it is built yet.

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
| Kubenex (Next.js) | Web UI | [`manifests/kubenex/`](manifests/kubenex/), [`argocd-apps/kubenex.yaml`](argocd-apps/kubenex.yaml) |
| SQL Gateway (FastAPI) | Turns HTTP into Thrift calls. Keeps query history and scheduled jobs | code in the `kubenex` repo (`deploy/sql-gateway`) |
| Spark Thrift Server | SQL endpoint (HiveServer2), Hive metastore client | [`platform/spark-thrift/`](platform/spark-thrift/) |
| Spark 3.5 master + worker | Runs the queries (worker: 2 cores) | [`platform/spark/`](platform/spark/) |
| PostgreSQL 16 | Hive metastore, query history, Airflow metadata | [`platform/postgres/`](platform/postgres/) |
| MinIO | S3 storage: `raw-data`, `processed-data` (the warehouse) | [`platform/minio/`](platform/minio/) (Helm values) |
| Airflow 2.10 | Runs scheduled notebooks through a factory DAG | [`platform/airflow/`](platform/airflow/) |
| Jupyter | PySpark kernel for Python cells | [`platform/jupyterhub/`](platform/jupyterhub/) |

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
├── argocd-apps/
│   ├── stream-kubenex.yaml        # running
│   └── kubenex.yaml               # data platform UI (stopped)
├── manifests/                     # ArgoCD syncs these
│   ├── stream-kubenex/            # running
│   └── kubenex/                   # stopped; Jenkins in the kubenex repo writes here
├── platform/
│   ├── k3s/                       # node config: registries.yaml, server config
│   ├── metallb/ registry/ jenkins/ headlamp/ cloudflare/ namespaces.yaml   # infrastructure (running)
│   └── postgres/ spark/ spark-thrift/ airflow/ jupyterhub/ minio/          # data platform (stopped)
├── scripts/
│   ├── archive.sh                 # save secrets, Helm values, node config (outside git)
│   ├── apps-save.sh apps-down.sh apps-up.sh apps.conf   # save, remove, restore the project apps
├── docs/
│   ├── diagrams/                  # draw.io diagrams (.drawio.svg)
│   ├── roadmap.md                 # next: portfolio, NAS, Jellyfin, OpenCloud
│   ├── rebuild.md                 # rebuild the cluster from zero
│   ├── setup-log.md               # the original step-by-step setup log
│   └── hp-node-3-thermal-fix.md   # pve3 freeze: cause and fix
└── archive/                       # no longer used: old apps, old plan (see archive/README.md)
```

## Operate

All commands run **on the Mac**, from the repo root, with `kubectl` pointed at
`100.112.249.53:6443` over Tailscale.

| Task | Command or doc |
|---|---|
| Rebuild the cluster from zero | [`docs/rebuild.md`](docs/rebuild.md) |
| Save secrets, Helm values, node config | `scripts/archive.sh` (writes to `~/homelab-archive/<date>/`) |
| Save / remove / restore the project apps | `scripts/apps-save.sh`, `scripts/apps-down.sh`, `scripts/apps-up.sh` |
| Find drift between git and the cluster | `kubectl diff -k manifests/stream-kubenex` |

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
