# Roadmap: portfolio, NAS, media, and a private drive

Written 2026-12-06. Nothing here is built yet. Do the phases in order. Each
phase ends in something that works on its own, so you can stop after any phase.

![Homelab target](diagrams/homelab-target.drawio.svg)

## Decisions

| Topic | Decision | Why |
|---|---|---|
| Portfolio | Static site on **Cloudflare Pages** at `amanhogan.com` | Free, global, no cluster needed. It stays up when the homelab is down. |
| NAS | **4-bay** box, **TrueNAS Community Edition**, **2 × 8 TB** ZFS mirror (RAID 1) | 8 TB usable. Two empty bays to grow. No 2-bay box to sell later. ZFS pools move to any TrueNAS box. |
| Media | **Jellyfin on the NAS** | The data is local to it. Intel Quick Sync on the NAS transcodes. |
| Private drive | **OpenCloud** + **Keycloak**, plus a small **Python companion service** | Accounts per person, apps for desktop and phone. You build only the part you want to learn. |
| Remote access | **Tailscale only** for the drive and Jellyfin | Fast (direct WireGuard). Cloudflare rules forbid serving video through a free plan. |
| Proxmox cluster | **Not now** | A cluster does not pool storage. The main gain is HA for the k3s-server VM. Revisit later. |
| VLANs | **Not now** | The eero cannot route VLANs. VLANs need a new router first. |
| Longhorn | **Not used** | Storage is `local-path` now and NFS on the NAS later. |

## Where the work goes

| What | Repo |
|---|---|
| This roadmap, NAS notes, cluster manifests (csi-driver-nfs, Tailscale operator, OpenCloud, Keycloak), ArgoCD apps | `kubernetes-homelab` (this repo) |
| Portfolio site | `portfolio` (new repo) |
| Python companion service | `kube-cloud` (its from-scratch drive design is replaced by OpenCloud) |

## Phases

| Phase | Result | Cost | Effort |
|---|---|---|---|
| 0. Checks and cleanup | Known upload speed and NAT type. No stale Cloudflare routes. | $0 | 1 evening |
| 1. Portfolio | `https://amanhogan.com` served by Cloudflare Pages, updated on `git push` | $0 | 1–2 weekends |
| 2. Buy the NAS | 4-bay box and 2 × 8 TB disks on the switch | about $1,350 | save up |
| 3. TrueNAS | A healthy mirror pool with datasets, snapshots, and scrubs | $0 | 1 evening |
| 4. Jellyfin | Movies on the Roku at home and on the phone away from home | $0 | 1 evening |
| 5. Cluster storage and backups | StorageClass `nfs-nas`. Proxmox VM backups on the NAS. | $0 | 1 weekend |
| 6. Tailscale operator | Cluster services on the tailnet with HTTPS names | $0 | 1 evening |
| 7. OpenCloud | A private drive with accounts, 20 GiB to start | $0 | 1 weekend |
| 8. Companion service | A Python service that uses the OpenCloud API | $0 | as wanted |
| Optional: dev VM | Code with git on a VM, from any laptop | $0 | 1 evening |

---

### Phase 0: Checks and cleanup

1. **Mac**: check for carrier NAT (CGNAT). Compare the public IP with the WAN
   IP in the eero app (Settings → Network settings → the internet section).

   ```bash
   curl -s https://ifconfig.me
   ```

   The same IP means no CGNAT. A different IP, or a WAN IP in
   `100.64.0.0/10`, means CGNAT. Tailscale still works with CGNAT, but more
   connections go through its slower relays.
2. **Mac**: run a speed test and write down the **upload** speed. It caps
   streaming away from home. 1080p needs about 5–10 Mbps per stream.
3. **Browser (Cloudflare dashboard)**: delete the tunnel routes to removed
   apps: `diagram.`, `proxmox.`, `tracker.`. Leave `amanhogan.com` until
   Phase 1 replaces it.
