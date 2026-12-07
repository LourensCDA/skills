---
name: codex-review
description: Independent code review of the current diff by the Codex CLI (gpt-6-sol, high effort), read-only. Use for /codex-review, 'codex review this', or a second opinion before a PR.
---

Get an independent review of the current diff from Codex. Do not edit code.

## Steps

1. Go to the repo root (`git rev-parse --show-toplevel`).
2. Find the integration branch. Use the one the repo's CLAUDE.md names. Else use the default branch (`git symbolic-ref refs/remotes/origin/HEAD`).
3. Run the review. If the branch has commits ahead of the integration branch:

   ```
   codex review --base <integration-branch> -c model='"gpt-6-sol"' -c model_reasoning_effort='"high"'
   ```

   If nothing is committed yet, use `--uncommitted` in place of `--base <integration-branch>`.
4. If Codex rejects the model, retry once without `-c model=...`. Note which model ran.
5. Save the result to `.ai/_reviews/<branch>-codex-review.md`. Use `/` → `-` in the branch name.

## Review file

Frontmatter: `stage: implementation`, `model`, `diff` (base branch or `uncommitted`, plus the HEAD hash), `timestamp`, `outcome`.

List each finding under its severity: blocker, high, medium, low. Give each one file, line, evidence and recommendation. Keep Codex's wording for the evidence. Add a one-line summary at the top.

## If Codex is unavailable

Codex is unavailable if it is not installed, not signed in, or still fails after one retry. Say so. Offer the built-in `/code-review` on Opus at high effort as a fallback. If the user accepts, save that result to the same file with `mode: degraded (not independent)`.

## Report

Tell the user the file path, the count per severity, and the blocker and high findings in one line each.
