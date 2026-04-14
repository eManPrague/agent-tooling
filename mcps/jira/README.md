# Jira MCP

Setup guide for connecting your agent to Atlassian Rovo MCP for Jira access.

## Supports

- OpenCode
- Codex
- Claude Code
- Cursor
- JetBrains AI Assistant

## Prerequisites

- Atlassian Cloud site with Jira enabled
- Access to the Atlassian site you want to use
- Node.js 18+
- `npx`
- A browser for the OAuth login flow

## Server Endpoint

Use Atlassian's remote MCP server through `mcp-remote`:

```text
https://mcp.atlassian.com/v1/mcp
```

The first login is handled through Atlassian OAuth in the browser. No local PAT is required for the basic setup below.

## Codex

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.atlassian]
command = "npx"
args = ["-y", "mcp-remote", "https://mcp.atlassian.com/v1/mcp"]
```

## OpenCode

Add to `~/.config/opencode/opencode.json` or `opencode.jsonc`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "atlassian": {
      "type": "local",
      "command": ["npx", "-y", "mcp-remote", "https://mcp.atlassian.com/v1/mcp"],
      "enabled": true
    }
  }
}
```

## Claude Code

Add to `~/.claude.json` for user scope or `.mcp.json` in the repo for project scope:

```json
{
  "mcpServers": {
    "atlassian": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.atlassian.com/v1/mcp"]
    }
  }
}
```

## Cursor

Add to `~/.cursor/mcp.json` for global scope or `.cursor/mcp.json` for project scope:

```json
{
  "mcpServers": {
    "atlassian": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.atlassian.com/v1/mcp"]
    }
  }
}
```

## JetBrains AI Assistant

In the IDE:

1. Open `Settings`
2. Go to `Tools | AI Assistant | Model Context Protocol (MCP)`
3. Click `Add`
4. Choose `STDIO`
5. Paste:

```json
{
  "mcpServers": {
    "atlassian": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.atlassian.com/v1/mcp"]
    }
  }
}
```

## Verify

After restart, verify with two prompts:

- `Find my recent Jira issues`
- `Open issue ABC-123 and summarize it`

Expected result:

- the browser opens an Atlassian login/consent flow on first use
- Jira issues can be searched and read after login

## Notes

- This uses Atlassian's hosted MCP endpoint, proxied by `mcp-remote`
- Access is limited by the signed-in Atlassian user's permissions
- The same server can also expose Confluence and other Atlassian products, but this guide is focused on Jira support for our ticket skills
- If your org blocks MCP usage, an Atlassian admin may need to allow it first
