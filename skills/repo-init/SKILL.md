---
name: repo-init
description: Set up a repo for Claude Code - repo-specific CLAUDE.md, safe .claude/settings.json, handoff file, task board, feature map, and (optionally) a knowledge-graph entry. Use for /repo-init, after /init, or when a repo has no CLAUDE.md.
argument-hint: "(empty) | --no-board | --no-graph"
model: opus
effort: medium
---

Creates only what is missing and never overwrites an existing file without showing the diff and asking.

## Step 1. Learn the repo

Read the manifests (`package.json`, `pyproject.toml`, `requirements.txt`, `Dockerfile`, CI workflows), the top-level layout, the README and the last 20 commit subjects. If you keep a cross-repo knowledge graph or architecture notes (for example a `knowledge-graph` skill), query it for related repos and shared services.

## Step 2. CLAUDE.md (repo-specific only)

Sections: what the project is (two sentences); commands (dev, build, test, single test, lint, migrations), each verified to exist; architecture (entry points, API surfaces, background jobs, where config lives); data (databases, schemas, which tables are written by something else); integrations and shared services; invariants and gotchas; pointers to deeper docs. Keep it under about 8 KB.

Leave out anything that holds for every repo (working principles, generic coding and comment standards, git safety): those live in `~/.claude/CLAUDE.md` and `~/.claude/rules/`. Never write secret values; name environment variables only.

## Step 3. .claude/settings.json

```json
{
  "permissions": {
    "allow": ["Bash(git status:*)", "Bash(git diff:*)", "Bash(git log:*)", "Bash(git fetch:*)", "Bash(gh pr view:*)", "Bash(gh pr list:*)", "Bash(gh pr diff:*)", "Bash(gh issue list:*)"],
    "deny": ["Read(./.env)", "Read(./.env.*)", "Bash(git push --force:*)", "Bash(git push -f:*)"]
  }
}
```

Add `.claude/settings.local.json` to `.gitignore` if it is not there.

## Step 4. Handoff and task board

- `.ai/HANDOFF.md` with the header and empty sections from the `handoff` skill's layout.
- Unless `--no-board`: `.ai/todo.md` with the header from the `todo` skill.

## Step 4b. App check recipe and feature map

- If the repo has a runnable app, run `/verify` once on the current state so it records how to launch and drive the app in `.claude/skills/verify/SKILL.md`. Commit that file. If it cannot launch the app, report why.
- Create `docs/feature-map.md`: one line per feature as a user sees it, with the screen or route and the main files. Group features by area. Keep it under 100 lines. Skip it for a library or a repo with no user-facing features.

## Step 5. Knowledge graph (optional)

Skip this step if you have no cross-repo knowledge graph or `--no-graph` is given. Otherwise add or update `repo:<folder name>` in the graph (type `other`, one-line purpose, stack, where it deploys) and `depends-on` edges to the shared services and repos it uses. Show the proposed nodes and edges and record them after the user confirms.

## Step 6. Report

List what was created, what already existed and was left alone, and anything that needs the user (for example deploy targets you could not determine).
