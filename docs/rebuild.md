# Rebuild the Cluster from Zero

This guide rebuilds the whole cluster from this repo plus one archive folder.
It does **not** restore data. Postgres tables, MinIO files, MongoDB, and the
images in the local registry start empty.

Steps 1–3 and 5 rebuild the cluster as it runs now (see the README). Step 4,
the data platform, is optional: it was torn down on 2026-10-25.

Since 2026-12-08, ArgoCD installs everything after k3s. You install ArgoCD,
restore the Secrets, and apply one starting file (`bootstrap/root-app.yaml`).

`docs/setup-log.md` explains *why* each step exists. This file is the short,
current version: the right IPs, 3 nodes, and pinned versions.

## Before you start

You need:

- **This repo** on the Mac.
- **An archive folder**, made by `scripts/archive.sh` while the old cluster
  was running. It lives in `~/homelab-archive/<date>/` and holds the secrets,
  Helm values, versions, and node config.
- **Tailscale** on the Mac.

If `secrets.json` was encrypted, decrypt it first:

```bash
gpg -d ~/homelab-archive/<date>/secrets.json.gpg > ~/homelab-archive/<date>/secrets.json
```

## Versions captured on 2026-10-25

| Part | Version |
|---|---|
| k3s | v1.36.2+k3s1 |
| ArgoCD | v3.4.3 |
| MetalLB | v0.14.8 |
| Helm: jenkins | jenkins-5.9.25 (pinned in `argocd-apps/jenkins.yaml`) |
| Helm: minio | minio-5.4.0 (archived) |
| Helm: headlamp | headlamp-0.42.0 (pinned in `argocd-apps/headlamp.yaml`) |

`versions.txt` in the archive has every image tag.

## Addresses

| Host | LAN IP | Runs |
|---|---|---|
| pve1 | 192.168.4.210 | VM `k3s-server` (192.168.4.220) |
| pve2 | 192.168.4.211 | VM `k3s-agent` (192.168.4.221) |
| pve3 | 192.168.4.212 | VM `k3s-agent-2` (192.168.4.222) |

Gateway: `192.168.4.1`. MetalLB pool: `192.168.4.240–250`. Registry: `192.168.4.245:5001`.

---

## 1. Proxmox and VMs

Follow `setup-log.md` Phase 0 and Phase 1 to install Proxmox and create one
Ubuntu 22.04 VM on each host. Then, **on each Proxmox host**:

```bash
qm set <VMID> --onboot 1
```

Without this, the VM stays off after a power cut.

**On each VM**, before you install k3s:

```bash
# Stop cloud-init from replacing the static IP on every reboot
echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg

# Kubernetes needs swap off
sudo swapoff -a && sudo sed -i '/ swap / s/^/#/' /etc/fstab

# Trust the plain-HTTP in-cluster registry
sudo mkdir -p /etc/rancher/k3s
```

Then copy `platform/k3s/registries.yaml` to `/etc/rancher/k3s/registries.yaml`
on **every** VM. Copy `platform/k3s/server-config.yaml` to
`/etc/rancher/k3s/config.yaml` on **k3s-server only**.

Install Tailscale on each VM (`setup-log.md` Phase 1, Step 7).

**SSH with keys only.** Do this on the 3 VMs and the 3 Proxmox hosts, **from the
Mac**, after the names in `~/.ssh/config` work. First copy the key (it asks for
the password one last time), then turn passwords off:

```bash
for h in server agent-1 agent-2 pve1 pve2 pve3; do ssh-copy-id -i ~/.ssh/id_ed25519.pub $h; done
for h in server agent-1 agent-2; do ssh -t -o PasswordAuthentication=no $h "printf 'PasswordAuthentication no\nKbdInteractiveAuthentication no\n' | sudo tee /etc/ssh/sshd_config.d/10-keys-only.conf >/dev/null && sudo sshd -t && sudo systemctl reload ssh && sudo sshd -T | grep -i ^passwordauth"; done
for h in pve1 pve2 pve3; do ssh -o PasswordAuthentication=no $h "printf 'PasswordAuthentication no\nKbdInteractiveAuthentication no\n' > /etc/ssh/sshd_config.d/10-keys-only.conf && sshd -t && systemctl reload ssh && sshd -T | grep -i ^passwordauth"; done
```

Each host must print `passwordauthentication no`. If you lose the key, log in with
the password on the Proxmox web page (**Shell** for a host, **Console** for a VM)
and delete that file.

