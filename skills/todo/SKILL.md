---
name: todo
description: Add, list, claim or complete items on the repo's shared task board (.ai/todo.md) used by Claude Code, Codex and Cursor. Use for /todo, "add a todo", "mark X done", or "claim item 3".
argument-hint: "<new item> [for codex|claude|cursor] | done <n or text> | claim <n or text> | (empty to list)"
allowed-tools: Read, Write, Edit
model: haiku
effort: low
---

You maintain the shared task board at `.ai/todo.md`. Follow the repo's CLAUDE.md and collaboration rules where they exist; they win over this skill.

User input: $ARGUMENTS

## The file

```markdown
# Todo

| Done | Item | Importance | Assigned | Claimed | Added | Due | Model | Strategy |
| :--: | ---- | ---------- | -------- | ------- | ----- | --- | ----- | -------- |
| [ ] | Wire up recording playback on the agent page | High | claude | claude 2026-06-19 | 2026-06-19 | [ ] | opus | |
| [ ] | Scaffold the migration for X | Medium | either | — | 2026-07-22 | [x] | | compete |
```

- If the file does not exist, create it with the heading and header rows above (older boards may lack `Strategy`; add the column when you next write).
- **Done** `[ ]` open, `[x]` done. Open rows at the top, done rows below.
- **Importance** `High`, `Medium` or `Low` (default `Medium`).
- **Assigned** `claude`, `codex`, `cursor` (Cursor Composer) or `either` (default). Only set a specific tool when the user says so.
- **Claimed** `—` until work starts, then `<agent> <YYYY-MM-DD>`.
- **Added** today's date.
- **Due** `[x]` only when the user says it should run today; clear it when done.
- **Model** blank or `default`, or the exact model for the assigned tool; a specific model needs a specific tool, not `either`.
- **Strategy** blank or `default` (one implementer plus a review), or `compete` (two independent implementations, keep the better) only when the user asks.
- An Item starting `lane:<name> step N` is part of a stacked lane worked in step order by `/work-todos`.

## Actions

1. **Empty input**: print the table, or say the board is empty.
2. **Done** (`done`, `complete`, `finish`, `x`, `✓` plus a row number or text): find the single best-matching open row; if ambiguous, show the table and ask. Mark it `[x]`, clear Due, move it below the open rows, confirm.
3. **Claim** (`claim` plus a reference): refuse and ask if the row is assigned to a different tool, unless the user says to take it over or the handoff file shows the claim is stale. Set Claimed, confirm.
4. **Anything else**: add a row with the text verbatim (strip a trailing `for <tool>` into Assigned), importance from the wording, Due only if the user says today, Model and Strategy only if asked. Confirm the row's settings in one line.

## Working the board

When asked to "work the todo list" (one row at a time; for an unattended run use `/work-todos`): claim the highest-importance open row assigned to you or `either`; never silently take a row assigned to a tool that is not here; select a requested non-default model first, or ask if it is unavailable; on completion mark it done and update the handoff file; if interrupted, leave it claimed and record state and next step under `## Task board` in the handoff file.

Keep replies to one or two lines after a change. Never commit; only write `.ai/todo.md` (and the handoff file on interruption).
