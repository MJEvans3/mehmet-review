---
name: pattern-check
description: "Review the current branch's diff against repo conventions, reuse opportunities, and how-things-are-done-here. Uses Serena + LSP (with graceful fallback to Serena pattern search, then Grep-only). Auto-detects language(s). Learns verified patterns into `.pattern-check/learned.md` (repo-local, git-excluded) so each run starts smarter. Invoke after /full-review as a final pass, or standalone when asked to check for reuse gaps, convention drift, or 'are we doing this the way the rest of the repo does it'."
argument-hint: "[base-ref] [focus-area]"
---

# pattern-check

Review the current diff against existing codebase patterns. Answers one question: **"Are we reinventing something the repo already has, or doing it differently than everywhere else?"**

Runs **after** `/full-review` as a final pass (or standalone). Does NOT re-do security review, bug hunting, or style nits — stays in its lane.

Learns over time: findings and verified patterns are appended to `.pattern-check/learned.md` at the repo root (git-excluded, local-only) so each run starts smarter than the last.

## Step 0: Detect Environment

Read `~/.claude/cache/env-detect.json` if present:
```json
{"type": "LOCAL"|"CLOUD", "tools": {"gh": bool, "npm": bool, "npx": bool, "semgrep": bool}}
```
Fallback: `which gh 2>/dev/null && echo "LOCAL" || echo "CLOUD"`

**LOCAL:** Use `gh`, `git`, Serena MCP (with LSP attempt), Grep, Glob, Read.
**CLOUD:** Use `mcp__github__*` for any PR/GitHub operations. Serena + LSP typically unavailable — drop to Serena pattern search (if available) or Grep-only. Still fully functional.

## Execution

Dispatch the `pattern-check` subagent with:
- `base` — the diff base ref (default `main` or `origin/HEAD`)
- `focus` — optional user-provided areas to prioritize (from `$ARGUMENTS`)
- `repo_root` — from `git rev-parse --show-toplevel`

The subagent will:

1. **Bootstrap** `.pattern-check/learned.md` at repo root; append `.pattern-check/` to `.git/info/exclude` (never touch tracked `.gitignore`). Read prior learnings first.
2. **Gather context** in parallel: `git diff --name-only <base>...HEAD`, `git diff <base>...HEAD`, root `AGENTS.md`/`CLAUDE.md`/`ARCHITECTURE.md`, and any touched-module `AGENTS.md`/`README.md`.
3. **Detect languages** from diff file extensions.
4. **Pick tooling tier** (fall through on failure): Serena+LSP → Serena pattern search → Grep-only. Log the tier to the user.
5. **Review the diff** along three axes:
   - **REUSE gap check** — newly-introduced helpers/utilities that duplicate existing ones (search `*util*`, `*helper*`, `*commons*`, module utility files, stdlib).
   - **CONVENTION drift check** — naming, file placement, layer boundaries, DI/logging/error-handling idioms vs. sibling files.
   - **PATTERN mismatch check** — for each non-trivial new capability, find 2-3 sibling implementations and flag divergence from the majority shape.
6. **Evidence requirement** — every finding cites `file:line` on both sides (the diff code AND the existing pattern). No claims without proof. Pattern claims based on one source drop to INFO.
7. **Update `.pattern-check/learned.md`** with newly verified patterns (≥2 sources, dated, confidence tagged).
8. **Report** in the structured format below.

## Report Format

```
# pattern-check — <branch> vs <base>

Tooling tier: <Serena+LSP | Serena pattern | Grep-only>
Files reviewed: <N>
Languages: <kotlin, typescript, ...>
Prior learnings applied: <N entries from learned.md>

## Findings

### [REUSE | CONVENTION | PATTERN | INFO] <Title>
- Diff: path:line
- Existing pattern: path:line (+ N other callers)
- Issue: <one sentence>
- Fix: <one sentence or "discuss — judgment call">

...

## Learned this run
- <topic>: <one-line rule> (confidence)
- ...

## Summary
<1-2 sentence bottom line: "clean", "N reuse gaps", "significant drift in X">
```

Order: REUSE > CONVENTION > PATTERN > INFO.

## Agent Invocation

Use the Agent tool with `subagent_type="pattern-check"`. Pass `repo_root`, `base`, and `focus` in the prompt. Relay findings back to the user verbatim — do not summarize away file:line evidence. Briefly mention if `.pattern-check/learned.md` was updated.

## Notes

- **Review-only.** Never modify source code.
- **Never touch `.gitignore`** — only `.git/info/exclude`.
- **Empty diff** (<10 lines changed): report that and exit, don't pad.
- **Stays in lane**: does not duplicate `/full-review` findings around security/correctness/tests.
