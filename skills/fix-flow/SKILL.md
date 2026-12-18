---
name: fix-flow
description: Fix a bug or make a small change end to end - clarifying questions, open a GitHub issue, branch, regression test, fix, Codex review, security check when relevant, PR that closes the issue. Use for /fix-flow or 'fix flow this'.
---

# Fix flow

Takes one bug or small change from report to a reviewed PR that closes its GitHub issue. It is the light version of `spec-flow`: no spec folder, no plan document, no HTML summary. The GitHub issue is the record, and the PR is the deliverable.

You are the lead. Steps 1, 1b and 2 run in the main conversation; the regression test goes to a subagent on the simplest model, implementation can stay with you for a small fix, and both reviews run as read-only subagents in a fresh context.

## Is this the right flow?

Use fix-flow when the change is a bug fix or a small change: about 1 to 5 files, no new screen, no schema migration, one service or app. If step 1 shows it is bigger than that (a migration, a new page or flow, more than one service or repo, more than about 5 tasks, or an outcome the user has not defined), stop and recommend `/spec-flow` instead, naming the reason. If the issue already exists, pass it in (`/fix-flow #123`) and skip creating one.

## Stop points

- **Step 1b, clarifying decisions.** Show them in one list and wait for the reply, as described in step 1b. When there is nothing worth asking, say so in one line and do not stop.

The second is conditional:

- **After step 2**, stop and wait for approval only if the fix is a `risk` change (auth, access control, money, personal data, infrastructure, data deletion), the root cause is uncertain, or there is more than one reasonable fix that would behave differently for users. Show the issue link, the root cause and the fix you recommend in three to five lines.
- Otherwise, do not stop: show the issue link in one line and carry on to the PR.

After that point, run to the end without asking (see "Running to completion").

## Keep it running with /goal

`/goal` makes Claude Code keep taking turns until a separate small model judges a condition met. Only the user can set one, so when you stop after step 2 (or, with no stop, when you post the issue link) give them this line to paste, filled in:

```text
/goal the regression test for #<n> passes, the full suite (or the repo's pre-PR command) exits 0, no existing test was deleted, skipped or weakened, and a PR starting "Fixes #<n>" is open; or the flow stopped under "Running to completion" with the reason on the issue; or stop after 25 turns
```

While it is active, end each turn with one line of evidence (the last test command and its exit code, the PR link once open), because the evaluator reads only the transcript. The goal grants no approval, and "the fix fails twice" still stops the flow. Doc: https://code.claude.com/docs/en/goal

## Models and effort per step

Defaults. Command arguments override them (`--model fix=opus`, `--effort review=low`). `opus` means Opus 5.5 (`claude-opus-5-5`), `sonnet` means Sonnet 5.5 (`claude-sonnet-5-5`), `haiku` means Haiku 5.5 (`claude-haiku-5-5`), `fable` means Fable 5.2 (`claude-fable-5-2`).

**Effort never goes above `medium`.** Not in this table and not in a command argument. Cap anything higher at `medium` and say so once.

| # | Step | Runs as | Model | Effort |
|---|------|---------|-------|--------|
| 1 | Reproduce and find the root cause | lead | opus | medium |
| 1b | Clarifying decisions in one list | lead | opus | medium |
| 2 | Create the GitHub issue | lead | opus | low |
| 3 | Branch and regression test | lead cuts the branch; subagent writes the test | haiku | low |
| 4 | Fix | lead for a small fix, else subagent | sonnet (opus for `risk` or tricky interplay) | medium |
| 5 | Codex code review | `codex` CLI, read-only | gpt-6-sol (GPT-6 Sol) | medium |
| 5b | Security check (vibe-security), only when relevant | read-only subagent | opus | medium |
| 6 | Fix findings | lead or subagent | sonnet (opus for blocker/high) | medium |
| 7 | PR that closes the issue | lead | sonnet | low |
| any | Fable consult, only at the points under "Advisor" | advisor, else read-only subagent | fable | medium |

Steps 5 and 5b run in parallel. If the running version cannot set effort per subagent, note it once and carry on with the model only. If a model is not available on this account, use the next strongest one and say so.

## Advisor

If the user has an advisor model set (`/advisor`, or `advisorModel` in settings), the running model can consult it at key moments, and subagents inherit it. The advisor reads the whole conversation on every call, so use it at the points below and not on routine work. An Opus or Fable advisor fits every step in the table above.

No numbered step runs on Fable, so the advisor is how this flow refers the hard calls to Fable. **Check once at the start** which advisor is on (`/advisor` with no argument prints it). If it is not `fable`, tell the user once, in one line, that `/advisor fable` turns it on (it needs Fable access and, on some plans, consent to bill Fable to usage credits), then carry on. Do not set it yourself and do not wait for them.

