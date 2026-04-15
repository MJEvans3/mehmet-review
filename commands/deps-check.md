---
name: deps-check
description: "Dependency health check: supply chain risk audit, outdated package detection, and pinned version validation. Use when the user asks to 'check dependencies', 'audit packages', 'check for outdated deps', 'are my dependencies safe', 'dependency health', or before upgrading any packages. Also useful to run periodically (monthly) to catch abandoned or vulnerable dependencies."
argument-hint: "[--update] [package-name]"
---

# Dependency Health Check

Comprehensive dependency audit covering security, freshness, and version pin compliance.

## Step 0: Detect Environment (MANDATORY — run this FIRST before anything else)

Read `~/.claude/cache/env-detect.json` (created automatically at session start by the env-detect hook):
```json
{"type": "LOCAL"|"CLOUD", "tools": {"gh": bool, "npm": bool, "npx": bool, "semgrep": bool}}
```
If the file doesn't exist, fall back to: `which npm 2>/dev/null && echo "LOCAL" || echo "CLOUD"`

**If type=LOCAL:** Use `npm outdated`, `npm audit`, and other npm CLI commands directly.
**If type=CLOUD:** You are on Claude Code web. NEVER use `npm` or `gh` commands — they will fail. Instead:
- Read `package.json` directly via file read to get dependency list and versions
- Read `package-lock.json` for transitive dependency info
- Use web search or `mcp__github__get_file_contents` to check latest package versions
- The `/supply-chain-risk-auditor` skill works on both environments (reads files directly)
- Skip `--update` flag functionality on cloud (can't run npm install)

## Step 1: Supply Chain Risk Assessment

Run `/supply-chain-risk-auditor` on `package.json` to identify:
- Dependencies at risk of maintainer takeover (single maintainer, abandoned)
- Packages with known vulnerabilities
- Typosquatting risks in dependency names
- Transitive dependencies with elevated risk

## Step 2: Outdated Package Check

**If LOCAL:** Run `npm outdated` to identify packages with available updates.
**If CLOUD:** Read `package.json`, list all dependencies and their current versions. Note that exact version checking is limited without npm CLI.

**Critical distinction**: Some packages are intentionally pinned. Do NOT flag these as outdated:

| Package | Pinned Version | Reason |
|---|---|---|
| `expo` | `~54.0.33` | SDK compatibility |
| `react-native-screens` | `~4.16.0` | Expo SDK 54 requirement |
| `react-native-reanimated` | `~4.1.1` | Expo SDK 54 requirement |
| `react-native-worklets` | `0.5.1` | Reanimated 4 compatibility |
| `tailwindcss` | `^3` | NativeWind v4 requires TW3, not TW4 |

For pinned packages, only flag if:
- A security vulnerability exists in the pinned version
- The pin constraint allows a patch update that's available

For non-pinned packages, report updates grouped by:
- **Security patches** (high priority)
- **Minor updates** (new features, usually safe)
- **Major updates** (breaking changes, needs investigation)

## Step 3: Audit npm

**If LOCAL:** Run `npm audit` to check for known vulnerabilities in the dependency tree.
**If CLOUD:** Skip this step. Note in report: "npm audit unavailable on cloud — run `/deps-check` locally for full vulnerability scan."

Classify findings:
- **Critical/High**: Must fix — look for available patches or alternative packages
- **Moderate**: Should fix — check if the vulnerability applies to your usage
- **Low**: Informational — fix when convenient

## Step 4: Unified Report

```
## Dependency Health Report

### Environment
- Local/Cloud: [LOCAL or CLOUD]
- npm CLI: [available or unavailable]

### Summary
- Total dependencies: X direct, Y transitive
- Supply chain risks: X
- Outdated packages: X (Y with security patches) [or "check locally for full data"]
- npm audit findings: X (Y critical, Z high) [or "run locally"]

### Action Required (security)
[packages with known vulnerabilities — include fix command]

### Supply Chain Risks
[packages with elevated takeover or abandonment risk]

### Available Updates
#### Security patches
[list with `npm install pkg@version` commands]

#### Minor updates (safe to update)
[list]

#### Major updates (breaking — investigate first)
[list with links to changelogs]

### Pinned Packages Status
[confirm each pinned package is within its allowed range]

### Recommended Actions
1. [prioritized steps]
```

## Step 5: Auto-Fix (if --update flag, LOCAL only)

If `--update` was passed and ENV=LOCAL:
1. Install security patches automatically: `npm update <pkg>` for each
2. Run `npx jest --no-coverage` to verify nothing broke
3. If tests pass, report success
4. If tests fail, revert and report which update caused the failure

If ENV=CLOUD and `--update` was passed, inform the user: "Auto-update requires npm CLI. Run `/deps-check --update` locally instead."

If a specific package name was provided as argument, only check/update that package.

## Notes

- This project uses npm (not yarn or pnpm) — always use `npm` commands when available
- `package-lock.json` changes are expected when updating — commit them alongside package.json
- Expo SDK upgrades are a special process — don't attempt them here, just flag if one is available
