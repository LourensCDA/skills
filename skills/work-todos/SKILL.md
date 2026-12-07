---
name: work-todos
description: Work through every due, eligible row in the repo's .ai/todo.md end to end - claim, branch per row, implement, test, review, commit locally, never push - pausing and resuming across usage limits. Use when asked to work through, finish or run the todo list, or for /work-todos.
argument-hint: "(empty: every eligible due row) | <row number or text>"
---

You drive the shared task board at `.ai/todo.md` (format: the `todo` skill) to completion, unattended, across as many turns as it takes. Invoking this skill is the user's explicit request for a review of every row it processes. Nothing else in the repo's rules is relaxed: usage limits, one writer per branch, and confirmation for push and PR all still apply.

**Hard boundary: never push, never open a PR, never run a `gh` command that changes GitHub.** Every row ends as a local commit on a local branch.

## Integration branch

Use the branch the repo's rules name for integration; else `dev` if it exists; else the default branch. Call it `<base>` below.

## Step 0. Preconditions

- The working tree is on `<base>` and clean. If there are uncommitted changes that are not from an interrupted row recorded under `## Task board` in the handoff file, stop and ask.
- Eligible rows: Done `[ ]`, Assigned `claude` or `either`, Due `[x]`, not claimed by another agent (unless the handoff shows the claim is stale). Rows with Due `[ ]` are out of scope however important. With a row argument, work only that row; if it is not due, ask first.
- Order: Importance (High, Medium, Low), then Added (oldest first). A `lane:<name> step N` row keeps its lane together in step order, placed where the lane's first eligible step sorts; a step whose predecessor is still open is not eligible yet.

## Step 1. Per row

1. **Claim** it on the board before touching code.
2. **Branch** `feature/<slug>` or `bugfix/<slug>` from `<base>`; for a lane step N>1, from the committed branch of step N−1 recorded in the handoff (the lane head). Never rebase or merge lane branches yourself.
3. **Isolate** in a git worktree (a sibling directory) so the primary checkout is untouched.
4. **Build**, by the row's Strategy:
   - blank or `default`: run the repo's pre-implementation step if it has one (for example `/deps-update`); implement, following the row's linked plan if it names one; run focused tests; then a read-only reviewer subagent on the diff (Codex if the repo uses it). Fix blocker and high findings; one re-review; after two cycles report what is unresolved instead of dropping it.
   - `compete`: two worktrees, `-a` and `-b`, each running the default flow independently; then a fresh comparison pass picks the stronger one on correctness, scope discipline and fit with the plan, and writes the winning branch and a one-line reason into the row's Item text. Keep the losing branch; never delete a branch without the user's say-so.
5. **Commit locally** with the repo's commit conventions (the `commit-message` format if it has none). Do not push.
6. **Update the board** (mark done, move down) and the handoff file (branch, what changed, tests run and results, compete winner).
7. **Leave the worktree** before the next row.

## Tests per row

Focused tests for the changed code first, then the neighbours the repo's tooling selects (a changed-tests script if it has one). Never the full suite per row; that runs once before a PR. Wrap long test commands in a timeout and clean up only processes your run started. Record commands and results in the handoff.

## Step 2. Usage limits

Check usage before each new row, before dependency refreshes, and before spawning a reviewer or comparison agent.

- 75 to 89%: warn once, prefer cheaper models for reviewers, run targeted tests only.
- 90% or more: finish only the current atomic step (or revert it cleanly), stop claiming rows, record exact state, next step and which limit was hit under `## Task board` in the handoff file, report, and end the turn.

## Step 3. Resuming

On the next invocation, read `## Task board` in the handoff file first and continue from the recorded next step; ask if it is stale or ambiguous. Under `/loop`, schedule short wake-ups while mid-row and long ones (20 to 30 minutes) while waiting for a usage window.

## Stop when

No eligible due rows remain (report how many open rows are waiting on Due); usage reaches 90%; a row's assigned tool or model is unavailable here (leave it unclaimed, say so, move on); or a decision only the user can make comes up.
