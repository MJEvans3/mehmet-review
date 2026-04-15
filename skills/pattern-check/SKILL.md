---
name: pattern-check
description: Use when finishing a PR, after /full-review, or when asked to check for reuse gaps, convention drift, or "are we doing this the way the rest of the repo does it". Reviews the current diff against repo patterns using Serena + LSP + grep, learns patterns over time into a local, git-excluded knowledge file.
---

# pattern-check

## Overview

Reviews the current branch's diff against existing codebase patterns, naming conventions, and reuse opportunities. Runs **after** `/full-review` as a final pass focused on one question: **"Are we reinventing something the repo already has, or doing it differently than everywhere else?"**

Learns over time: findings and verified patterns are appended to `.pattern-check/learned.md` at the repo root (git-excluded, local-only) so each run starts smarter than the last.

## When to Use

- End of a PR write, after `/full-review`
- User says "pattern check", "check for reuse", "are we following conventions", "/pattern-check"
- After large refactors where new helpers / translators / services were introduced
- Before merging code that touches an unfamiliar module

**NOT for:** security review (use `/full-review`), bug hunting (use `/full-review`), style-only nits that lint catches.

## Workflow

1. **Invoke the `pattern-check` subagent** via the Agent tool. Pass the diff base (default: `main` or `origin/HEAD`) and any user-provided focus areas.
2. Subagent returns a **structured findings report** (see format below).
3. Relay findings to the user **verbatim** — do not summarize away file:line evidence.
4. If the subagent updated `.pattern-check/learned.md`, mention it briefly ("learned N new patterns").

## Subagent Responsibilities

The `pattern-check` subagent MUST:

1. **Auto-detect language(s)** from the diff (kotlin / typescript / python / go / etc.)
2. **Initialize tooling** in this order, falling through on failure:
   - Serena LSP (kotlin-lsp for `.kt`, typescript-lsp for `.ts/.tsx`, etc.)
   - If LSP fails to init (common for large monoliths like Light): fall back to Serena `search_for_pattern` + `find_symbol` (non-LSP) + Grep
   - Always usable: Grep, Glob, Read
3. **Bootstrap**: ensure `.pattern-check/learned.md` exists at repo root; if creating it, also append `.pattern-check/` to `.git/info/exclude` (never to tracked `.gitignore`).
4. **Read** `.pattern-check/learned.md` first — prior learnings inform this pass.
5. **Read** repo-level convention docs if present: `AGENTS.md`, `CLAUDE.md`, `ARCHITECTURE.md`, module-level `AGENTS.md`/`README.md` for touched modules.
6. **Analyze diff** along three axes:
   - **Reuse gaps** — new helpers/utilities that duplicate existing ones (search `*util*`, `*helper*`, `*commons*`, module utility files)
   - **Convention drift** — naming, file placement, layer boundaries, DI patterns vs. what the rest of the repo does
   - **Pattern mismatches** — how 2-3 sibling modules solve the same problem differently than the diff does
7. **Every finding must cite** `file:line` evidence for both the diff code AND the existing pattern it diverges from. No claims without proof.
8. **Update `.pattern-check/learned.md`** with verified patterns discovered this run (see format below). Never record unverified speculation.

## Finding Format

```
### [SEVERITY] Title
- Diff: path/to/new.kt:42
- Existing pattern: path/to/existing.kt:108 (+ 2 other callers)
- Issue: one sentence
- Fix: one sentence (or "discuss — judgment call")
```

Severities: `REUSE` (existing utility missed), `CONVENTION` (naming/layer/placement drift), `PATTERN` (solves problem differently than rest of repo), `INFO` (observation, no action needed).

## Learned Patterns File Format

`.pattern-check/learned.md` is append-only, grouped by topic. Each entry:

```
## <topic, e.g. "UUID generation" or "Service-layer error handling">
- Rule: <one line>
- Evidence: file:line, file:line, file:line (at least 2 sources)
- First seen: YYYY-MM-DD
- Confidence: high | medium (medium = only 2 sources; high = 3+ across modules)
```

Rules:
- **Never** record a pattern seen in only one file
- **Never** record patterns that contradict existing entries without reconciling (supersede with a dated note)
- **Never** commit this file — it is local-only knowledge

## Red Flags

- Finding without `file:line` evidence → drop it
- Pattern claim based on one example → needs ≥2 sources or drop to INFO
- LSP init hang >30s → abandon LSP, use Serena pattern search + Grep
- Subagent summarizing instead of quoting → re-run asking for verbatim evidence
