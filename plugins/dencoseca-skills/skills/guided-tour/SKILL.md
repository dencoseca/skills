---
name: guided-tour
description: Interactive stop-by-stop walkthrough of the changes on a branch, commit, or commit range, explaining what changed and why, pausing for questions at every stop. Use when the user asks for a guided tour, "walk me through this branch/PR/these changes", "explain this branch to me bit by bit", or wants to learn a set of changes they didn't write (e.g. AI-authored work or a colleague's PR).
---

# Guided Tour

Walk the user through a set of code changes as a sequence of small, ordered stops. One stop per message. The user asks questions at each stop; move on only when they say so. The goal is understanding — what changed, why it changed, and how the pieces connect — not review sign-off.

## 1. Resolve the scope

- **No arguments**: tour the commits on the current branch. Find the base with `git merge-base HEAD <default-branch>` (detect the default branch: `main`, falling back to `master`), then use `git diff <base>...HEAD`.
- **A single commit**: tour just that commit (`<sha>^..<sha>`).
- **A range** (`a..b` or `a...b`): tour exactly that range as given.
- **A branch name**: tour that branch against its merge-base with the default branch (it must be checked out or fetchable; work read-only — never switch the user's checkout without asking).

Committed changes only. Ignore uncommitted working-tree changes unless the user asks for them.

**Stacked-branch check (always do this before building the tour).** Read `git log --oneline <base>..HEAD`. If the earliest commit(s) look like a squashed or merged base of *different* work — typically a commit message referencing a different ticket id than the branch name — tell the user and ask whether to exclude it. If excluded, re-base the scope on that commit (`git diff <that-sha>..HEAD`) and, for any file touched by both tickets, always diff against the excluded commit so the tour shows only the in-scope delta.

## 2. Gather context before building the itinerary

Do the research up front so stops explain *why*, not just *what*:

- Read the full diff (`--stat` first, then file by file) and the commit messages — commit messages often state intent.
- Extract the ticket id from the branch name (pattern `[A-Z][A-Z0-9]+-\d+`). If an issue-tracker MCP is available (Jira, ADO, Linear…), read the ticket, its parent/epic, and any linked tickets that explain scope boundaries ("out of scope: X" is tour gold — it explains what the code deliberately doesn't do). If no tracker is reachable, say so once and build the tour from commits and code alone.
- Check for relevant design/contract documentation the user's tools expose (notes MCPs, repo docs, READMEs added in the diff).
- Read enough *unchanged* surrounding code to explain how the changes plug in.
- Note known limitations, accepted defects, and deliberate spec divergences you find (in comments, ticket text, or docs) — these make the best teaching moments and must be presented honestly, not papered over.

## 3. Build the itinerary

- Order stops by **concept and data flow**, not by file path. A good default shape: wiring/entry points → each subsystem in the order data moves through it → cross-cutting state/types → UI → housekeeping (docs, config, lockfiles) last.
- One concept per stop. A stop should discuss roughly 10–40 lines of code across one or two files. Split big files into multiple stops; merge trivial files into one housekeeping stop.
- Give each stop a plain-English title ("The mock — handing out upload slots", not "index.ts part 2").
- Open the tour with: one message containing the itinerary (numbered, one line per stop) **followed immediately by stop 1**. Don't make the itinerary its own message.

## 4. Deliver stops

Rules for every stop message:

- **One stop per message. Never two.** Even if a stop turns out small.
- Throughout the tour, including follow-up answers, use a repo-relative path and exactly one line number for every file link, e.g. `src/router.ts:12`. Never use a line range in a file link. For a block, link to its first relevant line. If another location matters, give it a separate link. **Verify each line number against the working tree** before citing it.
- Lead with the problem the code solves, then walk the code, then connect it outward: which ticket/contract rule demanded it, what it deliberately doesn't do, what depends on it.
- Name known limitations and accepted defects plainly, including who owns the fix and where it's tracked.
- Point out recurring patterns the first time they appear ("you'll see this guard eight more times") so later stops can move faster.
- End every stop by inviting questions and naming what the next stop covers. Then stop — do not continue until the user responds.

## 5. Handle questions and steering

- Answer questions fully before moving on; research with tools if the answer isn't already in hand. Prefer a concrete walked example over an abstract explanation.
- If a question exposes a gap in the team's documentation (a decision not written down, an inconsistency nobody recorded), point that out and offer to capture it — append to the relevant note, ticket, or code comment — but only with the user's go-ahead.
- The user steers: they can skip stops, reorder, ask for more depth, or end the tour early. When ending, offer a recap only if asked — don't force one.
- If the conversation gets compacted mid-tour, restate the remaining itinerary at the next stop so neither side loses the map.

## Tone

Teach a smart colleague who hasn't seen this code, not a lecture hall. Complete sentences, plain terms, no acronym soup. Prefer "here's the trap this avoids" over "this is best practice". It's fine — good, even — to show the one-line diff that carries a big idea and spend the whole stop on the idea.
