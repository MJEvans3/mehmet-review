---
name: full-review
description: "Pre-PR review chain: security-focused diff analysis + 8-agent comprehensive code review (including OWASP security specialist and pattern-check convention reviewer) + fresh-context verification to eliminate false positives. Use this before creating a PR, after finishing a feature or bug fix, when you want a thorough review of your changes, or when asked to 'review my code', 'check my changes', or 'review before PR'. Runs differential-review then pr-review-toolkit + security-reviewer + pattern-check, then a verification agent for complete coverage."
argument-hint: "[PR #number] [--security-only] [--quick] [--no-verify]"
---

# Pre-PR Review Chain

Run a multi-stage review of all uncommitted or branch changes, producing a verified summary.

## Execution contract (read before running)

This command has four mandatory stages that execute in order:

1. **Stage 1** — Security-focused diff review (differential-review)
2. **Stage 2** — 8-agent parallel batch (pr-review-toolkit + security-reviewer + pattern-check)
3. **Stage 3** — **Fresh-context deep verification** ← **THIS IS NON-OPTIONAL** unless `--quick` / `--no-verify` was passed OR zero Critical/Important findings exist
4. **Stage 4** — Unified summary + fix plan

**You MUST reach Stage 3 before synthesizing.** Do not skip it because "findings look solid," "time is running low," or "agents agreed." Every skipped verification pass ships false positives to the user. The Stage 3 agent is expected to take 5–15 minutes, consume 60k–150k tokens, and make 20–60 tool calls. Those are floors — treat lower numbers as a signal you cut corners.

If you find yourself about to write the Stage 4 summary without having launched Stage 3, STOP and launch it first.

## Step 0: Detect Environment (MANDATORY — run this FIRST before anything else)

Read `~/.claude/cache/env-detect.json` (created automatically at session start by the env-detect hook):
```json
{"type": "LOCAL"|"CLOUD", "tools": {"gh": bool, "npm": bool, "npx": bool, "semgrep": bool}}
```
If the file doesn't exist, fall back to: `which gh 2>/dev/null && echo "LOCAL" || echo "CLOUD"`

**If type=LOCAL:** Use `gh` CLI and `git` commands for all GitHub/git operations.
**If type=CLOUD:** You are on Claude Code web. NEVER use `gh` commands — they will fail. Use GitHub MCP tools instead:
- `mcp__github__pull_request_read` instead of `gh pr diff` or `gh pr view`
- `mcp__github__list_commits` instead of `gh pr commits`
- `mcp__github__get_file_contents` instead of `gh api` calls
- `git diff` and `git log` still work (git is available on cloud)
- Parse repo owner/name from `git remote get-url origin` for MCP tool parameters

## Stage 1: Security-Focused Diff Review (differential-review)

Run `/diff-review` to analyze the git diff for:
- Security regressions and new vulnerabilities
- Blast radius of changes (what else could break)
- Test coverage gaps for changed code
- Git history context (how this code evolved)

If a PR number was provided (e.g., `/review PR #31`):
- **LOCAL:** `gh pr diff <number>` to get the diff
- **CLOUD:** `mcp__github__pull_request_read` with the PR number to get diff and details

If `--security-only` was passed, stop here and present the security findings. Skip Stage 2.

## Stage 2: Comprehensive Code Review (pr-review-toolkit + security-reviewer)

Run `/review-pr` which spawns 6 specialized agents in parallel, **plus** a 7th security-reviewer agent and an 8th pattern-check agent launched alongside them in the same parallel batch:

1. **code-reviewer** — bugs, logic errors, convention adherence
2. **code-simplifier** — clarity and maintainability improvements
3. **comment-analyzer** — comment accuracy and potential rot
4. **pr-test-analyzer** — test coverage completeness and edge cases
5. **type-design-analyzer** — type encapsulation and invariant quality
6. **silent-failure-hunter** — swallowed errors, bad fallbacks, empty catches
7. **security-reviewer** *(`review:security-reviewer` agent)* — OWASP Top 10 vulnerability assessment, auth/access control audit, input validation, cryptographic review
8. **pattern-check** *(`pattern-check` agent)* — reuse gaps, convention drift, and pattern mismatches vs. the rest of the repo, using Serena + LSP (with graceful fallback) + Grep; reads and appends to repo-local `.pattern-check/learned.md`

