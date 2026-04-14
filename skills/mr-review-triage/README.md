# mr-review-triage

Conservative helper for checking whether GitLab MR review comments were actually addressed.

## What It Does

- reads MR discussion threads
- focuses on unresolved reviewer feedback
- compares the original concern with the current MR and local file state
- classifies each thread as resolved, unresolved, partial, or needing reviewer decision
- resolves only the threads the user explicitly confirms are safe

## What It Does Not Do

- does not edit code
- does not commit
- does not auto-resolve threads

## Requires

GitLab MCP must already be configured.

See `../../mcps/gitlab/README.md`.

## Install

Install from the shared repo with `skills.sh`:

```bash
npx skills add https://github.com/jblxo/agent-tooling --skill mr-review-triage
```

## Example Prompts

```text
Check whether my comments on https://gitlab.eman.cz/group/project/-/merge_requests/42 were addressed
```

```text
/mr-review-triage !42
```

## Intended Behavior

- analyze first
- classify conservatively
- ask before resolving anything
- leave debatable threads open
