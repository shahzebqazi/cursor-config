# cursor-agents vs cursor-config vs my-cursor-config

## cursor-agents (public)

**Skills, MCP, rules, and agent packages** any operator can fork:

- Platform agents (macOS, Linux, Pi, DigitalOcean patterns)
- Product agents (music streaming, Mastodon)
- No account emails, cloud resource IDs, or personal clone trees

## cursor-config (public, this repo)

**Shareable workspace documentation:**

| Path | Why public |
|------|------------|
| `docs/GIT_WORKSPACE.md` | Generic `~/Git` conventions |
| `docs/WORKSPACE_AGENTS.md` | Delegation model (no hostnames) |
| `examples/git-workspace/manifest.yaml` | Template with placeholders |
| `patterns/` | Workflow notes without live inventory |

## my-cursor-config (private)

**Operator layer** — do not mirror here:

| Path | Why private |
|------|-------------|
| `workspaces/*.yaml` | Machine IDs, local roots |
| `PI_SERVER/` | systemd units, sync cron, steward |
| `macbook/` | Personal Mac bundle |
| `tools/cursor-config-sync/` | IDE settings capture |
| `docs/CONSOLIDATION.md` | Live GitHub consolidation state |

## Infra repos (not Cursor agents)

Keep router, Pi, and droplet facts in private infra repos (`my-pi-server-config`, `my-droplet-config`, etc.).

## Loading order on a machine

1. Clone **cursor-agents** — enable product/platform skills.
2. Clone **cursor-config** (this repo) or **my-cursor-config** (private) — apply workspace docs and manifests.
3. Point agents at private infra repos only when a task needs live inventory.
