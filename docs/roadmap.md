# Roadmap: portfolio, NAS, media, and a private drive

Written 2026-12-06. Phase 2 was done on 2026-12-08; nothing else is built
yet. Do the phases in order. Each phase ends in something that works on its
own, so you can stop after any phase.

![Homelab target](diagrams/homelab-target.drawio.svg)

## Decisions

| Topic | Decision | Why |
|---|---|---|
| Layout | **The NAS stores files. The cluster runs the apps.** | Storage and compute stay separate, as in a company data center. You learn more Kubernetes, and the NAS can be cheaper. |
| Portfolio | Static site on **Cloudflare Pages** at `amanhogan.com` | Free and global. It stays up when the homelab is down. |
| NAS | **UGREEN DH4300 Plus** (4 bays), UGREEN's own OS (UGOS Pro), **2 × 8 TB WD Red Plus (WD80EFPX), new**, mirrored (RAID 1) | About $1,050–1,150. 8 TB usable, two empty bays to grow. Changed from 2 × 4 TB on 2026-12-19: movies, shows, photos, device backups and old games could reach 2.5–5 TB in 5 years, and 8 TB drives cost the same per TB. Shares folders over NFS. |
| Irreplaceable files | **A second copy on the 1 TB SSD**, once the videos move off it (Phase 8) | The mirror protects against a dead drive, not against deleting a file by mistake. Photos, code and device backups cannot be downloaded again. |
| Media | **Jellyfin on the cluster**, with video conversion on the Intel GPU of k3s-agent-2 | The mini PCs have Intel Quick Sync. The NAS chip is ARM, which is less proven for Jellyfin. |
| Private drive | **OpenCloud** + **Keycloak**, plus a small **Python companion service** | Accounts per person, apps for desktop and phone. You build only the part you want to learn. |
| Remote access | **Tailscale only** for the drive and Jellyfin | Fast (direct WireGuard). Cloudflare rules forbid serving video through a free plan. |
| Proxmox cluster | **Not now** | A cluster does not pool storage. The main gain is HA for the k3s-server VM. Revisit later. |
| VLANs | **Not now** | The eero cannot route VLANs. VLANs need a new router first. |
| Longhorn | **Not used** | Storage is `local-path` now and NFS on the NAS later. |
| Deploys | **ArgoCD installs everything from git.** Other people's software: the official Helm chart, a pinned version, and a settings file. Your own apps: Kustomize, with `base/` and `overlays/prod/` (one overlay per environment; `prod` is the homelab cluster). One starting file: `bootstrap/root-app.yaml`. | The company pattern. A rebuild is: install k3s, install ArgoCD, restore Secrets, apply one file. |
| Secrets | **Made by hand** with `kubectl create secret`. Only `.example` files go in git. | Locked Secrets in git (Sealed Secrets) can come later. |

**Trade-off you accepted:** media and the drive go down when the cluster (or
k3s-agent-2) is down. The NAS keeps your files safe either way.

## Where the work goes

| What | Repo |
|---|---|
| This roadmap, NAS notes, ArgoCD Applications (`argocd-apps/`), settings for other people's software (`platform/<tool>/`), YAML for your own apps (`apps/<app>/`) | `kubernetes-homelab` (this repo) |
| Portfolio site | `portfolio` (new repo) |
| Python companion service | `kube-cloud` (its from-scratch drive design is replaced by OpenCloud) |

## Phases

