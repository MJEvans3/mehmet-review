---
name: deep-review
description: "Comprehensive periodic codebase review combining architecture analysis, code quality (350+ rules + 280+ checks), security scanning (semgrep + insecure defaults + OWASP specialist), dependency health (supply chain + npm audit + outdated), differential review, 8-agent PR review (incl. security-reviewer and pattern-check), and 4-specialist hierarchical review — all in one command. Use periodically (weekly/bi-weekly), before releases, after major refactors, or when you want the most thorough possible review of the entire codebase. Subsumes /audit, /deps-check, and /full-review into a single deep pass. Triggers on: 'deep review', 'comprehensive review', 'periodic review', 'review everything', 'full codebase review', 'pre-release review', 'health check', 'review the whole project'."
argument-hint: "[--full] [--skip-deps] [--skip-security] [path-or-scope]"
---

# Comprehensive Deep Review

Periodic "catch everything" review that combines architecture, code quality, security, and dependency health into one orchestrated pass. This exists because incremental PR reviews miss cross-cutting concerns — design rot, accumulated tech debt, architectural drift, and dependency risks only become visible at the codebase level.

## Execution contract (read before running)

This command has four mandatory stages that execute in order:

1. **Wave 1** — Independent scans (architecture, code-quality, semgrep, insecure-defaults, deps), run in parallel
2. **Wave 2** — Multi-perspective review (diff-review + 8-agent parallel batch + hierarchical if available)
3. **Wave 2.5** — **Fresh-context deep verification** ← **THIS IS NON-OPTIONAL** unless there are zero Critical/Important findings
4. **Wave 3** — Synthesis + remediation plan

**You MUST reach Wave 2.5 before synthesizing.** Do not skip it because "findings look solid," "time is running low," or "agents agreed." Every skipped verification pass ships false positives to the user. The Wave 2.5 agent is expected to take 8–20 minutes, consume 80k–200k tokens, and make 30–80 tool calls. Those are floors — treat lower numbers as a signal you cut corners, not as efficiency.

If you find yourself about to write the Wave 3 synthesis report without having launched Wave 2.5, STOP and launch it first.

## Step 0: Detect Environment (MANDATORY)

Read `~/.claude/cache/env-detect.json`:
```json
{"type": "LOCAL"|"CLOUD", "tools": {"gh": bool, "npm": bool, "npx": bool, "semgrep": bool}}
```
If missing: `which gh 2>/dev/null && echo "LOCAL" || echo "CLOUD"`

**LOCAL:** Use CLI tools directly.
**CLOUD:** Use MCP tools. Semgrep and npm may be unavailable — adapt and note in report.

## Wave 1: Independent Scans (run ALL in parallel)

These scans are independent of each other. Launch every available scan simultaneously as background agents to maximize throughput. Each scan covers a domain the others don't — that's why we run all of them rather than picking one "best" tool.

### Scan A — Architecture & Design Principles *(pragmatic-clean-code-reviewer)*

Apply the pragmatic-clean-code-reviewer skill at **L4 (Infra level)** — skip the questionnaire and set directly:
- D2 (Internal team), R3 (Careful), S2 (Active development)

This catches design rot that line-level review tools miss: SOLID violations, coupling creep, abstraction boundary erosion, error handling inconsistency, DRY/KISS/YAGNI violations.

Scope: `src/`, `app/` directories. Exclude `node_modules/`, `.expo/`, `__tests__/`.

