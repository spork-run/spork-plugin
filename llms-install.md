# Installing Spork MCP in Cline

Spork is a **hosted remote Streamable HTTP MCP server** — nothing needs to be cloned, built, or installed locally.

## Step 1: Add the remote MCP server to Cline's MCP settings

Add the following entry under `mcpServers` in Cline's MCP settings file (`cline_mcp_settings.json`):

### Option A (Recommended — OAuth 2.1 browser sign-in with per-agent spend caps)

```json
{
  "mcpServers": {
    "spork": {
      "url": "https://mcp.spork.run/mcp",
      "type": "streamableHttp",
      "disabled": false,
      "autoApprove": [
        "get_balance",
        "estimate_cost",
        "list_jobs",
        "get_job"
      ]
    }
  }
}
```

When Cline connects, it opens `https://spork.run/oauth/consent` where you can sign in (1,000 free trial credits, no card required), choose allowed tools, and set per-call or daily credit caps.

### Option B (Scoped API Key)

If you prefer a static Bearer API key (`spork_live_*` created at `https://spork.run/app/keys`):

```json
{
  "mcpServers": {
    "spork": {
      "url": "https://mcp.spork.run/mcp",
      "type": "streamableHttp",
      "headers": {
        "Authorization": "Bearer YOUR_SPORK_API_KEY"
      },
      "disabled": false,
      "autoApprove": [
        "get_balance",
        "estimate_cost",
        "list_jobs",
        "get_job"
      ]
    }
  }
}
```

### Option C (Zero-Account Instant Sandbox — 10 free credits/week)

To try Spork without signing in, set `"url": "https://mcp.spork.run/try"` (no headers or OAuth required).

## Step 2: Verify the connection (0 credits)

Call the zero-credit `get_balance` or `estimate_cost` tool to confirm Spork is connected and ready. Do not spend credits just to verify setup.

## Full Docs

- https://spork.run/agents/cline
- https://spork.run/docs/mcp
