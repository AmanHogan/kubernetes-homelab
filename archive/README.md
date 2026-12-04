# Archive

Files that no longer match anything in the cluster. They stay in git as a
record, and so the apps can come back. Nothing here is applied by ArgoCD
unless you apply the Application yourself.

Archived on 2026-12-04. The folders keep their old layout under `archive/`.

| Path | What it was | Ran until |
|---|---|---|
| `argocd-apps/`, `manifests/c4-diagram/`, `platform/c4-diagram-mongodb/` | c4-diagram: C4 diagram editor (Next.js + MongoDB), `diagram.amanhogan.com` | 2026-10-25 |
| `argocd-apps/`, `manifests/commitments/`, `platform/mongodb/` | commitments: web version of the commitments app (Next.js + MongoDB) | 2026-10-25 |
| `argocd-apps/`, `manifests/tracker/`, `platform/tracker-mongodb/` | tracker (Next.js + MongoDB), `tracker.amanhogan.com` | 2026-10-25 |
| `argocd-apps/`, `manifests/proxmox-visualizer/` | proxmox-visualizer: Proxmox dashboard, `proxmox.amanhogan.com` | 2026-10-25 |
| `docs/PLAN.md` | The original build plan, by phase | — |
| `docs/learning-path.md` | The data platform learning roadmap | — |
| `docs/databricks-ui-architecture.md` | The first design for the Kubenex UI | — |
| `docs/images/` | Screenshots of proxmox-visualizer and c4-diagram | — |

The data platform (Postgres, Spark, Thrift Server, Airflow, Jupyter, MinIO)
and Kubenex are **not** here. Their files stay in `platform/` and
`manifests/kubenex/`, because `scripts/apps-up.sh` and the kubenex Jenkins job
use those paths.

## Bring an app back

The ArgoCD Applications here already point at `archive/manifests/<app>`.

On the Mac, from the repo root:

```bash
scripts/apps-up.sh
```

`apps-up.sh` restores every saved app from `~/homelab-archive/apps-latest`. It
rewrites the ArgoCD path to `archive/manifests/<app>` for each app archived
here. The app's Secret and MongoDB come back from the save. Their data does not.

To bring back one app only, apply its namespace and Secret from the save,
then its Application:

```bash
kubectl apply -f archive/argocd-apps/<app>.yaml
```

The app image must be in the registry (`192.168.4.245:5001/<app>`). Rebuild it
with its Jenkins job if the registry was reset. To use the app in public again,
add its route back to the Cloudflare tunnel.
