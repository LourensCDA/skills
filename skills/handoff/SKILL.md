---
name: handoff
description: Write the session state to .ai/HANDOFF.md so a fresh session can continue the work, then tell the user to /clear. Use for /handoff, when a handoff hook asks for it, when context is large, or before a long break.
argument-hint: "(empty) | <note to add, e.g. \"waiting on the client's answer\">"
effort: low
---

# Handoff

Write a note that lets a fresh session continue this work without the chat history. Then the user runs `/clear`. A fresh session costs far less per message than a long one, and much less than `/compact` after the prompt cache has gone cold.

## When to run

- The user types `/handoff`.
- A hook message asks for a handoff (context is large, or a usage limit is close).
- One job is done and the next job is different: hand off, then start fresh.
- Do not run it for a short chat with nothing to carry over. Say so instead.

## Step 1. Find the file

1. Find the repo root (`git rev-parse --show-toplevel`). Outside a git repo, use the current folder.
2. Use `.ai/HANDOFF.md`. If it does not exist, create it with the header from step 2.
3. If `.ai/HANDOFF.md` is over 15 KB, move everything except the current snapshot to the end of `.ai/handoff-archive.md` first.

## Step 2. Write the snapshot

Replace the current snapshot. Do not append history. Keep it under 80 lines. Use this layout:

```markdown
# Handoff
Current snapshot only. Keep under 15 KB; move history to .ai/handoff-archive.md.

Updated: <YYYY-MM-DD HH:MM> · Agent: Claude Code (<model>) · Branch: <branch>

## Goal
<one or two sentences: what the user wants, in their words>

## Status
<done / in progress / blocked, and the one thing that is next>

## Done
- <change, file, and how it was checked>

## Next steps
1. <exact next action, with the command or file>

## Open questions and doubts
- <what is unsure, what the user still has to decide>

## Key files
- <path>: <why it matters>

## Verification
- <tests or checks run, and their result>

## Risks
- <what could break, what not to touch>
```

Rules:

- Write facts the next session cannot get from `git diff` or the code: intent, decisions, dead ends, and the reason for each.
- Name exact paths, commands, issue and PR numbers.
- List uncommitted changes from `git status --short` under Done or Next steps.
- If a spec-flow run is active, write its next step to its `state.md` first, and point to that file under Next steps. Do not copy it.
- If `.ai/todo.md` has a row claimed for this work, leave it claimed and name it under Status.
- Add the argument text, if given, under Open questions and doubts.
- Never write secrets, tokens or passwords.

## Step 3. Tell the user

Reply in at most three lines:

1. "Handoff written to `.ai/HANDOFF.md`."
2. The next step, in one line.
3. "Run `/clear` to start fresh. The new session loads the note automatically."

Do not run `/clear` yourself. Do not commit the file unless the user asks.
