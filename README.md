# Claude skills

A set of skills for [Claude Code](https://code.claude.com/docs/en/skills) and [claude.ai](https://support.claude.com/en/articles/12512180-use-skills-in-claude) that cover a developer's daily loop: plan a feature, fix a bug, review it, check it for security mistakes, commit, open a PR, and hand the work to a fresh session.

Each skill is a folder with a `SKILL.md` file. Copy the ones you want; none of them needs the others, except where the table says so.

## The skills

### Workflows

| Skill | What it does | Uses |
| - | - | - |
| [spec-flow](skills/spec-flow/SKILL.md) | Runs a feature end to end: spec and outcomes, a short list of decisions to confirm (answer with codes such as `3b`), plan, independent plan review, tasks with a model and effort each, an HTML plan summary with UI designs, implementation, tests per task, code review, security check, fixes and a summary. Gives you a `/goal` line to keep it running until every task is done or blocked. | vibe-security, handoff; Codex CLI optional |
| [fix-flow](skills/fix-flow/SKILL.md) | Takes a bug or small change from report to a PR that closes its GitHub issue: root cause, a short list of decisions to confirm, issue, regression test, fix, review with a scan for comments that excuse missing work, security check when relevant. Gives you a `/goal` line to keep it running to the PR. | `gh`, vibe-security; Codex CLI optional |
| [work-todos](skills/work-todos/SKILL.md) | Works through every due row on the repo's task board unattended: one branch per row, implement, test, review, commit locally. Never pushes. Pauses and resumes across usage limits. | todo, commit-message |

### Review and security

| Skill | What it does | Uses |
| - | - | - |
| [vibe-security](skills/vibe-security/SKILL.md) | Audits a codebase or a diff for the security mistakes AI-written apps make: exposed keys, client-side access control, auth gaps, injection, payments, AI keys. A full-audit mode maps the app, hunts with parallel subagents and has a fresh subagent try to disprove each finding; a diff-scoped mode does the same for Critical and High findings in code reviews. | |
| [grumpy-reviewer](skills/grumpy-reviewer/SKILL.md) | Adversarial, negative-only review of any document (specs, designs, policies, proposals, plans, contracts). Hunts defects, omissions, ambiguity and unstated assumptions, and grades each finding by severity and confidence. Works well on claude.ai. | |
| [codex-review](skills/codex-review/SKILL.md) | Gets an independent, read-only review of the current diff from the OpenAI Codex CLI and saves it by severity. Also flags comments that excuse missing work. | Codex CLI |

### Git and GitHub

| Skill | What it does | Uses |
| - | - | - |
| [commit-message](skills/commit-message/SKILL.md) | Drafts a Conventional Commits message from the staged diff and commits only after you confirm. | |
| [pr](skills/pr/SKILL.md) | Drafts and opens a pull request with separate confirmations for the push and the PR. Also reports what an existing PR changes. | `gh` |
| [deps-update](skills/deps-update/SKILL.md) | Refreshes JavaScript/TypeScript dependencies within their semver ranges, gates on typecheck, tests and lint, and keeps the bump out of the feature diff. | npm, pnpm or yarn |

### Repo upkeep

| Skill | What it does | Uses |
| - | - | - |
| [repo-init](skills/repo-init/SKILL.md) | Sets up a repo for Claude Code: a repo-specific CLAUDE.md, a safe `.claude/settings.json`, a handoff file, a task board and a feature map. | handoff, todo |
| [update-claude-md](skills/update-claude-md/SKILL.md) | Brings a repo's CLAUDE.md back in line with the code, with minimal edits and a size budget. | |
| [readme](skills/readme/SKILL.md) | Updates README.md so setup, run, test and deployment steps match the code. | |
| [todo](skills/todo/SKILL.md) | Adds, lists, claims and completes rows on a shared task board in `.ai/todo.md`, usable by more than one coding agent. | |
| [handoff](skills/handoff/SKILL.md) | Writes the session state to `.ai/HANDOFF.md` so a fresh session can carry on, then tells you to `/clear`. | |

### Your Claude setup

| Skill | What it does | Uses |
| - | - | - |
| [setup-audit](skills/setup-audit/SKILL.md) | Read-only audit of a Claude Code setup: `claude doctor`, plain-text secrets in config, failing or duplicate MCP servers, skills that don't load, broken rule links, drift between copies of a skill, stale or conflicting instructions (with `/doctor prompt-audit`), skills with no baseline test, and a repo where `CLAUDE.md` and `AGENTS.md` can give Claude Code and Codex different rules. Written for Windows and PowerShell. | |
| [video-review](skills/video-review/SKILL.md) | Turns YouTube videos or long transcripts into a checked list of changes worth making to your skills, rules and settings. | A browser tool for YouTube transcripts |
| [tool-shelf](skills/tool-shelf/SKILL.md) | A checked shelf of outside agent skills and open-source apps (web design, diagrams, SEO, media, self-hosting), with install commands, licences and cautions. Links to them; copies nothing. | |

## Install in Claude Code

Personal skills live in `~/.claude/skills/<name>/SKILL.md` and work in every project on your machine. Project skills live in `.claude/skills/<name>/SKILL.md` inside a repo and work for anyone who clones it.

```bash
git clone https://github.com/LourensCDA/skills.git
mkdir -p ~/.claude/skills
cp -r skills/skills/fix-flow ~/.claude/skills/     # one skill
cp -r skills/skills/* ~/.claude/skills/            # or all of them
```

On Windows (PowerShell):

```powershell
git clone https://github.com/LourensCDA/skills.git
Copy-Item -Recurse skills\skills\fix-flow "$HOME\.claude\skills\"
```

To pick up later changes with `git pull`, link the folder instead of copying it (`ln -s` on macOS and Linux, `New-Item -ItemType Junction` on Windows).

Restart Claude Code, then run `/skills` to check they loaded. Type `/<skill-name>` to run one, or describe the task and Claude picks the skill from its description.

## Install on claude.ai

1. Turn on code execution: **Settings > Capabilities > Code execution and file creation**. On Team and Enterprise plans an owner turns on skills for the organization first.
2. Zip one skill folder, so the zip holds `fix-flow/SKILL.md` (and any `references/` folder beside it).
3. Go to **Customize > Skills**, click **+**, choose **Create skill**, then **Upload a skill**, and pick the zip.

The folder name must match the `name` in `SKILL.md`. Skills that run git, `gh` or the Codex CLI, or read your local config (`setup-audit`), need Claude Code; on claude.ai they can only advise.

## Things to know

- **Models.** Some skills set a model and effort per step (for example `opus`, `sonnet`, `haiku`, `fable`). If a model is not on your plan, the skill uses the next strongest and says so. Override per run with arguments such as `--model fix=opus`.
- **Codex review.** spec-flow, fix-flow and codex-review use the [OpenAI Codex CLI](https://github.com/openai/codex) for an independent review when it is installed and signed in, and fall back to a fresh Claude subagent when it is not.
- **Context7.** spec-flow and fix-flow use the Context7 MCP server for library docs when it is connected, and fall back to the installed packages' own docs.
- **No AI attribution.** commit-message, pr, fix-flow and spec-flow leave AI attribution out of commits, PRs and issues by default; fix-flow and spec-flow also run an attribution check command before every push and after every PR. If your repo requires disclosure, its rules win; or delete that rule from the skill.
- **Repo rules win.** Every skill reads the repo's CLAUDE.md and follows it where they differ.

## Credits

- `vibe-security` is adapted from [raroque/vibe-security-skill](https://github.com/raroque/vibe-security-skill) (MIT) and [BehiSecc/VibeSec-Skill](https://github.com/BehiSecc/VibeSec-Skill) (Apache-2.0). See [its third-party notices](skills/vibe-security/LICENSE-THIRD-PARTY.md).

## Licence

MIT, see [LICENSE](LICENSE), except where a skill folder carries its own notice.
