---
name: pr-ready
description: >
  Review current work, run the required project verification, create or keep a
  suitable branch, commit the ready changes, and stop before push with a clear
  status summary. If the user explicitly asks for push, push only after review,
  verification, branch preparation, and commit have succeeded.
---

# PR Ready

Prepare current work for PR or MR review.

## Input

Accept one of:

- current working tree
- current branch
- explicit scope from the user

If the branch or scope is ambiguous, ask one short clarification question.

## Workflow

1. Inspect the current git state.
2. Review the changes for bugs, regressions, and missing verification.
3. Run the required verification for the repository.
4. Fix small review or verification issues when they are directly actionable.
5. If the work is ready, create or keep a suitable branch.
6. Commit the relevant changes.
7. If and only if the user explicitly asked for push, push the branch.
8. Report what succeeded, what failed, and what should happen next.

## Review Rules

- Default to a code review mindset.
- Look for bugs, behavioral regressions, risky edge cases, and missing validation.
- Keep the review practical.
- If you find a small fix that is clearly part of the same work, implement it.
- If you find a larger blocker, stop and report it instead of forcing a commit.

## Verification Rules

- Run the required verification for the repository if defined.
- Otherwise run the smallest meaningful verification for the changed area.
- Report every command you ran and whether it passed or failed.
- If verification fails, fix what is reasonable and rerun the relevant checks.
- If failures remain, do not create a misleading ready commit.

## Branch Rules

- If already on a sensible feature branch, keep it.
- If on the default branch, detached HEAD, or an obviously unsuitable branch, create a new branch first.
- If a new branch is needed, infer naming from repository conventions when possible.
- Otherwise use a short descriptive branch name.
- Do not push the branch unless the user explicitly asked for it.

## Commit Rules

- Commit only when the work is genuinely ready based on the review and verification outcome.
- Stage only the relevant changes.
- Do not include unrelated files.
- Infer commit message conventions from repository history or documented conventions when possible.
- Do not bypass hooks.
- Do not amend unless the user explicitly asks, or a hook modified files from the commit you just created and they need to be included.

## Push Rules

- Default behavior is no push.
- Push only when the user explicitly asks for it.
- Push only after the work is genuinely ready.
- Do not force push unless the user explicitly asks for it.
- Report whether push happened or was intentionally skipped.

## Stop Conditions

Stop without committing when:

- review found a meaningful unresolved blocker
- required verification is still failing
- the work is not clear enough to commit safely

In that case, report the blockers and the next action.

## Output

Return the result in this structure.

### Review
- key findings or `No blocking findings`

### Verification
- commands run
- pass/fail for each

### Branch
- current branch kept or new branch created
- branch name

### Commit
- commit created or not created
- commit hash and message if created

### Ready To Push
- `Yes` or `No`

### Push
- pushed or not pushed
- remote branch name if pushed
- if not pushed, state whether it was skipped by default or waiting for user confirmation

### Failed Or Blocked
- remaining failures or blockers
- if none, say so explicitly

### Next Actions
- short actionable list for the user

## Constraints

- Keep the flow simple.
- Do not push unless the user explicitly asks.
- Do not create a PR or MR unless the user asks.
- Do not commit unrelated changes.
- Ask at most one clarification question if the branch or scope is ambiguous.
