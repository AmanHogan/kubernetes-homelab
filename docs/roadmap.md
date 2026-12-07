# Roadmap: portfolio, NAS, media, and a private drive

Written 2026-12-06. Nothing here is built yet. Do the phases in order. Each
phase ends in something that works on its own, so you can stop after any phase.

![Homelab target](diagrams/homelab-target.drawio.svg)

## Decisions

| Topic | Decision | Why |
|---|---|---|
| Layout | **The NAS stores files. The cluster runs the apps.** | Storage and compute stay separate, as in a company data center. You learn more Kubernetes, and the NAS can be cheaper. |
| Portfolio | Static site on **Cloudflare Pages** at `amanhogan.com` | Free and global. It stays up when the homelab is down. |
| NAS | **UGREEN DH4300 Plus** (4 bays), UGREEN's own OS (UGOS Pro), **2 × 4 TB WD Red Plus (WD40EFPX), new**, mirrored (RAID 1) | About $790. 4 TB usable. Two empty bays to grow. Shares folders over NFS. |
| Media | **Jellyfin on the cluster**, with video conversion on the Intel GPU of k3s-agent-2 | The mini PCs have Intel Quick Sync. The NAS chip is ARM, which is less proven for Jellyfin. |
| Private drive | **OpenCloud** + **Keycloak**, plus a small **Python companion service** | Accounts per person, apps for desktop and phone. You build only the part you want to learn. |
| Remote access | **Tailscale only** for the drive and Jellyfin | Fast (direct WireGuard). Cloudflare rules forbid serving video through a free plan. |
| Proxmox cluster | **Not now** | A cluster does not pool storage. The main gain is HA for the k3s-server VM. Revisit later. |
| VLANs | **Not now** | The eero cannot route VLANs. VLANs need a new router first. |
| Longhorn | **Not used** | Storage is `local-path` now and NFS on the NAS later. |

**Trade-off you accepted:** media and the drive go down when the cluster (or
k3s-agent-2) is down. The NAS keeps your files safe either way.

## Where the work goes

| What | Repo |
|---|---|
| This roadmap, NAS notes, cluster manifests (csi-driver-nfs, Intel GPU plugin, Tailscale operator, Jellyfin, OpenCloud, Keycloak), ArgoCD apps | `kubernetes-homelab` (this repo) |
| Portfolio site | `portfolio` (new repo) |
| Python companion service | `kube-cloud` (its from-scratch drive design is replaced by OpenCloud) |

## Phases

| Phase | Result | Cost | Effort |
|---|---|---|---|
| 0. Checks and cleanup | Known upload speed and NAT type. No stale Cloudflare routes. | $0 | 1 evening |
| 1. Portfolio | `https://amanhogan.com` served by Cloudflare Pages, updated on `git push` | $0 | 1–2 weekends |
| 2. Buy the NAS | DH4300 Plus and 2 × 4 TB disks on the switch | about $790 | 1 order |
| 3. NAS setup | A mirrored pool with NFS shares for media, k8s, and backups | $0 | 1 evening |
| 4. Cluster storage and backups | StorageClass `nfs-nas`. Proxmox VM backups on the NAS. | $0 | 1 weekend |
| 5. GPU for the cluster | k3s-agent-2 sees the Intel GPU; pods can request it | $0 | 1 weekend |
| 6. Tailscale operator | Cluster services on the tailnet with HTTPS names | $0 | 1 evening |
| 7. Jellyfin | Movies on the Roku at home and on the phone away from home | $0 | 1 evening |
| 8. OpenCloud | A private drive with accounts, 20 GiB to start | $0 | 1 weekend |
| 9. Companion service | A Python service that uses the OpenCloud API | $0 | as wanted |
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

| Item | Model | About |
|---|---|---|
| NAS | **UGREEN DH4300 Plus**, diskless (no drives included) | $400 |
| Disks | 2 × **WD Red Plus 4 TB, WD40EFPX**, new, sold by the retailer or WD | $390 |
| **Total** | | **$790** |

