# GitHub Projects for agent task tracking

Use a **GitHub Project** as the canonical backlog when humans and agents share a site or infra repo.

## Conventions

- Card title = outcome, not file path.
- Link PRs to cards; close cards when merged to `main`.
- Agents: check the project before creating duplicate issues.

## When not to use Projects

- One-off doc fixes in static sites—commit directly with a clear message.
- Private operator repos where issues are disabled—use local `tasks.md` instead.