## 2. k3s

Set `node-ip` in **one place only**: the install flag below. If it is also in
`config.yaml`, k3s joins the two values as `"IP,IP"` and kubelet crash-loops
with no clear error.

**On k3s-server:**

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.36.2+k3s1 sh -s - server \
  --write-kubeconfig-mode 644 \
  --disable servicelb \
  --node-ip=192.168.4.220 \
  --tls-san=192.168.4.220 \
  --tls-san=k3s-server

sudo cat /var/lib/rancher/k3s/server/node-token   # copy this
```

**On k3s-agent** (then the same on **k3s-agent-2** with `.222`):

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.36.2+k3s1 \
  K3S_URL=https://192.168.4.220:6443 K3S_TOKEN=<TOKEN> sh -s - agent \
  --node-ip=192.168.4.221
```

**On the Mac**, copy the kubeconfig and point it at the Tailscale IP:

```bash
scp aman@100.112.249.53:/etc/rancher/k3s/k3s.yaml ~/.kube/config
sed -i '' 's/127.0.0.1/100.112.249.53/' ~/.kube/config
kubectl get nodes        # all 3 Ready
```

The Tailscale IP may change on a fresh Tailscale install. If it does,
update the IP above, `platform/k3s/server-config.yaml`, and every
`100.112.249.53` in the docs.

## 3. ArgoCD and the starting file

ArgoCD installs everything else from git. You only install ArgoCD by hand,
make the namespaces that hold hand-made Secrets, restore those Secrets, and
apply the starting file.

**On the Mac**, from the repo root:

```bash
# ArgoCD. --server-side is required: the ApplicationSet CRD is too large for
# a normal apply, and without it the applicationset-controller crash-loops.
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.4.3/manifests/install.yaml
kubectl patch svc argocd-server -n argocd \
  -p '{"spec":{"type":"NodePort","ports":[{"name":"https","port":443,"nodePort":30789}]}}'

# Namespaces for the Secrets below. ArgoCD takes them over later.
for ns in cicd cloudflare stream tailscale cert-manager; do kubectl create namespace $ns; done

# Secrets, from the archive. secrets.json also holds the secrets of apps that
# are torn down. kubectl prints "namespaces ... not found" for those and still
# applies the rest. Make those namespaces first if you plan to restore the apps.
kubectl apply -f ~/homelab-archive/<date>/secrets.json

# The starting file. ArgoCD reads argocd-apps/ and creates one Application per file.
kubectl apply -f bootstrap/root-app.yaml
```

If `secrets.json` has no `cicd/jenkins` Secret (archives made before
2026-12-08), make one. The command is in `platform/jenkins/values.yaml`. If it
has no `tailscale/operator-oauth` Secret, see roadmap Phase 7, steps 3 and 4. If
it has no `cert-manager/cloudflare-api-token` Secret, see the top of
`platform/cert-manager/certificate.yaml`.

Before you apply the starting file, delete the old `argocd`, `jenkins`,
`headlamp`, `stream`, `homelab` and `tailscale-operator` machines in the
Tailscale admin page. If you do not, the new ones get names like `jenkins-1`.

After the rebuild, the `homelab` machine has a new address. Put it in the
`*.amanhogan.com` record at Cloudflare ("DNS only"). To see it:

```bash
kubectl get svc traefik-tailscale -n kube-system -o jsonpath='{.status.loadBalancer.ingress[*].ip}'
```

Each Application deploys one part:

| Application | What it deploys | Source |
|---|---|---|
| `metallb` | Load balancer IPs `192.168.4.240–250` | `platform/metallb/` (vendor YAML, v0.14.8) |
| `registry` | Image registry `192.168.4.245:5001` | `platform/registry/` |
| `jenkins` | Jenkins in `cicd` | Helm chart 5.9.25 + `platform/jenkins/values.yaml` |
| `headlamp` | Headlamp on NodePort 32526 | Helm chart 0.42.0 + `platform/headlamp/` |
| `cloudflared` | Cloudflare tunnel | `platform/cloudflare/` |
| `stream-kubenex` | The stream app | `apps/stream-kubenex/overlays/prod` |
| `tailscale-operator` | Tailnet names with HTTPS for ArgoCD, Jenkins, Headlamp and the stream app | Helm chart 1.106.5 + `platform/tailscale-operator/` |
| `cert-manager` | The HTTPS certificate for `*.amanhogan.com` | Helm chart v1.21.3 + `platform/cert-manager/` |
| `traefik` | The private names under `amanhogan.com`: Traefik settings and routes | `platform/traefik/` |

