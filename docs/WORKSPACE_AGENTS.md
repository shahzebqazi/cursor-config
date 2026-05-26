# Workspace agents

Workspace agents coordinate **which repo owns a task**—they do not replace product agents in **cursor-agents**.

## Delegation model

| Task type | Owner |
|-----------|--------|
| Mastodon post from draft | `cursor-agents` / mastodon-agent |
| LAN music / MPD | `cursor-agents` / music-streaming-agent |
| macOS WM harness pattern | `mac-config` examples |
| Pi disk hygiene, timers | private `my-cursor-config` / steward (not mirrored here) |
| Router / VPN / DNS | private infra repo |

## Read order for a new machine

1. [`docs/BOUNDARY.md`](BOUNDARY.md)
2. [`docs/GIT_WORKSPACE.md`](GIT_WORKSPACE.md)
3. [`examples/git-workspace/manifest.yaml`](../examples/git-workspace/manifest.yaml)
4. **cursor-agents** [`docs/HUB_INDEX.md`](https://github.com/shahzebqazi/cursor-agents/blob/main/docs/HUB_INDEX.md)

## Private operator hub

When you maintain a homelab, clone **my-cursor-config** (private) for machine YAML, sync policy, and meta-agent charters. This public repo stays free of hostnames and credentials.
