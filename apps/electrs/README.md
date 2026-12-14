# electrs

[electrs](https://github.com/romanz/electrs) (romanz, "Electrum Rust Server") v0.12 indexing the in-cluster `apps/bitcoin-core` node. It serves Electrum wallets on the LAN (Sparrow, Electrum) and the `apps/mempool` backend in `electrum` mode.

This is upstream `romanz/electrs`, **not** the `Blockstream/electrs` or `mempool/electrs` forks (Esplora backends with a much larger index).

## Why

Wallets that use public Electrum servers leak every address and balance to a third party. With a personal server against our own node, wallet lookups never leave the homelab. It replaces the electrs on the old Knots VM (being retired).

## Requirements on bitcoin-core (done 2026-12-14)

- **Bitcoin Core 31+**: electrs 0.12 reads blocks through REST endpoints added in Core 30/31 (`bindex`). Node runs 31.3.
- **`rest=1`** in `apps/bitcoin-core/base/configmap.yaml`. REST is served on the RPC port 8332 and has **no authentication**; `rpcallowip=10.0.0.0/8` is the only gate (NetworkPolicy pending).
- **`rpcauth=electrs:<salt>$<hash>`** line in the bitcoin-core SOPS secret (`rpcauth.conf`). The plaintext password goes in this app's secret.
- `txindex` is **not** needed. P2P `8333` is **not** used since 0.12.

## Image

`getumbrel/electrs:v0.12.0`, pinned by digest (`sha256:83cb57d7…`, checked 2026-12-14). There's no official image: [getumbrel/docker-electrs](https://github.com/getumbrel/docker-electrs) builds the romanz tag from source. It runs as user `electrs` (UID 1000, home/WORKDIR `/data`), `ENTRYPOINT ["electrs"]`, `STOPSIGNAL SIGINT`, amd64 + arm64.

**Upgrade to 0.12.1:** it only changes `bindex` (TCP port reuse) and dependencies, with no index format change. When Umbrel publishes `v0.12.1`, swap tag + digest in `overlays/homelab/patch-deployment.yaml`, no reindex.

## Layout

- `base/`: namespace, `config.toml` ConfigMap, PVC (RWO, 150Gi), Deployment, ClusterIP Service (`50001` Electrum + `4224` metrics)
- `overlays/homelab/`: image, `worker-prox` nodeSelector, hardened securityContext, volumes, PVC on `longhorn-bitcoin` without backup, LAN LoadBalancer `192.168.1.196:50001`, SOPS secret with `auth.toml`

## Configuration

`/etc/electrs/config.toml` (ConfigMap) is one of electrs' default config files and loads automatically. The container runs `electrs --conf /etc/electrs-secret/auth.toml`, which adds the secret on top. `auth` is only accepted in a config file (not env or args), so it can't go anywhere else.

Main options: `db_dir = "/data/db"` (subfolder, because the ext4 root has `lost+found` and `db_dir` must be empty or electrs-owned), `daemon_rpc_addr = bitcoin-core.bitcoin-core.svc.cluster.local:8332`, listening on `0.0.0.0` inside the pod. Full list: `internal/config_specification.toml` at the release tag.

## Storage

- PVC `electrs-data`, **150Gi** on `longhorn-bitcoin`: the same ~2TB disk (two 1TB SSDs) on `worker-prox` as the chain (1 replica, `strict-local`, `Retain`). The class belongs to `apps/bitcoin-core`, and electrs doesn't work without it anyway.
- Index size: ~7% of `blocks/*.dat` at the end (~60–65 GB at 900 GB of chain), with a peak of ~14% (~125 GB) just before the final compaction. It grows ~6–7 GB/year. Expandable: increase `storage` in `base/pvc.yaml`.
- **No backup** (`recurring-job-group.longhorn.io/none`): the index is derived from bitcoind and electrs rebuilds it by itself (`auto_reindex`).
- **Shared disk:** with 1300Gi (bitcoin-core) + 150Gi (electrs) scheduled, about 339 Gi are left for either volume to grow on that disk (Longhorn limit: scheduled ≤ max − reserved).
- `Retain`: deleting the PVC (or a Flux prune) leaves a `Released` PV and the Longhorn volume. Delete both by hand to free the space.
- **To do after the first deploy:** pin `volumeName` in `overlays/homelab/patch-pvc.yaml` (`kubectl -n electrs get pvc electrs-data -o jsonpath='{.spec.volumeName}'`), like bitcoin-core, so a recreated PVC binds to the existing index instead of a new empty volume.

## Resources

`requests` cpu `500m`, memory `2Gi`, **no limits** (decision of 2026-12-14). electrs can use more RAM than that during the initial index. If `worker-prox` comes under memory pressure (12 GB VM, shared with bitcoind and Longhorn, Talos OOM history), add a memory limit first.

## Network access

| Who | How |
|---|---|
| electrs → bitcoind | `bitcoin-core.bitcoin-core.svc:8332` (JSON-RPC + REST) |
| mempool backend | `electrs.electrs.svc:50001` (ClusterIP) |
| Prometheus/Alloy | `electrs.electrs.svc:4224/metrics` (ClusterIP only) |
| Wallets on the LAN | `192.168.1.196:50001`, plain TCP (`:t`), via Service `electrs-lan` |
| Wallets outside home | Only through the VPN (WireGuard). **Never** port-forward 50001 |

The Electrum protocol has no TLS and no authentication here: anyone on the LAN can query it. TLS (`:s`, 50002) would need a TCP proxy (Traefik `IngressRouteTCP`). It isn't set up.

## Operations

**Initial index:** it takes hours. It reads every block from bitcoind over REST (~200 MB/s in the upstream example), so it loads the same disk. Don't run it at the same time as a bitcoind reindex or upgrade. The ports open right away, before indexing, so the pod is `Ready` while still indexing.

```bash
kubectl -n electrs logs -f deploy/electrs
# "bindex::chain ... height=N: indexed 1000 blocks" while indexing
# "bindex::db] started auto compactions" = initial index done
kubectl -n bitcoin-core exec deploy/bitcoin-core -- bitcoin-cli getblockcount   # compare with the last height
```

**Test:**

```bash
echo '{"jsonrpc":"2.0","method":"server.version","params":["","1.4"],"id":0}' | nc 192.168.1.196 50001
# {"id":0,"jsonrpc":"2.0","result":["electrs 0.12.0","1.4"]}
electrum --oneserver --server=192.168.1.196:50001:t
```

**Config change:** the ConfigMap and Secret don't restart the pod. Run `kubectl -n electrs rollout restart deploy/electrs` after Flux applies the change. Shutdown gets 120 s so RocksDB closes cleanly.

**Restart only with `rollout restart`, never by deleting the pod** (for example `ctrl-d` in k9s). RWO limits the volume to one node, not one pod: on a manual delete the ReplicaSet starts the new pod while the old one is still closing RocksDB, and the new one fails with `RocksDB failed: IO error: While lock file: /data/db/bitcoin/LOCK: Resource temporarily unavailable`. If it happens, just wait for the old pod to finish. Don't use `--force --grace-period=0`: the process keeps running on the node.

**Debug:** set `log_filters = "DEBUG"` temporarily (for example, to list the RPC methods it calls before setting `rpcwhitelist` on bitcoind).

**Rotate the password:** (1) put a new `rpcauth=electrs:...` line in the bitcoin-core secret, (2) put the new **plain-text** password in `overlays/homelab/secret.yaml` as `auth = "electrs:<password>"` (quoted, it's TOML), (3) `grep -c '^sops:'` both secrets (= 1), push, (4) restart bitcoin-core, then electrs.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `bitcoind RPC polling failed` with HTTP **401** | The secret holds the generator output (`salt$hash`, 97 chars) instead of the password you typed into the generator | Put the plain-text password in `auth.toml`. The `rpcauth=` line only goes to bitcoind |
| `invalid TOML value ... line 1 column 8` | Value without quotes | `auth = "electrs:<password>"`. No `#` or `"` in the password |
| `GET http://<cluster-ip>:8332/rest/... failed: Io(Os { code: 99, kind: AddrNotAvailable ... })`, pod restarts | 0.12.0 `bindex` opens one TCP connection per REST request and runs the pod out of ephemeral ports ([romanz/electrs#1360](https://github.com/romanz/electrs/issues/1360)) | Harmless: each restart resumes the index. If it keeps happening, add the safe sysctl `net.ipv4.ip_local_port_range: "1024 65535"` to the pod `securityContext.sysctls`, or move to v0.12.1 |
| RocksDB `LOCK: Resource temporarily unavailable` | Two electrs pods on the same index (manual pod delete) | Wait for the old pod; use `rollout restart` |

The order of entries in `clusters/homelab/apps/kustomization.yaml` doesn't matter: Flux applies one Kustomization in a single batch.

**Read-only root filesystem:** if electrs fails at startup with a write error outside `/data`, remove `readOnlyRootFilesystem` from the patch and note why here.

## References

- https://github.com/romanz/electrs/tree/v0.12.1/doc (`config.md`, `usage.md`, `upgrading.md`, `monitoring.md`), `RELEASE-NOTES.md`
- Offline copy: `docs/electrs/electrs-v0.12.1/` and `docs/electrs/PESQUISA-instalacao-k8s.md` in the k8s agent
