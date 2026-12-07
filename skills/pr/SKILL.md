---
name: pr
description: Draft and open a GitHub pull request for the current branch with gh, with a separate confirmation for the push and for creating the PR; also reports what an existing PR changes. Use for /pr, "open a PR", or "what does PR 123 change".
argument-hint: "(empty: infer from the branch) | <base branch> | report <PR number or URL>"
allowed-tools: Read, Bash(git status:*), Bash(git branch:*), Bash(git log:*), Bash(git diff:*), Bash(git rev-parse:*), Bash(git push:*), Bash(gh pr create:*), Bash(gh pr view:*), Bash(gh pr list:*), Bash(gh pr diff:*), Bash(gh pr checks:*)
---

Follow the repo's version-control rules (CLAUDE.md, AGENTS.md, `.claude/rules/version-control.md` or similar) where they exist; they win over this skill. Never treat an earlier approval as covering this run.

## Base branch

Use, in order: the branch the user named; the base the repo's rules name; `dev` if it exists and the branch was cut from it; otherwise the remote's default branch (`gh repo view --json defaultBranchRef`).

## Step 1. Verify state

- `git status`: the working tree must be clean. If not, stop and ask the user to commit or stash.
- The current branch must not be the base branch, `main` or `master`.
- Check whether the branch has an upstream and whether it is ahead or behind.

## Step 2. Confirm the push

If there are unpushed commits or no upstream, say exactly what will be pushed (branch, remote, commit count) and ask. Push only after a yes (`-u` if there is no upstream). Never force-push.

## Step 3. Read every commit

`git log <base>..HEAD` and `git diff <base>...HEAD`: the PR covers all of them, not just the last one.

## Step 4. Draft

- Title under 70 characters.
- Body: `## Summary` with one to three bullets on what changed and why; `## Test plan` as a checklist of what was run and what a reviewer should check. Use the repo's PR template if it has one (`.github/pull_request_template.md` or `.github/PULL_REQUEST_TEMPLATE/`).

Show the draft and ask for confirmation.

## Step 5. Create

Only after confirmation: `gh pr create --base <base> --title ... --body ...` with a heredoc. Return the URL. Never merge from this skill.

## Reporting on an existing PR

With `report <PR>`, use `gh pr view`, `gh pr diff` and `gh pr checks` (read-only) and list, without judging the code: database schema changes and migrations; scheduled jobs, workers and cron changes; features added or changed; new external services, APIs or libraries; new environment variables or settings; new public endpoints; anything deleted or deprecated; CI status.

## Rules

- Each remote-changing step (push, create) needs its own yes; confirming the draft is not confirming the push.
- No `--no-verify`, no amending pushed commits.
- By default the title and body must not reference Claude, Anthropic or any AI agent, and must not include `Co-Authored-By` or "Generated with" lines; strip any such line before creating the PR. If the repo's rules require AI disclosure, follow them instead.
