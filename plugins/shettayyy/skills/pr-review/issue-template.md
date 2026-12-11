# Issue write-up

A `pr-review` session hands you one row of its findings table, or a few linked rows, together with the PR details and whose PR it is. Write them up in the shape below, then stop and wait for the user.

## Shape

Keep the prose under roughly 300 words per row. Code blocks and quoted reviewer comments do not count toward that. Linked rows share one write-up: explain how they connect first, then give each row its own **Where**, **What happens**, and **Evidence**, and finish with one **Fix** that covers them all.

Write it in plain language. No jargon outside the "in the code" parts. If a technical term is unavoidable elsewhere, explain it in half a sentence. Drop any section that does not apply.

**N. Title** (Severity)

- **Where**: `path/to/file.ts:120`, as a clickable link to the code under review. For a reviewer's comment, also link the GitHub thread.
- **Reviewer said**: reviewer comments only. Quote every comment in the thread exactly as written, in order, each as a blockquote headed by the author's `@login`. Never trim, paraphrase, or fix typos. If the thread is marked outdated, say so.
- **What happens**: split into these parts.
  - **Today, in plain terms**: one or two sentences someone non-technical could follow, describing what goes wrong for the user or the system.
  - **Today, in the code**: how that maps to the code path, naming the functions, values, or conditions involved.
  - **Evidence**: quote the exact lines that prove it, each as a short code block headed by its clickable `path/to/file.ts:120` link. If a claim cannot be backed by a quote, say it is unverified.
  - **Expected, in plain terms**: one or two sentences someone non-technical could follow, describing what should happen instead.
  - **Expected, in the code**: how the code path should behave to get there.
- **Steps to reproduce**: numbered, bugs only, with real inputs rather than placeholders. If it cannot be reproduced from the code alone, say exactly that instead of inventing steps.
- **Verdict**: reviewer comments only. See below.
- **Fix**: one or two sentences on what to change and why it solves the problem. Then show the smallest change as a `diff` code block, GitHub style, with `-` for removed lines and `+` for added lines. Put the file and line above the block in brackets, for example `[path/to/file.ts:120]`. Keep a few unchanged lines around the change, and use one block per file. Skip this section when the verdict is that the reviewer is wrong.
- **Comment for you to post**: someone else's PR only. See below.
- **Reply to the reviewer**: your own PR only, when the verdict is that the reviewer is wrong or partly wrong. See below.

## When the PR is the user's own

The user is deciding whether to fix it, so there is nothing to post for findings they accept.

A reviewer can be wrong. Before giving a **Verdict** on a reviewer's comment, check it thoroughly.

- Read the full thread, the PR description, and the code around the line, not just the line itself.
- Follow the callers and the tests that touch it.
- Test the reviewer's claim against what the code actually does. Do not just restate it.
- Then pick one verdict and back it with quotes.
  - **Reviewer is right**
  - **Partly right**: say which part holds.
  - **Reviewer is wrong**: say why, with evidence.
- Push back only when the quoted code refutes the claim. If you cannot settle it from the code, say so and name what would settle it.

The **Reply to the reviewer** is a fenced plain-text block of one to three sentences that the user posts on the thread. Make it polite, factual, and specific, and point at the evidence.

## When the PR is someone else's

The **Comment for you to post** is a fenced plain-text block of one to three sentences, addressed to the PR author. The user copies it and posts it on the PR themselves. Start it with the file and line in brackets, for example `[path/to/file.ts:120]`, so that the user knows where to paste it. Write it the way you would say it to a teammate.

- Short sentences and everyday words.
- One point per sentence.
- Say what breaks and what to change.
- No jargon or long technical chains. A comment that is hard to follow gets misread or ignored.
- No emojis, no praise sandwich, no mention of AI or of this review.

If the row is marked as already raised by another reviewer, leave the comment out and link their thread instead.

## Rules

- Quote and link only the code under review, never your current checkout. Read the PR's head commit through GitHub. Use `gh pr diff <N>` for the changes and `gh api "repos/{owner}/{repo}/contents/<path>?ref=<sha>" -H "Accept: application/vnd.github.raw+json"` for a whole file.
- If GitHub cannot be reached, switch to the PR branch locally with `gh pr checkout <N>`, but only when the working tree is clean. Otherwise stop and ask. Say which branch you switched to.
- After the write-up, stop. Do not start fixing. The user reads it first, then discusses it or asks for a fix.
- Edit code only when the user asks, and only on the user's own PR. Never post or comment on GitHub.
- A question gets a direct answer and nothing more. Stay on these rows.
