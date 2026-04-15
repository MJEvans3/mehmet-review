---
name: pr
description: "Commit, push, and create a pull request in one step. Stages changes, writes a well-formatted commit message, pushes the branch, and creates a PR with summary and test plan using gh CLI. Use when the user says 'create a PR', 'open a pull request', 'push and create PR', 'ship it', 'let's PR this', or is done with their work and ready to submit. Handles the full git flow from uncommitted changes to an open PR."
argument-hint: "[commit message or PR title]"
---

# Commit + Push + Create PR

One-step workflow from uncommitted changes to an open pull request.

## Arguments

`$ARGUMENTS` — Optional commit message or PR title. If not provided, auto-generate from the changes.

## Step 0: Detect Environment (MANDATORY — run this FIRST before anything else)

Read `~/.claude/cache/env-detect.json` (created automatically at session start by the env-detect hook):
```json
{"type": "LOCAL"|"CLOUD", "tools": {"gh": bool, "npm": bool, "npx": bool, "semgrep": bool}}
```
If the file doesn't exist, fall back to: `which gh 2>/dev/null && echo "LOCAL" || echo "CLOUD"`

**If type=LOCAL:** Use `gh` CLI for PR creation and GitHub operations.
**If type=CLOUD:** You are on Claude Code web. NEVER use `gh` commands — they will fail. Use GitHub MCP tools instead:
- `mcp__github__create_pull_request` instead of `gh pr create`
- `mcp__github__pull_request_read` instead of `gh pr view`
- `git` commands (status, diff, log, commit, push) still work on cloud
- Parse repo owner/name from `git remote get-url origin` for MCP tool parameters

## Step 1: Assess Current State

Run these in parallel:
- `git status` (no `-uall` flag) — see all changed/untracked files
- `git diff` + `git diff --staged` — see actual changes
- `git log --oneline -10` — recent commits for message style reference
- `git branch --show-current` — current branch name
- `git log main..HEAD --oneline` — all commits on this branch

If on `main`, stop and ask the user to create a feature branch first. Never push directly to main.

## Step 2: Pre-Flight Check

Quick sanity gate before committing. Scan the diff (`git diff` + `git diff --staged` + untracked files) for:

- **Debug code**: `console.log`, `console.warn`, `console.error` (unless in a proper error handler), `debugger`, `// @ts-ignore` without explanation
- **Leftover TODOs**: `TODO`, `FIXME`, `HACK`, `XXX` in newly added lines (ignore pre-existing ones — only check the `+` lines in the diff)
- **Secrets**: hardcoded API keys, tokens, passwords, `.env` values pasted into source files
- **Test artifacts**: `.only` on test cases (`describe.only`, `it.only`, `test.only`)

If any issues are found:
1. List them with file and line number
2. Ask the user: "Found X pre-flight issues. Fix before continuing, or proceed anyway?"
3. If the user says fix, fix them, then re-run the check
4. If the user says proceed, continue to Step 3

Also run `npx jest --no-coverage` to verify tests pass (skip on CLOUD if npx unavailable). If tests fail, warn the user and ask whether to proceed or fix first.

## Step 3: Stage and Commit

1. Review all changes and identify what should be committed
2. Warn about and exclude sensitive files (`.env`, credentials, API keys)
3. Stage relevant files by name (avoid `git add -A` or `git add .`)
4. Write a commit message that:
   - Follows the repo's existing style (check git log)
   - Uses conventional commit format: `type(scope): description`
   - Types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `style`, `perf`
   - Focuses on **why** not **what**
   - Stays under 72 chars for the subject line
   - Adds body with details if the change is non-trivial
5. If `$ARGUMENTS` was provided, use it as the basis for the commit message

Create the commit with:
```
git commit -m "$(cat <<'EOF'
type(scope): description

Body if needed.

Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>
EOF
)"
```

## Step 4: Push

```bash
git push -u origin $(git branch --show-current)
```

If the push fails due to diverged history, inform the user — never force push without explicit permission.

## Step 5: Create PR

Analyze ALL commits on the branch (not just the latest) to write the PR.

PR title rules:
- Under 70 chars
- No period at the end
- Use imperative mood ("Add feature" not "Added feature")

PR body format:
```
## Summary
- [1-3 bullet points covering all changes on the branch]

## Changes
- [file-level or feature-level breakdown]

## Test plan
- [ ] [specific testing steps]
- [ ] [edge cases to verify]
- [ ] [run `npx jest --no-coverage` and verify all tests pass]

Generated with [Claude Code](https://claude.com/claude-code)
```

**If ENV=LOCAL:**
```bash
gh pr create --title "the pr title" --body "$(cat <<'EOF'
[PR body here]
EOF
)"
```

**If ENV=CLOUD:**
Parse owner and repo from `git remote get-url origin`, then use `mcp__github__create_pull_request` with:
- `owner`: repo owner
- `repo`: repo name
- `title`: PR title
- `body`: PR body (same format as above)
- `head`: current branch name
- `base`: "main"

## Step 6: Auto-Merge (if clean)

After the PR is created, check if the pre-flight (Step 2) found **zero issues** and tests passed:

**If clean (no pre-flight issues, tests passed):**
- **LOCAL:** `gh pr merge <number> --squash --auto` (enables auto-merge once CI passes)
- **CLOUD:** `mcp__github__merge_pull_request` with `merge_method: "squash"` — but only if no required status checks are pending. If checks are required, inform the user: "PR created and clean — it will merge automatically once CI passes."

**If there were pre-flight issues** (even if the user chose to proceed anyway):
- Do NOT auto-merge
- Report: "PR created but skipping auto-merge — pre-flight found issues that were bypassed."

**If `--no-merge` was passed as argument:**
- Skip this step entirely

## Step 7: Report

Output the PR URL and:
- Whether auto-merge was enabled or skipped (and why)
- Brief summary of what was submitted

## Safety Rules

- Never push to `main` or `master` directly
- Never force push unless the user explicitly asks
- Never skip git hooks (no `--no-verify`)
- Never commit `.env`, `.env.local`, credentials, or API keys
- If pre-commit hooks fail, fix the issue and create a NEW commit (don't amend)
- Always stage files by name, not with `-A` or `.`
