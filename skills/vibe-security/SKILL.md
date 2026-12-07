---
name: vibe-security
description: Audits codebases for common security vulnerabilities that AI coding assistants introduce in "vibe-coded" applications. Checks for exposed API keys, broken access control (Supabase RLS, Firebase rules), missing auth validation, client-side trust issues, insecure payment flows, and more. Use this skill whenever the user asks about security, wants a code review, mentions "vibe coding", or when you're writing or reviewing code that handles authentication, payments, database access, API keys, secrets, or user data — even if they don't explicitly mention security. Also trigger when the user says things like "is this safe?", "check my code", "audit this", "review for vulnerabilities", or "can someone hack this?".
license: MIT
metadata:
  author: Chris Raroque (original, MIT); adapted, with the web-app guide from BehiSecc/VibeSec-Skill (Apache-2.0)
  version: "1.2"
model: opus
effort: high
---

Audit code for security vulnerabilities commonly introduced by AI code generation. These issues are prevalent in "vibe-coded" apps — projects built rapidly with AI assistance where security fundamentals get skipped.

AI assistants consistently get these patterns wrong, leading to real breaches, stolen API keys, and drained billing accounts. This skill exists to catch those mistakes before they ship.


## The Core Principle

Never trust the client. Every price, user ID, role, subscription status, feature flag, and rate limit counter must be validated or enforced server-side. If it exists only in the browser, mobile bundle, or request body, an attacker controls it.


## Audit Process

Examine the codebase systematically. For each step, load the relevant reference file only if the codebase uses that technology or pattern. Skip steps that aren't relevant.

For a whole-codebase audit, run these steps through **Full-audit mode** below (map, hunt, disprove). For a quick look at one file or area, run them directly.

1. **Secrets & Environment Variables** — Scan for hardcoded API keys, tokens, or credentials. Check for secrets exposed via client-side env var prefixes (`NEXT_PUBLIC_`, `VITE_`, `EXPO_PUBLIC_`). Verify `.env` is in `.gitignore`. See `references/secrets-and-env.md`.

2. **Database Access Control** — Check Supabase RLS policies, Firebase Security Rules, or Convex auth guards. This is the #1 source of critical vulnerabilities in vibe-coded apps. See `references/database-security.md`.

3. **Authentication & Authorization** — Validate JWT handling, middleware auth, Server Action protection, and session management. See `references/authentication.md`.

4. **Rate Limiting & Abuse Prevention** — Ensure auth endpoints, AI calls, and expensive operations have rate limits. Verify rate limit counters can't be tampered with. See `references/rate-limiting.md`.

5. **Payment Security** — Check for client-side price manipulation, webhook signature verification, and subscription status validation. See `references/payments.md`.

6. **Mobile Security** — Verify secure token storage, API key protection via backend proxy, and deep link validation. See `references/mobile.md`.

7. **AI / LLM Integration** — Check for exposed AI API keys, missing usage caps, prompt injection vectors, and unsafe output rendering. See `references/ai-integration.md`.

8. **Deployment Configuration** — Verify production settings, security headers, source map exposure, and environment separation. See `references/deployment.md`.

9. **Data Access & Input Validation** — Check for SQL injection, ORM misuse, and missing input validation. See `references/data-access.md`.

10. **Web Application Attack Surface** — Object-level access (IDOR), mass assignment, XSS, CSRF, open redirects, SSRF, file uploads, XXE, path traversal, JWT handling and security headers. See `references/web-app-secure-coding.md`.

If doing a partial review or generating code in a specific area, load only the relevant reference files.


## Core Instructions

- Report only genuine security issues. Do not nitpick style or non-security concerns.
- When multiple issues exist, prioritize by exploitability and real-world impact.
- If the codebase doesn't use a particular technology (e.g., no Supabase), skip that section entirely.
- When generating new code, consult the relevant reference files proactively to avoid introducing vulnerabilities in the first place.
- If you find a critical issue (exposed secrets, disabled RLS, auth bypass), flag it immediately at the top of your response — don't bury it in a long list.


## Output Format

Organize findings by severity: **Critical** → **High** → **Medium** → **Low**.

For each issue:
1. State the file and relevant line(s).
2. Name the vulnerability.
3. Explain what an attacker could do (concrete impact, not abstract risk).
4. Show a before/after code fix.

Skip areas with no issues. End with a prioritized summary.

### Example Output

#### Critical

**`lib/supabase.ts:3` — Supabase `service_role` key exposed in client bundle**

The `service_role` key bypasses all Row-Level Security. Anyone can extract it from the browser bundle and read, modify, or delete every row in your database.

```typescript
// Before
const supabase = createClient(url, process.env.NEXT_PUBLIC_SUPABASE_SERVICE_KEY!)

// After — use the anon key client-side; service_role belongs only in server-side code
const supabase = createClient(url, process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!)
```

#### High

**`app/api/checkout/route.ts:15` — Price taken from client request body**

An attacker can set any price (including $0.01) by modifying the request. Prices must be looked up server-side.