The skill references rules with citations (CC-##, CA-##, PP-##) — preserve these in findings for traceability.

### Scan B — Structured Code Quality Checks *(code-review skill, 280+ checks)*

Apply the code-review skill in **branch review mode** (vs main) with full checklist:
- Logic & correctness (null handling, async issues, race conditions, edge cases)
- Performance (N+1 patterns, unnecessary re-renders, memory leaks, bundle size)
- Security (OWASP Top 10 — this overlaps with Scan C intentionally for coverage)
- Code smells and maintainability

Use confidence scoring — only surface findings at confidence >= 70.

Scope: `src/`, `app/` directories.

### Scan C — Static Security Analysis *(semgrep)* — skip if `--skip-security`

Run `/semgrep` in "important only" mode (high-confidence security vulnerabilities).
If `--full` was passed, use "run all" mode instead (full ruleset including quality rules).

Focus: `src/`, `app/`, `supabase/functions/`
Exclude: `node_modules/`, `.expo/`, `android/`, `ios/`, `__tests__/`

If CLOUD and semgrep unavailable, note in report: "Semgrep skipped — run locally for static analysis."

### Scan D — Insecure Defaults — skip if `--skip-security`

Run `/insecure-defaults` to detect:
- Hardcoded secrets or credentials
- Fail-open authentication patterns
- Permissive CORS or security headers
- Weak cryptographic defaults
- Environment variables with insecure fallbacks

### Scan E — Supply Chain + Dependency Health — skip if `--skip-deps`

Run these together:
1. `/supply-chain-risk-auditor` — maintainer risk, abandonment, typosquatting
2. **LOCAL:** `npm outdated` — available updates
3. **LOCAL:** `npm audit` — known vulnerabilities

**CLOUD adaptation:** Read `package.json` and `package-lock.json` directly. Skip npm commands; note limitation in report.

Pinned packages — do NOT flag as outdated unless a security vulnerability exists in the pinned version:

| Package | Pin | Reason |
|---|---|---|
| expo | ~54.0.33 | SDK compatibility |
| react-native-screens | ~4.16.0 | Expo SDK 54 requirement |
| react-native-reanimated | ~4.1.1 | Expo SDK 54 requirement |
| react-native-worklets | 0.5.1 | Reanimated 4 compatibility |
| tailwindcss | ^3 | NativeWind v4 requires TW3 |

## Wave 2: Multi-Perspective Review (run ALL in parallel)

Launch after Wave 1 completes. These review passes benefit from Wave 1's findings as context — mention any critical Wave 1 findings when briefing these agents so they can investigate related areas.

### Review A — Security-Focused Diff Review

Run `/diff-review` against the full branch diff (`git diff main...HEAD`). If on main with no branch diff, use the full working tree.

### Review B — 8-Agent Comprehensive Review

Run `/review-pr` which spawns 6 specialist agents in parallel, **plus** a 7th `review:security-reviewer` agent and an 8th `pattern-check` agent launched in the same parallel batch (parity with `/full-review`):
1. **code-reviewer** — bugs, logic errors, convention adherence
2. **code-simplifier** — clarity and maintainability
3. **comment-analyzer** — comment accuracy, potential rot
4. **pr-test-analyzer** — test coverage gaps and edge cases
5. **type-design-analyzer** — type encapsulation, invariant quality
6. **silent-failure-hunter** — swallowed errors, bad fallbacks, empty catches
7. **security-reviewer** *(`review:security-reviewer` agent)* — OWASP Top 10, auth/access control audit, input validation, cryptographic review. Complements Scan C (semgrep static analysis) with adversarial reasoning about the new code.
8. **pattern-check** *(`pattern-check` agent)* — reuse gaps, convention drift, pattern mismatches vs. sibling modules. Uses Serena + LSP (with graceful fallback to Serena pattern search, then Grep-only). Reads and appends to repo-local `.pattern-check/learned.md` so each run starts smarter. Scope it to the branch diff (or working tree if on main).

### Review C — Hierarchical Multi-Specialist Review *(dotclaude)* — if available

If `/review:hierarchical` is available, run it. This deploys 4 specialist agents:
1. **code-reviewer** — correctness and standards
2. **security-reviewer** — vulnerability detection
3. **tech-lead-reviewer** — architecture, design patterns, system impact
4. **UX-reviewer** — user experience and interface consistency

If the dotclaude review plugin is not installed, skip this step and note in the report:
"Hierarchical multi-specialist review skipped — install via: `/plugin marketplace add FradSer/dotclaude` then `/plugin install review@frad-dotclaude`"

## Wave 2.5: Deep Verification (fresh-context agent) — **MANDATORY**

**This stage is NOT optional.** Running `/deep-review` without this stage produces a report full of false positives and shallow claims. You are explicitly forbidden from skipping, compressing, or deferring this stage except in the single case defined below.

**Why this exists:** Wave 1 and Wave 2 agents operate independently and optimize for coverage (breadth). Each agent tries to find issues in its domain, creating pressure to report *something*. Security reviewers reason adversarially, producing theoretical attack chains. Architecture reviewers flag violations that may be intentional trade-offs. Without a deep verification pass, you will present the user a report containing ~30-50% false positives and miss the root-cause insights that only come from tracing execution paths the specialists didn't follow.

### When to run

After Wave 1 + Wave 2 complete, collect ALL findings rated Critical or Important across all agents. **You MUST launch the verification agent immediately after Wave 2.** The only permitted skip condition is: **zero Critical/Important findings exist** — in which case you still state explicitly in the report "Verification skipped: 0 Critical/Important findings".

**Red flags that mean you're about to incorrectly skip this stage:**
- "The findings look solid, no need to verify" — every pass says this; verify anyway
- "Time is running low, I'll synthesize now" — the time was budgeted for this stage
- "The user is waiting" — they're waiting for a reliable report, not a fast one
- "Two agents agreed, must be real" — two agents agreeing can both be wrong; verify anyway
- "I already read the code" — you read it through the agent's framing; fresh-context reading is different

### Effort expectations

This stage is **the single most expensive stage of the entire command** by design.

- **Wall-clock budget:** plan for 8–20 minutes per run depending on finding count. If you complete verification in under 5 minutes with 5+ findings, you did not do the work — restart with deeper reading.
- **Token budget:** expect 80k–200k tokens consumed by this single agent. Low token usage is a signal of shallow work, not efficiency.
- **Tool-call budget:** expect 30–80 tool calls (Read, Grep, Bash for git log). A run with <15 tool calls has not traced enough.

These are floors, not ceilings. Going deeper is correct.

### How to run

Launch a **single fresh-context verification agent** (general-purpose Agent) with the prompt below. Do **not** tell the agent which findings you think are real or false positives — that biases it.

> You are a senior code verification agent performing the deepest possible analysis. Your job is to verify every review finding against the actual codebase AND to find issues the review agents missed by tracing execution paths they didn't follow.
>
> **This is the most rigorous stage of a multi-stage review.** Upstream agents produced breadth; you produce depth. A superficial pass defeats the entire purpose of this review. Take the time. The user wants a correct report, not a fast one.
>
> **Do NOT trust the review agents' conclusions** — verify everything by reading the actual code. Do NOT take file:line references at face value — confirm they still point to the claimed code.
>
> ## Findings to verify
> [List each Critical and Important finding with: the claim, the file:line, which agent(s) reported it, and the multi-tool agreement count]
>
> ## Minimum per-finding work requirement (NON-NEGOTIABLE)
>
> For EVERY finding in the list above, you must do ALL of the following. A finding without all of these completed is an unverified finding — do not include it in your verdict table, go back and do the work:
>
> 1. **Read the actual code** at the referenced file — open a window of **at least 100 lines** around the claimed line (50 before, 50 after). If the function is longer, read the whole function plus both caller sites.
> 2. **Trace the execution path at minimum 2 call levels deep** in BOTH directions:
>    - **Callees:** for every function the claimed code calls, read that function's body
>    - **Callers:** grep for every call site of the claimed function and read enough of each caller to know the pre-conditions they guarantee
> 3. **Check all consumers** — if the finding claims "X will crash" / "X leaks" / "X is wrong", grep for every consumer of X (not just the flagged one). For each consumer, note whether it guards against the claimed failure mode. A minimum of **3 grep queries** per finding.
> 4. **Check git history** — `git log --oneline -10 <file>` and `git log -p -S '<claimed identifier>' -- <file>` to see if the code was recently changed or has been stable. Was the flagged behavior deliberately introduced? Is it pre-existing and therefore not a PR regression?
> 5. **Construct the concrete failure scenario** — describe the exact sequence of events (user action → HTTP request → function call → state → failure) that would make this finding fire. If you cannot construct a concrete scenario from the actual codebase (not a hypothetical), the finding is likely DISMISSED.
> 6. **Domain-specific checks:**
>    - **Security claims:** Can the attacker actually control the input? Trace from the HTTP/auth boundary to the vulnerable code. Is there middleware, validation, or an allowlist between them?
>    - **Race conditions:** What are the actual thread/request interleavings? Is there a lock, UNIQUE constraint, optimistic lock, or framework guarantee (e.g., single-threaded event loop, React batching) that prevents the race?
>    - **Performance claims:** What is the realistic data size at 1 month / 6 months / 1 year of production usage? Is this a hot path (per-request) or cold path (once per deploy)? Run a grep to find the call frequency.
>    - **State machine / transition claims:** Read the state enum, the transition table/handlers, and the actual enforcement point. Trace a real transition path end-to-end.
> 7. **Give a verdict** with concrete evidence:
>    - **CONFIRMED** — real issue, keep severity. Provide the concrete failure scenario (step-by-step, not hypothetical).
>    - **DOWNGRADED** — real but less severe than claimed. Explain precisely why (e.g., guard at file:line, cold path with 0.01%/yr frequency, pre-existing per git log, user cannot control input).
>    - **DISMISSED** — false positive or purely theoretical. Explain precisely what the agent got wrong (e.g., "agent did not notice the `require` check at file:line that makes this unreachable").
>
> Every verdict cites **both** the finding's file:line AND at least one additional file:line proving your verdict (the guard, the git commit, the consumer's precondition, etc.). No verdict is valid without this second citation.
>
> ## Then: find what the agents MISSED (equally mandatory)
>
> Verification is half the job. Depth analysis is the other half. The review agents optimized for breadth — you optimize for depth. For each CONFIRMED Critical/Important finding, and for the top 2 most complex files in the diff, investigate:
>
> - **Interaction effects** between the finding and other recent changes (read `git log --oneline <file>` for context)
> - **Adjacent code paths** with the same bug pattern — if one call site has the bug, grep for all call sites; if one state transition is wrong, check every transition in the enum
> - **Downstream effects** — if this bug fires, what cascading failures happen? What does the caller do with the exception / bad return value?
> - **Upstream causes** — is there a structural root cause (missing transaction envelope, missing validation layer, wrong dispatch order) that would fix multiple findings at once? This is the highest-value output of the whole review — explicitly hunt for it.
> - **Concurrency patterns nearby** — any claim-then-act sequence, check-then-use sequence, read-modify-write sequence in the diff? Each is a potential race.
>
> Expect to produce 2–5 NEW findings per review. A review that produces zero NEW findings is unusual and should be explicitly explained ("diff is small and simple" / "findings were comprehensive").
>
> Mark new findings as **NEW** with severity and full evidence (same standard as verification citations). New findings from depth analysis should typically have **higher** confidence than the original scan findings because you traced the full execution path.
>
> ## Output format (use exactly this structure)
>
> ### Work performed
> - Files read in full: <N>
> - Files read in part: <N>
> - Grep queries run: <N>
> - Git log queries run: <N>
> - Tool calls total: <N>
>
> ### Verdict Table
> | # | Finding | Source Agent(s) | Claimed Severity | Verdict | Primary Evidence (file:line) | Verdict Evidence (file:line) |
> |---|---------|----------------|-----------------|---------|-----------------------------|------------------------------|
>
> ### New Findings (from depth analysis)
> | # | Finding | Severity | File:Line | Concrete Scenario | Evidence |
> |---|---------|----------|-----------|-------------------|----------|
>
> ### Dismissed Findings (explain precisely)
> - [finding] — [what the agent got wrong, with citation to the thing they missed]
>
> ### Root Cause Analysis
> If multiple findings share a structural root cause, name it here and list which findings collapse into it. The remediation plan should fix the root, not the symptoms. If no such pattern exists, say so explicitly: "No shared root cause across findings."
>
> ### Depth audit
> Confirm you met the minimum work requirement:
> - [ ] Read ≥100 lines of context for every finding
> - [ ] Traced callers and callees for every finding
> - [ ] Ran ≥3 grep queries per finding
> - [ ] Checked git history for every finding
> - [ ] Constructed a concrete scenario for every CONFIRMED/DOWNGRADED finding
> - [ ] Produced ≥2 NEW findings OR explicitly justified why zero was appropriate
>
> If any checkbox is unchecked, do not return yet — go back and finish. The user's time is worth more than your completion.

