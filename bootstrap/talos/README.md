# Talos Bootstrap

Talos bootstrap files and runbook for the homelab cluster.

## Quick start

Fill in the IPs at the top of the script and run:

```bash
bash bootstrap/talos/bootstrap-talos.sh
```

This applies all machine configs with health checks between each node, bootstraps the cluster, and upgrades workers to the custom Image Factory image with `iscsi-tools` + `util-linux-tools` for Longhorn.

## Contents

- `clusterconfig/`: Talos machine configs, committed **GPG-encrypted** (`*.yaml.gpg`, they contain cluster secrets), plus plain machine-config patches (`readahead-longhorn.yaml`)
- `factory/`: Talos Image Factory schematic and custom image reference
- `bootstrap-talos.sh`: automated bootstrap script

---

## Node IPs

| Node | IP |
|---|---|
| controlplane-proxmox | `<IP_CONTROLPLANE>` |
| worker-prox | `<IP_WORKER_PROX>` |
| worker-rasp | `<IP_WORKER_RASP>` |

---

## Step 1 — Apply machine configs

Decrypt the configs first (the script and the commands below expect the plain `.yaml` files; don't commit them):

```bash
cd bootstrap/talos/clusterconfig
for f in *.yaml.gpg; do gpg --output "${f%.gpg}" --decrypt "$f"; done
```

Run from the `bootstrap/talos/` directory. Use `--insecure` on first apply (nodes don't have certificates yet):

```bash
talosctl apply-config --insecure -n <IP_CONTROLPLANE> --file clusterconfig/controlplane.yaml
talosctl apply-config --insecure -n <IP_WORKER_PROX> --file clusterconfig/worker-prox.yaml
talosctl apply-config --insecure -n <IP_WORKER_RASP>  --file clusterconfig/worker-rasp.yaml
```

## Step 2 — Bootstrap the cluster

Run **once only** on the controlplane — bootstrapping twice will corrupt the cluster:

```bash
talosctl -e <IP_CONTROLPLANE> -n <IP_CONTROLPLANE> bootstrap
```

## Step 3 — Get kubeconfig

```bash
talosctl -e <IP_CONTROLPLANE> -n <IP_CONTROLPLANE> kubeconfig ./kubeconfig
export KUBECONFIG=./kubeconfig
```

## Step 4 — Check cluster health

```bash
# Check Talos health on each node
talosctl -e <IP_CONTROLPLANE> -n <IP_CONTROLPLANE> health
talosctl -e <IP_CONTROLPLANE> -n <IP_WORKER_PROX> health
talosctl -e <IP_CONTROLPLANE> -n <IP_WORKER_RASP>  health

# Check Kubernetes nodes are Ready
kubectl get nodes -o wide
```

## Step 5 — Upgrade workers to the custom image

**Only required if the machine config files (`worker-prox.yaml` / `worker-rasp.yaml`) do not already have `machine.install.image` pointing to the custom Image Factory image.** If the configs already reference the custom image, applying them in Step 1 is enough — skip this step.

**Why this matters:** Longhorn requires `iscsi-tools` and `util-linux-tools` baked into the node image. The workers **must** run the custom image from the Image Factory — the default Talos image will not work with Longhorn.

The schematic is defined in `factory/talos-schematic.yaml`. The resulting image is:

```
factory.talos.dev/metal-installer/613e1592b2da41ae5e265e8789429f22e121aab91cb4deb6bc3c0b6262961245:v1.12.6
```

Upgrade both workers (the same schematic works for both AMD64 and ARM64):

```bash
talosctl -e <IP_CONTROLPLANE> -n <IP_WORKER_PROX> upgrade \
  --image factory.talos.dev/metal-installer/613e1592b2da41ae5e265e8789429f22e121aab91cb4deb6bc3c0b6262961245:v1.12.6 \
  --wait

talosctl -e <IP_CONTROLPLANE> -n <IP_WORKER_RASP> upgrade \
  --image factory.talos.dev/metal-installer/613e1592b2da41ae5e265e8789429f22e121aab91cb4deb6bc3c0b6262961245:v1.12.6 \
  --wait
```

> `connection reset by peer` during upgrade is expected — the node reboots. Validate after it comes back.

Validate extensions and `iscsid` are active on both workers:

```bash
talosctl -e <IP_CONTROLPLANE> -n <IP_WORKER_PROX> get extensions
talosctl -e <IP_CONTROLPLANE> -n <IP_WORKER_RASP>  get extensions

talosctl -e <IP_CONTROLPLANE> -n <IP_WORKER_PROX> service iscsid
talosctl -e <IP_CONTROLPLANE> -n <IP_WORKER_RASP>  service iscsid
```

Expected: `siderolabs/iscsi-tools`, `siderolabs/util-linux-tools` listed, `iscsid` running on both nodes.

---

## Machine config patches

Changes made to a running node after bootstrap. Keep them in the encrypted configs too, or a later `apply-config` with an old file removes them.

| Node | Change | Why |
|---|---|---|
| worker-prox | `UserVolumeConfig` `bitcoin` (xfs, `minSize: 1800GiB`), selector `'/dev/disk/by-id/scsi-0QEMU_QEMU_HARDDISK_drive-scsi3' in disk.symlinks`, mounted at `/var/mnt/bitcoin` | ~1.95TB disk (two SSDs joined on the Proxmox host) for the Bitcoin chain and electrs index, added to Longhorn as `ssd-bitcoin` with tag `bitcoin`. The selector matches the VM slot, not the disk serial; `minSize` stops Talos from formatting a smaller disk by mistake. Formatting takes ~2 minutes |
| worker-prox | `UserVolumeConfig` `longhorn` (xfs, VM slot `scsi2`, `minSize: 400GiB`, `grow: true`), mounted at `/var/mnt/longhorn` | Longhorn disk `hd-barracuda`. An empty disk on the same slot is formatted and mounted automatically |
| worker-prox | `clusterconfig/readahead-longhorn.yaml`: udev rule that sets `read_ahead_kb=128` on Longhorn iSCSI devices (`IET` / `VIRTUAL-DISK`) | The kernel default of 8192 made bitcoind's LevelDB random reads thousands of times more expensive and nearly stopped the IBD |

```bash
talosctl -n <IP_WORKER_PROX> patch mc --patch @clusterconfig/readahead-longhorn.yaml --dry-run   # check the diff
talosctl -n <IP_WORKER_PROX> patch mc --patch @clusterconfig/readahead-longhorn.yaml             # needs a reboot on Talos 1.12.6
```

Stop bitcoind before a reboot of `worker-prox`: a 1-replica volume goes down with the node.
