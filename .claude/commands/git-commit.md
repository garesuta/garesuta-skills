# Commit Command

**IMPORTANT: This command ONLY runs when explicitly invoked via `/commit`. Do NOT auto-commit after code modifications. Wait for user to explicitly run `/commit`.**

Goal: Safe, attributed git commit for the configured git user.

## 0. CLI Stability - CRITICAL

**NEVER run git commands in parallel** - this causes CLI hangs. Run ALL commands sequentially.

**Avoid large output:**
- Use `git diff --stat` for overview (NOT full `git diff`)
- Use `Read` tool to view specific changed files if needed
- Always set timeout (5-10 seconds) on git commands
- Never run multiple Bash tools in parallel for git operations

**Command pattern:**
```bash
# ✅ CORRECT - sequential with --stat
git --no-pager status --short
# then
git --no-pager diff --stat
# then
git --no-pager log --oneline -5

# ❌ WRONG - parallel calls or full diff
# Running status, diff, and log in parallel
# Using git diff without --stat (outputs entire file contents)
```

## 1. Identity & Attribution
- **Author**: Use `git config user.name` & `git config user.email` (linked GitHub account)
- **Credit**: No co-authors/AI attribution unless requested

## 2. Safety Protocols

**Forbidden Files:**
- Secrets: `.env`, `.env.*`, `*.pem`, `*.key`, `id_rsa`, `secrets.*`, `credentials.*`
- Logs: `*.log`, `npm-debug.log`, `yarn-error.log`
- System: `.DS_Store`, `node_modules/`, `dist/`, `build/`, `__pycache__/`, `.venv/`

**Critical Flags:**
- No `--no-verify` (hooks must pass)
- No `--no-gpg-sign` (sign if GPG configured)
- No `--amend` (unless fixing immediate prev commit)

## 3. NO VERSION BUMPING - CRITICAL

**NEVER touch `package.json` version field.** Version bumping is handled ONLY by `/push` command.

- Do NOT modify `"version"` in `package.json`
- Do NOT run `npm version`
- Do NOT create versioned sections in CHANGELOG.md (e.g., `## [1.x.x]`)
- ONLY add entries under the existing `## [Unreleased]` section in CHANGELOG.md

## 4. Execution Flow

**Run each step SEQUENTIALLY (one at a time, never parallel):**

1. `git --no-pager status --short` - check state (timeout: 5s)
2. `git --no-pager diff --stat` - review summary (**stop** if secrets/debug found)
3. `git --no-pager log --oneline -5` - check recent commits for message style
4. If need to see file contents, use `Read` tool on specific files (NOT `git diff`)
5. Stage: `git add <specific-files>` (avoid `git add .` or `-A`)
6. Construct message (Conventional Commits)
7. `git commit -m "..."`
8. Update CHANGELOG.md - add entry to `## [Unreleased]` section (Section 6)
9. `git add CHANGELOG.md && git commit --amend --no-edit`
10. `git --no-pager status --short` - verify (timeout: 5s)

## 5. Commit Message Standard

**Format**: `<type>(<scope>): <description>`

| Type | Desc |
|------|------|
| feat | new feature |
| fix | bug fix |
| docs | docs only |
| style | formatting |
| refactor | no fix/feat |
| perf | performance |
| test | tests |
| build | build/deps |
| ci | CI config |
| chore | other |
| revert | revert commit |

**Rules**: Imperative mood, no period, max 72 chars, scope opt but recommended

## 6. Changelog (REQUIRED)

After EVERY commit → update `CHANGELOG.md` by adding entry to `## [Unreleased]` section.

### Always Add to [Unreleased]

- Find `## [Unreleased]` section at the top of CHANGELOG.md
- Add your entry under the appropriate category (Added/Changed/Fixed)
- **NEVER create version sections** - that's done by `/push`

### If CHANGELOG.md missing, create:

```markdown
# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/), [SemVer](https://semver.org/)

## [Unreleased]

### Added

### Changed

### Fixed
```

### Type → Category Map

| Type | Category |
|------|----------|
| feat | Added |
| fix | Fixed |
| docs/style/refactor/perf/test/build/ci/chore | Changed |
| security | Security |
| deprecate | Deprecated |
| remove | Removed |

### Entry Format

- w/ scope: `- **scope**: Description`
- w/o scope: `- Description`

### Commit Changelog

```bash
git add CHANGELOG.md
git commit --amend --no-edit
```

## 7. Grouping

- **Atomic**: Split unrelated changes into separate commits
- **Ask**: "Changes in X & Y. Separate commits?"

## 8. README Updates

### When to Update:
- `feat`: usage/API/feature docs
- Breaking changes: install/config/migration
- New deps: requirements
- New commands: usage section
- Deprecated: mark in docs

### Skip Update:
- Bug fixes (no behavior change)
- Internal refactors
- Test additions
- Style changes

### If Needed:
1. Ask: "README needs updating?"
2. If YES: targeted updates only
3. Commit: `docs(readme): update for <change>`
