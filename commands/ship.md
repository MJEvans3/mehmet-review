---
name: ship
description: "End-to-end feature shipping pipeline: implement → review → PR in one command. Auto-routes between GSD quick and quick --full based on task risk. Creates feature branches, runs 8-agent code review with verified findings and auto-fix, and creates PRs with context-rich descriptions. Use when shipping features, bug fixes, or refactors: '/ship fix the swipe flicker', '/ship add dark mode toggle'. Also use when the user says 'ship it', 'implement and create PR', 'build and ship this', or wants the full implement-review-PR workflow."
argument-hint: "[task description] [--quick] [--full] [--skip-review] [--review-only]"
---

# Ship — Implement → Review → PR → Learn

One command to go from task description to open pull request, with intelligent routing, safety gates, and a learning loop that makes future runs smarter.

## Arguments

`$ARGUMENTS` — Task description and optional flags:
- `--quick`: Force GSD quick mode (no plan-check, no verification)
- `--full`: Force GSD quick --full (plan-check + verification)
- `--skip-review`: Skip Stage 2 review (for trivial or pre-reviewed changes)
- `--review-only`: Skip Stage 1 implement (review + PR existing changes)
- No flag: Auto-detect mode based on risk assessment

---

## Stage 0: Triage & Setup

### 0-pre. Load Ship Learnings

Read the project's `MEMORY.md` index and scan for entries related to shipping, review patterns, or implementation gotchas (look for files with `ship_` prefix or descriptions mentioning "ship", "review", "false positive", "routing"). Read the relevant memory files.

