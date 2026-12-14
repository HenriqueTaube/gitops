# bitcoin-core

[Bitcoin Core](https://github.com/bitcoin/bitcoin) v31.3 full node (mainnet, unpruned) running inside the cluster. It is the node behind [`apps/electrs`](../electrs/) and [`apps/mempool`](../mempool/).

> **This node does not serve as a peer for other users.** It accepts **no inbound connections from the internet**: no LoadBalancer IP, no router port forward for `8333`. It only opens **outbound** connections, downloads and validates the full chain, and relays blocks/transactions only to the peers it connected to. Other nodes on the internet can't connect to it or sync from it.

## Why

Replaces the Bitcoin Knots node that used to run on a Proxmox Ubuntu VM, so the node is managed by GitOps like the rest of the homelab. Keeps the 83-byte `datacarriersize` OP_RETURN relay limit (set explicitly, because since v30 the default became 100000).

## Image

`bitcoin/bitcoin:31.3` from Docker Hub, built from [willcl-ark/bitcoin-core-docker](https://github.com/willcl-ark/bitcoin-core-docker) using the release binaries from bitcoincore.org (GPG-verified at build time). The Debian tag is multi-arch (`amd64`, `arm64`, `arm/v7`), but the pod is pinned to `worker-prox` anyway because of storage (see below). The `-alpine` tags are `amd64`-only, so don't use them.

31.x is required by electrs 0.12, which reads blocks through the REST endpoints used by its `bindex` crate.

## Storage

The chain lives on a **~2TB disk on `worker-prox`**: two SSDs (Crucial BX500 1TB + Kingston A400 960GB) joined into a single ~1.95TB volume on the Proxmox host and passed through to the VM as slot `scsi3`, formatted xfs by Talos (Talos mount `/var/mnt/bitcoin`, added as a Longhorn disk with the tag `bitcoin`), through the `longhorn-bitcoin` StorageClass (`overlays/homelab/storageclass.yaml`, owned by this app like `platform/cloudnativepg` owns its class):

- `numberOfReplicas: "1"` + `diskSelector: "bitcoin"`: one copy, only on that disk. **There is no redundancy at any level:** if either of the two SSDs fails, the whole volume is lost and the chain has to be downloaded again. The other Longhorn disks (500GB HDD, 120GB Pi SSD) are too small.
- `dataLocality: strict-local`: the data path stays local to the node, so there's no network replica hop.
- `reclaimPolicy: Retain`: deleting the PVC (or a Flux prune) keeps the Longhorn volume, so the chain isn't lost.
- The PVC is pinned to its volume (`volumeName` in `overlays/homelab/patch-pvc.yaml`) and has `kustomize.toolkit.fluxcd.io/prune: disabled`, like the namespace (`patch-namespace.yaml`). A recreated PVC binds to the existing chain instead of a new empty volume.
- **No backup:** the PVC is in the empty `none` recurring-job group (`recurring-job-group.longhorn.io/none`). 1.3 TB doesn't fit on the NFS backup target, and the chain can always be re-downloaded.
- The pod has `nodeSelector: kubernetes.io/hostname: worker-prox`. It **never** runs on `worker-rasp`. If worker-prox is down, bitcoin-core is down. That's accepted.
- **Shared disk:** `apps/electrs` uses the same class and disk (150Gi). With 1300Gi + 150Gi scheduled, about **339Gi** are left for either volume to grow (Longhorn limit: scheduled ≤ max − reserved; the disk shows ~1819Gi max in Longhorn).

The image entrypoint runs as root, runs `chown -R` on the datadir and drops to `gosu`. The deployment bypasses it (`command: bitcoind`) and runs directly as UID/GID `101` (the image's `bitcoin` user) with a hardened `securityContext`. `fsGroupChangePolicy: OnRootMismatch` stops the kubelet from running `chown` over the 1300Gi volume on every start.

## Layout

- `base/`: namespace, `bitcoin.conf` ConfigMap, Deployment, ClusterIP Service (RPC/REST `8332`, P2P `8333`), PVC (RWO, 1300Gi)
- `overlays/homelab/`: `longhorn-bitcoin` StorageClass, PVC patch (class, pinned `volumeName`, no backup, no prune), namespace patch (no prune), `worker-prox` nodeSelector, securityContext, volumes, SOPS secret with the `rpcauth` lines

## RPC and REST access

RPC is only reachable inside the cluster at `bitcoin-core.bitcoin-core.svc:8332` (`rpcallowip=10.0.0.0/8`).

**One `rpcauth` user per client**, all in `overlays/homelab/secret.yaml` (`rpcauth.conf`, included from `bitcoin.conf`):

| User | Client |
|---|---|
| `henrique` | admin |
| `electrs` | `apps/electrs` |
| `mempool` | `apps/mempool` backend |

Each password can be rotated alone, a leak stays contained to one client, and the log shows who made each call. `rpcwhitelist` is not set yet (setting it blocks every user without a whitelist by default).

**`rest=1` is on** (needed by electrs 0.12). REST is served on the same port 8332 and has **no authentication**: `rpcallowip` is the only gate. A NetworkPolicy that limits 8332 to `electrs` and `mempool` is pending.

Adding or rotating a user:

```bash
# The password is what you TYPE into the generator. It prints "rpcauth=user:salt$hash" for bitcoind.
# The client gets the plain-text password, never the salt$hash.
python3 -c '
import getpass, hashlib, hmac, secrets
user = input("user: "); pw = getpass.getpass("password (no #): ")
salt = secrets.token_hex(16)
print(f"rpcauth={user}:{salt}${hmac.new(salt.encode(), pw.encode(), hashlib.sha256).hexdigest()}")'
# (or share/rpcauth/rpcauth.py from a bitcoin/bitcoin checkout)

# put the "rpcauth=..." line into overlays/homelab/secret.yaml, then encrypt and check
sops --encrypt --in-place apps/bitcoin-core/overlays/homelab/secret.yaml
grep -c '^sops:' apps/bitcoin-core/overlays/homelab/secret.yaml   # must be 1

# after Flux applies it: bitcoind only reads rpcauth at startup
kubectl -n bitcoin-core rollout restart deploy/bitcoin-core
```

The password can't contain `#` (comment in `bitcoin.conf`) or `"` (breaks the electrs TOML).

`bitcoin-cli` inside the pod uses the cookie file and needs no password:

```bash
kubectl -n bitcoin-core exec deploy/bitcoin-core -- bitcoin-cli -datadir=/home/bitcoin/.bitcoin getblockchaininfo
```

## Operations

- **Config changes** (`configmap.yaml`, `secret.yaml`) don't restart the pod. Run `kubectl -n bitcoin-core rollout restart deploy/bitcoin-core` after Flux applies them. Restarting bitcoind also drops electrs for a moment (it resumes by itself), so avoid it during electrs' initial index.
- **Shutdown:** `terminationGracePeriodSeconds: 300` gives bitcoind time to flush `dbcache`. A SIGKILL mid-flush means a long reindex.
- **Disk:** the mainnet chain is ~900 GB and grows ~80–100 GB/year. The PVC is 1300Gi and expandable (increase `storage` in `base/pvc.yaml`), but growth now competes with electrs for the ~339Gi left on the disk.
- **Read-ahead:** the Longhorn iSCSI device came up with `read_ahead_kb=8192`, which made LevelDB random reads ~5,600× more expensive and nearly stopped the IBD. A Talos udev rule sets it to 128 (`bootstrap/talos/clusterconfig/readahead-longhorn.yaml`, see [bootstrap/talos](../../bootstrap/talos/README.md#machine-config-patches)).
- **Resources:** IBD finished on 2026-12-13. It runs with `dbcache=1000` and memory `2Gi` request / `4Gi` limit. `worker-prox` is a 12 GB VM shared with electrs and Longhorn.
- **Logs:** stdout only (`printtoconsole=1`, `nodebuglogfile=1`), collected by Alloy into Loki. No `debug.log` on the volume.

## Network access

| Who | How | LAN IP needed? |
|---|---|---|
| Internet peers (inbound P2P) | — (blocked by design, see top) | No |
| Outbound P2P to the Bitcoin network | Pod egress through the node | No |
| `bitcoin-cli` / admin | `kubectl exec` | No |
| electrs | Service `bitcoin-core.bitcoin-core.svc:8332`: JSON-RPC (`rpcauth` `electrs`) + REST (blocks, no auth). Since 0.12 electrs **doesn't use P2P 8333** | No |
| mempool backend | Same Service, port 8332, JSON-RPC (`rpcauth` `mempool`) | No |
| Wallets (Sparrow, Electrum…) | Through **electrs** (`192.168.1.196:50001`), never straight to bitcoind | **Yes, for electrs**: a MetalLB IP on the electrs Service, not on this one |

Inbound from the internet is blocked only because nothing exposes `8333` outside the cluster. **Don't add a LoadBalancer or port forward for `8333` unless you want the node to start serving peers.**
