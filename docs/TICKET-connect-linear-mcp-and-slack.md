# Ticket: Connect the Linear MCP to Claude, then connect Claude to Slack

**Type:** Task / Setup
**Priority:** Medium
**Labels:** integrations, mcp, linear, slack, claude

---

## Summary

Set up the end-to-end workflow that lets the team create and manage Linear
tickets from Claude — including from Slack with `@Claude`. This has two parts:

1. **Connect the Linear MCP server to Claude** so Claude can read and write
   Linear issues.
2. **Connect Claude to Slack** so teammates can invoke Claude (and therefore
   Linear) directly from a Slack channel.

Once both are connected, you can write something like
`@Claude create a ticket for X` in Slack and Claude will create it in Linear.

---

## Part 1 — Connect the Linear MCP to Claude

Linear publishes a hosted **remote MCP server** (OAuth-authenticated), so there
is nothing to self-host. The server URL is:

```
https://mcp.linear.app/sse
```

### Option A — Claude Code (CLI)

1. Add the server with SSE transport:
   ```bash
   claude mcp add --transport sse linear https://mcp.linear.app/sse
   ```
2. Start Claude Code and run `/mcp` to view connectors.
3. Select **linear** and choose **Authenticate** — this opens a browser OAuth
   flow. Sign in to Linear and approve the requested scopes.
4. Confirm the tools are available (e.g. `list_issues`, `create_issue`) by
   running `/mcp` again; the server should show as **connected**.

### Option B — Claude Desktop / claude.ai (Connectors)

1. Open **Settings → Connectors** (Desktop) or **Settings → Connectors** on
   claude.ai.
2. Click **Add custom connector**.
3. Name it `Linear` and paste the URL `https://mcp.linear.app/sse`.
4. Save, then click **Connect** and complete the Linear OAuth login.
5. Verify by asking Claude: *"List my Linear teams"* — it should return real
   data from your workspace.

### Verification

- Ask Claude: *"Create a test issue in Linear titled 'MCP connection test'."*
- Confirm the issue appears in Linear, then delete/close it.

---

## Part 2 — Connect Claude to Slack

This adds Claude to your Slack workspace so teammates can mention `@Claude`
in a channel to ask questions and (via the Linear MCP from Part 1) create
tickets without leaving Slack.

1. Go to the **Claude Slack integration** and install the Claude app into your
   Slack workspace (from claude.ai **Settings → Connectors**, or the Slack App
   Directory). Approve the requested Slack permissions.
2. A workspace admin may need to approve the app installation.
3. Invite the Claude app into the relevant channel(s):
   ```
   /invite @Claude
   ```
4. Link the Slack account to the same Claude account that has the Linear MCP
   connected (Part 1), so Claude can act with your Linear permissions.

### Verification

- In a channel, post: `@Claude are you connected?` and confirm it replies.
- Then post: `@Claude create a ticket that ...` and confirm a new Linear issue
  is created.

---

## Acceptance Criteria

- [ ] Linear MCP server (`https://mcp.linear.app/sse`) is connected to Claude
      and authenticated via OAuth.
- [ ] Claude can list and create Linear issues (verified with a test issue).
- [ ] The Claude app is installed in the Slack workspace and invited to the
      target channel(s).
- [ ] `@Claude` in Slack responds, and can create a Linear ticket on request.

## Notes

- The Linear MCP uses OAuth, so no API token needs to be stored in config.
- Each user connects the Linear MCP to **their own** Claude account; Claude
  acts with that user's Linear permissions.
- You only need to connect a repository/monorepo if you want Claude to read
  your code or files — it is **not** required just to create Linear tickets.
