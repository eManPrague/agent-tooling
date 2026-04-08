# Agent Tooling

Shared MCP setup guides and reusable agent skills for internal team use.

## Layout

- `mcps/` contains setup guides for MCP servers
- `skills/` contains reusable agent skills

## Available MCP Guides

- `mcps/gitlab/README.md` - GitLab MCP setup for supported agents

## Available Skills

- `skills/mr-resolve/README.md` - interactive helper for GitLab MR review threads

## Recommended Flow

1. Set up GitLab MCP first using `mcps/gitlab/README.md`
2. Install the skill from `skills/mr-resolve/`
3. Use the skill on merge requests with unresolved review feedback
