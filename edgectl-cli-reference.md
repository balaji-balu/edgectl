# edgectl CLI Reference

Unified CLI for the Edge Orchestration Platform.

## Global Flags
| Flag | Type | Default | Description |
|------|------|----------|-------------|
| `--output, -o` | string | table | Output format (table, json, yaml) |
| `--verbose, -v` | bool | false | Enable verbose logging |
| `--site` | string | — | Site scope override |
| `--node` | string | — | Node scope override |

---

## 🔹 CO (Control Orchestrator)

| Command | Description | Example |
|----------|--------------|----------|
| `edgectl co list apps` | List all available applications | |
| `edgectl co describe app <name>` | Show app details | |
| `edgectl co deploy --site site-1 --app vision` | Trigger a deployment | |
| `edgectl co rollout status <deployment-id>` | View rollout status | |
| `edgectl co rollback <deployment-id>` | Roll back to previous version | |
| `edgectl co diff <deployment-id>` | Show diff between revisions | |
| `edgectl co list sites` | List sites | |
| `edgectl co list nodes --site site-1` | List nodes under site | |
| `edgectl co status` | CO service health | |
| `edgectl co metrics` | Prometheus metrics summary | |

---

## 🏠 LO (Local Orchestrator)

| Command | Description | Example |
|----------|--------------|----------|
| `edgectl lo status` | Show LO health | |
| `edgectl lo sync` | Sync Git and CO | |
| `edgectl lo list deployments` | List local deployments | |
| `edgectl lo describe deployment <id>` | Show deployment info | |
| `edgectl lo redeploy <id>` | Retry failed deployment | |
| `edgectl lo diff` | Show desiredstate diff | |
| `edgectl lo metrics` | Display metrics | |
| `edgectl lo fsm state` | Dump FSM state table | |
| `edgectl lo logs` | Show logs | |

---

## ⚙️ EN (Edge Node)

| Command | Description | Example |
|----------|--------------|----------|
| `edgectl en status` | Show node health | |
| `edgectl en list containers` | List running workloads | |
| `edgectl en logs <container-id>` | View logs | |
| `edgectl en restart <container-id>` | Restart workload | |
| `edgectl en apply --deployment <id> --yaml desiredstate.yaml` | Apply deployment manually | |
| `edgectl en metrics` | Display node metrics | |
| `edgectl en connectivity` | Verify NATS/OCI access | |
| `edgectl en cache list` | List cached images | |
| `edgectl en cache prune` | Remove old cache | |

---

## ⚙️ Config & Utility

| Command | Description |
|----------|--------------|
| `edgectl config set --key co.url --value http://localhost:8080` | Set a config value |
| `edgectl config view` | View config |
| `edgectl login` / `logout` | Authenticate / end session |
| `edgectl version` | Show CLI version |
| `edgectl completion bash|zsh` | Generate shell completion |

---

## Example Workflow

```bash
# Discover and deploy
edgectl co list apps
edgectl co deploy --site site-1 --app vision

# Observe deployment
edgectl co rollout status 8e23af4
edgectl lo status
edgectl en metrics
