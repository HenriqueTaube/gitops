# n8n

Automação de workflows. Recebe os eventos do Flux (`/webhook/flux-events`), abre os PRs de atualização de
imagem e pede aprovação (terminal ou UI na LAN). Não tem credenciais do cluster.

- **Acesso:** `http://192.168.1.189:5678` (MetalLB, só LAN; de fora pelo WireGuard). HTTP puro, sem exposição pública.
- **Interno (Flux):** `http://n8n.n8n.svc.cluster.local:5678`
- **Imagem:** `n8nio/n8n` (multi-arch), tag no `images:` do overlay, com markers do Flux.
  Atualização do próprio n8n: sempre com aprovação manual + dump recente.
- **Banco:** CNPG `pg-n8n` (2 instâncias, `longhorn-2`), secret `n8n-db-secret`.
- **Dados:** PVC `n8n-data` (5Gi, `longhorn-2`, 2 réplicas) em `/home/node/.n8n`. Com backup Longhorn.
- **Dump:** CronJob `n8n-pg-dump` diário 03:30, guarda 7 em `n8n-pg-dump` (2Gi, com backup).
- **Chave:** `N8N_ENCRYPTION_KEY` no `secret.yaml` (SOPS). Nunca trocar: as credenciais no banco ficam ilegíveis.

## Comandos

```bash
kubectl -n n8n get pods,pvc,svc,cluster
kubectl -n n8n logs deploy/n8n
# dump antes de aprovar update do n8n
kubectl -n n8n create job --from=cronjob/n8n-pg-dump n8n-pg-dump-manual-$(date +%s)
```