### Processing verification results

Update the findings list for Wave 3 synthesis:
- **CONFIRMED** findings keep their severity
- **DOWNGRADED** findings move to the lower severity category
- **DISMISSED** findings are removed entirely (mention in a "Dismissed" section in the report)
- **NEW** findings are added at their assessed severity
- Note the verification verdict next to each finding in the final report for transparency

## Wave 3: Synthesis

This is the most important wave. Raw findings are noise — synthesis is signal.

### 3a. Deduplicate

Multiple tools will flag the same issue (by design — overlapping coverage catches more). Deduplicate by:
1. Group findings referencing the same file:line range (within 5 lines)
2. Keep the most specific and actionable version
3. Use the highest severity any tool assigned
4. Note agreement — findings flagged by 2+ tools get a confidence boost
5. Discard clear false positives (e.g., intentional patterns documented in CLAUDE.md)

### 3b. Unified Report

```
## Deep Review Report

### Environment
- Local/Cloud: [LOCAL or CLOUD]
- Tools: semgrep [Y/N], npm [Y/N], dotclaude [Y/N]
- Scope: [full codebase or specified path]
- Date: [YYYY-MM-DD]
- Flags: [--full, --skip-deps, --skip-security if used]

### Executive Summary
- Total unique findings: X (after dedup)
- Critical: X | Important: X | Suggestions: X
- Architecture health: [good / needs attention / concerning]
- Security posture: [clean / minor issues / action required]
- Dependency health: [healthy / updates available / vulnerabilities found]

---

### Critical (fix before next release)
N. **[file:line]** — [description] *(source: [tool(s)], confidence: [H/M])*

### Important (fix soon — design rot or risk accumulating)
N. **[file:line]** — [description] *(source: [tool(s)])*

### Suggestions (improve when convenient)
N. **[file:line]** — [description] *(source: [tool(s)])*

---

### Architecture Assessment
*(from pragmatic L4 + dotclaude tech-lead + code-review)*
- SOLID violations
- Coupling / cohesion concerns
- Abstraction boundary drift
- Design pattern consistency

### Security Findings
*(from semgrep + insecure-defaults + diff-review + dotclaude security-reviewer)*
- Vulnerabilities
- Insecure defaults
- Auth/CORS issues

### Dependency Health
*(from supply-chain + npm outdated + npm audit)*
- Known vulnerabilities (with fix commands)
- Supply chain risks
- Available updates (grouped: security patches / minor / major)
- Pinned package status

### Code Quality
*(from anthroos 280+ checks + pr-review-toolkit agents)*
- Logic issues / edge cases
- Performance concerns
- Code smells
- Maintainability

### Pattern & Reuse Findings
*(from pattern-check)*
- REUSE gaps — existing helpers/utilities the diff missed
- CONVENTION drift — naming, layering, placement vs. sibling modules
- PATTERN mismatches — how 2-3 sibling modules solve this differently
- Any new entries appended to `.pattern-check/learned.md` this run

### Test Coverage
*(from pr-test-analyzer)*
- Coverage gaps
- Missing edge case tests
- Untested functionality
```