The security-reviewer complements Stage 1's diff-review: where diff-review catches security *regressions* by comparing old vs new code, the security-reviewer performs adversarial *reasoning* about the new code itself — thinking like an attacker to find auth bypass, injection, broken access control, and insecure design patterns that automated diff analysis misses.

The pattern-check agent occupies a different lane from code-reviewer (which flags bugs and convention adherence generically): it specifically answers "is the repo already doing this another way, and did we miss an existing helper?" by cross-referencing the diff against 2-3 sibling modules. Its findings are strictly REUSE / CONVENTION / PATTERN — if a finding overlaps with security or correctness, it defers to the specialists.

**Scoping the security-reviewer:** Pass it the same diff/file list that Stage 1 identified. It should focus on changed files, not the entire codebase — this keeps it fast and relevant to the PR. If Stage 1 flagged specific security concerns, mention them in the security-reviewer's prompt so it can investigate deeper.

**Scoping the pattern-check agent:** Pass it the repo root, the diff base ref, and the changed file list. It auto-detects language(s) and picks the best available tooling tier (Serena+LSP → Serena pattern search → Grep-only). On first run in a repo it bootstraps `.pattern-check/learned.md` and adds `.pattern-check/` to `.git/info/exclude`. On subsequent runs it reads prior learnings and appends new verified ones.

**Launching them:** Spawn the security-reviewer as an Agent with `subagent_type="review:security-reviewer"` and the pattern-check agent with `subagent_type="pattern-check"`, both in the same parallel batch as the `/review-pr` agents. Security-reviewer output follows: Risk Level, Attack Surface, then findings grouped by Critical/High/Medium/Best Practice. Pattern-check output follows its own format: findings tagged REUSE/CONVENTION/PATTERN/INFO with file:line evidence on both sides, plus a "Learned this run" section.

If `--quick` was passed, skip Stage 2 and only run the diff-review.

### Calibration guidance for review agents

When briefing each agent, include this calibration instruction in the prompt:

> **Calibration: Report real issues, not theoretical ones.**
> - A finding is Critical only if it WILL cause a bug, crash, data loss, or security breach in production with normal usage.
> - A finding is Important only if it creates a real risk under plausible conditions, not hypothetical multi-step attack chains.
> - Theoretical attacks requiring the user to control inputs they cannot actually control are not real findings.
> - Pre-existing issues that are NOT introduced by this PR should be noted as "pre-existing" and downgraded by one severity level.
> - If you are unsure whether something is a real issue, say so explicitly rather than inflating the severity.
> - An empty report is a valid outcome. Do not manufacture findings to justify your existence.

## Stage 3: Verification (fresh-context deep check) — **MANDATORY**

**This stage is NOT optional.** Skipping this stage produces a report where ~30-50% of the Critical/Important findings are false positives. The ONLY permitted skip paths are:
- `--quick` or `--no-verify` was explicitly passed on the command line
- Zero Critical/Important findings exist after Stages 1+2 (in which case, state "Verification skipped: 0 Critical/Important findings" in the report)

Do NOT skip for any of these reasons — all of them are rationalizations:
- "The findings look solid" — every review says this; verify anyway
- "Time is running low" — the time was budgeted for this stage
- "The user is waiting" — they're waiting for a correct report, not a fast one
- "Multiple agents agreed" — multiple agents can be wrong together; verify anyway
- "I already read the code" — fresh-context reading is different from reading through an agent's framing

After Stages 1+2 complete, collect all findings rated Critical or Important. Pattern-check REUSE and CONVENTION findings should also be included for verification (they make concrete claims like "X already exists at file:line" that benefit from a fresh-context check).

### Effort expectations

This stage is **the single most expensive stage of /full-review** by design.

- **Wall-clock budget:** 5–15 minutes depending on finding count. Completing in under 3 minutes with 5+ findings = shallow work; restart with deeper reading.
- **Token budget:** expect 60k–150k tokens. Low token usage signals shallow work, not efficiency.
- **Tool-call budget:** expect 20–60 tool calls. Under 12 tool calls has not traced enough.

These are floors, not ceilings.

