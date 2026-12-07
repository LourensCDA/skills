---
name: update-claude-md
description: Refresh a repo's CLAUDE.md so commands, architecture, routes, roles, API surfaces, database, env vars, rules and skills match the current code, with minimal edits and a size budget. Use for /update-claude-md.
argument-hint: "(empty: full pass) | <sections to check, e.g. \"env vars\" or \"routes and roles\">"
model: opus
effort: medium
---

Refresh CLAUDE.md so it matches the code: **$ARGUMENTS**

If a scope is given, check only those sections; otherwise check every section. Accuracy beats completeness: wrong guidance is worse than missing guidance.

## Size budget

CLAUDE.md loads in every session. Target under 200 lines (Anthropic's guidance: longer files cost context and reduce adherence). Before keeping or adding a line, ask whether Claude would find it in a minute by reading the code (folder layout, obvious scripts, framework defaults); if so, cut it. Keep what the code cannot tell: commands with non-obvious flags, conventions, gotchas, invariants, where things live that are hard to find. Keep each module, schema or service to a short summary and put detail in the repo's reference docs (for example `.ai/modules/*.md`, `docs/`), path-scoped rules in `.claude/rules/`, or the knowledge graph. Do not add change-log detail (migration names, every API path, SQL function names). Anything that is the same in every repo belongs in the global `~/.claude/CLAUDE.md` or `~/.claude/rules/`, not here; point to it instead of copying it.

## Step 1. Read

Read CLAUDE.md in full, plus AGENTS.md if present. Note the structure and tone and keep them: you are fixing drift, not reorganising.

## Step 2. Verify each section against its source

Trust the code, not the existing text:

- **Commands**: manifest scripts (`package.json`, `pyproject.toml`, Makefile, task runners). Every documented command must exist and do what it says.
- **Architecture and routes**: the actual route or module folders, and any route helper modules.
- **Auth and access**: the role definitions and guard functions in code; the access-control reference doc if the repo has one.
- **API surfaces**: the handler folders and router registration.
- **Database**: the schema file (Prisma, SQLAlchemy models, migrations): schemas and tables named in CLAUDE.md must still exist.
- **Environment variables**: search for each documented name; add ones the code now requires, remove ones nothing reads. Names only, never values.
- **Rules and skills lists**: must match the files actually in `.claude/rules/` and `.claude/skills/`. User-level skills in `~/.claude/` stay out.
- **Pointers**: every referenced file or folder must exist.
- **Feature map**: if `docs/feature-map.md` exists, add, rename or remove lines for features that changed since it was last updated. Each listed screen, route and file must still exist.

When unsure whether something is a real convention, search the code before documenting it.

## Step 3. Edit minimally

Fix what is wrong, add what is genuinely new, remove what is stale or aspirational. Do not invent conventions or document unbuilt behaviour. Keep process and governance notes (checklists, invariants, clauses) unless the code behind them changed.

## Step 4. Report

Give the line count before and after (flag it if still over 200). Summarise changes by section, list everything removed with the evidence it was stale, and list anything where code and docs disagree and the intent is unclear: ask instead of guessing. If nothing was out of date, say so.
