---
description: Unread Organify notifications and who's online
---

# Organify inbox: $ARGUMENTS

Show what's new in the user's Organify. `$ARGUMENTS` may contain a workspace name to scope to (otherwise cover all workspaces).

## Steps

1. Call `organify.notifications.unread-count` (scoped to the workspace if one was given/resolved).
2. Optionally call `organify.notifications.online-users` for presence.

## Output

A short digest: unread count and the most important items first. Keep it brief. Synthesize — don't paste raw tool output.

If authentication is required, ask the user to complete the OAuth flow in the browser. Never ask for a password or token.
