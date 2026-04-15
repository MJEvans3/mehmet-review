---
name: audit
description: "Full security + code quality audit. Runs semgrep static analysis, insecure-defaults detection, and supply-chain dependency risk assessment in parallel. Use when you want a comprehensive security scan of the codebase, before a release, after major changes, when asked to 'audit security', 'check for vulnerabilities', 'scan the codebase', or 'run a security audit'. Goes deeper than a PR review — scans the entire codebase, not just a diff."
argument-hint: "[--full] [path-or-scope]"
---

# Full Security + Quality Audit

Comprehensive codebase-wide security and quality analysis using three specialized tools in parallel.

## Step 0: Detect Environment (MANDATORY — run this FIRST before anything else)

Read `~/.claude/cache/env-detect.json` (created automatically at session start by the env-detect hook):
```json
{"type": "LOCAL"|"CLOUD", "tools": {"gh": bool, "npm": bool, "npx": bool, "semgrep": bool}}
```
If the file doesn't exist, fall back to: `which gh 2>/dev/null && echo "LOCAL" || echo "CLOUD"`

**If type=LOCAL:** Use `gh`, `semgrep`, `npm` CLI tools directly.
**If type=CLOUD:** You are on Claude Code web. NEVER use `gh` commands. Adapt each scan:
- **Semgrep:** If `tools.semgrep=false`, skip Scan A entirely. Note in report: "Semgrep unavailable on cloud — run `/audit` locally for full static analysis."
- **npm:** If `tools.npm=false`, read `package.json` and `package-lock.json` directly and analyze dependencies manually.
- **GitHub:** Use `mcp__github__get_file_contents` and `mcp__github__pull_request_read` instead of `gh` commands.
- `git` commands still work on cloud.

## Step 1: Run Scans in Parallel

Launch all available scans simultaneously:

**Scan A — Static Analysis (Semgrep)** *(skip if NO_SEMGREP)*
Run `/semgrep` in "important only" mode (high-confidence security vulnerabilities).
If `--full` was passed, run in "run all" mode instead (full ruleset including quality rules).
Focus on: `src/`, `app/`, `supabase/functions/`
Exclude: `node_modules/`, `.expo/`, `android/`, `ios/`, `__tests__/`

**Scan B — Insecure Defaults** *(works on both LOCAL and CLOUD)*
Run `/insecure-defaults` to detect:
- Hardcoded secrets or credentials
- Fail-open authentication patterns
- Permissive CORS or security headers
- Weak cryptographic defaults
- Environment variables with insecure fallbacks

**Scan C — Supply Chain Risk** *(works on both LOCAL and CLOUD)*
Run `/supply-chain-risk-auditor` to assess:
- Dependencies at risk of takeover (low maintainer count, abandoned)
- Known vulnerabilities in dependency tree
- Typosquatting risks
- Unusual or suspicious packages

## Step 2: Collect and Deduplicate

Gather findings from all scans that ran. Deduplicate where the same issue was found by multiple tools (e.g., a hardcoded secret found by both semgrep and insecure-defaults).

## Step 3: Unified Report

Present a single report:

```
## Security Audit Report

### Environment
- Local/Cloud: [LOCAL or CLOUD]
- Semgrep: [available or skipped]
- npm: [available or file-based analysis]

### Summary
- Semgrep: X findings (Y critical, Z high) [or "skipped — run locally"]
- Insecure Defaults: X findings
- Supply Chain: X dependencies at risk

### Critical Findings (act immediately)
[findings with severity critical/high]

### Medium Findings (plan to fix)
[findings with severity medium]

### Low / Informational
[findings with severity low or informational]

### Supply Chain Risks
[dependency health issues, sorted by risk level]

### Recommended Actions
1. [prioritized list of what to fix and how]
```

If a path or scope argument was provided, limit the scans to that path/scope only.

## Step 4: Remediation Plan

After presenting the report, produce a concrete, actionable remediation plan. The user should be able to say "yes" or "fix all" and you execute the fixes.

### Format

```
## Remediation Plan

I'll make these changes if you approve:

### Immediate (do now — automated fixes)
1. **[command or file:line]** — [what you'll do and why]
   e.g., "Run `npm audit fix` to patch undici and minimatch"
2. **[file:line]** — [what you'll change]
   e.g., "Replace hardcoded Supabase URL in cors.ts:5 with Deno.env.get('SUPABASE_URL')"
...

### Requires manual verification (can't fully automate)
3. **[file or dashboard]** — [what needs checking and how]
   e.g., "Verify production Supabase dashboard has enable_confirmations = true"
...

### Won't fix (acknowledge but skip)
- [item] — [reason: dev-only dependency, intentional pin, resolves with SDK upgrade, etc.]

### Tests to add
- [test description] → [test file]
...

Say **"fix all"** to apply all automated fixes, **"fix immediate only"** for just the critical items, or tell me which numbers to skip.
```

### Rules for the remediation plan
- Separate automated fixes (code changes, npm commands) from manual verification steps (dashboard checks, config reviews)
- For `npm audit fix` type fixes, state whether the fix is breaking or non-breaking
- For code changes, reference exact file and line number
- Group fixes by file to minimize context switching
- For supply chain issues, distinguish between "fix available now" vs "waiting on upstream"
- For config changes (e.g., Supabase config.toml), note if they require a redeploy
- Never include items you identified as false positives or acceptable risks
- If you're on CLOUD, note which fixes require local execution (npm commands)

### After approval
When the user approves, execute all approved fixes in sequence:
1. Run any npm commands first (npm audit fix, etc.)
2. Apply code changes grouped by file
3. Run tests if available: `npx jest --no-coverage` (LOCAL only)
4. Present a summary of what was changed and what still needs manual verification

## Project-Specific Notes

- Supabase Edge Functions (`supabase/functions/`) run in Deno — `crypto.randomUUID()` is valid there (unlike in Hermes/RN)
- MMKV storage is encrypted — secrets stored there are acceptable
- `.env.local` is gitignored — check that secrets aren't leaking into committed files
- Pinned dependencies (expo ~54.0.33, react-native-reanimated ~4.1.1, etc.) should not be flagged as "outdated"
