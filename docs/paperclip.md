# Paperclip

[Paperclip](https://github.com/paperclipai/paperclip) is an agent management platform: companies,
agents, tasks and budgets, with a web UI at `paperclip.home.jakehulberg.com`. This cluster runs it
as an experiment ([experiments](../apps/experiments/README.md)), and it's currently on hold. Each
agent run is an Agent Sandbox under gVisor ([airlock](airlock.md#gvisor)), with its traffic going
through [Agent Vault](agent-vault.md).

The server is a fork build. Upstream Paperclip doesn't yet support Agent Sandbox `v1beta1` or
Agent Vault, so see [The fork](#the-fork) before upgrading.

## How it fits together

```mermaid
flowchart LR
  browser --> gw["traefik-gateway"] --> svc["paperclip:3100"]
  subgraph pc[paperclip]
    svc --> server[paperclip-server]
    server --> db[(paperclip-db)]
  end
  server -->|"(1) Sandbox CR, pods/exec"| sbx
  subgraph tenant["paperclip-(company id), gVisor"]
    sbx[sandbox pod]
  end
  sbx -->|"(2) Kubernetes Auth, session"| infisical["cluster Infisical :8080"]
  sbx -->|"(3) Paperclip MCP tools"| svc
  sbx -->|"(4) HTTPS_PROXY"| proxy["agent-vault-proxy:17323"]
  proxy -->|"+ GitHub token"| gh[api.githubcopilot.com]
  proxy --> openai[OpenAI]
```

1. When an agent runs, the server's Kubernetes sandbox plugin creates the company's namespace on
   first use, then a `Sandbox` in it, and runs the agent's commands with `pods/exec`
2. The pod's `session` sidecar logs in as the `paperclip` identity and opens an Agent Vault
   session on the `paperclip` access bundle
   ([Agent Vault](agent-vault.md#how-it-fits-together))
3. The agent calls Paperclip's own MCP servers at
   `http://paperclip.paperclip.svc.cluster.local:3100`
4. Every other request goes through the proxy. The proxy adds the GitHub MCP token. OpenAI
   traffic passes through as is, because Codex uses the OAuth login copied into the pod

Sandbox pods are deleted when the run ends. Work persists in the workspace that the plugin syncs
back to the server's `paperclip-home` volume.

## What's where

| Path | What |
|---|---|
| `apps/experiments/paperclip/paperclip.yaml` | Namespace, CloudNativePG cluster `paperclip-db` (one instance, no backup), PVC `paperclip-home`, Deployment `paperclip-server`, Service `paperclip:3100` |
| `apps/experiments/paperclip/rbac.yaml` | ServiceAccount `paperclip` and the ClusterRole the sandbox plugin uses to create tenant namespaces and Sandboxes |
| `apps/experiments/paperclip/secrets-sync.yaml` | Syncs `/paperclip` from Infisical Cloud into `paperclip-secrets` |
| `apps/experiments/paperclip/httproute.yaml` | Route for `paperclip.home.jakehulberg.com` |
| `apps/agent-vault/proxy.yaml` | The proxy's NetworkPolicy also accepts the tenant namespaces |
| [`jakehulberg/paperclip`](https://github.com/jakehulberg/paperclip/tree/homelab), branch `homelab` | The fork, and the workflow that builds its images |
| Paperclip database | The `k8s-gvisor` environment's Agent Vault settings, and each agent's adapter settings ([Settings outside git](#settings-outside-git)) |
| Cluster Infisical | Identity `paperclip` (Kubernetes Auth), access bundle `paperclip`, Agent Vault service `github-mcp` |
| GitHub | The OAuth App behind `github-mcp` ([GitHub MCP](#github-mcp)) |

## Secrets

| Secret | What | Used by |
|---|---|---|
| `BETTER_AUTH_SECRET` | Signs UI sessions and agent tokens, `openssl rand -hex 32` | `paperclip-server` |
| `PAPERCLIP_TOOL_ACTION_SIGNING_SECRET` | Signs tool actions, `openssl rand -hex 32` | `paperclip-server` |
| `paperclip-db-app` | Database URI, written by CloudNativePG | `paperclip-server` (`DATABASE_URL`) |

The first two live in Infisical Cloud `/paperclip`. Codex's OAuth login stays in Paperclip's AI
connection and is copied into each sandbox pod by choice: API pricing rules out an API key.

## The fork

The fork is upstream `v2026.1202.0` plus:

- [paperclipai/paperclip#13734](https://github.com/paperclipai/paperclip/pull/13734): Agent Sandbox
  `v1beta1`
- Plugin fixes for running in-cluster: default API host, `imageRegistry` as `<host>/<org>`, and
  `remoteCwd` on leases
- Agent Vault: the `session` sidecar, and egress limited to DNS, the server, the proxy and
  Infisical
- The Codex runtime image `agent-runtime-codex:v2`, with GitHub MCP in `/etc/codex/config.toml`

Every push to `homelab` runs `.github/workflows/homelab-images.yml` (about 25 minutes uncached),
which pushes:

- `ghcr.io/jakehulberg/paperclip:2026.1202.0-k8s-<run number>`
- `ghcr.io/jakehulberg/agent-runtime-{base,codex,claude}:<VERSION>`, from the workflow's `VERSION`

To deploy a new server build, set the tag in `apps/experiments/paperclip/paperclip.yaml` and merge.
To upgrade Paperclip, rebase `homelab` onto the new release tag first.

## Settings outside git

The plugin manifest stored in Paperclip's `plugins` table predates the fork's Agent Vault fields,
so the UI form doesn't show them. They're set in the database instead:

| Row | Setting |
|---|---|
| `environments` `k8s-gvisor`, column `config` | `agentVaultIdentityId` (the `paperclip` identity), `agentVaultAccessBundle: paperclip`, `agentVaultCaFingerprint` ([CA fingerprint](agent-vault.md#ca-fingerprint)), `agentVaultProjectId` |
| `agents`, each agent | Adapter `codex_local` with `engine: cli` and `dangerouslyBypassApprovalsAndSandbox: true` |

Why the agent settings:

- The plugin doesn't support the `paperclip_runner` adapter. Turn off **Paperclip Runner** in
  the UI's experimental settings so new agents get `codex_local`
- The `acp` engine needs `codex-acp`, which the runtime image doesn't have
- The gVisor sandbox is the isolation, so Codex's own sandbox is off

To read or change the environment's settings:

```sh
kubectl exec -n paperclip paperclip-db-1 -- psql -U postgres -d paperclip -Atc \
  "select config from environments where name = 'k8s-gvisor'"   # JSON with agentVault* keys
```

## Sandbox network

The plugin creates two NetworkPolicies in each tenant namespace: `paperclip-deny-all`, and
`paperclip-egress-allow`, which allows:

- `kube-dns:53`
- Pods labeled `app: paperclip-server` on port 3100. This is why the Deployment has that name
  and label
- `agent-vault-proxy:17323` in `agent-vault`, and port 8080 in `infisical`

The plugin only creates these policies. It never updates them. After a plugin change, delete
`paperclip-egress-allow`, and the next run recreates it.

## GitHub MCP

Codex finds the GitHub MCP server at `https://api.githubcopilot.com/mcp/` from
`/etc/codex/config.toml` in the runtime image. A per-agent setting won't work: each run gets a new
`CODEX_HOME`, and with a managed AI connection Paperclip rejects `-c` overrides.

The `github-mcp` service in the `paperclip` bundle holds the GitHub OAuth token. GitHub doesn't
offer dynamic client registration, so the service uses a GitHub OAuth App:

- Callback URL `https://infisical.home.jakehulberg.com/agent-vault/oauth/callback`
- If the agent offers **Connect GitHub** through `my.paperclip.app`, cancel it. That path goes
  around Agent Vault

Adding another MCP server means editing `docker/agent-runtime/Dockerfile.codex` in the fork,
bumping `VERSION`, and rebuilding.

## Checking it

```sh
kubectl get pods,cluster -n paperclip                          # paperclip-server and paperclip-db-1 Running
kubectl get sandbox,pods -n paperclip-<company id>             # a pod per active run, 2/2 Running
kubectl logs -n paperclip-<company id> <pod> -c session        # session opened
kubectl logs -n agent-vault deploy/agent-vault-proxy | grep accessBundle=paperclip  # decision=brokered
```

## Troubleshooting

- **Sandbox pod forbidden:** the tenant LimitRange sets a minimum of `100m` CPU and `128Mi` per
  container. Check `kubectl get events -n paperclip-<company id>`
- **Run fails with "Unknown adapter type: paperclip_runner":** set the agent to `codex_local`
  ([Settings outside git](#settings-outside-git))
- **"Codex ACP server command is not available":** set the agent's engine to `cli`
- **Paperclip MCP tools fail with "HTTP request failed":** the server pod lost its
  `app: paperclip-server` label, or `paperclip-egress-allow` is stale. Delete the policy and run
  again
- **Session sidecar 401 `KubernetesTokenReviewerUnauthorized`:** the `paperclip` identity has no
  token reviewer JWT and CA. Add them from Secret `infisical-token-reviewer` in `infisical`
  ([Kubernetes Auth](agent-vault.md#kubernetes-auth))
- **"No Agent Vault project is set":** `agentVaultProjectId` is missing from the environment
