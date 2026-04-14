# pr-ready

Review current work, run the required verification, prepare the branch, create a commit if the work is ready, and stop before push by default.

## What It Does

- reviews the current changes for bugs, regressions, and missing verification
- runs the required repository verification or the smallest meaningful checks
- fixes small directly related issues when appropriate
- creates or keeps a suitable branch
- creates a commit when the work is genuinely ready
- pushes only if the user explicitly asks for it

## Requires

- a git repository
- enough local tooling to run the repository verification commands

## Install

Install from the shared repo with `skills.sh`:

```bash
npx skills add https://github.com/eManPrague/agent-tooling --skill pr-ready
```

## Example Prompts

```text
Prepare the current changes for PR. Use pr-ready.
```

```text
Review, verify, commit, and push this branch if everything passes. Use pr-ready.
```

## Intended Behavior

- review first
- verify before commit
- commit only when genuinely ready
- do not push unless explicitly asked