| Phase | Result | Cost | Effort |
|---|---|---|---|
| 0. Checks and cleanup | Known upload speed and NAT type. No stale Cloudflare routes. | $0 | 1 evening |
| 1. Portfolio | `https://amanhogan.com` served by Cloudflare Pages, updated on `git push` | $0 | 1–2 weekends |
| 2. GitOps layout (**done 2026-12-08**) | ArgoCD installs everything from git, from one starting file | $0 | 1 evening |
| 3. Buy the NAS | DH4300 Plus and 2 × 8 TB disks on the switch | about $1,050–1,150 | 1 order |
| 4. NAS setup | A mirrored pool with NFS shares for media, k8s, and backups | $0 | 1 evening |
| 5. Cluster storage and backups | StorageClass `nfs-nas`. Proxmox VM backups on the NAS. | $0 | 1 weekend |
| 6. GPU for the cluster | k3s-agent-2 sees the Intel GPU; pods can request it | $0 | 1 weekend |
| 7. Tailscale operator (**done 2026-12-14**) | Cluster services on the tailnet with HTTPS names | $0 | 1 evening |
| 8. Jellyfin | Movies on the Roku at home and on the phone away from home | $0 | 1 evening |
| 9. OpenCloud | A private drive with accounts, 20 GiB to start | $0 | 1 weekend |
| 10. Companion service | A Python service that uses the OpenCloud API | $0 | as wanted |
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
4. Optional, **Mac**: delete the unused PVC `stream-data` (see "Known loose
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

### Phase 2: GitOps layout

ArgoCD installs everything. One starting file, `bootstrap/root-app.yaml`,
points ArgoCD at `argocd-apps/`. Each file there is one Application.

| Kind | How | Example |
|---|---|---|
| Other people's software with a usable Helm chart | Application with the chart, a pinned version, and `platform/<tool>/values.yaml` | Jenkins, Headlamp |
| Other people's software where the chart does not fit | Application with Kustomize over the vendor's own YAML, pinned by version in the URL | MetalLB, Intel GPU plugin |
| Your own plain YAML for a tool | Application on `platform/<tool>/` | registry, Cloudflare tunnel |
| Your own apps | Application on `apps/<app>/overlays/prod`, which builds on `apps/<app>/base` | stream-kubenex |

The repo files are done (2026-12-08). These steps switch the cluster over.

**Already checked on 2026-12-08:**
- `kubectl diff` shows no difference for the registry, the tunnel, the MetalLB
  pool and the Headlamp account.
- Helm renders of Jenkins and Headlamp match the live installs.
- The only expected changes:
  - The stream app gets a new ConfigMap name (`stream-nginx-<hash>`), so its
    pod restarts once. Its strategy is Recreate, so the Roku has about a
    minute without the app.
  - The Jenkins chart no longer makes the password Secret
    (`existingSecret: jenkins`). The live Secret stays, with the same
    password.
  - Headlamp's port moves from a hand patch into `values.yaml`.
  - The stream app's objects get standard labels (`app.kubernetes.io/name`,
    `app.kubernetes.io/part-of`, `environment: prod`). Selectors do not change.
  - `stream-data` (the old video volume) leaves git. It has `Prune=false`, so
    ArgoCD leaves it on the cluster. Delete it yourself later (Phase 0, step 4).

**Order matters in step 1.** The live `stream-kubenex` Application still
reads `manifests/stream-kubenex`, which no longer exists. Between the push and
step 2, ArgoCD shows an error for it. It deletes nothing, because it cannot
read the path.

1. **Mac**: commit and push this repo (`kubernetes-homelab`) first. Then
   push `stream-kubenex` (new Jenkinsfile). Push the `kubenex` Jenkinsfile any
   time; that app is archived.
2. **Mac**: apply the starting file, then check the list:

   ```bash
   kubectl apply -f bootstrap/root-app.yaml
   kubectl get applications -n argocd
   ```

   `root` and `stream-kubenex` turn Synced and Healthy by themselves. The
   others show OutOfSync, because their automated sync is off.
3. **Browser (ArgoCD UI, `https://100.112.249.53:30789`)**: for each
   Application in this order: `metallb`, `registry`, `jenkins`, `headlamp`,
   `cloudflared`:
   1. Open it and click **Diff**. Expect only small ArgoCD or Helm label
      changes. Stop and ask if a Deployment, StatefulSet, or Service changes
      in another way.
   2. Click **Sync** (leave Prune off), then wait for Synced and Healthy.
   3. Check it still works before the next one:

      | App | Check (on the Mac) |
      |---|---|
      | metallb | `kubectl get svc -A \| grep LoadBalancer`: same IPs as before (`.245`, `.246`, `.247`) |
      | registry | `curl -s http://192.168.4.245:5001/v2/_catalog` lists `stream-kubenex` |
      | jenkins | the Jenkins UI login works with the old password |
      | headlamp | `http://100.112.249.53:32526` loads |
      | cloudflared | `kubectl get pods -n cloudflare`: Running |

4. **Mac**: remove Helm's own records of Jenkins and Headlamp, so `helm`
   can no longer change them. **Do not run `helm uninstall`**: it deletes
   the running apps. These commands delete only Helm's record Secrets:

   ```bash
   kubectl delete secret -n cicd -l owner=helm,name=jenkins
   kubectl delete secret -n kube-system -l owner=helm,name=headlamp
   helm list -A          # only traefik and traefik-crd (k3s owns those)
   ```

