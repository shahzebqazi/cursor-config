# cursor-config

**Public** Cursor workspace patterns—docs, examples, and editor-agnostic notes you can fork without pulling in an operator's machines, tokens, or homelab inventory.

**Private** full operator layer: **[my-cursor-config](https://github.com/shahzebqazi/my-cursor-config)** (workspaces, Pi sync, MacBook bundle, systemd).

**Product agents** (Mastodon, MPD, platform skills): **[cursor-agents](https://github.com/shahzebqazi/cursor-agents)**.

## What belongs here vs private

| **cursor-config** (this repo) | **my-cursor-config** (private) |
|-------------------------------|--------------------------------|
| Generic `~/Git` layout docs | Per-machine `workspaces/*.yaml` |
| Example manifest templates | Live clone lists and branch policy |
| Sanitized agent patterns | `PI_SERVER/` systemd and sync |
| Setup prompts (redacted) | IDE capture, session pointers |
| Boundary and routing docs | Hostnames, IPs, emails |

See [`docs/BOUNDARY.md`](docs/BOUNDARY.md).

## Contents

| Path | Purpose |
|------|---------|
| [`docs/GIT_WORKSPACE.md`](docs/GIT_WORKSPACE.md) | Canonical `~/Git` workspace layout |
| [`docs/WORKSPACE_AGENTS.md`](docs/WORKSPACE_AGENTS.md) | How workspace agents relate to product repos |
| [`examples/git-workspace/manifest.yaml`](examples/git-workspace/manifest.yaml) | Template manifest (placeholders) |
| [`patterns/`](patterns/) | Editor-agnostic workflow notes |

## Related repos

| Repo | Visibility |
|------|------------|
| [cursor-agents](https://github.com/shahzebqazi/cursor-agents) | public |
| [mac-config](https://github.com/shahzebqazi/mac-config) | public |
| [my-mac-config](https://github.com/shahzebqazi/my-mac-config) | private |
| [my-cursor-config](https://github.com/shahzebqazi/my-cursor-config) | private |

## License

MIT — see [LICENSE](LICENSE).
