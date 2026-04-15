---
name: deep-review
description: "Comprehensive periodic codebase review combining architecture analysis, code quality (350+ rules + 280+ checks), security scanning (semgrep + insecure defaults + OWASP specialist), dependency health (supply chain + npm audit + outdated), differential review, 8-agent PR review (incl. security-reviewer and pattern-check), and 4-specialist hierarchical review — all in one command. Use periodically (weekly/bi-weekly), before releases, after major refactors, or when you want the most thorough possible review of the entire codebase. Subsumes /audit, /deps-check, and /full-review into a single deep pass. Triggers on: 'deep review', 'comprehensive review', 'periodic review', 'review everything', 'full codebase review', 'pre-release review', 'health check', 'review the whole project'."
argument-hint: "[--full] [--skip-deps] [--skip-security] [path-or-scope]"
---

# Comprehensive Deep Review

Periodic "catch everything" review that combines architecture, code quality, security, and dependency health into one orchestrated pass. This exists because incremental PR reviews miss cross-cutting concerns — design rot, accumulated tech debt, architectural drift, and dependency risks only become visible at the codebase level.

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

## Wave 2.5: Deep Verification (fresh-context agent)

**Why this exists:** Wave 1 and Wave 2 agents operate independently and optimize for coverage (breadth). Each agent tries to find issues in its domain, creating pressure to report *something*. Security reviewers reason adversarially, producing theoretical attack chains. Architecture reviewers flag violations that may be intentional trade-offs. The verification agent has fresh context, reads actual code deeply, and applies practical judgment — catching false positives before they waste developer time while also finding issues the specialists missed by going deeper into specific code paths.

### When to run

After Wave 1 + Wave 2 complete, collect ALL findings rated Critical or Important across all agents. If there are **zero** Critical/Important findings, skip to Wave 3.

### How to run

Launch a **single fresh-context verification agent** (general-purpose Agent) with this prompt structure:

> You are a senior code verification agent performing the deepest possible analysis. Your job is to verify every review finding against the actual codebase AND to find issues the review agents missed by tracing execution paths they didn't follow. Do NOT trust the review agents' conclusions — verify everything by reading the actual code.
>
> ## Findings to verify
> [List each Critical and Important finding with: the claim, the file:line, which agent(s) reported it, and the multi-tool agreement count]
>
> ## For each finding, you MUST:
> 1. **Read the actual code** at the referenced file and line — not just the line, but 50+ lines of surrounding context
> 2. **Trace the execution path** — what actually happens at runtime? Follow function calls 2-3 levels deep. Check callers and callees.
> 3. **Check all consumers** — if the finding claims "X will crash", grep for every consumer of X and verify whether they guard against the claimed condition
> 4. **Check if pre-existing** — `git log --oneline -5 <file>` to see if the code was recently changed or has been stable
> 5. **For security claims**: Can the attacker actually control the input? What is the realistic attack path? Trace from the HTTP boundary to the vulnerable code.
> 6. **For race condition claims**: What are the actual interleavings? Is there a React batching or event loop guarantee that prevents the race?
> 7. **For performance claims**: What is the actual data size at 1 month, 6 months, 1 year of usage? Is the O(n) claim on a hot path or a cold path?
> 8. **Give a verdict**:
>    - **CONFIRMED** — real issue, keep severity. Provide the concrete scenario.
>    - **DOWNGRADED** — real but less severe than claimed. Explain why (e.g., guard exists, cold path only, pre-existing).
>    - **DISMISSED** — false positive or purely theoretical. Explain what the agents got wrong.
>
> ## Then: find what the agents MISSED
> This is equally important as verification. The review agents optimized for breadth — you optimize for depth. For each Critical/Important finding that was CONFIRMED, investigate the surrounding code for:
> - **Interaction effects** between the finding and other recent changes (check git log for the file)
> - **Adjacent code paths** that have the same bug pattern but weren't flagged
> - **Downstream effects** — if this bug fires, what cascading failures happen?
> - **Upstream causes** — is there a root cause that would fix multiple findings at once?
>
> For any new finding, mark as **NEW** with severity and evidence. New findings from depth analysis often have higher confidence than the original scan findings because you've traced the full execution path.
>
> ## Output format
>
> ### Verdict Table
> | # | Finding | Source Agent(s) | Claimed Severity | Verdict | Evidence |
> |---|---------|----------------|-----------------|---------|----------|
>
> ### New Findings (from depth analysis)
> | # | Finding | Severity | File:Line | Evidence |
> |---|---------|----------|-----------|----------|
>
> ### Dismissed Findings (explain why)
> - [finding] — [what the agent got wrong and why]
>
> ### Root Cause Analysis
> If multiple findings share a root cause, note it here so the remediation plan can address the root rather than symptoms.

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