5. **Mac**: mark the Jenkins password Secret as hand-made, so
   `scripts/archive.sh` saves it (the script skips Secrets that Helm made):

   ```bash
   kubectl annotate secret jenkins -n cicd meta.helm.sh/release-name- meta.helm.sh/release-namespace-
   kubectl label secret jenkins -n cicd app.kubernetes.io/managed-by-
   scripts/archive.sh    # the "secrets:" line now lists cicd/jenkins
   ```

6. **Mac**: turn on automated sync. In each of `metallb.yaml`,
   `registry.yaml`, `jenkins.yaml`, `headlamp.yaml` and `cloudflared.yaml` in
   `argocd-apps/`, replace the "Automated sync is off" comment with:

   ```yaml
       automated:
         prune: true
         selfHeal: true
   ```

   Commit and push.
7. **Jenkins**: run the `stream-kubenex` job once. It must commit
   "Deploy stream-kubenex:<tag>" to this repo, with the change in
   `apps/stream-kubenex/overlays/prod/kustomization.yaml`. ArgoCD then
   deploys the new tag.
8. Optional, **Mac**: delete the empty `monitoring` namespace. Nothing
   uses it.

   ```bash
   kubectl delete namespace monitoring
   ```

Done when: `kubectl get applications -n argocd` shows 7 Applications, all
Synced and Healthy with automated sync (`stream-kubenex` stays OutOfSync
until you delete `stream-data`: ArgoCD wants to prune it, and `Prune=false`
stops it); `helm list -A` shows only Traefik;
and a Jenkins build changes the stream app without any hand step.

**Every phase after this one** adds a file to `argocd-apps/` and pushes. No
`helm install` and no `kubectl apply`, except for Secrets.

### Phase 3: Buy the NAS

| Item | Model | About |
|---|---|---|
| Item | Model | Price on 2026-12-18 |
|---|---|---|
| NAS | **UGREEN DH4300 Plus**, diskless (no drives included) | $373.99 at UGREEN's store (list $439.99; $340–350 on Black Friday) |
| Disks | 2 × **WD Red Plus 8 TB, WD80EFPX**, new | $374.99 each at Newegg, $339.99 with a promo code; $389.99 each at WD |
| **Total** | | **about $1,050–1,150** plus tax |

- Check the drive model number: **WD80EFPX** is the 8 TB WD Red Plus. WD80EAAZ
  is a WD Blue (a desktop drive) and WD8005FFBX is a WD Red Pro; neither is the
  one to buy.
- Buy from the store itself: "Sold and shipped by Newegg", or WD's own store.
  No marketplace sellers, and no "renewed" or "recertified" drives.
- Optional: buy one drive from each store. Drives from the same batch can share
  a defect, so two batches lower the small chance that both fail together.
- You can also buy one drive now and the second one within a few months. See
  Phase 4, step 4. Until the second drive is in, keep only files you can
  download again on the NAS.
- Note each store's return deadline (about 30 days), and keep the receipts and
  serial numbers. After the return window, WD's 3-year warranty applies.
- Connect the NAS to a free GS308E port.

Why 8 TB: hard drive prices are high because of demand from AI data centers,
and most forecasts expect that to last through 2027. Waiting would save little,
and 8 TB drives cost the same per TB as 4 TB drives.

Facts checked 2026-12-06: the DH4300 Plus has a Rockchip RK3588C (ARM),
8 GB RAM (soldered), one 2.5 GbE port, and runs Docker. UGOS Pro shares
over SMB and NFS. It has no iSCSI and no VMs; this plan needs neither.

### Phase 4: NAS setup

1. Set up the NAS with the UGREEN app or browser. Update UGOS Pro first.
2. Give it a static LAN IP outside the hosts (`.210–.222`) and MetalLB
   (`.240–.250`), for example `192.168.4.230`. Reserve it in the eero app.
3. **Test each drive before you use it.** Look at the box first: a drive should
   come in proper padding. In the Storage app, run the **full (extended) SMART
   test** on each drive, not the quick one. On 8 TB it takes about 12–16 hours.
   If a drive shows errors, return it to the store instead of using the warranty.
