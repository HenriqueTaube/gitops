# metallb

Bare-metal load balancer for the homelab cluster. Runs in Layer2 mode, assigning real LAN IP addresses to `LoadBalancer` type services from a reserved address pool. Used by Forgejo, Grafana, Loki, WireGuard, electrs, mempool, and other services to get stable, fixed IPs on the local network without relying on NodePort.

## Why

On bare-metal clusters there is no cloud provider to handle `LoadBalancer` type services. MetalLB fills that gap by assigning real IP addresses from a local address pool to services that request them.

The cluster uses Cilium as the CNI, which includes its own load balancer (CiliumLB). MetalLB was chosen anyway to keep the load balancer as a dedicated, separate component — easier to reason about and troubleshoot independently.

## Address pool

`overlays/homelab/pool.yaml` defines `homelab-pool`: **`192.168.1.189-192.168.1.196`** (grown from `.190-.195` on 2026-12-14 to make room for electrs). Services pick their IP with `loadBalancerIP`:

| IP | Service |
|---|---|
| `192.168.1.189` | free |
| `192.168.1.190` | Grafana |
| `192.168.1.191` | Forgejo (Git + container registry) |
| `192.168.1.192` | Loki |
| `192.168.1.193` | mempool frontend (also set in `apps/agente-ingles`, not deployed) |
| `192.168.1.194` | Orçamentos `site-orcamentos` (also set in `infrastructure/traefik`, not deployed) |
| `192.168.1.195` | WireGuard |
| `192.168.1.196` | electrs (`electrs-lan`, Electrum `50001`) |

The pool range must stay outside the router's DHCP range. Before deploying `agente-ingles` or `traefik` again, move them to a free IP.

## Layout

- `base/`: Helm repository and release
- `overlays/homelab/`: address pool and L2 advertisement
