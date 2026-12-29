# grafana

Metrics and log dashboards for the homelab cluster. Monitors both Kubernetes workloads and the Proxmox hypervisor — external VMs ship logs via Alloy to Loki, which Grafana queries for visualization. Datasources and dashboards are declared as code in this repository (Grafana provisioning). Uses PostgreSQL via CloudNativePG as its database backend.

## Why

Grafana was first deployed in an Ubuntu Server VM to monitor the Proxmox hypervisor. As the cluster grew, it was migrated into Kubernetes to keep all workloads managed by GitOps.

Grafana is one of the main platform services. It connects to Loki for log visualization, to Prometheus for metrics, and to CloudNativePG for its database backend. Since 2026-12-28 its datasources and dashboards come from Git, so a restored or recreated database gets the same configuration back.

## Provisioning

| What | Where | Mounted at |
|---|---|---|
| Datasources `loki` (uid `dfkadlswcwf0gf`, default) and `prometheus` (uid `efub09opyu60wc`) | `overlays/homelab/configmap-datasources.yaml` | `/etc/grafana/provisioning/datasources` |
| Dashboard provider `homelab` | `overlays/homelab/configmap-dashboard-provider.yaml` | `/etc/grafana/provisioning/dashboards` |
| Dashboards (`proxmox`, `k8s_views_global`, `k8s_views_nodes`) | `overlays/homelab/dashboards/*.json`, packed by the `grafana-dashboards` `configMapGenerator` | `/var/lib/grafana-dashboards` |

- The datasource `uid`s and names match the ones that were already in the database. Changing them breaks every dashboard that points to them.
- The provider has `allowUiUpdates: false`, `disableDeletion: true` and `updateIntervalSeconds: 30`, and the datasources are `editable: false`. **Git is the source: changes saved in the Grafana UI are not kept.**
- The `configMapGenerator` uses `disableNameSuffixHash: true`, so changing a dashboard JSON doesn't restart the pod. Grafana picks it up within about 30 s, after the kubelet refreshes the ConfigMap volume (up to about a minute).
- The dashboard JSON files are kept as exported from Grafana. The copies in the [homelab repo](https://github.com/HenriqueTaube/homelab/tree/master/kubernetes/grafana/config) (`kubernetes/grafana/config/`) are the documentation and backup copies.

### Changing a dashboard

1. Edit the dashboard in Grafana and export its JSON, with "export for sharing externally" off so the datasource uids stay. It can't be saved in the UI.
2. Update the copy in the homelab repo (`kubernetes/grafana/config/`).
3. Copy it to `overlays/homelab/dashboards/<name>.json`. A new dashboard also needs a line under `files:` in the `configMapGenerator`.
4. Commit and push. Flux applies it, and the dashboard updates without a restart.

## Image

The image is set only in the `images:` field of `overlays/homelab/kustomization.yaml` (`grafana/grafana`, tag in quotes). The base uses the `grafana:latest` placeholder. The `$imagepolicy` markers are there for Flux image automation (planned: minor/patch automatic, major with approval).

A new Grafana version migrates the database schema on startup, and provisioning doesn't prevent that. **Take a dump before any upgrade:**

```bash
kubectl -n grafana-longhorn-db exec pg-grafana-longhorn-1 -c postgres -- pg_dump -U postgres -Fc grafana > ~/grafana-$(date +%F).dump
```

## Database

Grafana 12 keeps dashboards in the `resource` table (unified storage, migrated on 2026-04-26), not in `dashboard`, which is empty. To list them:

```sql
select resource, name, folder, value::jsonb->'spec'->>'title' from resource where resource in ('dashboards','folders');
```

The CloudNativePG cluster is `pg-grafana-longhorn` in the `grafana-longhorn-db` namespace.

## Layout

- `base/`: namespaces, deployment (placeholder image), service, and base secret
- `overlays/homelab/`: CloudNativePG cluster, database secret, service patch, provisioning ConfigMaps, dashboard JSON files, deployment patch with the provisioning volumes, and `images:`
