---
name: spec-flow
description: Run a feature end to end without Spec Kit - spec and outcomes, clarifying questions, plan, Codex plan review, tasks with method/model/effort each, HTML plan summary with UI designs, implement, test each task, Codex code review, vibe-security check, fix, summary. Use for /spec-flow or 'spec flow this'.
argument-hint: "<feature idea> | --resume <slug> | --from <step> | --only T003,T004"
---

# Spec flow

Takes one feature from idea to reviewed, tested code. It needs no `.specify/` folder, scripts or templates: everything it writes is plain Markdown in one folder per feature, plus one HTML summary.

You are the lead. You stay in the main conversation, keep it small, and hand each step to a subagent on the model and effort in the table, so your context stays small. Where the table allows the lead for small tasks, do those yourself rather than starting a subagent. Only steps 1 and 2 run in the main conversation, because subagents cannot ask the user questions.

## Stop points

There are at most two, and no others:

1. **After step 2, only when something blocks**: show the finalised spec and wait for approval. Something blocks when a clarifying question is still unanswered, or an assumption in the finalised spec would change scope, security or the user experience. When nothing blocks, do not stop: say so in one line and run steps 3 to 4b straight through. (The decision list in step 2 is a dialogue, not a stop point: it waits for the reply.)
2. **After step 4b**: show the HTML plan summary (what the feature achieves, a diagram and UI examples) and wait for approval.
   With it, give the user the ready-to-paste `/goal` line from "Keep it running with /goal". Pasting that line counts as the approval.

After the stop 2 approval, run steps 5 to 9 through to the summary without stopping or asking. Anything that would have been a question becomes a recorded assumption or a blocked item in the summary (see "Running to completion").

## Where files go

Use `<root>/<slug>/` where `<root>` is the first that applies: a folder the repo's CLAUDE.md or AGENTS.md names for specs, else `.ai/flow/` if `.ai/` exists, else `docs/flow/`. Files: `spec.md`, `plan.md`, `plan-review.md`, `tasks.md`, `plan-summary.html`, `review.md`, `summary.md`, `state.md`.

`state.md` holds the current step, the branch, the resolved model table, whether Context7 and Codex are available, and the next action. Update it after every step so `--resume <slug>` can continue in a fresh session.

## Models and effort per step

Defaults. Override order, highest first: command arguments (`--model plan=opus`, `--model codex=<id>`, `--effort implement=low`), the `model=` / `effort=` on a task line, `flow.yml` in the feature folder, `~/.claude/spec-flow.yml`, this table. `opus` means Opus 5.5, `sonnet` Sonnet 5.5, `haiku` Haiku 5.5, `fable` Fable 5.2.

**Effort cap: nothing in this flow runs above medium.** That covers every step, task, subagent, judge, critic, reviewer, fallback reviewer and both Codex calls. If an override, a task line or a config file asks for `high`, `xhigh` or `max`, run it at `medium` and note it once in `state.md`.

**Where Fable runs.** Steps 3 and 3c (the plan), the fallback reviewers when Codex is unavailable, and the step 7b security check for a complex feature run on `fable`. Every other step that needs a strong model runs on `opus`, and the hard calls are referred to Fable through the advisor (see "Advisor").

| # | Step | Runs as | Model | Effort |
|---|------|---------|-------|--------|
| 1 | Spec and outcomes (draft) | lead | opus | medium |
| 2 | Clarifying decisions in one list, then finalise the spec | lead | opus | medium |
| | **Stop 1: approve the spec, only when something blocks** | | | |
| 3 | Plan | Plan subagent | fable | medium |
| 3b | Codex plan review | `codex` CLI, read-only | gpt-6-sol | medium |
| 3b fallback | Plan review when Codex is unavailable | read-only subagent | fable | medium |
| 3c | Adjust plan for findings | Plan subagent | fable | medium |
| 4 | Tasks, each with method, model and effort | subagent | sonnet | medium |
| 4b | HTML plan summary (3-minute read, diagram and UI examples) | subagent | opus | medium |
| | **Stop 2: approve the plan and tasks** | | | |
| 5 | Implement (per task) | subagent, or lead for small tasks | the task's own model (sonnet or opus) | the task's own effort (low or medium) |
| 6 | Test (per task): write or extend the focused test and run it | separate test subagent | haiku | low |
| 6b | Check in the running app (`/verify`), UI and flow tasks only | subagent | haiku | low |
| 7 | Codex code review | `codex` CLI, read-only | gpt-6-sol | medium |
| 7 fallback | Code review when Codex is unavailable | read-only subagent | fable | medium |
| 7b | Security check (vibe-security) | read-only subagent | opus, or fable for a complex feature | medium |
| 8 | Fix findings | subagent | sonnet (opus for blocker/high findings) | medium |
| 9 | Summary | lead | haiku | low |
| any | Fable advice, only at the points under "Advisor" | advisor, else read-only subagent | fable | medium |