All Applications sync by themselves. On a new cluster some fail at first
(for example, MetalLB's IP pool before its webhook is up, or Services that
wait for an IP). ArgoCD retries, and they turn Healthy within a few minutes.

## 4. Data platform (optional)

The easy way is `scripts/apps-up.sh` (see the last section). Its files moved to
`archive/` on 2026-12-08. To build it from the repo instead, apply in this
order. Each one depends on the one before it.

```bash
kubectl create namespace data-platform
kubectl create namespace kubenex
helm repo add minio https://charts.min.io/
helm install minio minio/minio --version 5.4.0 -n data-platform -f archive/platform/minio/values.yaml
kubectl apply -f archive/platform/postgres/postgres.yaml
kubectl -n data-platform rollout status deploy/postgres --timeout=5m

kubectl apply -f archive/platform/spark/spark.yaml
kubectl apply -f archive/platform/spark-thrift/spark-thrift.yaml
kubectl apply -f archive/platform/airflow/airflow.yaml
kubectl apply -f archive/platform/jupyterhub/jupyterhub.yaml

# SQL gateway (code lives in the kubenex repo)
~/dev/kubenex/deploy/sql-gateway/deploy.sh
```

MinIO's chart creates the 4 buckets on first boot. Then add the Kubenex app:
`kubectl apply -f archive/argocd-apps/kubenex.yaml`. Before that, fix
`JUPYTER_URL` in `archive/manifests/kubenex/deployment.yaml`: it says port
8000, but Jupyter listens on 8888.

## 5. Apps

The stream app came up in step 3. **Its pod stays in `ImagePullBackOff`
until its image is rebuilt**, because the new registry is empty. Run the
stream-kubenex Jenkins job. It builds the image and sets the tag in
`apps/stream-kubenex/overlays/prod/kustomization.yaml`.

Old apps (c4-diagram, commitments, tracker, proxmox-visualizer, kubenex) are
in `archive/`. See `archive/README.md` to bring one back.

`stream-kubenex` also needs its API token Secret before its pod can start.
It comes back from `secrets.json`. If it is missing
(see `apps/stream-kubenex/base/secret.yaml.example`):

```bash
kubectl create secret generic stream-api -n stream --from-literal=token="$(openssl rand -hex 32)"
```

`stream-kubenex` keeps its videos on an external SSD attached to pve3 and passed
through to k3s-agent-2 (`scsi1`, by-id path), mounted at `/mnt/stream-media` via
fstab with `nofail`. The pod only starts if `/mnt/stream-media/stream` exists,
which it does only when the drive is mounted (`apps/stream-kubenex/base/media-volume.yaml`).

Jenkins starts fresh: re-add the GitHub credentials and pipeline jobs
(`setup-log.md` Phase 2).

## 6. Check

```bash
kubectl get nodes
kubectl get pods -A | grep -v -E "Running|Completed"
kubectl get applications -n argocd
```

New password for ArgoCD, and the Headlamp token (the Jenkins password came
back from `secrets.json`, or from the Secret you made in step 3):

```bash
kubectl get secret jenkins -n cicd -o jsonpath='{.data.jenkins-admin-password}' | base64 -d
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
kubectl create token headlamp-admin -n kube-system --duration=8760h
```

Update `HOMELAB-ACCESS.md` with the new values.

## Tear down or restore only the project apps

The project apps (kubenex, tracker, proxmox-visualizer, c4-diagram,
commitments, data-platform, portfolio) can be removed and restored without
touching the infrastructure. The list lives in `scripts/apps.conf`. They were
saved and removed on 2026-10-25. stream-kubenex is not in the list: it runs now.
`apps-up.sh` points ArgoCD at `archive/manifests/<app>` for the apps that
were moved to `archive/`.

```bash
scripts/apps-save.sh    # save them exactly as they run now (no data)
scripts/apps-down.sh    # save, then delete them; asks you to type "yes"
scripts/apps-up.sh      # bring them back from the latest save
```

Saves go to `~/homelab-archive/apps-<timestamp>/`. They come straight from the
live cluster, so they also capture things that were never committed to git.
Add `DRY_RUN=1` in front of `apps-down.sh` or `apps-up.sh` to see what
would happen without changing anything.

## Keep the archive current

Run this after any change to secrets, Helm values, or node config:

```bash
scripts/archive.sh
```
