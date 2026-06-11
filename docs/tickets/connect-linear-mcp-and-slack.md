# Ticket: Connect the Linear MCP to Claude, then connect Claude to Slack

**Type:** Task / Setup
**Status:** To Do

## Overview

This ticket documents the two-step setup for using Claude with Linear and Slack:

1. Connect the **Linear MCP** to your Claude account so Claude can create and read Linear tickets.
2. Connect **Claude to Slack** so you can invoke Claude (e.g. `@claude`) directly from a Slack channel.

Once both are in place, you can ask Claude from Slack to create Linear tickets for you.

---

## Part 1 — Connect the Linear MCP to Claude

The Linear MCP server lets Claude read and write Linear issues on your behalf.

### Option A — Claude (web / desktop app)

1. Go to **Settings → Connectors** (also called Integrations) in the Claude app.
2. Click **Add custom connector** / **Browse connectors** and find **Linear**, or add it via its remote MCP URL:
   - Remote MCP URL: `https://mcp.linear.app/sse`
3. Click **Connect** and complete the **OAuth** flow — log in to Linear and authorize access to your workspace.
4. Confirm the connector shows as **Connected**. Claude can now use Linear tools (create issue, list issues, comment, etc.).

### Option B — Claude Code (CLI)

1. Add the Linear MCP server:
   ```bash
   claude mcp add --transport sse linear https://mcp.linear.app/sse
   ```
2. Run `claude` and complete the OAuth login when prompted (`/mcp` shows connection status).
3. Verify with `/mcp` that **linear** is listed and authenticated.

### Verify it works

Ask Claude: *"Create a test Linear ticket titled 'Hello from Claude'."* You should see the issue appear in your Linear workspace.

---

## Part 2 — Connect Claude to Slack

This lets you talk to Claude from Slack by mentioning it (e.g. `@claude` / `@Claude`).

1. In Slack, install the **Claude** app from the Slack App Directory (or have a workspace admin approve/install it).
2. Authorize the app — grant the requested scopes and complete the OAuth flow that links the Slack app to your Claude account.
3. **Invite Claude to a channel**: in the target channel, type `/invite @claude` (or `@claude` and accept the invite prompt).
4. Set the default repository/context if your setup uses one, so Claude knows where to operate when triggered from Slack.
5. Test it: post `@claude what can you do?` in the channel and confirm Claude replies in the thread.

---

## Part 3 — Putting it together

With both connected, from a Slack thread you can:

```
@claude create a Linear ticket summarizing this thread
```

Claude will use the Linear MCP to create the ticket and reply in Slack with a link to the new issue.

> **Note:** You only need to connect to a repo/monorepo if you want Claude to read your code or files. Creating Linear tickets does **not** require a repo connection.

---

## Acceptance criteria

- [ ] Linear MCP connector is connected and authenticated in Claude.
- [ ] A test Linear ticket can be created from Claude.
- [ ] The Claude Slack app is installed and invited to at least one channel.
- [ ] `@claude` responds in Slack.
- [ ] A Linear ticket can be created from a Slack thread via `@claude`.

---

_Source Slack thread: https://capstone-playassist.slack.com/archives/C0B74NNMB0C/p1781199844205919_