Pass `model` and `effort` on each Agent call. If the running version cannot set effort per subagent, note it once and carry on with the model only. If the lead is not on the step 1 model, tell the user at the start which model and effort to switch to (`/model`, `/effort`). If a model in the table is not available on this account, note it and use the next strongest one, still at medium effort or below.

Both Codex steps always pass the model and the effort explicitly (`-m` on `codex exec`, `-c model=` on `codex review`, which has no `-m`; `-c model_reasoning_effort='"medium"'` on both), so they do not depend on the repo's or the machine's Codex default. If Codex rejects the model name, retry once without the model override and record in the review file which model actually ran.

**Complex feature**: any `risk` task, more than 15 tasks, a schema migration, or changes across more than one service, app or repo. A complex feature runs its step 7b security check on `fable` instead of `opus`, still at medium effort. Record the classification in `state.md` at stop 2.

## Advisor

If the user has an advisor model set (`/advisor`, or `advisorModel` in settings), the running model can consult it at key moments, and subagents inherit it. The advisor reads the whole conversation on every call, so use it at the points below and not on routine work.

Fable runs only the plan, the fallback reviewers and the security check for a complex feature, so the advisor is how this flow refers the hard calls in the other steps to Fable.

- **Check once at the start.** Record in `state.md` whether an advisor is on and which model (`/advisor` with no argument prints it). If it is not `fable`, tell the user once, in one line, that `/advisor fable` turns it on (it needs Fable access and, on some plans, consent to bill Fable to usage credits), then carry on. Do not set it yourself and do not wait for them.
- **Fable advice without an advisor.** When no Fable advisor is on, send the same questions to a read-only subagent on `fable` at medium effort instead. Brief it with the task line or finding, the relevant part of the spec and plan, the options you are weighing, and the diff if there is one. Ask for a recommendation and its reason in ten lines or fewer. Use it only at the points below, at most once per point. If Fable is not available on this account, carry on without it and say so in the summary.
- **Pairing.** A Fable advisor covers every step, including the Fable plan steps.
- **When to consult.** Put "consult the advisor" in these briefs (or run the Fable advice subagent at these points):
  - step 1, when the outcomes or scope are unclear enough that two reasonable specs would differ: before step 2;
  - step 5, a `risk` task: before choosing the approach, and before reporting PASS;
  - step 5, any task whose test fails: before the second attempt (a second failure blocks the task);
  - step 7b on `opus`, any Critical or High security finding: before it is reported;
  - step 8, a blocker or high finding whose root cause is not obvious: before changing code.
- **Not a review.** The advisor has seen the conversation, so it is not independent, and the Fable advice subagent works from your framing. Neither replaces the step 3b plan review, the step 7 code review, their degraded fallback reviewer, or the step 7b security check, and its advice is not recorded as a review finding.
- Record in `summary.md` which advisor or Fable advice ran, and where. Never mention it in commits, PRs or issues (see "No AI attribution").

## Before you start

- Read the repo's CLAUDE.md / AGENTS.md and follow them; where they conflict with this skill, they win, except that invoking this skill is the user's explicit request for the step 3b plan review, the step 7 code review and the step 7b security check, and for running steps 5 to 9 without pausing.
- If the repo has a handoff file or a decision log, read the parts that touch this feature. If the `knowledge-graph` skill is available, query the knowledge graph for the repo, the modules, schemas and services the feature touches, and the decisions linked to them. Cite relevant hits in the spec.
- **Context7.** Check once whether Context7 tools are available (tool names containing `context7`, normally `resolve-library-id` and `query-docs`). Record the answer in `state.md`. Steps 3, 4b and 5 use it when it is there; when it is not, they fall back to the versions' own docs in the repo (`node_modules/<pkg>/` docs, type definitions, changelogs) and say so.
- Work on a feature branch cut from the repo's integration branch. Never commit, push or open a PR unless the user asks.
- **No AI attribution.** No commit, PR, issue or comment made during this flow may mention Claude, Claude Code, Anthropic, Codex or any other AI tool, or say that an AI generated it. Read "No AI attribution" below before the first commit, and run its attribution check command at the points it names.

