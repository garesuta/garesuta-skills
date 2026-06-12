# Push Command

**IMPORTANT: This command ONLY runs when explicitly invoked via `/push`. Do NOT auto-push after commits or modifications. Wait for user to explicitly run `/push`.**

Goal: Safe git push with version bump selection via user prompt and changelog versioning.

## 0. CLI Stability - CRITICAL

**NEVER run git commands in parallel** - this causes CLI hangs. Run ALL commands sequentially.

**All git commands MUST use:**
- `--no-pager` flag to prevent pager from opening
- Timeout of 5-10 seconds
- Sequential execution (one command at a time)

```bash
# ✅ CORRECT
git --no-pager status --porcelain
git --no-pager fetch origin
git --no-pager log --oneline -5

# ❌ WRONG - parallel or missing --no-pager
git status  # May open pager
# Running multiple git commands in parallel
```

## 1. Pre-Push Checks

**Run each step SEQUENTIALLY:**

### Step 1: Check Uncommitted Changes
```bash
git --no-pager status --porcelain
```

**If output not empty (uncommitted changes exist):**
- Ask user: "You have uncommitted changes. Run /commit first?"
- **If YES**: Execute commit command via `.claude/commands/git-commit.md`, then continue
- **If NO**: Abort push with message "Push cancelled - uncommitted changes exist"

### Step 2: Check Remote Differences
```bash
git --no-pager fetch origin
git --no-pager log origin/$(git branch --show-current)..HEAD --oneline
```

**If no commits ahead of origin:**
- Inform user: "Nothing to push - branch is up to date with origin"
- Exit

## 2. Version Bump Selection - USE AskUserQuestion TOOL

**REQUIRED: Always ask the user which version bump they want using the AskUserQuestion tool.**

### Step 1: Analyze Changes
1. Read current version: `node -p "require('./package.json').version"`
2. Review commits since last push: `git --no-pager log origin/$(git branch --show-current)..HEAD --oneline`
3. Determine your **suggested** bump based on changes

### Step 2: Suggest Version Bump

Analyze the commits and suggest based on:

| Suggested Bump | When to Suggest |
|----------------|-----------------|
| **+letter** (Recommended for most) | Bug fixes, small features, style changes, single file changes |
| **+0.0.1 (patch)** | After letter 'z', or bundled small features |
| **+0.1.0 (minor)** | New page/section, major feature, significant changes |
| **+1.0.0 (major)** | Breaking changes only (rarely suggest this) |

### Step 3: Ask User with AskUserQuestion Tool

**MUST use the AskUserQuestion tool** with this format:

```
Use AskUserQuestion tool with:
- question: "Which version bump do you want? Current: X.X.X"
- header: "Version"
- options (put your suggested option FIRST with "(Recommended)" suffix):
  1. Your suggested option (Recommended) - e.g., "+letter: X.X.Xa" with description
  2. +letter: X.X.X → X.X.Xa - "Small change, bug fix, style tweak"
  3. +patch: X.X.X → X.X.Y - "Bundled features, after letter 'z'"
  4. +minor: X.X.X → X.Y.0 - "New section, major feature"
```

**Example AskUserQuestion call:**
```json
{
  "questions": [{
    "question": "Which version bump? Current: 1.5.11i",
    "header": "Version",
    "options": [
      {"label": "+letter: 1.5.11j (Recommended)", "description": "Small change - style improvements"},
      {"label": "+patch: 1.5.12", "description": "Bundled features or after letter 'z'"},
      {"label": "+minor: 1.6.0", "description": "New section or major feature"}
    ],
    "multiSelect": false
  }]
}
```

### Step 4: Apply Version Bump

Based on user's selection:

**+letter (a-z):**
- Use Edit tool to update `"version"` in package.json
- 1.5.11 → 1.5.11a, 1.5.11a → 1.5.11b, ..., 1.5.11z → 1.5.12

**+patch:**
```bash
npm version patch --no-git-tag-version
```

**+minor:**
```bash
npm version minor --no-git-tag-version
```

**+major (rare):**
```bash
npm version major --no-git-tag-version
```

## 3. Update CHANGELOG.md

### Step 1: Get New Version
```bash
node -p "require('./package.json').version"
```

### Step 2: Convert [Unreleased] to Version Section

1. Find `## [Unreleased]` section
2. Move its content to a new version section with today's date
3. Create new empty `## [Unreleased]` section above

**Before:**
```markdown
## [Unreleased]

### Added
- Feature X
- Feature Y

### Fixed
- Bug Z

## [1.5.11h] - 2026-01-28
```

**After:**
```markdown
## [Unreleased]

### Added

### Changed

### Fixed

## [1.5.11i] - 2026-01-29

### Added
- Feature X
- Feature Y

### Fixed
- Bug Z

## [1.5.11h] - 2026-01-28
```

### Step 3: Commit Version Bump
```bash
git add package.json CHANGELOG.md
git commit -m "chore(release): bump version to X.X.X"
```

## 4. Execute Push

```bash
git --no-pager push origin $(git branch --show-current)
```

**On success:** "Successfully pushed to origin"

**On failure:** Display error, do not retry automatically

## 5. Execution Flow Summary

**Run each step SEQUENTIALLY (one at a time, never parallel):**

1. `git --no-pager status --porcelain` - check uncommitted (timeout: 5s)
2. **Ask**: "Uncommitted changes found. Run /commit?" (if applicable)
3. `git --no-pager fetch origin` - fetch remote (timeout: 10s)
4. `git --no-pager log origin/branch..HEAD --oneline` - check if ahead (timeout: 5s)
5. Read `package.json` - get current version
6. Analyze commits to determine suggested bump
7. **USE AskUserQuestion TOOL** - ask user which version bump with your suggestion marked "(Recommended)"
8. Apply version bump based on user selection
9. Update `CHANGELOG.md` - convert [Unreleased] to version section
10. `git add package.json CHANGELOG.md && git commit` - commit version bump
11. `git --no-pager push origin <branch>` - push all changes (timeout: 30s)
12. Confirm success

## 6. Safety Protocols

- Never force push (`--force` or `-f`)
- Never push to protected branches without confirmation
- Always fetch before comparing with origin
- Preserve all existing changelog entries
- **Always ask user for version bump selection** - never auto-select
