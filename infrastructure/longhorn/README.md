# longhorn

Distributed persistent storage for the homelab cluster.

## Why

Longhorn provides persistent volumes with automatic replication across nodes. Key reasons for choosing it:

- Built-in snapshot and backup support
- Agent runs per node, managing volumes locally
- Supports NFS export — used for off-cluster backups
- Volumes are automatically distributed and replicated across nodes
- Simple to install, close to plug and play

Before adopting Longhorn, persistent storage was handled with plain Kubernetes PVs and PVCs — volume data only existed on the node where it was first created. This meant pods could not be scheduled freely: if Kubernetes placed a pod on a different node, it failed to mount its data. Rather than pinning pods to nodes with `nodeSelector`, the fix was adopting Longhorn and setting its replica count equal to the number of nodes (2 replicas for 2 nodes today). This replicates volume data to every node, letting pods schedule freely, with the extra replicas doubling as backup — and volumes are also backed up to an NFS target for extra safety.

## Disks

| Node | Longhorn disk | Path | Hardware | Tag |
|---|---|---|---|---|
| worker-prox | `hd-barracuda` | `/var/mnt/longhorn` | Seagate ST500VT003 500GB HDD, VM slot `scsi2`, 20Gi reserved | — |
| worker-prox | `ssd-bitcoin` | `/var/mnt/bitcoin` | ~1.95TB: two SSDs (Crucial BX500 1TB + Kingston A400 960GB) joined into one volume on the Proxmox host, VM slot `scsi3`. Longhorn max ~1819Gi | `bitcoin` |
| worker-rasp | `ssd` | `/var/mnt/ssd/longhorn` | Kingston A400 120GB SATA SSD on a USB adapter (`uas` driver; has hung under rebuild load twice) | — |

The disks are mounted by Talos `UserVolumeConfig` (Talos always mounts them at `/var/mnt/<name>`).

## StorageClasses

| Class | Where | Replicas | Used by |
|---|---|---|---|
| `longhorn` | Created by the Longhorn install (default class) | Longhorn default replica count | Forgejo, Forgejo DB, Loki, mempool DB, WireGuard |
| `longhorn-2` | `base/config.yaml` | 2, one per node | Grafana's CloudNativePG cluster |
| `longhorn-bitcoin` | [apps/bitcoin-core](../../apps/bitcoin-core/overlays/homelab/storageclass.yaml) | 1, `strict-local`, `diskSelector: bitcoin`, `Retain` | bitcoin-core (1300Gi) and electrs (150Gi) |

The 2-replicas-per-node rule above doesn't apply to `longhorn-bitcoin`: the chain and the electrs index are too big for the other disks and can be rebuilt from the network, so they have one copy and their pods are pinned to `worker-prox`.

## Backups

Longhorn RecurringJob `backups` (`longhorn-system`): `task: backup`, cron `0 1 */2 * *` (01:00 every 2 days), `groups: [default]`, `retain: 2`. Every volume without a recurring-job label falls into `default`.

Backup targets, both on the same disk of the Nextcloud VM (`192.168.1.224`):

| Target | URL |
|---|---|
| `default` (used by `longhorn-2`) | `nfs://192.168.1.224:/srv/backup/nfs/nfs2` |
| `nfs` | `nfs://192.168.1.224:/srv/backup/nfs` |

`nfs2` is a subfolder of `nfs`, so they share the free space: if one fills the disk, both fail, while still showing `AVAILABLE true`.

The Bitcoin volumes are excluded: their PVCs carry `recurring-job.longhorn.io/source: enabled` + `recurring-job-group.longhorn.io/none: enabled`, so they leave the `default` group (a 1.3TB backup once filled the NFS disk and broke every other backup).

Scheduling on a disk follows Longhorn's two rules: real free space must stay above 25% of the disk max, and the sum of scheduled volume sizes must stay under max − reserved. Volumes are thin, so an empty disk can take more nominal size than it looks.

## Troubleshooting

See [docs/troubleshooting/longhorn.md](../../docs/troubleshooting/longhorn.md) for real incidents during setup: PodSecurity requirements, replica count gotchas, Talos system extensions, and kubelet extraMounts.

## Layout

- `base/`: `longhorn-system` namespace and the `longhorn-2` StorageClass. Longhorn itself was installed from the official manifest, outside Flux
- `overlays/homelab/`: homelab entrypoint
- `tests/`: manual test manifests and experiments
