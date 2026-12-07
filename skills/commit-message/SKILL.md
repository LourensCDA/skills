---
name: commit-message
description: Draft a Conventional Commits message from the staged diff (type, 50-character summary, explains why) and commit only after explicit confirmation. Use for /commit-message or "write a commit message".
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git add:*), Bash(git commit:*)
model: haiku
effort: low
---

## Context

- Current status: !`git status --short`
- Staged changes: !`git diff --staged`

If nothing is staged, show `git status`, list what could be staged, and ask which files to include. Never run `git add .` on your own: the working tree may hold unrelated or secret files (`.env*`, local config, scratch output).

## Task

Write a commit message for the staged changes. Use present tense and explain why the change was made, not only what changed.

Types (use only these):

- `feat` new feature
- `fix` bug fix
- `docs` documentation
- `style` formatting with no behaviour change
- `refactor` restructuring with no new feature or fix
- `perf` performance
- `test` tests
- `build` build system or dependencies
- `ci` CI pipeline configuration
- `chore` other tooling and maintenance

Format (Conventional Commits):

```
<type>: <summary, 50 characters or less>

<optional body: what changed and why, and anything a reviewer must know>
<issue or ticket reference, where there is one>
```

- Count the summary length without the `<type>: ` prefix. If it is over 50 characters, shorten it and move detail to the body.
- If the staged changes hold unrelated work, say so and suggest splitting them into separate commits.

## Output

1. A short summary of the staged changes.
2. The proposed message.
3. Ask for confirmation. Commit only after the user says yes, using a heredoc so the formatting survives.

## Rules

- Follow the repo's own version-control rules (CLAUDE.md, AGENTS.md, `.claude/rules/`) where they exist; they win over this skill, including on trailers.
- Never commit to `main` or `master` directly; if the current branch is one of them, stop and say so.
- Never use `--no-verify`, never amend a pushed commit, never push from this skill.
- By default the message must not reference Claude, Anthropic or any AI agent, and must not include `Co-Authored-By` or "Generated with" lines; strip any such line before committing. If the repo's rules require AI disclosure, follow them instead.
