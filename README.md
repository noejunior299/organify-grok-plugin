# Organify plugin for Grok Build

Official Organify plugin: manage workspaces, projects, tasks, sprints, notifications, and background jobs from Grok Build via Organify's hosted MCP server.

- **MCP server:** `https://mcp.organify.studio/mcp` (Streamable HTTP, declared in `.mcp.json`)
- **Auth:** OAuth 2.1 + PKCE with dynamic client registration, completed in the browser on first connection — Google, GitHub, or a 6-digit email code. Nothing to install, no API key to paste.
- **Skill:** `skills/organify/SKILL.md` (discovery, reporting, and write-op confirmation workflows)

## Tools (16)

Read-only: `organify.system.status`, `organify.users.batch-get`, `organify.workspaces.get-by-id`, `organify.workspaces.summary`, `organify.workspaces.by-owner`, `organify.workspaces.members`, `organify.projects.get-by-id`, `organify.projects.summary`, `organify.projects.by-workspace`, `organify.projects.tasks-by-project`, `organify.tasks.detail`, `organify.tasks.activity`, `organify.notifications.online-users`, `organify.notifications.unread-count`.

Write (the skill instructs agents to confirm with the user first): `organify.jobs.publish-event`, `organify.jobs.reprocess-dlq`.

## Network endpoints & credentials

- The plugin calls exactly one network endpoint: `https://mcp.organify.studio/mcp` (plus its OAuth discovery/authorize/token endpoints on `https://mcp.organify.studio`).
- Authentication is per-user OAuth in the browser. The plugin ships no secrets, runs no local code or hooks, and collects no telemetry.
- Server-side, private projects are enforced per authenticated user: tools only return data that user may access.

## License

MIT — see [LICENSE](LICENSE).
