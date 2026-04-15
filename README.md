# mehmet-review

Pre-PR and periodic review commands for [Claude Code](https://claude.com/claude-code). Installs as a plugin — works on local desktop, cloud (claude.ai/code), and IDE integrations.

## What you get

### Slash commands

| Command | What it does |
|---|---|
| `/full-review` | Pre-PR review chain: security-focused diff analysis + 8 parallel review agents (code / simplifier / comments / tests / types / silent failures / OWASP security / pattern-check) + fresh-context verification. Run before every PR. |
| `/deep-review` | Comprehensive periodic review. Adds: semgrep static analysis, insecure-defaults detection, supply-chain + npm audit + npm outdated, pragmatic clean-code architecture review (L4), 280+ code-review checks, hierarchical 4-specialist review, and deeper "find what was missed" verification. Run weekly/bi-weekly or before releases. |
| `/pattern-check` | Reviews the current diff for reuse gaps, convention drift, and pattern mismatches vs. the rest of the repo. Uses Serena + LSP (with graceful fallback to Serena pattern search → Grep-only). Learns verified patterns into repo-local `.pattern-check/learned.md` (git-excluded). Auto-detects language. |
| `/audit` | Full security + code quality audit. Semgrep + insecure-defaults + supply-chain, run in parallel. |
| `/deps-check` | Dependency health check: supply chain, npm audit, outdated packages, pinned version validation. |
| `/ship` | End-to-end feature shipping: implement → review → PR in one command. |
| `/pr` | Commit, push, and open a PR with a well-formatted description. |

### Subagent

- `pattern-check` — dispatched by `/pattern-check`, `/full-review`, and `/deep-review`. Does the actual reuse/convention/pattern analysis with tooling-tier fallback.

## Install

```bash
# Add this plugin's repo as a marketplace
/plugin marketplace add MJEvans3/mehmet-review

# Install the plugin
/plugin install mehmet-review
```

After install, all slash commands above become available.

## Platform support

| Environment | Works? | Notes |
|---|---|---|
| **Claude Code desktop (Mac/Win)** | ✅ Full | All tools usable: `gh`, `semgrep`, `npm`, `make`, Serena+LSP. |
| **Claude Code web (claude.ai/code)** | ✅ Degraded | LLM-driven review agents, GitHub MCP, pattern-check in Grep-only mode — all functional. Skipped on cloud: `semgrep`, `npm audit`/`outdated`, local builds (`make`/`gradle`), LSP-backed symbol resolution. Each command detects environment via `~/.claude/cache/env-detect.json` (or `which gh` fallback) and skips unavailable steps with a note in the report. |
| **IDE integrations (VS Code / JetBrains)** | ✅ Full | Same as desktop. |

## `/pattern-check` memory

`/pattern-check` bootstraps `.pattern-check/learned.md` at the repo root on first run and appends `.pattern-check/` to `.git/info/exclude` (never `.gitignore`). Each run reads prior learnings and appends new verified patterns (≥2 sources across modules, dated, confidence tagged). Over time, each run starts smarter.

If you want learnings shared across collaborators instead of local-only, commit `.pattern-check/learned.md` manually — the plugin won't force either choice.

## Requirements

Plugin-bundled (works everywhere):
- Claude Code with plugin support

External tools (used where available, auto-skipped on cloud):
- `gh` CLI — LOCAL only
- `semgrep` — LOCAL only (install: `brew install semgrep`)
- `npm` / `npx` — LOCAL only, for JS/TS projects
- Serena MCP + language servers — LOCAL only, for LSP-backed symbol resolution
- `make` / `./gradlew` / `pytest` etc. — whatever your project uses for build/test verification

Nothing external is **required** — commands detect what's available and adapt.

## License

MIT