- Check the drive model number: WD**40**EFPX is the 4 TB drive. WD20EFRX is
  the 2 TB drive.
- Do not buy "renewed" or "recertified" drives, or drives from third-party
  sellers.
- Connect the NAS to a free GS308E port.

Facts checked 2026-12-06: the DH4300 Plus has a Rockchip RK3588C (ARM),
8 GB RAM (soldered), one 2.5 GbE port, and runs Docker. UGOS Pro shares
over SMB and NFS. It has no iSCSI and no VMs; this plan needs neither.

### Phase 3: NAS setup

1. Set up the NAS with the UGREEN app or browser. Update UGOS Pro first.
2. Give it a static LAN IP outside the hosts (`.210–.222`) and MetalLB
   (`.240–.250`), for example `192.168.4.230`. Reserve it in the eero app.
3. Create one storage pool as **RAID 1** with the two 4 TB disks. The first
   sync takes many hours; let it finish.
4. Create shared folders:

   | Folder | Use | NFS clients |
   |---|---|---|
   | `media` | Movies and shows for Jellyfin | k3s VMs (`192.168.4.220–222`) |
   | `k8s` | Volumes for the cluster (OpenCloud data) | k3s VMs |
   | `backups` | Proxmox vzdump files, `archive.sh` output | Proxmox hosts (`192.168.4.210–212`), Mac |

5. Turn on the NFS service. Give each share access for its clients only.
6. Turn on SMART tests and alerts. If UGOS offers snapshots for these
   folders, turn them on for `k8s` and `backups`.
7. Optional: phone photo backup in the UGREEN app. It runs on the NAS, so
   it keeps working when the cluster is down.

Done when: the pool shows healthy, and the Mac copies a test file to
`media` over SMB.

Upgrade path, for later: add two more disks in the empty bays, or replace
the 4 TB disks one at a time with bigger ones. Check UGOS's own steps
before you do either.

### Phase 4: Cluster storage and backups

1. **Mac**: install `csi-driver-nfs` with Helm. Keep the values in
   `platform/csi-driver-nfs/`. Create StorageClass `nfs-nas` (the `k8s`
   share) with `reclaimPolicy: Retain`.
2. **Mac**: test it with a small PVC and a pod that writes a file. Delete
   the pod and make it again; the file must still be there.