## Step 1. Spec and outcomes (draft)

Write a draft `spec.md`: the problem and who has it; **outcomes** (3 to 7 results a user or the business can observe, each measurable or checkable); in scope and out of scope; acceptance criteria per outcome as yes/no checks; constraints (access control, data, compatibility). Say what and why, not how.

**Speed, cost and size outcomes.** When an outcome is about how fast, how cheap or how small something is, measure the current value first. Record it in the spec as the baseline, with the command that measured it. Then set two numbers: the target that makes the outcome pass, and a stretch target ten times better than the baseline. A large target rules out small tuning, so the plan has to consider a different design. The stretch target is not an acceptance criterion. Step 9 reports the measured result against both numbers.

Where something is unknown, make an informed guess if a reasonable default exists and it would not change scope, security or the user experience. Otherwise mark it `[NEEDS CLARIFICATION: the specific question]`. Do not show the draft for review yet; go straight to step 2.

## Step 2. Clarifying decisions, in one list

**Build the queue.** Scan the draft for gaps and ambiguities across: scope and behaviour, users and roles, data and entities, user flows, non-functional needs (performance, security, audit), integrations, edge cases and failure handling, constraints and trade-offs, terminology, and how done is measured. Include every `[NEEDS CLARIFICATION]` marker. Keep only questions whose answer would change the spec, the plan or the tests. Drop any question the repo can answer: read the code, config, schema, docs, handoff file and knowledge graph first, and write what you find into the spec as a fact. Rank by impact times uncertainty and keep at most five. Do not pad the list, and do not show the queue.

**Show the decisions in one message.** Reading and typing cost the user more than deciding does, so give statements to approve, not questions to answer:

1. Number each decision and write it as one statement of what you will do if nobody objects, for example "1. Imports run as a background job." Name the part of the spec it affects in a few words.
2. Order by reach. A decision that would change the ones below it comes first.
3. Under each statement, list the alternatives as lettered one-line options (`b`, `c`). The statement itself is option `a`. Give no reasons unless asked.
4. Where no sensible default exists, write the item as a question, mark it `(open)` and ask for an answer of a few words.
5. End with the reply key.

**Reply key**, shown as one line under the list:

- `ok` accepts every decision.
- `3b` takes alternative `b` for decision 3 and accepts the rest. Several codes apply together (`2b 5c`).
- `3?` shows the reason and the trade-offs for decision 3 and changes nothing.
- Any other text is read as an answer in the user's own words.

**After the reply**, say in one line what was accepted and what changed. If a change affects other decisions, show only those again, with the same numbers. Stop after three rounds: anything still open becomes a stated assumption, or a blocker for stop 1.

**Write the answers in immediately:**

- Add `- Q: <the decision> -> A: <accepted, or the option chosen>` under `## Clarifications` / `### Session <date>` in `spec.md` (create the heading on the first answer).
- Update the section each answer affects (outcome, acceptance criterion, scope, data, constraint) and remove the matching `[NEEDS CLARIFICATION]` marker. Replace any statement an answer contradicts; do not leave both.
- Save the file.

**Stop asking when** no decision is open, three rounds have passed, or the user says "done", "good" or "no more". If there was nothing worth asking, say so in one line and move on.

**Finalise the spec.** Resolve every remaining marker with a stated assumption under `## Assumptions`, check the spec for contradictions and leftover placeholders, and confirm each outcome has acceptance criteria.

**Stop 1 (only when something blocks).** If a question is still unanswered, or an assumption would change scope, security or the user experience, show the finalised spec with a short list of what the answers changed, the assumptions made and what blocks. Continue when the user approves it. Otherwise do not stop: say "Spec final, no blockers; going on to the plan" in one line, and list the assumptions again at stop 2.

## Step 3. Plan

`plan.md`: approach and the alternatives rejected with the reason; files and modules to touch; data model and migrations; contracts (routes, payloads, error codes); access control; every screen, page or component that is added or changed and what it shows; test strategy; rollout and rollback; risks. Reuse what the repo already has before adding anything new.

