# forgejo

Self-hosted Git service running inside the cluster.

## Why

Used to back up all personal project repositories and collaborate with friends — sharing private repos, `.env` files, and project assets without depending on a third-party platform. Also serves as a self-hosted container registry: multi-arch images for personal projects are built and stored here, keeping the full image supply chain under my own control. Keeping data and infrastructure self-hosted is a core motivation for the homelab.

## Configuration

Since 2026-12-29, the non-secret `app.ini` settings (31 keys: server, database host/name/user, security, service, session, log, mailer, openid, cron, repository) are set as `FORGEJO__<section>__<KEY>` environment variables in `overlays/homelab/patch-deployment.yaml`. The image's `environment-to-ini` writes them into `/data/gitea/conf/app.ini` on the PVC at every start.

- **To change a setting, edit the env in the patch, not `app.ini`.** A value edited by hand in `app.ini` is overwritten at the next start.
- Section names with a dot or a hyphen are encoded: `.` = `_0X2E_`, `-` = `_0X2D_`. Example: `[repository.pull-request]` `DEFAULT_MERGE_STYLE` is `FORGEJO__repository_0X2E_pull_0X2D_request__DEFAULT_MERGE_STYLE`.
- **Secrets stay only in `app.ini` on the PVC**: `SECRET_KEY`, `INTERNAL_TOKEN`, `JWT_SECRET`, `LFS_JWT_SECRET` and the database password. Keys not listed in the env are left as they are. A wrong `SECRET_KEY` or `INTERNAL_TOKEN` breaks 2FA and sessions.

Settings kept as they were, to review later: `REVERSE_PROXY_TRUSTED_PROXIES = *`, `ENABLE_OPENID_SIGNUP = true` while registration is disabled, the update checker on with `OFFLINE_MODE = true`, and `ROOT_URL` on the IP (`http://192.168.1.191:3000/`) although there is an Ingress.

## Image

The image is set only in the `images:` field of `overlays/homelab/kustomization.yaml`: `codeberg.org/forgejo/forgejo`, pinned to `"14.0.5"` (the version that was already running; `14.0` was a floating tag). The base uses the `forgejo:latest` placeholder. The `$imagepolicy` markers are there for Flux image automation.

It is pulled from Codeberg, not from this Forgejo's own registry, so Forgejo never depends on itself to start. Back up the MariaDB database (`forgejo-db`) before a version upgrade: Forgejo migrates its schema on startup.

## Troubleshooting

See [docs/troubleshooting/forgejo.md](../../docs/troubleshooting/forgejo.md) for the full migration story: VM → local-path → NFS → Longhorn, including MariaDB collation issues, nested data directory, and Multi-Attach errors.

## Layout

- `base/`: namespace, deployment, service, and PVC
- `overlays/homelab/`: ingress, patches (deployment with the `FORGEJO__*` env and tolerations, PVC, service), and `images:`