These learnings inform the rest of the pipeline:
- **Complexity routing** (Stage 0f): Past runs may have revealed that certain areas are riskier than the default heuristics suggest. If a memory says "mirror/ changes should use --full", honor that.
- **Review calibration** (Stage 2c): Known false-positive patterns get added to the calibration prompt so review agents don't re-flag them. For example, if a past run learned "silent-failure-hunter flags the MMKV web fallback catch block every time — it's intentional", include that context.
- **Implementation awareness** (Stage 1): Known gotchas for this codebase that the planner/executor should account for (beyond what's in CLAUDE.md).

If no ship-related memories exist, proceed normally — the pipeline works fine without them, it just gets better as learnings accumulate.

Store any loaded learnings as `$SHIP_LEARNINGS` for use in later stages.

### 0a. Prerequisites & Environment

Read `~/.claude/cache/env-detect.json`:
```json
{"type": "LOCAL"|"CLOUD", "tools": {"gh": bool, "npm": bool, "npx": bool, "semgrep": bool}}
```
Fallback: `which gh 2>/dev/null && echo "LOCAL" || echo "CLOUD"`

Store as `$ENV_TYPE`. Use `gh` CLI on LOCAL, GitHub MCP tools on CLOUD.

Check GSD is available: `test -d ~/.claude/get-shit-done`. If missing and Stage 1 is needed, error:
> GSD not installed. Install the GSD plugin or use `--review-only` to skip implementation.

### 0b. Parse Arguments

Extract from `$ARGUMENTS`:
- Flags: `--quick`, `--full`, `--skip-review`, `--review-only`
- Remaining text → `$TASK`

### 0c. Working State Assessment

Run in parallel:
- `git status` (no `-uall`)
- `git branch --show-current`
- `git log main..HEAD --oneline 2>/dev/null`
- `git diff --stat`

Determine pipeline entry point:

| On main? | Uncommitted changes? | Branch commits? | Action |
|----------|---------------------|-----------------|--------|
| Yes | No | — | Need `$TASK` → full pipeline (implement + review + PR) |
| Yes | Yes | — | Ask: "You have uncommitted changes on main. Ship these as a new PR, or implement a new task?" |
| No | No | Yes | Changes already committed → review + PR (skip implement) |
| No | Yes | Any | Current branch work → review + PR (skip implement) |

If `--review-only` is set, always skip to Stage 2.

If `$TASK` is empty and Stage 1 is needed:
```
AskUserQuestion: "What do you want to ship?"
```

### 0d. Clarification Check

Before starting work, assess whether the task description is clear enough to act on. Ask a clarifying question ONLY if:
- The task could be interpreted in fundamentally different ways (e.g., "fix the card" — which card? what's broken?)
- A key detail is missing that would change the implementation approach (e.g., "add a button" — where? what does it do?)
- The task touches a sensitive area and the intent is ambiguous

Do NOT ask if:
- The task is specific enough to start (e.g., "fix the swipe flicker on the home screen card")
- The remaining details can be figured out by reading the code
- You're just being cautious — bias toward action

If clarification is needed, use AskUserQuestion with 2-3 concrete interpretations as options so the user can pick quickly rather than type an explanation.

### 0e. Branch Setup

If on `main`/`master` and Stage 1 will run:
1. Derive branch name from task:
   - Bug fix → `fix/kebab-summary` (max 50 chars)
   - Feature → `feat/kebab-summary`
   - Refactor → `refactor/kebab-summary`
   - Unclear → `ship/kebab-summary`
2. `git checkout -b <branch-name>`
3. Report the branch name.

### 0f. Complexity Assessment & Mode Routing

Skip if `--quick` or `--full` was explicitly set.

Analyze `$TASK` for risk signals to choose between GSD quick and quick --full:

**→ `--full` (plan-check + verification):**
- Touches auth, session, tokens, sign-in/sign-out
- Modifies storage (MMKV keys, clearUserData, sync layer)
- Changes provider ordering or context tree (`src/providers/`)
- Modifies Supabase schema, edge functions, or RLS
- Touches navigation routing, deep links, or onboarding flow
- Multi-file changes spanning layers (UI + logic + storage)
- Adds or modifies test infrastructure
- Mentions "migration", "refactor across", or "breaking"
- Task description is long or lists multiple changes

**→ quick (fast, no verification):**
- Single-file UI change (styling, copy, layout)
- Adding a new self-contained component
- Fixing a typo, copy error, or display bug
- Updating a constant, config value, or asset
- Simple bug fix where cause and fix are both clear

Present the routing decision briefly — not as a question, just as context:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 SHIP ► PIPELINE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Task:   $TASK
Branch: <branch>
Mode:   quick | quick --full  (<1-line reason>)
Stages: Implement → Review → PR → Learn
Prior:  <N learnings loaded | no prior learnings>

Starting...
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Stage 1: Implement

Skip if `--review-only` or if Stage 0c determined implementation is not needed.

### 1a. Execute GSD Quick

Read the GSD quick command at `~/.claude/commands/gsd/quick.md`, then follow its `execution_context` workflow reference to get the full process. Execute it with:
- Task description: `$TASK`
- Mode: the mode determined in Stage 0f (quick or --full)

The workflow will:
1. Initialize via `gsd-tools.cjs init quick`
2. Spawn gsd-planner to create a plan
3. (If --full) Run plan-checker validation loop
4. Spawn gsd-executor to implement
5. (If --full) Run gsd-verifier
6. Update STATE.md and commit artifacts

### 1b. Plan Review Checkpoint

After the planner creates the plan but BEFORE spawning the executor, pause and read the plan file. Present a brief summary to the user:

```
Plan: <N> task(s)
1. <task summary — what will change and where>
2. <task summary>

Key decisions:
- <any non-obvious approach the planner chose>
- <any trade-offs or alternatives considered>
```

This is informational, not a gate — proceed automatically unless the user interrupts. The purpose is transparency: the user sees what's about to happen and can say "wait, not like that" before code changes are made.

### 1c. Implementation Gate

After the executor completes:

1. **Verify changes exist**: `git diff main..HEAD --stat` shows files changed
2. **Run tests**: `npx jest --no-coverage` (LOCAL only; skip on CLOUD)

If tests fail:
```
AskUserQuestion:
  header: "Tests"
  question: "Tests failed after implementation. What should we do?"
  options:
  - "Fix the failures (Recommended)" → read failures, fix, re-run
  - "Continue to review" → proceed with failures noted
  - "Abort pipeline" → stop, leave changes in place
```

If everything passes:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 SHIP ► STAGE 1 COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Files changed: <N>
Tests: passing
Commits: <short list>

Starting Stage 2: Review...
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Stage 2: Code Review

Skip if `--skip-review` was passed.

### 2a. Gather Diff Context

Run in parallel:
- `git diff main..HEAD` — full diff
- `git diff main..HEAD --stat` — file summary
- `git log main..HEAD --oneline` — commit list

Store the changed file list for agent scoping.

### 2b. Security-Focused Diff Review

Spawn a differential-review agent to analyze:
- Security regressions and new vulnerabilities
- Blast radius (what else could break)
- Test coverage gaps

### 2c. 7-Agent Comprehensive Review

Spawn all 7 in parallel, each scoped to the changed files from 2a:

1. `review:code-reviewer` — bugs, logic errors, conventions
2. `pr-review-toolkit:code-simplifier` — clarity, maintainability
3. `pr-review-toolkit:comment-analyzer` — comment accuracy
4. `pr-review-toolkit:pr-test-analyzer` — test coverage completeness
5. `pr-review-toolkit:type-design-analyzer` — type encapsulation
6. `pr-review-toolkit:silent-failure-hunter` — swallowed errors, bad fallbacks
7. `review:security-reviewer` — OWASP Top 10, auth/access control

Include this calibration in each agent's prompt:
> **Calibration: Report real issues, not theoretical ones.**
> Critical = WILL cause bug/crash/data loss/security breach in production. Important = real risk under plausible conditions. Pre-existing issues are downgraded one level. An empty report is valid — do not manufacture findings.

If `$SHIP_LEARNINGS` contains known false-positive patterns, append them to the calibration:
> **Known false positives in this codebase (from prior /ship runs):**
> - <pattern from memory, e.g., "MMKV web fallback empty catch in storage.ts is intentional">
> - <pattern>
> Do not re-flag these unless the code has materially changed.

### 2d. Verify Findings

Collect all Critical + Important findings from 2b and 2c.

If zero Critical/Important → skip to 2e.

Otherwise, spawn a single fresh-context verification agent (general-purpose) that:
- Reads actual code at each referenced file:line
- Traces execution paths to verify each claim
- Verdicts each finding: **CONFIRMED** / **DOWNGRADED** / **DISMISSED**
- Looks for issues the review agents missed

### 2e. Review Gate

**If clean** (zero confirmed Critical/Important after verification):
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 SHIP ► REVIEW CLEAN ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

No critical or important issues.
<N> suggestions noted.

Proceeding to Stage 3: Ship...
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**If findings exist**, present them and a fix plan:

```
## Review Findings

### Critical (must fix)
1. [file:line] — description

### Important (should fix)
2. [file:line] — description

### Suggestions
- [items]

### Dismissed (verified false positives)
- [item] — reason

---

## Fix Plan

I'll make these changes:
1. **[file:line]** — what and why
2. **[file:line]** — what and why

Say "fix all" to apply everything, "fix critical only", or tell me which to skip.
```

After user approves:
1. Execute approved fixes
2. Re-run tests to confirm fixes are clean
3. Brief report of what changed
4. Continue to Stage 3

---

## Stage 3: Ship

### 3a. Pre-Flight Check

Scan the diff (`git diff` + `git diff --staged` + untracked) for:
- **Debug code**: `console.log`, `debugger`, `// @ts-ignore` without explanation
- **Leftover TODOs**: `TODO`, `FIXME`, `HACK` in `+` lines only
- **Secrets**: hardcoded API keys, tokens, passwords, `.env` values in source
- **Test artifacts**: `.only` on test cases

If found: list with file:line, ask fix or proceed. If clean: continue silently.

### 3b. Commit

Stage files by name (never `git add -A` or `git add .`). Exclude `.env`, credentials.

Write a commit message using conventional format, informed by `$TASK` and the implementation:
```bash
git commit -m "$(cat <<'EOF'
type(scope): concise description

Context from the task and key changes.

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>
EOF
)"
```

### 3c. Push & Create PR

Push:
```bash
git push -u origin $(git branch --show-current)
```
If push fails (diverged history), inform user — never force push.

Create PR with context-enriched body:

**LOCAL:** `gh pr create --title "..." --body "$(cat <<'EOF' ... EOF)"`
**CLOUD:** `mcp__github__create_pull_request` with owner/repo from `git remote get-url origin`

PR title: Under 70 chars, imperative mood, derived from `$TASK`.

PR body:
```
## Summary
- [1-3 bullets from $TASK and implementation]

## Review
- Security: clean | N findings fixed
- Code quality: clean | N suggestions
- Test coverage: [assessment]

## Test plan
- [ ] [specific testing steps]
- [ ] [edge cases from review agents]
- [ ] `npx jest --no-coverage` — all tests pass

Generated with [Claude Code](https://claude.com/claude-code) via `/ship`
```

### 3d. Auto-Merge Decision

Enable auto-merge ONLY if ALL true:
- Pre-flight: zero issues
- Review: zero Critical/Important findings (or all were fixed)
- Tests: passing

**LOCAL:** `gh pr merge <number> --squash --auto`
**CLOUD:** Inform user it's clean and mergeable.

If any gate was bypassed → skip auto-merge and say why.

### 3e. Final Report

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 SHIP ► COMPLETE ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

PR:     <url>
Branch: <name>
Mode:   quick | quick --full
Review: clean | N findings fixed
Merge:  auto-merge enabled | skipped (<reason>)

Implement ✓ → Review ✓ → Ship ✓ → Learn ...
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Stage 4: Learn

After the PR is created, assess whether this run produced knowledge worth preserving. The goal is to make the next `/ship` run smarter — not to log everything.

### 4a. Assess What Happened

Review the run and look for any of these learning signals:

1. **Review false positives** — Findings that were DISMISSED by the verification agent. If a review agent flagged something that's actually correct for this codebase, that's a pattern worth recording so future runs don't waste time re-flagging it.

2. **Routing mismatch** — Was the quick/--full decision wrong? If quick mode was chosen but the implementation hit unexpected complexity (multi-file changes, test failures, planner needed multiple tasks), record that the area is riskier than it appears. Vice versa if --full was used but everything was trivial.

3. **Implementation gotchas** — Did the executor hit a snag that wasn't covered by CLAUDE.md? A Hermes quirk, an undocumented provider dependency, a platform-specific workaround? If it's likely to recur, record it.

4. **Confirmed risk patterns** — If the review found CONFIRMED Critical/Important issues in a specific area, that area deserves --full routing in future runs.

### 4b. Decide: Record or Skip

**Skip** (no memory written) if:
- The run was clean and routine — no false positives, no gotchas, routing was correct
- The learning is already captured in CLAUDE.md or an existing memory
- It was a one-off issue unlikely to recur (e.g., a typo in a specific variable name)

**Record** if:
- The learning would change future behavior (different routing, better calibration, avoided mistake)
- It's surprising or non-obvious — you wouldn't know it from reading the code
- It's likely to come up again in similar tasks

Most runs will skip. That's expected — a clean run with no surprises means the pipeline is working well.

### 4c. Write the Memory

Use the project's auto-memory system. Write a file to the project memory directory and add a pointer to MEMORY.md.

**File format** (in the project memory directory):
```markdown
---
name: ship_<topic>
description: <one-line for relevance matching — be specific so future runs can find it>
type: feedback
---

<The learning itself — what was discovered>

**Why:** <What happened during the /ship run that surfaced this>
**How to apply:** <Specifically how future /ship runs should use this — which stage, what to do differently>
```

**Examples of good learnings:**

- `ship_mirror_routing.md`: "Changes to src/mirror/ should use --full mode. **Why:** /ship routed a mirror storage change to quick mode, but the review found a missing MMKV key in clearUserData. **How to apply:** Stage 0f routing — add mirror/ to the --full risk signals."

- `ship_silent_failure_mmkv.md`: "silent-failure-hunter flags the empty catch in mmkv.ts web fallback every run — it's intentional defensive code. **Why:** Dismissed as false positive in 3 consecutive /ship runs. **How to apply:** Stage 2c calibration — add to known false positives list."

- `ship_reanimated_classname.md`: "When touching animated components, the executor sometimes uses className instead of style prop. **Why:** Executor used className on Animated.View, caught by code-reviewer. **How to apply:** Stage 1 — include in planner constraints when task involves animations."

### 4d. Report

If a learning was recorded:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 SHIP ► LEARNED
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Saved: <memory name>
       <one-line description>

This will inform future /ship runs.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

If no learning was needed:
```
No new learnings — clean run.
```

---

## Safety

- Never push to main/master directly
- Never force push without explicit permission
- Never skip git hooks (no `--no-verify`)
- Never commit `.env`, `.env.local`, credentials, or API keys
- If pre-commit hooks fail, fix the issue and create a NEW commit (don't amend)
- Stage files by name, never with `-A` or `.`
- If any stage fails: report what happened, what's been done so far, and what the user can do next. Never silently swallow a failure.