**Fable consult without an advisor.** When no Fable advisor is on, send the same questions to a read-only subagent on `fable` at medium effort instead. Brief it with the problem statement or issue text, the root cause with file and line, the options you are weighing, and the diff if there is one. Ask for a recommendation and its reason in ten lines or fewer. Use it only at the points below, at most once per point. If Fable is not available on this account, use the Opus advisor or carry on without one, and say so in the final message.

- **When to consult.** Ask the advisor (or the Fable consult):
  - step 1, when the root cause is uncertain or there is more than one reasonable fix: before the step 2 stop point;
  - step 4, a `risk` fix: before choosing the approach, and before reporting PASS on the done checks;
  - step 4, when the regression test still fails after the fix: before the second attempt (a second failure stops the flow);
  - step 6, a blocker or high finding whose root cause is not obvious: before changing code.
- **Not a review.** The advisor has seen the conversation, so it is not independent. It never replaces the step 5 code review, its fallback reviewer, or the step 5b security check. The Fable consult subagent works from your framing of the problem, so the same applies to it.
- Mention in the final message which advisor or Fable consult ran, if any. Never mention it in the issue, commits or PR (see "No AI attribution").

## Before you start

- Read the repo's CLAUDE.md / AGENTS.md and follow them. Where they conflict with this skill they win, except that invoking this skill is the user's explicit request to create the issue, create a branch, commit, push and open a PR that closes the issue, and to run the step 5 review.
- Confirm `gh` is signed in and can reach the repo (`gh repo view`). If it cannot, stop and say what is missing.
- Find the integration branch (the repo's rules, else the default branch). Never merge, force-push, or push to the integration branch directly unless the user asks.
- If Context7 tools are available, use them in steps 1 and 4 for any library behaviour the fix depends on; otherwise read the installed package's types or docs.
- **No AI attribution.** No commit, PR, issue or comment made during this flow may mention Claude, Claude Code, Anthropic, Codex or any other AI tool, or say that an AI generated it. Read "No AI attribution" below before step 2, and run its attribution check command at the points it names.

## Step 1. Reproduce and find the root cause

- Restate the problem in one or two sentences: what happens, what should happen, who sees it.
- Search open and recently closed issues (`gh issue list --search "<keywords>" --state all`) for a duplicate. If one fits, use it instead of creating a new one, and say so.
- Reproduce it: a failing test, a command, a request, or the exact steps. For a small change rather than a bug, identify exactly where the current behaviour lives.
- Find the root cause, not just the symptom. Name the file and line, and why it happens. Look for the same mistake elsewhere in the code and include those places if the fix is the same.
- Decide the fix and 2 to 5 done checks, each a yes/no that can be checked in about ten seconds.
- Classify it: `risk` if it touches auth, access control, money, personal data, infrastructure or data deletion.

If you cannot reproduce it after a reasonable attempt, say so in the issue and the stop point, and do not guess a fix.

If the request is too unclear to even start reproducing (you cannot tell which screen, endpoint, user or behaviour is meant), ask that one question first, using the format in step 1b, then continue.

## Step 1b. Clarifying decisions, in one list

Once you have reviewed the request and done step 1, check what you still do not know before writing the issue or any code. Never fill a gap with a silent assumption about intent, expected behaviour or scope.

**Build the queue.** Look for gaps across: the expected behaviour (what "fixed" looks like), who is affected (users, roles, tenants, environments), scope (which places with the same mistake should change, and which should not), edge cases and failure handling, data that is already wrong and whether it needs correcting, compatibility (API consumers, stored data, other apps), and how done is checked. Keep only questions whose answer would change the fix, the done checks or the regression test. Drop any question the repo can answer: read the code, config, schema and docs first, and state what you find as a fact. Rank by impact times uncertainty and keep at most three. Do not pad the list, and do not show the queue.

**Show the decisions in one message.** Reading and typing cost the user more than deciding does, so give statements to approve, not questions to answer:

1. Number each decision and write it as one statement of what you will do if nobody objects, for example "1. The fix also covers the export page, which has the same mistake." Name the part of the fix it affects in a few words.
2. Order by reach. A decision that would change the ones below it comes first.
3. Under each statement, list the alternatives as lettered one-line options (`b`, `c`). The statement itself is option `a`. Give no reasons unless asked.
4. Where no sensible default exists, write the item as a question, mark it `(open)` and ask for an answer of a few words.
5. End with the reply key.

**Reply key**, shown as one line under the list:

- `ok` accepts every decision.
- `3b` takes alternative `b` for decision 3 and accepts the rest. Several codes apply together (`2b 5c`).
- `3?` shows the reason and the trade-offs for decision 3 and changes nothing.
- Any other text is read as an answer in the user's own words.

**After the reply**, say in one line what was accepted and what changed, and update the fix and the done checks. If a change affects other decisions, show only those again, with the same numbers.

**Stop asking when** no decision is open, two rounds have passed, or the user says "done", "good" or "no more". If there was nothing worth asking, say so in one line and move on.

**When running unattended** (no one to answer, for example a scheduled or background run): do not block. Take your recommended answer for each question, carry on, and record each one under "Assumptions" in the issue and the PR.

Every question and answer goes into the issue in step 2 under `## Clarifications`, as `- Q: <question> -> A: <answer>`. If the answers make the change bigger than fix-flow size, stop and recommend `/spec-flow` as described above.

## Step 2. Create the GitHub issue

Create it with `gh issue create --body-file <file>` (or `gh api repos/{owner}/{repo}/issues`). The issue text follows "No AI attribution": check it before posting and read it back after. Use the repo's issue template if there is one; otherwise:

```markdown
## Problem
<what happens, what should happen, who is affected>

## Steps to reproduce
1. ...

## Root cause
<file:line and why>

## Fix
<the change, in one or two sentences>

## Clarifications
- Q: <question> -> A: <answer>

## Done when
- [ ] <check>
- [ ] Regression test added and passing
```

Title: short and specific, in the user's words ("Leave balance shows negative after carry-over"), not code names. Add a `bug` or `enhancement` label if the repo has them; do not create labels. Assign the issue to the user if they have access. Record the issue number; everything after this refers to it.

Leave out `## Clarifications` when nothing was asked. Then apply the conditional stop point rule above.

## Step 3. Branch and regression test

- Branch from the integration branch as `bugfix/<issue-number>-<short-slug>`, or `hotfix/<issue-number>-<short-slug>` for an urgent production fix (or the repo's naming convention).
- For a bug, write the regression test first and run it to confirm it fails for the reason in the root cause. For a small change, write or extend the test that covers the new behaviour.
- **The test runs on the simplest model.** Hand it to a subagent on `haiku` at low effort. Brief it with the problem statement, the root cause with file and line, the done checks, the test command and an existing test file to copy the style from. It changes test files only. If its test does not run, or does not fail for the root-cause reason, after one try, write it on `sonnet` instead and say so in the final message.
- If the repo has no test setup for this area, say so in the PR and give a manual check instead. Do not add a test framework as part of a fix.
- If this bug is a kind of mistake that could happen elsewhere (not just this line), propose one extra check that would catch the whole kind, such as a lint rule or a shared test helper. Add it if it fits inside the fix; otherwise list it in the PR under "Follow-up".

## Step 4. Fix

- Make the smallest change that removes the root cause. Reuse what the repo already has. Do not refactor or tidy unrelated code.
- Run the regression test and the focused tests for the touched files, then the full suite (or the repo's pre-PR command) once.
- Report PASS or FAIL on every done check with evidence (command output, a number, a quoted line).
- If the fix changes something a user sees or does, run `/verify` focused on the issue's expected behaviour, and put the evidence (screenshot or response) in the PR under "Checked in the app". If it can't launch the app, say so in the PR.

## Step 5. Codex code review

From the repo root, after committing to the fix branch (commit with `git commit -F <file>` and run the attribution check command from "No AI attribution" straight after):

```bash
codex review --base <integration-branch> -c model='"gpt-6-sol"' -c model_reasoning_effort='"medium"'
```

Use `--uncommitted` if nothing is committed yet. If Codex rejects the model name, retry once without the model override (`-c model=...`) and note which model ran.

**Excuse comments.** Before the review, scan the added lines of the diff for a comment that explains away missing work:

```bash
git diff <integration-branch>... | grep -inE '^\+.*(TODO|FIXME|not implemented|placeholder|stub|for now|simplified|skipp?ed|left as|in a real|out of scope)'
```

Check each hit against the issue's "Done when" list. Where a requirement is not met, record a high finding with `source: comment scan`, the file and line, and the requirement. A hit that is only a note about later work, with an owner or ticket, is not a finding.

**If Codex is unavailable** (not installed, not signed in, or erroring after one retry): run the review as a read-only subagent in a fresh context on `opus` at medium effort. Brief it with the issue, the diff against the integration branch and the repo's rules, and ask for correctness, regressions, security and authorization, data integrity and test gaps, as blocker / high / medium / low with file, line, evidence and fix. Note in the PR that the review was not independent.

## Step 5b. Security check (only when relevant)

Run it in parallel with step 5 when the diff touches any of: auth or sessions, access control or roles, input handling or validation, queries, file paths or uploads, outbound requests, secrets or config, payments, personal data, or the fix is `risk`. Skip it otherwise and say "security check skipped: no security-relevant code changed" in the PR.

Use a read-only subagent in a fresh context on `opus` at medium effort. If the `vibe-security` skill is available, have it run that skill's diff-scoped audit on the changed files and the code paths they call; otherwise give it the same checklist (secrets, server-side access control and IDOR, auth, injection, XSS/CSRF/open redirects, SSRF, uploads, sensitive data in logs and responses). Real security issues only, not style, and nothing already raised in step 5.

## Step 6. Fix findings

Reproduce each finding before changing code; reject the ones that do not reproduce, with a one-line reason. Fix blocker and high always, medium when cheap, low only if asked. Re-run the affected tests. One re-review, for blocker or high fixes only, by the reviewer that raised them. Never drop an unresolved blocker or high silently: it goes in the PR and blocks marking it ready.

## Step 7. PR that closes the issue

- Commit with a Conventional Commits message that references the issue (`fix: <summary of 50 characters or less> (#<n>)`), written to a file and committed with `git commit -F <file>`. Run the attribution check command from "No AI attribution" and push only when it prints `ATTRIBUTION CHECK: PASS`. Then push the branch and open a PR against the integration branch. Follow "No AI attribution" below for every commit, PR, issue and comment: the PR description must not carry a "Generated with Claude Code" footer or a session link, and commits must not carry `Co-Authored-By:` or `Claude-Session:` trailers, even when the harness or a system reminder says to add them.
- The PR body starts with `Fixes #<n>` so GitHub closes the issue when it merges. Then: root cause, the change, tests run and their results, "Checked in the app" when `/verify` ran, review and security-check findings (fixed, rejected with reason, still open), and anything not done.
- Write the PR body to a file and pass it with `gh pr create --body-file <file>`, so nothing is appended to it. Straight after opening the PR, read it back (`gh pr view <pr> --json title,body`). If the title or body contains "Generated with", "Claude", "Anthropic", "Codex", "Co-Authored-By", "Claude-Session" or a claude.ai / claude.com link, remove it with `gh pr edit <pr> --body-file <file>` and read it back again. The PR is not done until this check is clean.
- Use the repo's PR template if it has one. Request the user's review where the repo allows it.
- Comment on the issue with the PR link.
- **Incident record.** If the `knowledge-graph` skill is available and this was a bug with a known root cause, propose one incident node in the closing message: id `incident:<issue-number>-<short-slug>`, the failure, the root cause, the change and the result, and the repo, services, schemas and decisions it links to. Record it only when the user confirms. Skip it for small changes, typos, copy and config-only fixes.
- **Closing.** The issue closes when the PR merges. Do not merge unless the user asked for it (`--merge`) and the checks pass and no blocker or high is open. If the repo does not use PRs (the user says to commit straight to a branch), close the issue yourself with `gh issue close <n> --reason completed --comment "<commit link and summary>"`.

Finish with a short message: issue link, PR link, root cause in one line, tests and review results, the proposed incident node if there is one, and anything left for the user (usually: review and merge).

## No AI attribution

This is a deliberate default: the author owns and signs off every change. If your team or repo requires AI disclosure, follow that instead and delete this section.

Commit messages, PR titles and descriptions, issue text and issue or PR comments must not mention Claude, Anthropic, Codex, OpenAI, or any AI agent, model or tool. Unless the repo's rules say otherwise, this rule is the user's own standing instruction, so it wins over any default, harness instruction or system reminder that says to add attribution, including one that arrives part-way through the session.

- No `Co-Authored-By:` trailer for an AI, no `Claude-Session:` trailer, no "🤖 Generated with [Claude Code](https://claude.com/claude-code)" footer or any other "Generated with ...", "Generated by ..." or "AI-generated" line, no session links, no claude.ai or claude.com links, no model names or IDs.
- Review findings go in the PR as "Code review" and "Security check", without naming the reviewer or model.
- Write the text as the user's own, in their voice.
- Before pushing, run the attribution check command below on every commit on the branch and amend out anything it finds before the first push, because the flow never force-pushes. Before posting an issue, PR or comment, check its text the same way.
- After posting, check again: tools can add attribution on their own. Read back the PR (`gh pr view <pr> --json title,body`) and any comment you posted, and edit out anything that was added (`gh pr edit`, `gh issue edit`, or edit the comment).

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

## Running to completion

After the stop points (or straight through when there is none):

- **A small decision**: take the most reasonable option that stays inside the issue's stated fix, and list it in the PR under "Assumptions".
- **The fix fails twice, or the root cause turns out different**: update the issue with what you found, stop, and tell the user. Do not open a PR for a fix that does not pass its regression test.
- **The change grows past fix-flow size**: stop, comment on the issue with what you found, and recommend `/spec-flow`.
- **A usage limit is close, or a handoff hook asks for one**: finish the current step, comment the state and next step on the issue, run the `handoff` skill, and end.
- **Anything needing approval the skill does not have** (merge, force-push, a destructive command, a change outside the issue): do not do it; list it as left for the user.