**Library and framework docs.** For every library, framework or external API the plan relies on in a way that matters (new APIs, version-sensitive behaviour, config, migrations between versions):

- Read the installed version from the lockfile or manifest.
- With Context7: `resolve-library-id` for the library, then `query-docs` for the specific API or pattern, at that version where Context7 offers it. Prefer what the docs say over what you remember; where they disagree with the existing code, follow the code's version and note it.
- Add a `## Library references` section to `plan.md`: library, installed version, Context7 library ID (or the local doc used), and the one-line fact the plan depends on. Step 5 briefs reuse these IDs.

## Step 3b. Codex plan review

Before any tasks are written, have Codex review the plan read-only. From the repo root:

```bash
codex exec -m gpt-6-sol -s read-only -c model_reasoning_effort='"medium"' "Review <root>/<slug>/plan.md against <root>/<slug>/spec.md and the code it touches. First check whether meeting the spec's outcomes would solve the problem the spec states, and report a blocker if it would not. Then check scope against the outcomes, wrong assumptions about the existing code and library versions, architecture, access control and security, migrations and compatibility, test strategy, rollback, and anything simpler that would meet the same outcomes. Report findings as blocker, high, medium or low, each with the plan section, evidence from the repo, and a recommendation. Do not edit files."
```

Save the output to `plan-review.md` with the model, date and the plan's hash.

**If Codex is unavailable** (not installed, not signed in, or erroring after one retry): run the same review as a read-only subagent in a fresh context that has not seen the planning conversation, on `fable` at medium effort. Give it the same instructions as the Codex prompt. Mark `plan-review.md` as `mode: degraded (not independent)` with the model used.

## Step 3c. Adjust the plan

Do not stop here. Go through every finding and decide:

- **Accept** when the evidence checks out against the repo or the spec and the change serves an outcome. Verify the evidence yourself first; do not accept a finding because it sounds right.
- **Reject** when it does not check out, widens scope beyond the outcomes, adds flexibility nobody asked for, or contradicts a clarification the user gave. Write the reason.
- **Hold for stop 2** when a finding would change an outcome, the scope or a clarification answer. Plan for the option you recommend, and list the finding under `## Decisions for you` at the top of `plan.md` with the alternative and what it would change.

Update `plan.md` for the accepted findings, and `spec.md` if an acceptance criterion changes. Record each finding in `plan-review.md` as accepted, rejected (why) or held for stop 2. One more review pass only if a blocker or high finding led to a material redesign; otherwise move on.

## Step 4. Tasks

`tasks.md`: one line per task, ordered by dependency, each small enough to implement and test in one sitting. **Every task line states its method, its model (`sonnet` or `opus`) and its effort. None is left to a default.**

```text
- [ ] T003 [P] [O2] [method:direct] [model=sonnet effort=medium] Add the queue-health route in src/app/api/queues/health/route.ts
      Test: npm test -- src/__tests__/queue-health.test.ts
      Done: 403 for a team leader on another team's queue? Count matches the fixture? Error body has `code`?
      Docs: /vercel/next.js (route handlers)
- [ ] T004 [O2] [risk] [method:direct] [model=opus effort=medium] Add the team-scoping guard in src/lib/queue-health-server.ts
      Test: npm test -- src/__tests__/queue-health-scope.test.ts
      Done: Unassigned queue hidden from team leaders? Manager sees all? Guard runs server side?
```

- `[P]` can run in parallel (touches no file another open task touches). `[O2]` is the outcome it serves.
- **Method**: `direct` (do it once; the usual choice), `bestof:N` (N independent attempts in separate worktrees, a separate judge on opus/medium picks one blind), `gauntlet` (builder against a critic comparing with a named reference, capped at 2 rounds unless told otherwise). Use the last two only where several designs are plausible or there is a real reference to beat. For these, the task's model and effort apply to the builders; the judge or critic is opus/medium.
- **Model and effort**, chosen per task (never above medium):

| Kind of task | Model | Effort |
|---|---|---|
| Setup, config, wiring, renames, copy changes | sonnet | low |
| Ordinary feature code, UI from an approved design | sonnet | medium |
| Several files with tricky interplay, a non-obvious algorithm, a difficult refactor | opus | medium |
| `risk` tasks: auth, access control, migrations, money, personal data, infrastructure | opus | medium, plus Fable advice (see "Advisor") |

