# Agent Tooling

Shared MCP setup guides and reusable agent skills for internal team use.

## Layout

- `mcps/` contains setup guides for MCP servers
- `skills/` contains reusable agent skills

## Available MCP Guides

- `mcps/gitlab/README.md` - GitLab MCP setup for supported agents

## Available Skills

- `skills/mr-resolve/README.md` - interactive helper for GitLab MR review threads
- `skills/mr-review-triage/README.md` - conservative checker for whether MR review comments were actually addressed

## Recommended Flow

1. Set up GitLab MCP first using `mcps/gitlab/README.md`
2. Install `skills/mr-review-triage/` to verify which threads are safe to resolve
3. Use `skills/mr-resolve/` when you want to implement changes for unresolved feedback
