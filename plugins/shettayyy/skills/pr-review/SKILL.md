---
description: Run /code-review on a PR, list the findings as a table, and open a separate session per finding on request.
argument-hint: '[level] [PR number | branch | path]'
disable-model-invocation: true
---

Review a pull request, list what needs attention, then hand each finding to its own session when the user asks.

Arguments: `$ARGUMENTS`

Read the first word as the effort level when it is one of `low`, `medium`, `high`, `xhigh`, `max`. Everything after it is the target (a PR number, a branch, or a path). Either part may be missing.

## Step 1: find out whose PR it is

Before reviewing, resolve the target to a PR and compare its author with the signed-in user.

- `gh pr view <target> --json number,url,author,headRefName,headRefOid`
- `gh api user --jq .login`

When the logins match, this is **your own PR**. Otherwise it is **someone else's PR**. When there is no PR, such as a path or the current diff, treat it as your own PR and skip the reviewer threads in Step 3.

## Step 2: run the review

Invoke the `code-review` skill with the level and target, for example `high 2318`. Do not review the code yourself instead.

- Never pass `--comment` or `--fix`, even when the user typed them. This skill never writes to GitHub.
- Never pass `ultra`. It cannot be launched from inside a skill. If the user asked for it, say so in one line and run the highest local level instead.

## Step 3: collect unresolved reviewer threads

Fetch every review thread with one GraphQL call:

```bash
gh api graphql -F o=OWNER -F r=REPO -F n=NUMBER -f query='
query($o:String!,$r:String!,$n:Int!){repository(owner:$o,name:$r){pullRequest(number:$n){
  reviewThreads(first:100){nodes{isResolved isOutdated path line
    comments(first:50){nodes{author{login} body url}}}}}}}'
```

Keep threads where `isResolved` is false and the first comment is not by the PR author.

- **Your own PR**: each kept thread becomes a table row. When a thread and a code-review finding describe the same problem, merge them into one row.
- **Someone else's PR**: do not add threads as rows. When a finding matches a thread, mark the row as already raised so that the user does not post it twice.

## Step 4: print the table, then stop

The review ends by reporting its findings. Do not restate them there. Print one markdown table and nothing else, sorted by severity from high to low:

| #   | Issue | What it is | Source | Linked | Severity |
| --- | ----- | ---------- | ------ | ------ | -------- |

- **Issue**: a title of eight words or fewer.
- **What it is**: at most two lines. No file paths, no code, no fix.
- **Source**: `review` for a code-review finding, or the reviewer's `@login` for a thread. Add `(already raised)` on someone else's PR when Step 3 found a match.
- **Linked**: the row numbers this one depends on or shares a fix with, or blank. Link rows only when fixing one changes or settles the other.
- **Severity**: the review does not emit one. Assign it from blast radius.
  - **Critical or High** when it breaks users, loses data, or opens a security hole.
  - **Medium** for a real bug on an edge path.
  - **Low** for cleanup, naming, or duplication.
  - At equal impact, a `CONFIRMED` finding outranks a `PLAUSIBLE` one.

Close with a single line: `Say open <number> to look at one in its own session.`

No summary, no preamble, no details, no "let me know if". If there is nothing to list, say that in one line and stop.

## Step 5: open a session on request

Open nothing until the user asks with `open 3`, `open 2,5`, or `open all`. Each request opens one session per group. A group is a row plus every row linked to it, followed transitively, so `open 3` also covers the rows that 3 is linked to.

Start each session with the desktop app's suggested-task tool, the one that offers the user a **Start session** button. Title it `PR <number> #<rows>: <issue title>`. The new session has none of this conversation, so the prompt must stand on its own and include these:

- Repository, PR number, URL, and head commit SHA.
- Whether it is the user's own PR or someone else's.
- Each row's number, title, severity, and source, plus the full code-review finding text or the reviewer thread's URL, outdated flag, and every comment with its author, copied verbatim.
- The instruction to read `issue-template.md` in this skill's base directory, by absolute path, and follow it.

When no such tool is available, say so in one line and offer to write the group up here, following `issue-template.md`.

After opening, reply with one line per session naming its title and rows, then stop. Do not write the findings up in this conversation, and do not answer questions about them here unless the user asks to.

## Rules for the whole run

- Do not read or quote source files here beyond what the review itself does. That belongs to the sessions, so that this conversation stays short.
- Never post, comment, commit, or edit from this session. The user posts any comment or reply themselves.