4. Optional, **Mac**: remove the unused PVC `stream-data` (see "Known loose
   ends" in the README).

Done when: the README "Known loose ends" table has no Cloudflare row.

### Phase 1: Portfolio on Cloudflare Pages

1. Create the `portfolio` repo. Use any static site tool (or plain HTML).
   Content: about, resume, projects (this repo and its diagrams, Kubenex,
   stream-kubenex), contact.
2. **Browser (Cloudflare)**: Workers & Pages → Create → Pages → connect the
   GitHub repo. Set the build command and the output folder.
3. **Browser (Cloudflare)**: remove the tunnel route and DNS record for
   `amanhogan.com`, then add `amanhogan.com` and `www.amanhogan.com` as
   custom domains of the Pages project. The tunnel record and the Pages
   record cannot both own the same name.
4. Keep `cloudflared` running. It serves no routes now, but later small
   public apps can use it.

Done when: `https://amanhogan.com` loads, and a `git push` to the
portfolio repo changes the live site.

### Phase 2: Buy the NAS

| Item | Choice | About |
|---|---|---|
| NAS | 4-bay, Intel CPU with Quick Sync, runs TrueNAS (for example UGREEN DXP4800 Plus) | $650 |
| Disks | 2 × 8 TB NAS disks (WD Red Plus or Seagate IronWolf) | $340–350 each |
| Optional | A small UPS for the NAS, so it shuts down cleanly in a power cut | |

- Buy the two disks from different shops or batches. Disks from one batch
  tend to fail close together.
- Connect the NAS to a free GS308E port.
- Check the vendor's warranty terms before you replace its OS with TrueNAS.

### Phase 3: TrueNAS

1. Install TrueNAS Community Edition on the NAS boot drive, not on the data
   disks.
2. Give it a static LAN IP outside the hosts (`.210–.222`) and MetalLB
   (`.240–.250`). For example `192.168.4.230`. Reserve it in the eero app.
3. Create pool `tank` as a **mirror** of the two 8 TB disks.
4. Create datasets:

   | Dataset | Use | Snapshots |
   |---|---|---|
   | `tank/media` | Movies and shows (Jellyfin) | daily, keep 2 weeks |
   | `tank/k8s` | NFS share for the cluster | hourly, keep 2 days; daily, keep 2 weeks |
   | `tank/backups` | Proxmox vzdump files, `archive.sh` output | daily, keep 2 weeks |

5. Schedule a monthly scrub and SMART tests. Turn on email alerts.

Done when: the pool shows healthy, and the Mac copies a test file to it over SMB.

Upgrade path, for later: add two more disks as a second mirror (the pool
grows), or replace the 8 TB disks one at a time with bigger ones.

### Phase 4: Jellyfin

1. Install Jellyfin from the TrueNAS apps. Mount `tank/media` read-only.
   Pass the Intel GPU (`/dev/dri`) to the app, and turn on Quick Sync in
   Jellyfin's playback settings.
2. Make one Jellyfin account per person.
3. Install the Tailscale app on TrueNAS and sign it in to your tailnet.
4. **Roku**: install the Jellyfin channel and connect to the NAS LAN IP.
5. **Phone (cellular, Tailscale on)**: open Jellyfin by its tailnet name.
   Run `tailscale ping <nas>` from a laptop away from home: "via DERP"
   means a relay, an `IP:port` means a direct path.
6. Optional: point stream-kubenex downloads at `tank/media` over NFS, so
   they show up in Jellyfin. The 1 TB USB SSD then becomes free.

Done when: a 1080p movie plays on the Roku at home and on the phone away
from home.

### Phase 5: Cluster storage and backups

1. **TrueNAS**: share `tank/k8s` over NFS. Allow only the three k3s VM IPs
   (`192.168.4.220–222`).
2. **Mac**: install `csi-driver-nfs` with Helm. Keep the values in
   `platform/csi-driver-nfs/`. Create StorageClass `nfs-nas` with
   `reclaimPolicy: Retain`.
3. **Mac**: test it with a small PVC and a pod that writes a file. Delete
   the pod and make it again; the file must still be there.
4. **Browser (Proxmox), each host**: Datacenter → Storage → Add → NFS, to
   `tank/backups`, content "VZDump backup file". Without a cluster, add it
   on each host.
5. **Browser (Proxmox), each host**: add a weekly backup job for the VM.
6. Copy `~/homelab-archive/` to `tank/backups` after each `archive.sh` run.
7. Optional: an off-site copy of `tank/backups` with TrueNAS Cloud Sync
   (Backblaze B2 or Cloudflare R2). This gives a 3-2-1 backup.

Done when: a test PVC on `nfs-nas` binds, and one VM is restored from a
vzdump file as a new VM.

### Phase 6: Tailscale operator

1. **Browser (Tailscale admin)**: turn on MagicDNS and HTTPS certificates.
   Create an OAuth client for the operator.
2. **Mac**: install the Tailscale Kubernetes operator with Helm in
   namespace `tailscale`. Create the OAuth secret with `kubectl create secret`,
   or pass it to Helm on the command line. It never goes in git.
3. **Mac**: expose a test service with an Ingress of class `tailscale`.

Done when: a phone on cellular opens `https://<test-name>.<tailnet>.ts.net`.

### Phase 7: OpenCloud

1. Check every image for AVX first. The nodes have none.
2. Namespace `opencloud`. Deploy Keycloak (with its database on `nfs-nas`).
   Make a realm, a client for OpenCloud, and one user per person.
3. Deploy OpenCloud with its Helm chart. Login is OIDC through Keycloak.
   Data PVC on `nfs-nas`.
4. Limit it to **20 GiB** to start. NFS does not enforce the PVC size, so set
   a ZFS quota on the dataset (for example a child dataset `tank/k8s/opencloud`
   with `quota=20G`), and a default quota per user in OpenCloud.
5. Expose OpenCloud and Keycloak on the tailnet with the operator. Browsers
   must reach Keycloak for the login redirect.
6. Add `argocd-apps/opencloud.yaml`, so ArgoCD deploys it from git.

Done when: two accounts each see only their own files, the Mac desktop app
syncs a folder, and a phone uploads a photo over Tailscale.

### Phase 8: Companion service (Python)

Repurpose the `kube-cloud` repo. FastAPI, built by Jenkins, deployed by
ArgoCD, the same pattern as stream-kubenex. It calls the OpenCloud API with
a Keycloak service account. Pick the features when you start. Ideas:

- "Send to drive": save a stream-kubenex download into a user's drive.
- A storage report per user.
- A nightly check that compares file checksums with the last run.

### Optional: dev VM (code with git from any laptop)

- A small Ubuntu VM on pve2 or pve3 (2 vCPU, 4 GB RAM). Each host has
  about 8 GB of RAM not given to a VM yet.
- After Phase 5, put its disk on the NAS (Proxmox NFS storage), not on the
  over-committed thin pool.
- Make a GitHub SSH key on the VM, or use SSH agent forwarding so the key
  stays on the laptop.
- At home, any laptop on the LAN reaches it at its `192.168.4.x` IP. Away
  from home, the laptop needs Tailscale.
- Use VS Code Remote-SSH: the editor runs on the laptop; files, git, and
  builds run on the VM.

## Later, not planned

- **Proxmox cluster**, for HA of the k3s-server VM. HA needs the VM disk on
  shared storage (the NAS). The cluster needs 2 of 3 hosts up to start VMs.
- **VLANs**, after a router that can route them (OPNsense, UniFi, Omada),
  with the eero in bridge mode.
- **Bigger pool**: a second mirror pair in the two empty bays.