Tests are not a task kind of their own: every task's test is written and run by a haiku subagent in step 6.

- Tag `risk` on anything in the last row.
- Every task has a test command and 3 to 6 done checks, each checkable in about ten seconds.
- `Docs:` lists the Context7 library IDs (from `## Library references`) the task depends on; omit it when none apply.

## Step 4b. HTML plan summary

Write `plan-summary.html`: one short, self-contained page (inline CSS and SVG, no external requests) that the user can read in **3 minutes or less**, about 600 words of prose at most, not counting the mockups and diagram labels. It answers one question: what will this feature achieve, and what will it look like? The Markdown files hold the detail; the page does not repeat them.

Sections, in this order:

1. **What it achieves**: the feature name and two or three sentences on the problem and the result. Then the outcomes as a short list, one line each, in plain words.
2. **Decisions for you**: only if something was held from step 3c. Use the step 2 format: numbered, the widest-reaching first, one line each as a statement of the recommended option, with the alternatives lettered (`b`, `c`) and the reply key under the list.
3. **How it works**: one simple diagram (inline SVG) of the main flow, with at most about 8 boxes, and three to five lines on the approach. Add a second diagram only if the data model changes.
4. **UI examples**: one rendered HTML/CSS mockup per main screen or component that is added or changed, in its main state with realistic sample data, using the repo's own theme. Show an empty or error state only where it matters to the user. At most three mockups; name any other changed screens in one line. Below each, one line: which roles see it. If the feature has no UI, say so in one line.
5. **At a glance**: one line each for the number of tasks (and how many are `risk`), whether the plan review changed anything, and the main risk.

Keep it plain. Leave out the file list, contracts, the task table, model and effort per task, cost shape, library references and review findings; they live in `plan.md`, `tasks.md` and `plan-review.md`, and the page links to them by name in one line at the bottom.

**Mockups must be buildable.** Draw them with the UI library the repo uses, at its installed version. Check the components with Context7 where available, otherwise against the repo's existing screens and the library's type definitions. Follow the repo's design.