If there are zero findings in any section, say so — don't manufacture issues. An empty section is a positive signal.

## Wave 4: Remediation Plan

After the report, produce a single actionable plan. The user should be able to say "go" and you execute everything.

```
## Remediation Plan

### Must fix (Critical)
1. **[file:line]** — [what you'll change and why] *(found by: [tools])*
...

### Should fix (Important)
N. **[file:line]** — [what you'll change and why] *(found by: [tools])*
...

### Recommended (Suggestions worth doing)
N. **[file:line]** — [what you'll change and why]
...

### Won't fix
- [item] — [reason: false positive, intentional, out of scope, etc.]

### Dependency actions
- `npm audit fix` — [what it fixes, breaking or not]
- `npm update <pkg>` — [for each safe update]
- [manual steps for major updates]

### Tests to add
- [test description] → [test file]

Say **"fix all"** to apply everything, **"fix critical only"**, or specify numbers to skip.
```

### Rules for the plan
- Every code fix references exact file:line
- Group fixes by file to minimize context switching
- Separate automated fixes (code changes, npm commands) from manual verification (dashboard checks, config)
- For dependency fixes, state whether breaking or non-breaking
- For config changes, note if redeploy is required
- Never include identified false positives
- On CLOUD, note which fixes require local execution

### After approval
1. Run npm commands first (npm audit fix, npm update, etc.)
2. Apply code changes grouped by file
3. Run `npx jest --no-coverage` (LOCAL only) to verify
4. Present summary of what changed + remaining manual steps

## Project Context

React Native / Expo SDK 54 / NativeWind project. Common issues to watch:
- `className` on Reanimated `Animated.View` — must use `style` prop
- `SafeAreaView` from `react-native` → use `react-native-safe-area-context`
- `crypto.randomUUID()` → `uuid()` from `src/utils/uuid.ts` (Hermes lacks it)
- Arrays in expo-router params → `JSON.stringify()` / `JSON.parse()`
- MMKV keys not cleaned in `clearUserData()`
- `npm:` imports in Edge Functions → `jsr:@supabase/supabase-js@2` (Deno 2)
- Supabase Edge Functions run in Deno — `crypto.randomUUID()` is valid there
- MMKV storage is encrypted — secrets stored there are acceptable
- `.env.local` is gitignored — check that secrets aren't in committed files
