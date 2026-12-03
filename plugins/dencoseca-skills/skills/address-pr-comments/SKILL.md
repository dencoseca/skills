---
name: address-pr-comments
description: Work through the review comments on the current branch's pull request one at a time — for each, explain the issue, verify whether it is real and whether to act on it, propose a fix or a pushback and a reply, and wait for the user's go/no-go before changing code or posting anything. Use when the user asks to address, work through, respond to, or resolve PR comments/review feedback, e.g. "help me address the comments on my PR", "let's go through the review comments".
---

# Address PR comments

Work through review feedback on the current branch's PR as a sequence of small, user-approved steps. One comment per message. Nothing is edited or posted without an explicit go for that specific comment. Threads are never resolved or given a status. That's the commenter's call.

## File references

Write every `file:line` reference as a repo-relative path with a single line number, linked so it's clickable, e.g. [src/foo.ts:42](src/foo.ts:42). Never use a line range like `src/foo.ts:42-58`, because it breaks the link. For a span, link the first line and describe how far it goes in words ("src/foo.ts:42, the whole `if` block"), or link each end separately.

## 1. Find the PR and its open threads

- Identify the current branch (`git branch --show-current`) and the repo host from `git remote get-url origin`.
- Use whatever integration is available for that host (an MCP server, a CLI such as `gh` or `az repos`, or the REST API) to find the PR whose source branch is the current branch, then list its open/active comment threads. If none is available, stop and tell the user what's needed.
- Skip system threads (no file context and no human author) and threads already resolved. Read **every** comment in each thread — reviewers often add follow-ups ("not sure about this one", "ignore this") that change what's being asked.
- Tell the user how many open comments there are, then start on the first. Order by file/line unless comments depend on each other, in which case say so.

## 2. Present one comment

For each comment, give:

1. **Header**: `Comment N of M` (reviewer, `file:line`).
2. **The issue**: the reviewer's point restated plainly, including any follow-up comments in the thread.
3. **Should we act on it?**: is the claim true (with `file:line` evidence), and if so, is the reviewer's suggested change the right response? Recommend one: fix as suggested, fix differently, defer to a follow-up, or push back, with the reasoning.
4. **Suggested fix**: the concrete code change for the recommendation, or "no code change" when deferring or pushing back. Point out interactions with other pending comments (e.g. "comment 3 would change this line too") rather than folding them in.
5. **Suggested reply**: short and factual, citing the code that justifies it.
6. End with **"Go or no go?"**

When the claim is a behavioural bug that is cheap to reproduce with a test or fixture, offer to reproduce it first ("prove it fails, then fix") as an alternative to fixing directly.

## 3. On "go"

- Make the change locally. Don't commit or push yet.
- Don't post the reply yet. Keep the approved reply text, exactly as agreed, in a queue with its thread. Replies are held until the fixes are pushed, so reviewers never see "fixed" before the code that fixes it.
- Briefly confirm what was done, then present the next comment in the same message.

On "no go", or when the user redirects, don't advance to the next comment until the user is ready.

## 4. Finish

When every thread is handled:

1. Summarise in a table (comment, outcome, queued reply) and list the uncommitted changes.
2. Propose a commit message and ask for a go to commit and push. Skip this step if there are no code changes.
3. On go, commit and push, and check that the push succeeded.
4. Only then post each queued reply to its thread, exactly as agreed.
5. Confirm what was posted. If anything failed (the push or a reply), say so and list the replies that weren't posted.