**No AI look.** Mockups, and the screens built from them, avoid the habits that make a page look AI-made (the list in Hallmark's checks):

- a small label above every heading, or tracked-capital labels everywhere;
- one word of a heading in a different colour;
- a sign-up, newsletter or call-to-action block the screen does not need;
- empty placeholder frames, stock-photo filler, or invented numbers and testimonials where real or sample data belongs;
- a form that shows a success message without sending anything;
- a top section that does not fit the screen, or a layout that breaks at phone width when the screen is meant for phones.

A rule from the repo's design system wins over this list.

Render the page once to check that it displays correctly and reads in about 3 minutes; if it runs long, cut words, not mockups. The Markdown files stay the source of truth: if the user asks for changes, update `plan.md` / `tasks.md` first and regenerate the HTML.

**Stop 2.** Give the user `plan-summary.html` and a three or four line message naming any decisions waiting for them (they answer with the step 2 reply codes, such as `ok` or `3b`). If stop 1 was skipped, list the spec assumptions too. This is the last chance to ask anything, so raise every open point now. Continue when the user approves; apply their answers to `plan.md` and `tasks.md`, and regenerate the HTML, first. The approved UI designs are the reference that the UI tasks are built and checked against.

## Step 5 and 6. Implement and test, task by task

Run each task on the model and effort written on its line. For each task, give the subagent a short brief: the task line, the spec outcome and acceptance criteria it serves, the relevant part of the plan, the approved UI design for that screen if it has one, an existing file that already does this well, the done checks, the test command, the lessons so far, and the Context7 library IDs from the task's `Docs:` line. Not your conversation. Every brief for a subagent that may commit also carries the commit rule from "No AI attribution", word for word: no `Co-Authored-By:` or `Claude-Session:` trailer, no "Generated with" or "Generated by" line, and no AI tool or model name anywhere in a commit message.

**Parallel tasks.** Tasks tagged `[P]` whose dependencies are all ticked can run at the same time: start one subagent per task in the same turn, each with `isolation: worktree` so no two edit the same checkout. Run at most 4 at once. Check each result as it comes back (test PASS, every done check PASS, diff touches only the files the task names) before you tick it and merge its worktree branch into the feature branch, one at a time. Run the attribution check command from "No AI attribution" on the worktree branch before merging it; a branch that fails is fixed first, never merged as it is. If two diffs touch the same file after all, merge the first, then re-run the second task on the updated branch instead of hand-merging. Untagged tasks and every `risk` task run one at a time.

**Docs while implementing.** Tell the subagent: before using an API it has not already seen used in this repo, or one whose behaviour changed between versions, query Context7 (`query-docs` with the given library ID, or `resolve-library-id` first for a library not listed) and follow the installed version. Do not guess signatures or options. Without Context7, read the type definitions or docs in the installed package instead.

**Tests run on haiku.** The implementing subagent reports what it changed. Then a separate test subagent on `haiku` at low effort, working in the same branch or worktree, writes or extends the focused test, runs it, and reports PASS or FAIL on every done check with evidence (command output, a number, a quoted line). Brief it with the task line, the done checks, the test command, the files changed and an existing test file to copy the style from. It changes test files only. The done checks are the completion criteria, so do not add a re-check or a "double-check your work" line to the brief.

If the haiku test does not run, or clearly tests the wrong thing, after one try, have it written on `sonnet` at low effort instead and note it on the task. If the test fails because of the implementation, the failure goes back to a subagent on the task's own model. A task is ticked only when its test passes and every check is PASS. Run focused tests only; the full suite runs once, before step 7.

**Use it like a user (step 6b).** For a task that changes something a user sees or does (a screen, a flow, an API response a client renders), after the focused test passes, run `/verify` with the task's done checks as its focus. Attach the evidence it produces (screenshots, the response body, the steps it took) to the task's PASS report. For a screen, also check the screenshots against the "No AI look" list in step 4b and report any item found as a FAIL unless the approved design kept it on purpose. If `/verify` cannot launch the app, say so on the task and mark that check "not verified in the app", not PASS. Skip this for back-end-only, config or docs tasks. The first successful run records how to launch the app in `.claude/skills/verify/SKILL.md`; commit that file with the task.

If a reviewer or test exposes a mistake likely to recur, first try to make it a check that fails on its own: a test, a lint rule, a type, or a hook. Add that check in the same task, run it once against the mistake to see it fail, then against the fix to see it pass. Only when no check is possible, add one line to `## Lessons` in `tasks.md` and include it in later briefs. Either way, list it in the summary under "New checks".

## Step 7. Codex code review

Before the code review, run `/verify` once on the whole feature, walking each spec outcome end to end as a user would, and record the result per outcome for `summary.md`. Skip this when the feature has nothing a user sees or does.

Run the full suite (or the repo's pre-PR test command) first. Run the attribution check command from "No AI attribution" on the feature branch and clear every hit. Then, from the repo root:

```bash
codex review --base <integration-branch> -c model='"gpt-6-sol"' -c model_reasoning_effort='"medium"'
```

Use `--uncommitted` if nothing is committed. Save the output to `review.md` under `## Code review` with the diff hash, model, date and findings as blocker / high / medium / low, each with file, line, evidence and recommendation.

**Excuse comments.** Before the review, scan the added lines of the diff for a comment that explains away missing work:

```bash
git diff <integration-branch>... | grep -inE '^\+.*(TODO|FIXME|not implemented|placeholder|stub|for now|simplified|skipp?ed|left as|in a real|out of scope)'
```

Check each hit against the done checks of the task that owns the file. Where a requirement is not met, record a high finding in `review.md` with `source: comment scan`, the file and line, and the requirement. A hit that is only a note about later work, with an owner or ticket, is not a finding.

**If Codex is unavailable** (not installed, not signed in, or erroring after one retry): run the review as a read-only subagent in a fresh context, on `fable` at medium effort. Brief it with the diff against the integration branch, the spec, the plan and the repo's rules, and ask for correctness, security and authorization, data integrity, compatibility and test gaps, using the same severity format. Mark the section `mode: degraded (not independent)` with the model used. For `risk` work, say in the summary that the review was not independent.

## Step 7b. Security check (vibe-security)

Run straight after the code review, before any fixes, on the same diff. It runs whether or not Codex was available.

- Use a read-only subagent in a fresh context, on `fable` at medium effort for a complex feature, otherwise `opus` at medium effort. On `opus`, get the Fable advice on any Critical or High finding before reporting (see "Advisor").
- If the `vibe-security` skill is available, preload it (or tell the subagent to read it and its reference files) and run its diff-scoped mode on the changed files and the code paths they call, including its disprove pass for Critical and High findings. Without the skill, audit the same scope for: hardcoded or client-exposed secrets (including `NEXT_PUBLIC_`/`VITE_` variables and committed `.env` files); access control enforced server side, including object-level (IDOR) and role checks; authentication and session or token handling; injection (SQL, command, path traversal) and input validation; XSS, CSRF and open redirects; SSRF and unsafe outbound requests; file upload handling; rate limiting on auth and expensive endpoints; webhook signature checks; sensitive data in logs, errors and responses; security headers and production config.
- Tell it not to repeat findings already in `## Code review` unless it has new evidence, and to report only real security issues, not style.
- Append the results to the same `review.md` under `## Security check (vibe-security)`, with the model used. Map severities: Critical to `blocker`, High to `high`, Medium to `medium`, Low to `low`. Each finding has file, line, the vulnerability, what an attacker could do, and the fix.

## Step 8. Fix findings

Work through both sections of `review.md` together. Reproduce each finding before changing code; reject the ones that do not reproduce and write the reason in `review.md`. Fix blocker and high always, medium when cheap, low only if asked. Security findings that do not reproduce still need a one-line reason for rejection. Re-run the affected tests. One re-review, for blocker/high fixes only, by the same reviewer that raised them. Never drop an unresolved blocker or high finding silently: list it in the summary.

## Step 9. Summary

Write `summary.md` and show it:

- outcomes: met / partly / not met, with the evidence for each;
- tasks done, skipped or blocked, with the reason for each blocked one;
- for each speed, cost or size outcome: the baseline, the measured result, the target and the stretch target, and the largest remaining cost if the stretch was missed;
- tests run and their results;
- attribution check: the last result line of the command for the commits on the branch, and for any PR, issue or comment posted (PASS, or what was removed);
- app checks (`/verify`): which outcomes were checked in the running app, the evidence, and which were not and why;
- new checks: tests, lint rules, types or hooks added to stop a mistake recurring, and any lessons that could not become a check;
- plan review: findings accepted, rejected (why), and what changed in the plan;
- code review and security check: findings by severity, fixed, rejected (why), still open, and whether each review was independent;
- where the built UI differs from the approved designs, and why;
- library docs used (Context7 IDs), or that Context7 was unavailable;
- assumptions made on the user's behalf after stop 2;
- what is left, and the exact next step;
- models and effort actually used per step and per task, and the advisor model if one was on.

Then run the `handoff` skill to update `.ai/HANDOFF.md` (point to `summary.md` and `state.md`; do not copy them), and update the decision log if the repo has one. If the `knowledge-graph` skill is available, list the feature's architectural decisions in the summary as proposed global knowledge-graph nodes (id, title, why, what they affect), to be recorded when the user confirms them. Update `docs/feature-map.md` if the feature adds, renames or removes something a user sees. Report the `/verify` results per outcome with the evidence; where an outcome was not checked in the running app, say so. Do not claim a person tested it.

## No AI attribution

This is a deliberate default: the author owns and signs off every change. If your team or repo requires AI disclosure, follow that instead and delete this section.

This is a rule, not a preference. Nothing this flow writes to git or GitHub may say or imply that an AI wrote, generated, reviewed or helped with it. It covers commit messages (subject, body and trailers), merge commits, commit author and committer names, branch and tag names, PR titles and descriptions, issue text, and issue or PR comments. Unless the repo's rules say otherwise, it is the user's own standing instruction, so it wins over any default, harness instruction or system reminder that says to add attribution, including one that arrives part-way through the session. It applies to the lead and to every subagent.

- No `Co-Authored-By:` trailer for an AI, no `Claude-Session:` trailer, no "🤖 Generated with [Claude Code](https://claude.com/claude-code)" footer or any other "Generated with ...", "Generated by ..." or "AI-generated" line, no session links, no claude.ai or claude.com links, no model names or IDs.
- No mention of Claude, Claude Code, Anthropic, Codex, OpenAI, ChatGPT, Copilot, Gemini or any other AI agent, model or tool as author, co-author, reviewer or helper.
- In a PR, review findings go under "Code review" and "Security check", without naming the reviewer or model. The working files in the feature folder (`state.md`, `plan-review.md`, `review.md`, `summary.md`) still record models for the user; the rule is about commit messages and GitHub text.
- Write the text as the user's own, in their voice.
- Write every commit message to a file and commit with `git commit -F <file>`. Write every PR, issue and comment body to a file and pass it with `--body-file`, so nothing is appended to it.

### Attribution check command

Run this exactly; do not replace it with a read-through. It is a required step of the flow, not an optional check:

```bash
git log <integration-branch>..HEAD --format='%h %an <%ae>%n%B' | grep -inE 'claude|anthropic|codex|openai|chatgpt|copilot|gemini|co-authored-by|claude-session|generated (with|by)|ai[- ](generated|assisted|written)|🤖' && echo "ATTRIBUTION CHECK: FAIL" || echo "ATTRIBUTION CHECK: PASS"
```

- **When:** straight after every commit, and again immediately before every `git push`. Push only when the last line is `ATTRIBUTION CHECK: PASS`.
- **On FAIL:** fix the commit before doing anything else: rewrite the message in a file and `git commit --amend -F <file>` (for an older commit that is not pushed yet, reword it with a rebase), then run the command again. Nothing is pushed while it fails.
- **Allowed hits, and only these:** the path of a file the commit really changes (for example `CLAUDE.md` or `.claude/...`), and a `Co-Authored-By:` line for a human. Everything else is removed.
- **Already pushed:** do not force-push. Stop and tell the user which commit carries the text.
- **GitHub text:** after creating or editing a PR, issue or comment, run the same pattern over what GitHub stored, and edit until it is clean:

```bash
gh pr view <pr> --json title,body --jq '.title, .body' | grep -inE 'claude|anthropic|codex|openai|chatgpt|copilot|gemini|co-authored-by|claude-session|generated (with|by)|ai[- ](generated|assisted|written)|🤖' && echo "ATTRIBUTION CHECK: FAIL" || echo "ATTRIBUTION CHECK: PASS"
```

Use `gh issue view <n> --json title,body,comments` the same way for an issue and its comments. Put the result line (`ATTRIBUTION CHECK: PASS`) in your final message to the user, never in the PR or the issue.

## Keep it running with /goal

`/goal` makes Claude Code start another turn until a separate small model judges a condition met, so the run does not stop halfway through the tasks. Only the user can set a goal, so at stop 2 give them this line to paste, with the paths and numbers filled in:

```text
/goal every task in <root>/<slug>/tasks.md is ticked [x] or marked [!] blocked with a reason, the full test suite exits 0 (or every failure is listed against a blocked task), <root>/<slug>/summary.md exists, and no existing test was deleted, skipped or weakened; or stop after <tasks x 3> turns
```

Rules while a goal is active:

- **Show the evidence in the conversation.** The evaluator reads only the transcript; it does not run commands or open files. End each turn with one line: tasks done/blocked/left, and the last test command with its exit code.
- **Blocked counts as finished.** Never retry a task a third time to satisfy the goal: the failure rule in "Running to completion" still wins.
- **The goal grants nothing.** Steps that need approval the skill does not have stay listed under "what is left".
- **Headless or resumed runs**: `claude -p "/goal ..." --output-format stream-json --verbose`. A goal comes back with `--resume`; `/goal clear` stops it.

Without a goal, run to completion as below. Doc: https://code.claude.com/docs/en/goal

## Running to completion

Between stop 2 and the summary, do not pause or ask. Instead:

- **Ambiguity or a small decision**: take the most reasonable option that stays inside the approved spec and plan, and record it under `## Assumptions` in `state.md`.
- **A task fails twice**: mark it `[!] blocked` in `tasks.md` with the reason and what was tried, skip every task that depends on it, and carry on with the rest. Still run steps 7 to 9 on what was built.
- **Something that needs approval the skill does not have** (commit, push, PR, a destructive command, a change outside the approved scope): do not do it; list it under "what is left". When the user does ask for a commit, push or PR, "No AI attribution" applies to it in full, including its check command before the push and after the PR is opened.
- **A usage limit is close, or a handoff hook asks for one**: finish the current task and its test, write the exact next step to `state.md`, write a partial summary, run the `handoff` skill, and end. `--resume <slug>` continues from there without repeating the stop points.
