---
name: setup-audit
description: "Read-only audit of the Claude Code setup: claude doctor, plaintext secrets, duplicate or failing MCP servers, skills that don't load, rule links, skill copy drift, stale or conflicting instructions, skills with no baseline test. Use for /setup-audit."
argument-hint: "(empty: all checks) | <check names, e.g. secrets mcp>"
---

# Setup audit

Check the Claude Code setup and report findings by severity. Report only. Do not change, move, delete or reinstall anything. After the report, ask which fixes to make, and make only those.

## Secrets stay masked

Never show or store a secret in full. This includes command output: `claude mcp list` prints server args, and these can hold passwords. Mask the output before you show it, quote it or save it. Show the file, the key path and the first 3 characters followed by `***`. Keep scan scripts and their output in your scratchpad.

## Locations

| Name | Path |
| - | - |
| Source folder (optional) | Your own version-controlled config folder, if you keep one (`skills\`, `rules\`, `CLAUDE.md`, `hooks\`). Called `<source>` below. Ask the user for its path if it is not named in `~\.claude\CLAUDE.md`. |
| Installed | `~\.claude` (`skills\`, `rules\`, `CLAUDE.md`, `settings.json`, `settings.local.json`) |
| User and local MCP config | `~\.claude.json` (top-level `mcpServers`, and `projects.<path>.mcpServers`) |
| Plugin MCP config | `~\.claude\plugins\**\.mcp.json` (synced and marketplace plugins) |
| Saved MCP configs and backups | `~\.claude\mcp-disabled\` |
| Repo config | `.mcp.json`, `.claude\settings.json`, `.claude\settings.local.json` in the current repo |
| claude.ai copies | `~\.claude\skills\synced\*\<skill>\SKILL.md`, if present |

If there is a source folder, it is the source of truth: `~\.claude\skills\<name>` should be a junction to `<source>\skills\<name>`, `~\.claude\rules\<name>.md` a symlink to `<source>\rules\<name>.md`, and `~\.claude\CLAUDE.md` a copy of `<source>\CLAUDE.md`. Without a source folder, skip the link checks in steps 4 to 6 and audit `~\.claude` on its own.

The commands below are for Windows (PowerShell). On macOS or Linux use `ls -l`/`readlink` for links and the same JSON and YAML parsers.

- `Get-Item -Force` shows `LinkType` (`Junction`, `SymbolicLink`, `HardLink` or empty) and `Target`.
- Read `.claude.json` with `ConvertFrom-Json -AsHashtable` (PowerShell 7) or Python `json`. Plain `ConvertFrom-Json` fails, because project keys can differ only in case (`C:/...` and `c:/...`).
- Parse YAML with a real parser (`python -c "import yaml"`), not a regex.

In a cloud or claude.ai session, the PC paths are not reachable. Run only step 6 there (the source folder against the synced claude.ai copies, if the session can reach the source folder), and record the other steps as Info.

## Severity

- **Critical**: a live secret in plain text for a production system (see step 2).
- **High**: something that is broken now and is in use: a skill that does not load, a broken link, a configured MCP server that fails to connect, a rule missing from `~\.claude\rules`. Also any other plain-text secret.
- **Medium**: something that works now but breaks silently later or wastes context: a hard link or copy instead of a symlink, a real folder instead of a junction, a duplicate MCP server, skill drift, frontmatter a strict parser rejects.
- **Low**: clutter or a small mismatch: an extra rule or skill not in the source folder, a description over 250 characters, a skill that loads twice, unused connectors that need sign-in.
- **Info**: a check that could not run, and why. Also things that look wrong but are not.

## Step 1. Run claude doctor

Run `claude doctor` with a 60 second timeout and no input (`$null | claude doctor` in PowerShell). Capture the output.

- If it prints results, copy each warning or error into the report at its severity.
- If it waits for input, offers a fix, or times out, stop it. Do not accept any fix. Continue with step 2.

`/doctor` is a slash command, so you cannot type it yourself. It does a fuller check than `claude doctor` (for example permission rules and CLAUDE.md size). At the end of the report, ask the user to run `/doctor` and paste anything new. `/doctor prompt-audit` is covered in step 6b.

## Step 2. Secrets in config

Read each config file in the Locations table. For every MCP server, check `args`, `env`, `headers` and `url`. For settings files, check `env` and hook commands.

Flag a value as a secret when one of these is true:

- A key name segment is `PASSWORD`, `PASSWD`, `PWD`, `SECRET`, `TOKEN`, `API_KEY`, `APIKEY`, `CLIENT_SECRET` or `PRIVATE_KEY`. Split names on `_`, `-` and case changes, and match whole segments. Ignore values that are dates, numbers or booleans, so `claudeCodeFirstTokenDate` is not a finding.
- A connection string holds a password: `scheme://user:password@host` or `Password=...;`.
- The value has a known key prefix: `sk-`, `sk-ant-`, `ghp_`, `gho_`, `github_pat_`, `xox`, `AKIA`, `AIza`, `ctx`, `eyJ` (a JWT).
- An argument follows `--password`, `-p`, `--token` or `--api-key`.

Do not flag empty values, references (`${VAR}`, `$env:VAR`, `%VAR%`) or placeholders (`YOUR_...`, `<...>`, `changeme`, `xxx`). A reference to a variable that is not set is a step 3 finding, not a secret.

Severity:

- **Critical**: the target is production. Treat it as production when the host, database, user or server name contains `prod`, or the host is a public IP or public DNS name that is not clearly dev or test.
- **High**: any other real secret. If you cannot tell whether it is production, rate it High and ask.

Backups and saved configs in `mcp-disabled\` count. A backup that holds a secret stays a finding after the live config is fixed. The fix is to move the value to an environment variable, reference it, and rotate any secret that sat in plain text.

## Step 3. MCP servers

1. Run `claude mcp list`. Mask secrets in its output first. Record each server, its scope and its status.
2. `claude mcp list` does not show every server. The desktop app and claude.ai can add servers that appear only in this session. Also list the MCP servers in your own tool list, by prefix (`mcp__<server>__`).
3. Rate servers that fail:
   - A server configured locally (user, project, local or plugin scope) that fails or needs auth: High. Check whether each `${VAR}` it uses is set, for the user (`[Environment]::GetEnvironmentVariable('NAME','User')`) and the process.
   - claude.ai connectors that need sign-in: Low, as one row that lists them all. Rate one High only if the user uses it.
4. Flag duplicates (Medium):
   - The same name in more than one scope.
   - The same command and args, or the same URL, under two names.
   - Two servers with the same tools in your tool list, for example a local Microsoft 365 MCP server and the claude.ai Microsoft 365 connector, or a GitHub plugin and the GitHub connector. Both load, so the tools show twice.
5. Flag `enabledPlugins` entries in settings that point to plugins or marketplaces that no longer exist (Medium).

## Step 4. Skills that do not load

For each folder in `~\.claude\skills` (skip `synced` and `.trash`) and in `<source>\skills`:

1. Check the link. A junction whose target is missing is High.
2. Check that `SKILL.md` exists and has `---` frontmatter at the top that closes with `---`. If not: High.
3. Parse the frontmatter with a YAML parser. A parse error does not stop the skill from loading, but fields can be dropped: Medium. The usual cause is an unquoted value with `: ` in it, such as `argument-hint`. The fix is to quote the value.
4. Check that `name` matches the folder name and uses only lowercase letters, digits and hyphens. A missing `name` still loads under the folder name: Low.
5. Check that `description` is present and at most 1024 characters. Over 250 is Low, because descriptions cost context in every session.
6. Note `disable-model-invocation: true` (Info). The skill then works only as a typed slash command, which is easy to mistake for a load failure.

Then compare with the skills listed in this session:

- A skill folder that is not in your skill list did not load: High. Say which check found the cause, or say the cause is unknown and ask the user to run `/skills` and `claude --debug` to see the load error.
- Skills that are in the list twice (a local copy and a claude.ai `anthropic-skills:` copy) load twice: Low, as one row. The fix is to keep one copy, or accept the context cost.

## Step 5. Rule and CLAUDE.md links

For each `<source>\rules\*.md`:

- `~\.claude\rules\<name>` is a symlink with the right target: pass.
- It is a hard link with the same content: Medium. An editor that saves by replacing the file breaks the link. Fix: turn on Developer Mode, then re-create the link as a symlink (`New-Item -ItemType SymbolicLink`) or re-run your install script.
- It is a plain copy, or a hard link with different content: Medium if the content matches, High if it differs.
- It is missing, or a symlink whose target is missing: High.

A rule with `paths:` in its frontmatter loads only when a matching file is open. Before that, it is not in session context. This is not a broken link (Info).

Flag files in `~\.claude\rules` that are not in the source folder (Low). Compare `~\.claude\CLAUDE.md` with `<source>\CLAUDE.md`. A difference is Medium.

## Step 6. Skill copy drift

A skill can have three copies: the source folder, `~\.claude\skills` and claude.ai (uploaded custom skills).

1. **Source and `~\.claude`.** For each source skill, `~\.claude\skills\<name>` must be a junction to it.
   - A real folder with the same content: Medium.
   - A real folder with different content: Medium, marked in bold. The old copy is the one that loads. Give the number of changed lines and what the change does, for example "uses emoji commit types, against the version-control rule".
   - A missing entry: High.
2. **Source and claude.ai.** For each skill that exists in both, compare the body after the frontmatter. Ignore line endings and trailing spaces. claude.ai rewrites frontmatter (quotes values, drops fields such as `argument-hint`), so do not compare frontmatter. A different body is Medium. Show the changed lines. Do not use file dates to say which copy is newer: synced copies carry the sync time, not the edit time. Judge from the content, and ask if you cannot tell.
3. If no claude.ai copies are on this machine, record Info: "claude.ai copies not checked here". The user can run this skill in a claude.ai or cloud session, where the synced copies are readable.

Known differences that are not drift: list any here that are deliberate (for example a claude.ai copy that is self-contained on purpose while the local copy uses reference files).

## Step 6b. Instruction content (prompt audit)

Steps 4 to 6 check that files load and match. This step checks what they say.

`/doctor prompt-audit` (Claude Code v2.1.283 or later) reads CLAUDE.md, CLAUDE.local.md, AGENTS.md and the rules, skills, commands, subagents and output styles under `.claude\` and `~\.claude\`, and reports outdated or conflicting instructions with proposed edits. It changes nothing until asked. It is a slash command, so you cannot run it, and it needs the bundled `/claude-api` skill turned on. Ask the user to run it in the same repo and paste the findings, or point you to them.

If the user does not run it, do a lighter pass yourself in a read-only subagent, over `~\.claude\CLAUDE.md`, the rules and each skill body (in the source folder if you keep one):

- references to a file, folder, command, skill, MCP server or setting that does not exist here;
- two instructions that contradict each other, with both locations;
- instructions written around an older model, version or tool that this setup no longer uses;
- patterns current models no longer need, which add cost without adding accuracy: verification rituals ("double-check your work", "verify before you finish"), emphasis boosters (IMPORTANT, MUST, CRITICAL, "be extra careful"), a reviewer or test subagent on every step, instructions that force subagents, and numbered steps where the order does not matter. Keep one check of finished work against stated done-criteria, steps whose order matters, and hard limits such as the commit and PR rules;
- rules that give no scope or reason. A rule should say when it applies and why, so Claude can apply it to cases the rule did not name.

Severity, for both sources:

- **High**: an instruction that points to something missing in a step the user runs often, or a contradiction between a rule and a skill that decides what Claude does (for example commit format, or when to stop and ask).
- **Medium**: other contradictions, and references to missing files or commands.
- **Low**: wording for an older model, duplicated instructions, and other clean-ups.

Fix the source, not the installed copy: with a source folder, edit the file there (linked skills and rules follow; copy `CLAUDE.md` again after the edit). Do not apply the edits the audit proposes until the user picks them in step 7.

## Step 6c. Skills with no baseline test

A skill earns its place only when Claude does the task better with it than without it. This step finds the skills nobody has tested. It reads files only. Do not run a benchmark in this audit: each one costs tokens.

For each skill in the source folder's `skills\` (or `~\.claude\skills` without one), look for test cases (`<skill>\evals\`) and results (`<skill>-workspace\iteration-*\benchmark.md`, beside the skill folder, as the `skill-creator` skill writes them):

- Test cases and a benchmark with a with-skill and a without-skill (or old-skill) result: pass. Record the benchmark's date and the pass-rate difference.
- A benchmark where the skill does no better than the baseline: Medium. Fix: shorten the skill to the parts that changed the result, or retire it.
- A benchmark older than the skill's last edit: Low. Fix: run it again.
- No test cases or no benchmark: Low, as one row that lists all such skills.

In the report, offer a `skill-creator` benchmark (the same tasks with and without the skill) for the skills the user names. Suggest the short, single-step skills first, for example `commit-message`, `pr` and `readme`, because one run is cheap. A flow skill (`spec-flow`, `fix-flow`, `work-todos`) costs a full run per test case: benchmark it only when the user asks, and on one small task.

Skills that only wrap a tool or a fixed procedure (for example `knowledge-graph`, `handoff`) have no useful without-skill baseline. Record them as Info, not as findings.

## Step 6d. CLAUDE.md and AGENTS.md in the current repo

Claude Code and Codex read different files. When a repo has both `CLAUDE.md` and `AGENTS.md`, Claude Code reads only `CLAUDE.md` by default, and Codex reads only `AGENTS.md`. The Codex reviews in `spec-flow`, `fix-flow` and `codex-review` then judge the code against rules that differ from the ones Claude worked to. Doc: https://code.claude.com/docs/en/memory#agents-md

Check the repo root and `.claude\`:

- Both files exist, and `CLAUDE.md` has no `@AGENTS.md` import (and `AGENTS.md` is not a link to `CLAUDE.md`): Medium. Fix: keep the shared rules in `AGENTS.md` and add the line `@AGENTS.md` to `CLAUDE.md`, or set Project instructions to `claude-md-and-agents-md` in `/config`.
- Both files exist with the import, but a rule in one contradicts the other: Medium, with both locations.
- Only `CLAUDE.md` exists and the repo uses a Codex review: Low. Codex gets no repo rules. Fix: move the shared rules to `AGENTS.md` and import it from `CLAUDE.md`.
- Only `AGENTS.md` exists: pass on Claude Code v2.1.277 or later, which reads it directly. On an older version: Medium.

Outside a repo, record this step as Info.

## Step 7. Report

Start with one line: the number of findings at each severity. Then one table per severity, highest first, with these columns:

| # | What | Where | Fix |

- **What**: the problem in one sentence.
- **Where**: the file, key path or link.
- **Fix**: the exact command or edit. Mark a fix that needs admin, Developer Mode, a restart, or a step only the user can do (rotate a key, set an environment variable).

Number rows across all tables. Put repeated findings of one kind in one row. End with the Info lines. Then ask: "Which of these do you want me to fix?" Make no change until the user names them. Some fixes (for example an install script that relinks folders) can be blocked by the auto-mode guard. Give the user the command to run themselves in that case.