4. Create one storage pool as **RAID 1** with the two 8 TB disks. The first sync
   takes many hours; let it finish.

   If you start with one drive: make the pool **Basic**. When the second drive
   is in and has passed step 3, open **Storage** > **Storage Pool & Volume**,
   click **···** on the pool, and choose **Change RAID type** > **RAID 1**. The
   files stay usable while it copies, but slower. The second drive must be 8 TB
   or bigger. (UGREEN's help page:
   https://support.ugnas.com/detail/article/en-US/392)
5. Create shared folders:

   | Folder | Use | NFS clients |
   |---|---|---|
   | `media` | Movies and shows for Jellyfin | k3s VMs (`192.168.4.220–222`) |
   | `k8s` | Volumes for the cluster (OpenCloud data) | k3s VMs |
   | `backups` | Proxmox vzdump files, `archive.sh` output | Proxmox hosts (`192.168.4.210–212`), Mac |

6. Turn on the NFS service. Give each share access for its clients only.
7. Turn on scheduled SMART tests and alerts (email or the UGREEN app), so you
   hear about a failing drive the same day. If UGOS offers snapshots for these
   folders, turn them on for `k8s` and `backups`.
8. Optional: phone photo backup in the UGREEN app. It runs on the NAS, so
   it keeps working when the cluster is down.

Done when: both drives passed the full SMART test, the pool shows healthy, and
the Mac copies a test file to `media` over SMB. Then fill it with files you can
download again first, and let it run for a couple of weeks: most drives that
fail early fail in this time, while you can still return them.

Upgrade path, for later: add two more disks of the same size as each other in
the empty bays, as a second RAID 1 pool. Or replace the 8 TB disks one at a time
with bigger ones. Check UGOS's own steps
before you do either.

### Phase 5: Cluster storage and backups

1. **Mac**: add `argocd-apps/csi-driver-nfs.yaml`: the official Helm chart
   (`https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts`,
   pinned version, for example `v4.10.0`) with
   `platform/csi-driver-nfs/values.yaml`. Put StorageClass `nfs-nas` (the
   `k8s` share, `reclaimPolicy: Retain`) in the same folder as a second
   source, like `headlamp-admin.yaml` in `argocd-apps/headlamp.yaml`. Push.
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

### Phase 6: GPU for the cluster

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
4. **Mac**: add the Intel GPU device plugin the same way as MetalLB:
   `platform/intel-gpu/kustomization.yaml` points at Intel's own YAML
   (`https://github.com/intel/intel-device-plugins-for-kubernetes/deployments/gpu_plugin?ref=<tag>`,
   for example `v0.37.3`), and `argocd-apps/intel-gpu.yaml` deploys it. Not
   the Helm chart: Intel's chart needs their operator and cert-manager as
   well. Pods ask for the GPU with `resources.limits: gpu.intel.com/i915: 1`.

Done when: a test pod that requests the GPU starts on k3s-agent-2 and sees
`/dev/dri`.

### Phase 7: Tailscale operator (done 2026-12-14)

Result: `https://jenkins.<tailnet>.ts.net` and the same for `argocd`,
`headlamp` and `stream`, with no port numbers, on every device that runs
Tailscale. The files are ready: `argocd-apps/tailscale-operator.yaml` and
`platform/tailscale-operator/`. Do the steps in this order.

1. **Browser (Tailscale admin, DNS page)**: check that MagicDNS is on, and turn
   on HTTPS certificates. To change the tailnet name, do it before this: the
   certificates contain it. Certificate names are public, the services are not.
2. **Browser (Tailscale admin, Access controls page)**: add the two tags to the
   policy file. Keep what is already there.

   ```json
   "tagOwners": {
     "tag:k8s-operator": ["autogroup:admin"],
     "tag:k8s":          ["tag:k8s-operator"],
   },
   ```

3. **Browser (Tailscale admin, Trust credentials page)**: create an OAuth
   credential with Read and Write on **Services**, **Devices > Core** and
   **Keys > Auth Keys**, and the tag `tag:k8s-operator`.
4. **Mac**: make the Secret by hand. It never goes in git. The second command
   asks for the ID and the secret, so they do not stay in the shell history:

   ```bash
   kubectl create namespace tailscale
   read "ID?Client ID: " && read -s "SECRET?Client secret: " && kubectl create secret generic operator-oauth -n tailscale --from-literal=client_id="$ID" --from-literal=client_secret="$SECRET"; unset ID SECRET
   ```

5. **Mac**: commit and push. ArgoCD installs the operator and the four names.

**Short names on your own domain.** Tailscale names always show the tailnet name.
`https://jenkins.amanhogan.com` and the others do not: one Cloudflare record,
`*.amanhogan.com`, gives the Tailscale address of Traefik, and Traefik sends each
name to its service. The record must be "DNS only". Only devices on the tailnet
can reach that address. Cloudflare Access does not apply, because the traffic
does not go through Cloudflare. Proxmox has names too (`pve1`, `pve2`, `pve3`).

To add a name later, add a block to `platform/traefik/routes.yaml`.

Done when: `tailscale-operator` is Synced and Healthy in ArgoCD, and a phone on
cellular with Tailscale on opens `https://jenkins.<tailnet>.ts.net`.

### Phase 8: Jellyfin

1. Your own YAML, like the stream app: `apps/jellyfin/base/` (namespace
   `jellyfin`, one Deployment, Service, PVCs) and
   `apps/jellyfin/overlays/prod/` (the image tag). Use the official
   `jellyfin/jellyfin` image with a pinned tag. One pod, pinned to
   k3s-agent-2, with the GPU from Phase 6.
2. Volumes: the NAS `media` share over NFS, **read-only**. Config and
   database on `local-path` (Phase 5, rule 3).
3. **Home LAN**: a LoadBalancer IP from MetalLB, for the Roku Jellyfin
   channel.
4. **Away from home**: a Tailscale Ingress, for example
   `https://media.<tailnet>.ts.net`.
5. In Jellyfin: turn on Intel QSV hardware acceleration. Make one account
   per person.
6. Optional: point stream-kubenex downloads at the `media` share, so they
   show up in Jellyfin. The 1 TB USB SSD then becomes free.
8. **The SSD becomes the second copy of irreplaceable files.** Delete the
   `stream-media` PV and its data only after the videos are on the NAS and play
   in Jellyfin. Move the SSD from pve3 to a USB port on the NAS. In UGOS, set a
   scheduled backup (weekly or daily) of the irreplaceable folders (photos,
   code, device backups) to the SSD, and keep old versions. 1 TB is enough for
   these; movies and shows do not go on it. This copy is in the same rack, so it
   does not protect against fire or theft: for that, add the off-site copy from
   Phase 5, step 7.
7. Add `argocd-apps/jellyfin.yaml` (path `apps/jellyfin/overlays/prod`,
   automated sync) and push. ArgoCD deploys it.

Done when: a 1080p movie plays on the Roku at home and on the phone away
from home, and the Jellyfin dashboard shows hardware transcoding. Run
`tailscale ping <node>` from away: "via DERP" means a relay, an `IP:port`
means a direct path.

### Phase 9: OpenCloud

1. Check every image for AVX first. The nodes have none.
2. Namespace `opencloud`. Deploy Keycloak, with its Postgres on
   `local-path`, through `argocd-apps/keycloak.yaml`. Pick the install type
   when you start this phase: a Helm chart if a maintained one fits, or your
   own YAML in `apps/keycloak/`. Make a realm, a client for OpenCloud, and one
   user per person.
3. Deploy OpenCloud with its Helm chart through `argocd-apps/opencloud.yaml`
   and `platform/opencloud/values.yaml`. Login is OIDC through Keycloak.
   File data on `nfs-nas`. Admin passwords and the OIDC client secret are
   made by hand with `kubectl create secret`.
4. Limit it to **20 GiB** to start. NFS does not enforce the PVC size. Set a
   default quota per user in OpenCloud. If UGOS can set a quota on the
   `k8s` shared folder, set that too.
5. Expose OpenCloud and Keycloak on the tailnet with the operator. Browsers
   must reach Keycloak for the login redirect.
6. Check that both Applications are Synced and Healthy.

Done when: two accounts each see only their own files, the Mac desktop app
syncs a folder, and a phone uploads a photo over Tailscale.

### Phase 10: Companion service (Python)

Repurpose the `kube-cloud` repo. FastAPI, built by Jenkins, deployed by
ArgoCD, the same pattern as stream-kubenex: `apps/companion/base/`,
`apps/companion/overlays/prod/`, and `argocd-apps/companion.yaml`. Jenkins
sets the tag with `kustomize edit set image`. It calls the OpenCloud API with
a Keycloak service account. Pick the features when you start. Ideas:

- "Send to drive": save a stream-kubenex download into a user's drive.
- A storage report per user.
- A nightly check that compares file checksums with the last run.

### Optional: dev VM (code with git from any laptop)

- A small Ubuntu VM on pve2 (2 vCPU, 4 GB RAM). Each host has about 8 GB
  of RAM not given to a VM yet.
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
- **More space**: two more disks in the empty bays.
- **GPU on a second node**, so Jellyfin can move if k3s-agent-2 is down.
