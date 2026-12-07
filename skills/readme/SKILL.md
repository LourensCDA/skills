---
name: readme
description: Update the project README.md so setup, run, test and deployment instructions match the current code. Use for /readme or "update the README".
model: sonnet
effort: medium
---

Update README.md to match the current implementation.

1. Read the current README.md, then CLAUDE.md / AGENTS.md and the manifest files (`package.json`, `pyproject.toml`, `requirements.txt`, `Dockerfile`, CI workflows) to learn how the project is actually set up, run, tested and deployed.
2. Verify every command and path you keep or add against the repo. Wrong instructions are worse than missing ones.
3. Cover, as far as they apply: what the project is; prerequisites; installation; environment variables (names and purpose only, never values) with a pointer to the example env file; running locally; tests; each service or API surface and how it is reached; deployment; where deeper docs live.
4. Remove outdated, inaccurate or aspirational instructions, and links that no longer resolve.
5. Write for a new contributor: short sections with clear headings, commands in code blocks.
6. Edit in place; keep sections that are already correct.

Finish with a short list of what changed and anything you could not verify.
