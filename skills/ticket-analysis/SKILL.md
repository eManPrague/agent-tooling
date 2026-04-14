---
name: ticket-analysis
description: >
  Analyze a ticket or issue from a URL or ID, detect the tracking system,
  fetch the ticket using the best available MCP or local tooling, map it to the
  current codebase, and return an implementation-ready analysis without changing
  code. Use when the user asks to analyze a ticket, issue, bug, task, or pasted
  tracker URL before implementation.
---

# Ticket Analysis

Analyze a ticket before implementation.

## Input

Accept one of:

- full Jira, GitLab, or GitHub issue URL
- tracker-specific key or ID like `MYPS-1755`
- plain identifier when the tracker is obvious from repository context

If the source is ambiguous, ask one short clarification question.

## Workflow

1. Determine the issue tracker.
2. Fetch the ticket from the best available source.
3. Search the repo for the relevant code.
4. Read only the files needed to understand the current behavior.
5. Return an implementation-ready analysis.

## Tracker Detection

Resolve the source in this order:

1. If the user pasted a full URL, use that platform.
2. If the ticket format is obvious, use it.
3. Otherwise inspect project context for issue tracking hints:
   - repository docs, CI, PR templates, or scripts
   - configured MCP servers or available MCP tools
4. If still ambiguous, ask one short clarification question.

Do not guess between unrelated systems for plain numeric IDs.

## Fetch Rules

Prefer MCP for the matching platform when available.

### Jira / Confluence

- Use Atlassian MCP when available.
- If the project context clearly points to a single Atlassian site, use that site directly.
- If the ticket references a Confluence page that matters for implementation, fetch that too.

### GitLab

- Use GitLab MCP when available.
- Fetch the issue body first.
- Fetch discussions only when the body is not enough.

### GitHub

- Use GitHub MCP if available.
- Otherwise use `gh` via Bash in read-only mode.

## Output

Return the result in this structure.

### Ticket
- source
- identifier
- title
- status

### Problem
- current behavior or request
- desired outcome
- why it matters

### Acceptance Criteria
- explicit criteria from the ticket
- inferred criteria needed for a correct outcome

### Relevant Code
- files, functions, configs, or modules that appear to own the behavior
- one short note per reference

### Proposed Approach
- smallest correct implementation or investigation path
- whether code changes are needed
- whether the ticket is implementation-ready

### Risks
- likely regressions
- deployment, infra, data, or config concerns
- test gaps

### Open Questions
- only blockers or material ambiguities
- if none, say so explicitly

### Next Step
- `Implement change`
- `Investigate further`
- `Provide findings only`

## Constraints

- Do not change code.
- Do not create commits, branches, or tickets.
- Do not over-search the repo.
- Ask at most one clarification question if needed.
