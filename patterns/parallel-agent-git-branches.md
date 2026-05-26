# Parallel agent git branches

When multiple agents touch one repo, use **topic branches per concern** and merge through a single integration branch (e.g. `macbook/` or `main`) only after human review.

## Rules

- One agent → one branch prefix (`mac-home`, `pi-disk`, `docs-only`).
- No force-push to shared integration branches.
- Publish policy: public repos get PRs; private operator repos may use direct merge when the tree is clean.

## Anti-patterns

- Duplicating the same charter in `cursor-config` and `cursor-agents`.
- Committing `.env`, API keys, or host-specific YAML into public mirrors.
