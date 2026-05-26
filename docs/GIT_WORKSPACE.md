# `~/Git` workspace

**Canonical dev clone root:** `~/Git/` on machines that run agents against a home lab or multi-repo workspace.

## Layout (example)

| Path | Repo | Notes |
|------|------|--------|
| `~/Git/cursor-config/` | public | Workspace docs and examples (this repo) |
| `~/Git/my-cursor-config/` | private | Operator hub when you need machine-specific YAML |
| `~/Git/cursor-agents/` | public | Pull with `--recurse-submodules` |
| `~/Git/mac-config/` | public | Sanitized Mac patterns |
| `~/Git/my-mac-config/` | private | Full Mac bootstrap |
| `~/Git/<infra-repo>/` | usually private | Pi, router, cloud inventory |

Avoid maintaining a parallel `~/Code/` tree—pick one root and symlink or document migration.

## First-time setup (template)

```bash
mkdir -p ~/Git
git clone https://github.com/shahzebqazi/cursor-config.git ~/Git/cursor-config
# Add your private operator clone when applicable:
# git clone git@github.com:YOUR_USER/my-cursor-config.git ~/Git/my-cursor-config
git clone --recurse-submodules https://github.com/shahzebqazi/cursor-agents.git ~/Git/cursor-agents
```

Copy and edit [`examples/git-workspace/manifest.yaml`](../examples/git-workspace/manifest.yaml) for your machines.

## Sync policy (operator-owned)

- Same **directory names** on every machine.
- **Pull-only** on appliances for public tool repos unless you are publishing.
- **Private repos** — pull only when the operator confirms a clean working tree.
- Keep the manifest of expected clones in your private anchor repo (e.g. `my-pi-server-config`).

## Workspace memory

- **`~/Git/AGENTS.md`** — workspace-level facts agents should reuse.
- **Product agents** — charters live under **cursor-agents**, not in personal infra repos.
