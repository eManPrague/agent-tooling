# ticket-analysis

Analyze a ticket or issue from a URL or ID and return an implementation-ready analysis without changing code.

## What It Does

- detects the issue tracker from URL, ID, and repository context
- fetches the ticket using the best available MCP or local tooling
- maps the request to the current codebase
- returns a concrete analysis with the next recommended step

## Requires

Tracker access must already be configured.

Supported sources include:

- Atlassian MCP for Jira and Confluence
- GitLab MCP for GitLab issues
- GitHub MCP or `gh` for GitHub issues

## Install

Install from the shared repo with `skills.sh`:

```bash
npx skills add https://github.com/eManPrague/agent-tooling --skill ticket-analysis
```

## Example Prompts

```text
Analyze ticket MYPS-1755
```

```text
Analyze this issue and tell me whether code changes are needed:
https://pplcz.atlassian.net/browse/MYPS-1755
```

## Intended Behavior

- analyze first
- fetch from the best available tracker source
- stay code-aware
- do not modify code
