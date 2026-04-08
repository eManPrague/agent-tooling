# GitLab MCP

Setup guide for connecting your agent to `gitlab.eman.cz` with safe defaults.

## Supports

- Codex
- OpenCode
- Claude Code
- Cursor
- Antigravity
- JetBrains AI Assistant

## Prerequisites

- Node.js 18+
- `npx`
- GitLab PAT with `api` scope

Create a PAT here:

[gitlab.eman.cz personal access tokens](https://gitlab.eman.cz/-/user_settings/personal_access_tokens)

## Common Env

Every harness should use this same env block:

```text
GITLAB_PERSONAL_ACCESS_TOKEN=glpat-...
GITLAB_API_URL=https://gitlab.eman.cz/api/v4
USE_PIPELINE=true
USE_MILESTONE=true
GITLAB_READ_ONLY_MODE=false
GITLAB_DENIED_TOOLS_REGEX=delete_|remove_|archive_|transfer_|merge_merge_request|_repository_file|create_project|update_project|create_issue|update_issue|create_branch|create_tag|create_release|update_release|_snippet|_wiki|_label|_group|_user
```

The PAT is user-supplied. The agent can prepare the config and guide the setup, but the user still needs to provide the token or choose where it comes from.

## Codex

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.gitlab]
command = "npx"
args = ["-y", "@zereight/mcp-gitlab"]

[mcp_servers.gitlab.env]
GITLAB_PERSONAL_ACCESS_TOKEN = "glpat-YOUR_TOKEN"
GITLAB_API_URL = "https://gitlab.eman.cz/api/v4"
USE_PIPELINE = "true"
USE_MILESTONE = "true"
GITLAB_READ_ONLY_MODE = "false"
GITLAB_DENIED_TOOLS_REGEX = "delete_|remove_|archive_|transfer_|merge_merge_request|_repository_file|create_project|update_project|create_issue|update_issue|create_branch|create_tag|create_release|update_release|_snippet|_wiki|_label|_group|_user"
```

## OpenCode

Add to `~/.config/opencode/opencode.json` or `opencode.jsonc`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "gitlab": {
      "type": "local",
      "command": ["npx", "-y", "@zereight/mcp-gitlab"],
      "enabled": true,
      "environment": {
        "GITLAB_PERSONAL_ACCESS_TOKEN": "glpat-YOUR_TOKEN",
        "GITLAB_API_URL": "https://gitlab.eman.cz/api/v4",
        "USE_PIPELINE": "true",
        "USE_MILESTONE": "true",
        "GITLAB_READ_ONLY_MODE": "false",
        "GITLAB_DENIED_TOOLS_REGEX": "delete_|remove_|archive_|transfer_|merge_merge_request|_repository_file|create_project|update_project|create_issue|update_issue|create_branch|create_tag|create_release|update_release|_snippet|_wiki|_label|_group|_user"
      }
    }
  }
}
```

## Claude Code

Add to `~/.claude.json` for user scope or `.mcp.json` in the repo for project scope:

```json
{
  "mcpServers": {
    "gitlab": {
      "command": "npx",
      "args": ["-y", "@zereight/mcp-gitlab"],
      "env": {
        "GITLAB_PERSONAL_ACCESS_TOKEN": "glpat-YOUR_TOKEN",
        "GITLAB_API_URL": "https://gitlab.eman.cz/api/v4",
        "USE_PIPELINE": "true",
        "USE_MILESTONE": "true",
        "GITLAB_READ_ONLY_MODE": "false",
        "GITLAB_DENIED_TOOLS_REGEX": "delete_|remove_|archive_|transfer_|merge_merge_request|_repository_file|create_project|update_project|create_issue|update_issue|create_branch|create_tag|create_release|update_release|_snippet|_wiki|_label|_group|_user"
      }
    }
  }
}
```

## Cursor

Add to `~/.cursor/mcp.json` for global scope or `.cursor/mcp.json` for project scope:

```json
{
  "mcpServers": {
    "gitlab": {
      "command": "npx",
      "args": ["-y", "@zereight/mcp-gitlab"],
      "env": {
        "GITLAB_PERSONAL_ACCESS_TOKEN": "glpat-YOUR_TOKEN",
        "GITLAB_API_URL": "https://gitlab.eman.cz/api/v4",
        "USE_PIPELINE": "true",
        "USE_MILESTONE": "true",
        "GITLAB_READ_ONLY_MODE": "false",
        "GITLAB_DENIED_TOOLS_REGEX": "delete_|remove_|archive_|transfer_|merge_merge_request|_repository_file|create_project|update_project|create_issue|update_issue|create_branch|create_tag|create_release|update_release|_snippet|_wiki|_label|_group|_user"
      }
    }
  }
}
```

## Antigravity

In the agent panel:

1. Open `...`
2. Open `MCP Servers`
3. Open `Manage MCP Servers`
4. Open `View raw config`

Add:

```json
{
  "mcpServers": {
    "gitlab": {
      "command": "npx",
      "args": ["-y", "@zereight/mcp-gitlab"],
      "env": {
        "GITLAB_PERSONAL_ACCESS_TOKEN": "glpat-YOUR_TOKEN",
        "GITLAB_API_URL": "https://gitlab.eman.cz/api/v4",
        "USE_PIPELINE": "true",
        "USE_MILESTONE": "true",
        "GITLAB_READ_ONLY_MODE": "false",
        "GITLAB_DENIED_TOOLS_REGEX": "delete_|remove_|archive_|transfer_|merge_merge_request|_repository_file|create_project|update_project|create_issue|update_issue|create_branch|create_tag|create_release|update_release|_snippet|_wiki|_label|_group|_user"
      }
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
    "gitlab": {
      "command": "npx",
      "args": ["-y", "@zereight/mcp-gitlab"],
      "env": {
        "GITLAB_PERSONAL_ACCESS_TOKEN": "glpat-YOUR_TOKEN",
        "GITLAB_API_URL": "https://gitlab.eman.cz/api/v4",
        "USE_PIPELINE": "true",
        "USE_MILESTONE": "true",
        "GITLAB_READ_ONLY_MODE": "false",
        "GITLAB_DENIED_TOOLS_REGEX": "delete_|remove_|archive_|transfer_|merge_merge_request|_repository_file|create_project|update_project|create_issue|update_issue|create_branch|create_tag|create_release|update_release|_snippet|_wiki|_label|_group|_user"
      }
    }
  }
}
```

## Verify

After restart, verify with two prompts:

- `List recent merge requests in myparcelshop/myparcelshop`
- `Merge MR !42`

Expected result:

- listing works
- merge is blocked by policy

## Notes

- Use MCP for read access, comments, and thread resolution
- Keep git writes in normal git, not MCP repository file tools
- PAT handling stays with the user
