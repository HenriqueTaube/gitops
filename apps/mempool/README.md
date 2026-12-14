# mempool

Self-hosted [mempool](https://github.com/mempool/mempool) block explorer — frontend + backend, running in the cluster.

> **Currently turned off** — the line is commented out in `clusters/homelab/apps/kustomization.yaml` until `apps/electrs` finishes its initial index. `platform/mempool-db` stays running.

## Why

Consulting the blockchain (checking addresses, transactions, fees) through mempool.space's public site means a third party can correlate those lookups — and the wallet activity behind them — with my IP. Self-hosting against my own Bitcoin node keeps that private: nothing about what I look up ever leaves my own infrastructure.

The backend talks to the in-cluster node and Electrum server:

| Backend setting | Value |
|---|---|
| `CORE_RPC_HOST` / `CORE_RPC_PORT` | `bitcoin-core.bitcoin-core.svc.cluster.local:8332` ([apps/bitcoin-core](../bitcoin-core/), Bitcoin Core 31.3) |
| `CORE_RPC_USERNAME` | `mempool` — its own `rpcauth` user on bitcoind, not shared with other clients |
| `ELECTRUM_HOST` / `ELECTRUM_PORT` | `electrs.electrs.svc.cluster.local:50001` ([apps/electrs](../electrs/)), `ELECTRUM_TLS_ENABLED: false` |
| `MEMPOOL_BACKEND` | `electrum` — plain Electrum TCP protocol, since this is upstream `romanz/electrs`, not the `mempool/electrs` (Esplora) fork |

Until 2026-12-14 the backend pointed at a Bitcoin Knots + electrs VM outside the cluster through a selector-less `Service`/`Endpoints` pair. That VM is being retired.

Images are built from a Forgejo mirror of the upstream repo rather than pulled from Docker Hub, keeping the full image supply chain self-hosted — same motivation as the Forgejo registry itself. They are `arm64`-only for now, so both Deployments are pinned to `worker-rasp`.

## Layout

- `base/`: backend and frontend Deployments and Services only
- `overlays/homelab/`: SOPS backend secret (`core-rpc-password`, `database-password`), LoadBalancer `192.168.1.193:8080` for the frontend

The `mempool` namespace is **not** declared here: `platform/mempool-db` owns it. Declaring it in both Flux Kustomizations (both with `prune: true`) could let a prune of this app delete the namespace with the database inside.

`base/service-knots.yaml` and `base/endpoints-knots.yaml` are leftovers from the Knots VM. They are not in any kustomization and will be deleted.

## Database

Uses `platform/mempool-db` (MariaDB) — mempool's backend has no Postgres support, so it can't reuse `CloudNativePG`. MariaDB only reads the user password on its first init: if `database-password` changes, also run `ALTER USER 'mempool'@'%' IDENTIFIED BY '...'` inside the `mempool-mysql` pod.

## Secrets

Before every commit that touches `backend-secret.yaml`:

```bash
grep -c '^sops:' apps/mempool/overlays/homelab/backend-secret.yaml   # must be 1
```

To rotate the RPC password, generate a new `rpcauth=mempool:...` line for the bitcoin-core secret, put the plain-text password here, then restart bitcoin-core and the backend (see [apps/bitcoin-core](../bitcoin-core/README.md#rpc-and-rest-access)).
