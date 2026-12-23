# homelab

k3s on three Mac minis and a Raspberry Pi, managed by Flux. Change the cluster by committing here.

## Layout

| Path | What |
|---|---|
| `lima/` | VM definitions for the minis |
| `k3s/` | k3s config copied onto each node (`server.yaml` on the minis only) |
| `clusters/homelab/` | Flux entrypoint: Flux itself, the Kustomizations that apply the folders below, and image update automation |
| `infrastructure/controllers/` | Shared software, applied first (Gateway API, Traefik, cert-manager, CloudNativePG, Infisical Operator, Agent Sandbox, Prometheus Operator CRDs) |
| `infrastructure/configs/` | Configuration for those controllers, applied second (Let's Encrypt issuer, wildcard certificate, Infisical Cloud connection, Cloudflare token sync) |
| `apps/` | Apps, applied last |
| `*/experiments/` | Software Jake is trying out, not recommendations (kagent, agentgateway). See [apps/experiments](apps/experiments/README.md) |
| `.sops.yaml` | Which files SOPS encrypts, and with which public key |
| `docs/` | Documentation |

## Docs

- [Reproduce](docs/reproduce.md): run this setup on your own machines
- [Plan](PLAN.md): build order and what runs on the cluster
- [Nodes](docs/nodes.md): hardware, VM sizes, resizing
- [Networking](docs/networking.md): Tailscale, reaching services
- [Bootstrap](docs/bootstrap.md): building the cluster from nothing
- [GitOps](docs/gitops.md): how Flux reads this repo, adding and removing apps
- [Secrets](docs/secrets.md): Infisical Cloud as source of truth, synced by the Infisical Operator
- [Storage](docs/storage.md): local-path volumes, CloudNativePG, backups
- [Infisical](docs/infisical.md): the cluster's Infisical, wiring, first boot
- [Authentik](docs/authentik.md): OIDC sign-in for the cluster's apps
- [Airlock](docs/airlock.md): agent sandboxes and the UI for claiming them
- [Airlock database and recovery](docs/airlock-database.md): migrations, backup checks, restores, and coordinated releases
- [Agent Vault](docs/agent-vault.md): the credential proxy for agent sandboxes
- [Paperless-ngx](docs/paperless.md): scan uploads, document storage and R2 backup checks
- [Paperclip](docs/paperclip.md): the agent management experiment, its fork and sandboxes
- [Certificates](docs/certificates.md): HTTPS for `*.home.jakehulberg.com`
- [Updates](docs/updates.md): Renovate, and what it doesn't cover
- [Incidents](docs/incidents/): what broke, why, what changed
- [Cheatsheet](docs/cheatsheet.md): everyday Lima, kubectl and Flux commands
- [Learning](learning/README.md): reading list for the concepts behind this repo