### How to run

Launch a **single fresh-context verification agent** (general-purpose Agent, NOT one of the review agents) with the prompt below. Do **not** hint at which findings you think are real — that biases it.

> You are a senior code verification agent. Your job is to deeply verify review findings against the actual codebase AND to catch issues the review agents missed.
>
> **This is the most rigorous stage of a multi-agent review.** Upstream agents produced breadth; you produce depth. A superficial pass defeats the purpose. Take the time. The user wants a correct report, not a fast one.
>
> **Do NOT trust the review agents' conclusions** — verify everything by reading the actual code. Do NOT take file:line references at face value — confirm they still point to the claimed code.
>
> ## Findings to verify
> [List each Critical and Important finding with: the claim, the file:line, and which agent reported it]
>
> ## Minimum per-finding work requirement (NON-NEGOTIABLE)
>
> For EVERY finding, you MUST complete ALL of these before returning a verdict:
>
> 1. **Read ≥100 lines of context** around the claimed line (50 before, 50 after). If the function is longer, read the whole function plus at least 2 caller sites.
> 2. **Trace ≥2 call levels in both directions:**
>    - Callees: read the body of every function the claimed code calls
>    - Callers: grep for every call site of the claimed function; read the precondition each establishes
> 3. **Grep ≥3 queries per finding** — consumers of the flagged symbol, related patterns elsewhere in the diff, existing guards.
> 4. **Check git history** — `git log --oneline -10 <file>` and `git log -p -S '<identifier>' -- <file>`. Is the behavior PR-introduced or pre-existing? Pre-existing issues get downgraded by one severity level.
> 5. **Construct the concrete failure scenario** — step-by-step (user action → request → code path → failure). If you cannot construct a concrete, non-hypothetical scenario, the finding is likely DISMISSED.
> 6. **Domain-specific checks:**
>    - **Security:** Can the attacker actually control the input? Trace from HTTP/auth boundary to the vulnerable code. Are there guards between them?
>    - **Races:** What are the real interleavings? Is there a lock, UNIQUE constraint, or framework guarantee (event loop, React batching) that prevents it?
>    - **Performance:** Hot path or cold path? Realistic data size at 6 months / 1 year?
>    - **State machines:** Read the transition table and enforcement points; trace a real end-to-end transition.
> 7. **Verdict** — with TWO citations (the finding's file:line AND file:line evidence for the verdict):
>    - **CONFIRMED** — real, keep severity. Include the concrete scenario.
>    - **DOWNGRADED** — real but less severe. Explain precisely why (guard at X, pre-existing per git, cold path, etc.).
>    - **DISMISSED** — false positive. Explain precisely what the agent got wrong, with citation to the thing they missed.
>
> A verdict without dual file:line citation is incomplete — go back and finish.
>
> ## Also: find what the agents MISSED (equally mandatory)
>
> Verification is half. Depth analysis is the other half. For every CONFIRMED Critical/Important finding and the top 2 most complex files in the diff, investigate:
> - **Adjacent code paths** with the same bug pattern (if one call site is buggy, check all call sites)
> - **Interaction effects** between this PR's changes (check the full diff)
> - **Downstream effects** — what cascades if this fires?
> - **Upstream root causes** — is there a structural cause that would fix multiple findings at once? This is the single highest-value output — hunt for it explicitly.
> - **Concurrency patterns** in the diff — any claim-then-act, check-then-use, read-modify-write? Each is a potential race.
>
> Expect 1–3 NEW findings per review. Zero NEW findings is unusual; explicitly justify it if so ("diff is small and simple" / "findings were exhaustive").
>
> ## Output format (use exactly this structure)
>
> ### Work performed
> - Files read in full: <N>
> - Files read in part: <N>
> - Grep queries: <N>
> - Git log queries: <N>
> - Tool calls total: <N>
>
> ### Verdict Table
> | # | Finding | Review Claim | Verdict | Primary Evidence (file:line) | Verdict Evidence (file:line) |
> |---|---------|-------------|---------|-----------------------------|------------------------------|
>
> ### New Findings
> | # | Finding | Severity | File:Line | Concrete Scenario | Evidence |
> |---|---------|----------|-----------|-------------------|----------|
>
> ### Dismissed Findings
> - [finding] — [what the agent got wrong, with citation]
>
> ### Root Cause Analysis
> If multiple findings share a root cause, name it. Otherwise state "No shared root cause across findings."
>
> ### Depth audit (confirm before returning)
> - [ ] Read ≥100 lines context for every finding
> - [ ] Traced callers and callees for every finding
> - [ ] Ran ≥3 greps per finding
> - [ ] Checked git history for every finding
> - [ ] Concrete scenario for every CONFIRMED/DOWNGRADED
> - [ ] Produced ≥1 NEW finding OR justified zero
>
> Any unchecked box → do not return, go finish the work.

**Why this stage exists:** Review agents operate independently and over-report. Each tries to find issues in its domain, creating pressure to report something. Security reviewers reason adversarially and produce theoretical attack chains. The verification agent has fresh context, reads actual code, and applies practical judgment — catching false positives before they waste developer time while also finding issues the specialists missed.

**Processing verification results:**
- **CONFIRMED** findings keep their severity in the final summary
- **DOWNGRADED** findings move to the lower severity category
- **DISMISSED** findings are removed from the summary entirely (mention in a "Dismissed" section so the user knows they were checked)
- **NEW** findings are added at their assessed severity

## Stage 4: Unified Summary

After verification (or after Stage 2 if `--no-verify`), present a single summary organized by severity:

```
## Review Summary

### Critical (must fix before merge)
- [list items — only CONFIRMED critical findings]

### Important (should fix)
- [list items — CONFIRMED important + DOWNGRADED critical]

### Suggestions (nice to have)
- [list items — DOWNGRADED important + suggestions from review agents]

### Dismissed (checked and cleared)
- [finding] — [reason: false positive, pre-existing, theoretical, etc.]

### Security Findings
- [from differential-review + security-reviewer — only verified findings]

### Pattern & Reuse Findings
- [from pattern-check — REUSE and CONVENTION items with file:line evidence on both sides]
- [note any "Learned this run" entries appended to `.pattern-check/learned.md`]

### Test Coverage
- [gaps identified by pr-test-analyzer]
```

If there are zero findings after verification, say so clearly — a clean review is a positive signal, not a failure of the review process.

## Stage 5: Fix Plan

After presenting the summary, produce a concrete, actionable fix plan. The user should be able to say "yes" or "go" and you execute all fixes.

### Format

```
## Fix Plan

I'll make these changes if you approve:

### Must fix (Critical + Important)
1. **[file:line]** — [what you'll change and why]
2. **[file:line]** — [what you'll change and why]
...

### Recommended fixes (Suggestions worth doing)
3. **[file:line]** — [what you'll change and why]
...

### Won't fix (acknowledge but skip)
- [item] — [reason: pre-existing, out of scope, risk too high, etc.]

### New tests to add
- [test description] → [test file]
...

Say **"fix all"** to apply everything, **"fix must-fix only"** to apply just the critical+important items, or tell me which numbers to skip.
```

### Rules for the fix plan
- Every fix must reference the exact file and line number
- Group fixes by file to minimize context switching during execution
- For each fix, briefly state what you'll change (not just "fix this") — the user needs to understand the change before approving
- Distinguish between code fixes, comment fixes, and test additions
- If a fix requires reading more code to implement correctly, say so — don't guess
- If you're on CLOUD and a fix requires running tests to verify, note that the user should verify locally after
- Never include fixes for issues identified as false positives in verification

### After approval
When the user approves, execute all approved fixes in sequence, grouped by file. After all fixes are applied, run a quick verification:
- Re-read modified files to confirm changes are correct
- On LOCAL: run `npx jest --no-coverage` if tests were modified
- Present a brief summary of what was changed

## Project Context

This is a React Native / Expo SDK 54 / NativeWind project. Watch for these common issues:
- `className` on Reanimated `Animated.View` — must use `style` prop instead
- `SafeAreaView` imported from `react-native` instead of `react-native-safe-area-context`
- `crypto.randomUUID()` usage — should be `uuid()` from `src/utils/uuid.ts` (Hermes lacks it)
- Arrays passed via expo-router params without `JSON.stringify()`
- MMKV storage keys not cleaned up in `clearUserData()`
