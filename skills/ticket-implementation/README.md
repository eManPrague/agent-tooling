# ticket-implementation

Implement a ticket or issue from a URL or ID with a lightweight analysis first and code changes only when they are actually needed.

## What It Does

- detects the issue tracker from URL, ID, and repository context
- fetches the ticket using the best available MCP or local tooling
- analyzes the request before changing code
- implements the smallest correct change when needed
- stops at findings only when no code change is required

## Requires

Tracker access must already be configured.

Supported sources include:

- Atlassian MCP for Jira and Confluence
- GitLab MCP for GitLab issues
- GitHub MCP or `gh` for GitHub issues

## Install

Install from the shared repo with `skills.sh`:

```bash
npx skills add https://github.com/eManPrague/agent-tooling --skill ticket-implementation
```

## Example Prompts

```text
Implement ticket MYPS-1755
```

```text
Fix this issue:
https://pplcz.atlassian.net/browse/MYPS-1755
```

## Intended Behavior

- analyze first
- implement only when needed
- keep changes minimal
- do not commit or push unless explicitly asked