```typescript
// Before
const session = await stripe.checkout.sessions.create({
  line_items: [{ price_data: { unit_amount: req.body.price } }]
})

// After — look up the price server-side
const product = await db.products.findUnique({ where: { id: req.body.productId } })
const session = await stripe.checkout.sessions.create({
  line_items: [{ price: product.stripePriceId }]
})
```

### Summary

1. **Service role key exposed (Critical):** Anyone can bypass all database security. Rotate the key immediately and move it to server-side only.
2. **Client-controlled pricing (High):** Attackers can purchase at any price. Use server-side price lookup.


## When Generating Code

These rules also apply proactively. Before writing code that touches auth, payments, database access, API keys, or user data, consult the relevant reference file to avoid introducing the vulnerability in the first place. Prevention is better than detection.


## References

- `references/secrets-and-env.md` — API keys, tokens, environment variable configuration, and `.gitignore` rules.
- `references/database-security.md` — Supabase RLS, Firebase Security Rules, and Convex auth patterns.
- `references/authentication.md` — JWT verification, middleware, Server Actions, and session management.
- `references/rate-limiting.md` — Rate limiting strategies and abuse prevention.
- `references/payments.md` — Stripe security, webhook verification, and price validation.
- `references/mobile.md` — React Native and Expo security: secure storage, API proxy, deep links.
- `references/ai-integration.md` — LLM API key protection, usage caps, prompt injection, and output sanitization.
- `references/deployment.md` — Production configuration, security headers, and environment separation.
- `references/data-access.md` — SQL injection prevention, ORM safety, and input validation.
- `references/web-app-secure-coding.md` — IDOR, mass assignment, XSS, CSRF, open redirect, SSRF, file upload, XXE, path traversal, JWT and security headers (from the vibesec guide).


## Full-audit mode (whole codebase)

Use this when asked to audit a whole repo or app, not a diff. It follows the method in Cloudflare's security-audit skill: whoever finds an issue never gets to confirm it.

1. **Map.** One read-only subagent maps the app before anyone hunts: entry points (routes, API handlers, server actions, webhooks, queues, scheduled jobs, CLI), trust boundaries (browser to server, service to service, tenant to tenant), roles, where data is stored and which outbound calls are made. It writes `.ai/security-audit/map.md` and a coverage list `.ai/security-audit/coverage.md`: one row per entry point or area, with the audit steps that apply to it.
2. **Hunt.** Start read-only hunter subagents in parallel, at most 4 at once, each with one audit step (or one attack class from `references/web-app-secure-coding.md`) and its reference file. Each hunter covers every coverage row its step applies to, marks the rows it checked, and returns candidate findings: file and line, the vulnerability, the attack path from entry point to impact, and what would prove it. Hunters do not rate severity.
3. **Disprove.** Each candidate goes to a fresh subagent that did not find it and is told to prove it wrong: look for the guard, validation, middleware, framework default, RLS policy or config that blocks the attack path. It returns one verdict:
   - **confirmed**: the full path from entry point to impact is traced in the code, and nothing blocks it;
   - **needs validation**: one named fact is still open (for example a runtime config value, or behaviour that needs the app running), with what would settle it;
   - **rejected**: the reason, with file and line of what blocks it.
   Merge duplicates before this step, so each issue is disproved once.
4. **Report.** Rate severity for confirmed findings only, and report them in the Output Format below. List needs-validation items after them, each with its open fact, and no severity. Give rejected candidates as a count, with one line each only if the user asks. End with the coverage: rows checked, rows not checked and why.

Rules for this mode:

- **Do not run the target's code** (builds, tests, scripts, the app) to prove a finding unless Claude Code's sandbox is on with network off. Native Windows has no sandbox (WSL2 only), so on Windows leave such leads as needs validation.
- **Runs add up.** Keep `.ai/security-audit/` between runs. A repeat run reads the last map, coverage and findings, re-checks code that changed since, and hunts the rows with the fewest checks. Cloudflare reports that one run found about half of what repeated runs found, so offer a second run for a large or high-risk codebase.
- Do not edit the code. Fixes come after the user picks them.
- Ask before writing `.ai/security-audit/` into a repo that does not ignore `.ai/`.


## Diff-scoped mode (used by spec-flow and code reviews)

When asked to check a change rather than a whole codebase (for example spec-flow step 7b):

- Scope: the changed files against the integration branch, plus the code paths they call into (guards, data access, outbound calls). Load only the reference files relevant to that code.
- Read the repo's own rules first (CLAUDE.md, access-control docs): a repo-specific rule such as "guards must use the server-side helper" is part of the check.
- Do not repeat findings already listed in the review document's code-review section unless you have new evidence.
- Do not edit files. Append results to the review document the caller names, under `## Security check (vibe-security)`, with the model used and the date. Map severities to the review contract: Critical → `blocker`, High → `high`, Medium → `medium`, Low → `low`. Each finding keeps file and line, the vulnerability, what an attacker could do, and the fix.
- Before a Critical or High finding goes into the document, give it to a fresh read-only subagent to disprove (as in Full-audit mode, step 3). Keep it only if confirmed. A needs-validation result goes in as `medium` with the open fact named. Drop rejected ones, and give their count.
- If nothing is found, write that, and list the areas checked so the reader can see the coverage.
