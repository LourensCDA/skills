---
name: deps-update
description: Pre-implementation dependency refresh for a JavaScript/TypeScript repo - install, list outdated, apply in-range updates only, gate with typecheck/tests/lint, revert on failure, keep it out of the feature diff. Use for /deps-update or as the first step of a non-urgent implementation task when the repo asks for it.
argument-hint: "(empty: standard refresh)"
allowed-tools: Read, Bash(git status:*), Bash(git diff:*), Bash(git checkout:*), Bash(npm install:*), Bash(npm outdated:*), Bash(npm update:*), Bash(npm test:*), Bash(npm run:*), Bash(npx tsc:*), Bash(pnpm:*), Bash(yarn:*)
model: sonnet
effort: low
---

Keeps dependency bumps small, tested and separate from feature work.

## Step 1. Preconditions

- Detect the package manager from the lockfile (`package-lock.json` npm, `pnpm-lock.yaml` pnpm, `yarn.lock` yarn). No lockfile or no `package.json`: say so and stop.
- `git status` must show no in-progress feature edits. If feature edits exist, skip the refresh and say why: dependency changes never mix into a feature diff.
- Skip for urgent fixes, planning, review or docs-only work.

## Step 2. Refresh

1. Install from the lockfile (`npm install` / `pnpm install` / `yarn install`).
2. List outdated packages (`npm outdated` or equivalent) and keep the output.
3. Apply in-range updates only (`npm update`, `pnpm update`, `yarn upgrade`), which respect the semver ranges in `package.json`. Never apply a major bump here.
4. From the outdated list, report packages with a major version available as candidates for the repo's task board (or the user), never applied automatically.

## Step 3. Gate

Use the repo's own scripts where they exist (`typecheck`, `test`, `lint` in `package.json`), otherwise `npx tsc --noEmit`, the test command and the lint command. Run in that order and stop at the first failure.

On failure: find which bump caused it (`git diff` on the lockfile), revert the manifest and lockfile (`git checkout -- package.json <lockfile>`), report the package and the failure, and carry on with the feature on the previous versions.

## Step 4. Isolate

If the gate passed and the manifest or lockfile changed, offer a standalone commit (`🔧 chore: update dependencies`). Commit only after explicit confirmation, and never include feature files.

If nothing changed, say so: "no updates" is a complete result.

## Step 5. Record

Write the outcome (packages changed or "no updates", majors reported) to the repo's handoff file if it has one.

Python and other ecosystems are out of scope; if the task touches them, remind the user to sync (`uv sync`, `pip install -r ...`) without bumping versions.
