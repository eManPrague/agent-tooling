---
name: mr-resolve
description: >
  Walk through GitLab merge request review threads interactively: read unresolved
  discussions, explain the code context, analyze whether the feedback is valid,
  propose one or more fixes, and wait for explicit user approval before editing
  code, replying, or resolving threads. Use when the user asks to resolve MR
  comments, address review feedback, fix unresolved threads, or provides a GitLab
  merge request URL or `!iid`. Requires a configured `gitlab` MCP server.
---

# MR Resolve

Resolve unresolved GitLab merge request discussions as an interactive review loop.

## Input

Accept one of:

- full MR URL
- short ref like `!42`
- current branch MR if the user clearly refers to the active MR

If the input is `!42`, derive the project from `git remote get-url origin`.

## Workflow

1. Fetch MR metadata with `get_merge_request`.
2. Fetch discussions with `mr_discussions`.
3. Keep only unresolved threads.
4. Stop early if nothing is unresolved.
5. Fetch MR diffs for code context.

Present a short summary:

```text
MR !42: title
source-branch -> target-branch
N unresolved threads across M files
```

Then work thread by thread, batching nearby comments on the same file only when that improves clarity.

For each thread:

1. Show the reviewer comment and referenced file/line context.
2. Read the current local file state.
3. Explain the surrounding code and why the reviewer is probably right, probably wrong, or ambiguous.
4. Call out risks, tradeoffs, and any interaction with nearby unresolved threads.
5. Propose one concrete fix, and offer alternatives when the choice is not obvious.
6. Wait for explicit user direction before doing anything else.

Use a decision point like this:

- implement the proposed fix
- implement a user-specified fix
- defer and leave the thread untouched
- discuss further before deciding

## Implementation Rules

- Do not edit code until the user has approved the approach for that thread or thread batch.
- Make only the accepted code changes.
- Stay consistent with nearby patterns in the repo.
- Watch for conflicts between unresolved threads on the same file.
- Run relevant formatter, lint, or tests when practical after applying changes.
- If validation fails, report it and wait for direction before any remote action.

## Approval Gates

Always require explicit user approval before each of these:

1. editing local files
2. posting a reply to a thread
3. resolving a thread
4. staging or committing changes

Default to conservative behavior:

- no automatic code edits
- no automatic thread replies
- no automatic thread resolution
- no automatic commit

## Reply and Resolve

For every implemented thread:

1. Ask whether to post a reply now, skip the reply, or draft reply text only.
2. If approved, reply with `create_merge_request_discussion_note`.
3. Ask separately whether to resolve the thread now.
4. Call `resolve_merge_request_thread` only if explicitly approved.

Threads stay unresolved unless the user explicitly asks to resolve them.

## Commit Prep

After the accepted fixes are done:

1. Stage only touched files.
2. Draft a commit message in this shape:

```text
resolve MR !42 review feedback
```

Optional body: one short line per resolved thread.

3. Show the staged diff and commit message before committing.

## Failure Cases

- Missing `gitlab` MCP server: direct the user to the setup guide.
- Auth or write failure: suggest checking PAT scope and MCP config.
- Thread resolved in the meantime: skip it.
- Referenced file missing locally: suggest checking out the MR source branch first.
- Reviewer feedback is unclear or debatable: present your interpretation and ask the user to choose the direction.
