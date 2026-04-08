# mr-resolve

Interactive helper for working through GitLab merge request review threads.

## What It Does

- reads unresolved MR discussion threads
- explains the code context around each comment
- analyzes whether the feedback looks valid, debatable, or unclear
- proposes a fix or alternative fixes
- waits for explicit user approval before editing code, replying, or resolving threads

## Requires

GitLab MCP must already be configured.

See `../../mcps/gitlab/README.md`.

## Install

Install from the shared repo with `skills.sh`:

```bash
npx skills add https://github.com/jblxo/agent-tooling --skill mr-resolve
```

## Example Prompts

```text
Resolve MR comments on https://gitlab.eman.cz/group/project/-/merge_requests/42
```

```text
/mr-resolve !42
```

## Intended Behavior

- analyze first
- ask before changing code
- ask before replying
- ask before resolving threads
