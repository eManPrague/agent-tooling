---
name: ticket-implementation
description: >
  Implement a ticket or issue from a URL or ID using the detected tracking
  system, with a small analysis first and code changes only when they are
  actually needed. Use when the user asks to implement or fix a ticket, issue,
  bug, or pasted tracker URL.
---

# Ticket Implementation

Implement a ticket end-to-end with a lightweight analysis first.

## Input

Accept one of:

- full Jira, GitLab, or GitHub issue URL
- tracker-specific key or ID like `MYPS-1755`
- plain identifier when the tracker is obvious from repository context

If the source is ambiguous, ask one short clarification question.

## Workflow

1. Determine the issue tracker.
2. Fetch the ticket from the best available source.
3. Understand the request and locate the relevant code.
4. Decide whether code or config changes are actually needed.
5. If yes, implement the smallest correct change.
6. Run the required verification for the repository.
7. Return a concise implementation summary.

If the ticket turns out to require only investigation or findings, stop after the analysis and explain that no code change is needed.

## Tracker Detection

Resolve the source in this order:

- URL first
- obvious ticket format second
- then project context and available MCP tools
- otherwise ask one short clarification question

## Fetch Rules

Prefer MCP for the matching platform when available.

### Jira / Confluence

- Use Atlassian MCP when available.
- Fetch linked Confluence pages only when needed for implementation.

### GitLab

- Use GitLab MCP when available.
- Pull in discussions only when the main description is not enough.

### GitHub

- Use GitHub MCP if available.
- Otherwise use `gh` in read-only mode unless the user asks for write actions.

## Implementation Rules

- Start with a short analysis, not a long planning phase.
- Make the smallest correct change.
- Follow repository instructions and local code patterns.
- Do not add broad refactors unless the ticket truly requires them.
- Do not commit, push, or update the ticket unless the user asks.

## If No Code Change Is Needed

Return:

- what you found
- why no code change is needed
- what the next human or process step should be

## Output

When code changed, return:

### Ticket
- source
- identifier
- title

### What Changed
- short summary of the implemented fix

### Files
- touched files with one short note each

### Verification
- commands run
- pass/fail result
- anything skipped and why

### Risks
- residual concerns or follow-ups

When no code changed, return:

### Ticket
- source
- identifier
- title

### Findings
- concise result of the investigation

### Why No Change Was Made
- exact reason

### Next Step
- what should happen next

## Constraints

- Keep the flow simple.
- Ask at most one clarification question if the source or intent is ambiguous.
- Do not create commits, branches, or tracker updates unless requested.
