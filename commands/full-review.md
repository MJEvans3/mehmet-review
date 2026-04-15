---
name: full-review
description: "Pre-PR review chain: security-focused diff analysis + 8-agent comprehensive code review (including OWASP security specialist and pattern-check convention reviewer) + fresh-context verification to eliminate false positives. Use this before creating a PR, after finishing a feature or bug fix, when you want a thorough review of your changes, or when asked to 'review my code', 'check my changes', or 'review before PR'. Runs differential-review then pr-review-toolkit + security-reviewer + pattern-check, then a verification agent for complete coverage."
argument-hint: "[PR #number] [--security-only] [--quick] [--no-verify]"
---

# Pre-PR Review Chain

Run a multi-stage review of all uncommitted or branch changes, producing a verified summary.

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

## Stage 3: Verification (fresh-context deep check)

**Skip this stage if `--quick` or `--no-verify` was passed.**

After Stages 1+2 complete, collect all findings rated Critical or Important. Pattern-check REUSE and CONVENTION findings should also be included for verification (they often make concrete claims like "X already exists at file:line" that benefit from a fresh-context check). If there are zero such findings, skip to Stage 4.

Launch a **single fresh-context verification agent** (general-purpose Agent, NOT one of the review agents) with this prompt structure:

> You are a senior code verification agent. Your job is to deeply verify review findings against the actual codebase. Do NOT trust the review agents' conclusions — verify everything by reading the actual code.
>
> ## Findings to verify
> [List each Critical and Important finding with: the claim, the file:line, and which agent reported it]
>
> ## For each finding, you must:
> 1. Read the actual code at the referenced file and line
> 2. Trace the execution path — what actually happens at runtime?
> 3. Check if the issue is introduced by this PR or pre-existing
> 4. For security claims: Can the attacker actually control the input? What is the realistic attack path?
> 5. For bug claims: Can you construct a concrete scenario where this fails?
> 6. Give a verdict: **CONFIRMED** (real, keep severity), **DOWNGRADED** (real but less severe than claimed), **DISMISSED** (false positive or purely theoretical)
>
> ## Also check for issues the review agents missed
> Read ALL changed files completely and look for:
> - Bugs or edge cases not flagged
> - Regressions from recent changes (check git log for context)
> - Interaction effects between different changes in the PR
> - MMKV keys, import changes, or dependency issues
>
> For any new finding, mark as **NEW** with severity and evidence.
>
> Return a verdict table:
> | # | Finding | Review Claim | Verdict | Evidence |
> |---|---------|-------------|---------|----------|

**Why this stage exists:** Review agents operate independently and tend to over-report. Each agent tries to find issues in its domain, creating pressure to report *something*. Security reviewers reason adversarially, producing theoretical attack chains. The verification agent has fresh context, reads actual code, and applies practical judgment — catching false positives before they waste developer time while also finding issues the specialists missed.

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