3. **Rule: databases do not go on NFS.** SQLite and Postgres can corrupt on
   NFS. App databases (Jellyfin config, Keycloak's Postgres) use
   `local-path`. Only files (media, OpenCloud data) use the NAS.
4. **Browser (Proxmox), each host**: Datacenter → Storage → Add → NFS, to
   the `backups` share, content "VZDump backup file". Without a cluster, add
   it on each host.
5. **Browser (Proxmox), each host**: add a weekly backup job for the VM.
6. Copy `~/homelab-archive/` to `backups` after each `archive.sh` run.
7. Optional: an off-site copy of `backups` (Backblaze B2 or Cloudflare R2),
   for a 3-2-1 backup.

Done when: a test PVC on `nfs-nas` binds, and one VM is restored from a
vzdump file as a new VM.

### Phase 5: GPU for the cluster

Jellyfin converts video on the Intel GPU (Quick Sync, UHD 630) of **pve3**,
the i5-8500T host of **k3s-agent-2**. It handles H.264 and HEVC; it cannot
encode AV1.

1. **pve3 (root)**: turn on VT-d in the BIOS. Turn on IOMMU on the kernel
   command line (`intel_iommu=on iommu=pt`), then reboot.
2. **pve3 (root)**: give the GPU to the VM. Two ways:
   - **GVT-g** (shares the GPU; pve3 keeps a screen): load `kvmgt`, add
     `i915.enable_gvt=1`, then add PCI device `00:02.0` with an MDev type
     to k3s-agent-2.
   - **Full passthrough** (simpler; pve3 loses its local screen): add PCI
     device `00:02.0` to k3s-agent-2.
3. **k3s-agent-2 (root)**: check that `/dev/dri/renderD128` exists, and that
   `vainfo` lists H.264 and HEVC profiles.
4. **Mac**: install the Intel GPU device plugin (Helm, in
   `platform/intel-gpu/`). Pods ask for the GPU with
   `resources.limits: gpu.intel.com/i915: 1`.

Done when: a test pod that requests the GPU starts on k3s-agent-2 and sees
`/dev/dri`.

### Phase 6: Tailscale operator

1. **Browser (Tailscale admin)**: turn on MagicDNS and HTTPS certificates.
   Create an OAuth client for the operator.
2. **Mac**: install the Tailscale Kubernetes operator with Helm in
   namespace `tailscale`. Create the OAuth secret with `kubectl create secret`,
   or pass it to Helm on the command line. It never goes in git.
3. **Mac**: expose a test service with an Ingress of class `tailscale`.

Done when: a phone on cellular opens `https://<test-name>.<tailnet>.ts.net`.

### Phase 7: Jellyfin

1. Namespace `jellyfin`. One pod, pinned to k3s-agent-2, with the GPU from
   Phase 5.
2. Volumes: the NAS `media` share over NFS, **read-only**. Config and
   database on `local-path` (Phase 4, rule 3).
3. **Home LAN**: a LoadBalancer IP from MetalLB, for the Roku Jellyfin
   channel.
4. **Away from home**: a Tailscale Ingress, for example
   `https://media.<tailnet>.ts.net`.
5. In Jellyfin: turn on Intel QSV hardware acceleration. Make one account
   per person.
6. Optional: point stream-kubenex downloads at the `media` share, so they
   show up in Jellyfin. The 1 TB USB SSD then becomes free.
7. Add `argocd-apps/jellyfin.yaml`, so ArgoCD deploys it from git.

Done when: a 1080p movie plays on the Roku at home and on the phone away
from home, and the Jellyfin dashboard shows hardware transcoding. Run
`tailscale ping <node>` from away: "via DERP" means a relay, an `IP:port`
means a direct path.

### Phase 8: OpenCloud

1. Check every image for AVX first. The nodes have none.
2. Namespace `opencloud`. Deploy Keycloak, with its Postgres on
   `local-path`. Make a realm, a client for OpenCloud, and one user per
   person.
3. Deploy OpenCloud with its Helm chart. Login is OIDC through Keycloak.
   File data on `nfs-nas`.
4. Limit it to **20 GiB** to start. NFS does not enforce the PVC size. Set a
   default quota per user in OpenCloud. If UGOS can set a quota on the
   `k8s` shared folder, set that too.
5. Expose OpenCloud and Keycloak on the tailnet with the operator. Browsers
   must reach Keycloak for the login redirect.
6. Add `argocd-apps/opencloud.yaml`.

Done when: two accounts each see only their own files, the Mac desktop app
syncs a folder, and a phone uploads a photo over Tailscale.

### Phase 9: Companion service (Python)

Repurpose the `kube-cloud` repo. FastAPI, built by Jenkins, deployed by
ArgoCD, the same pattern as stream-kubenex. It calls the OpenCloud API with
a Keycloak service account. Pick the features when you start. Ideas:

- "Send to drive": save a stream-kubenex download into a user's drive.
- A storage report per user.
- A nightly check that compares file checksums with the last run.

### Optional: dev VM (code with git from any laptop)

- A small Ubuntu VM on pve2 (2 vCPU, 4 GB RAM). Each host has about 8 GB
  of RAM not given to a VM yet.
- After Phase 4, put its disk on the NAS (Proxmox NFS storage), not on the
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
- **More space**: two more disks in the empty bays.
- **GPU on a second node**, so Jellyfin can move if k3s-agent-2 is down.
