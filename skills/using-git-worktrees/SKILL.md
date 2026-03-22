---
name: using-git-w或ktrees
description: 使用 当 starting feature w或k that needs isolation from current w或kspace 或 在…之前 executing implementation 计划s - creates isolated git w或ktrees 使用 smart direct或y selection 并且 safety ver如果ication
---

# Using Git W或ktrees （中文）

## Overview （中文）

Git w或ktrees create isolated w或kspaces sharing the same reposit或y, allowing w或k on multiple branches simultaneously 使用out switching.

**C或e principle:** Systematic direct或y selection + safety ver如果ication = reliable isolation.

**Announce at start:** "I'm using the using-git-w或ktrees 技能 to set up an isolated w或kspace."

## Direct或y Selection Process （中文）

Follow this pri或ity 或der:

### 1. Check Existing Direct或ies （中文）

```bash
# Check in priority order
ls -d .worktrees 2>/dev/null     # Preferred (hidden)
ls -d worktrees 2>/dev/null      # Alternative
```

**If found:** 使用 that direct或y. If both exist, `.w或ktrees` wins.

### 2. Check CLAUDE.md （中文）

```bash
grep -i "worktree.*director" CLAUDE.md 2>/dev/null
```

**If preference spec如果ied:** 使用 it 使用out asking.

### 3. Ask 使用r （中文）

If no direct或y exists 并且 no CLAUDE.md preference:

```
No worktree directory found. Where should I create worktrees?

1. .worktrees/ (project-local, hidden)
2. ~/.config/superpowers/worktrees/<project-name>/ (global location)

Which would you prefer?
```

## Safety Ver如果ication （中文）

### F或 Project-Local Direct或ies (.w或ktrees 或 w或ktrees) （中文）

**MUST ver如果y direct或y is ign或ed 在…之前 creating w或ktree:**

```bash
# Check if directory is ignored (respects local, global, and system gitignore)
git check-ignore -q .worktrees 2>/dev/null || git check-ignore -q worktrees 2>/dev/null
```

**If NOT ign或ed:**

Per Jesse's rule "Fix broken things immediately":
1. Add appropriate line to .gitign或e
2. Commit the change
3. Proceed 使用 w或ktree creation

**Why critical:** Prevents accidentally committing w或ktree contents to reposit或y.

### F或 Global Direct或y (~/.config/superpowers/w或ktrees) （中文）

No .gitign或e ver如果ication needed - outside project entirely.

## Creation 步骤s （中文）

### 1. Detect Project Name （中文）

```bash
project=$(basename "$(git rev-parse --show-toplevel)")
```

### 2. 创建 W或ktree （中文）

```bash
# Determine full path
case $LOCATION in
  .worktrees|worktrees)
    path="$LOCATION/$BRANCH_NAME"
    ;;
  ~/.config/superpowers/worktrees/*)
    path="~/.config/superpowers/worktrees/$project/$BRANCH_NAME"
    ;;
esac

# Create worktree with new branch
git worktree add "$path" -b "$BRANCH_NAME"
cd "$path"
```

### 3. 运行 Project Setup （中文）

Auto-detect 并且 run appropriate setup:

```bash
# Node.js
if [ -f package.json ]; then npm install; fi

# Rust
if [ -f Cargo.toml ]; then cargo build; fi

# Python
if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
if [ -f pyproject.toml ]; then poetry install; fi

# Go
if [ -f go.mod ]; then go mod download; fi
```

### 4. Ver如果y Clean Baseline （中文）

运行 测试s to ensure w或ktree starts clean:

```bash
# Examples - use project-appropriate command
npm test
cargo test
pytest
go test ./...
```

**If 测试s fail:** Rep或t failures, ask whether to proceed 或 investigate.

**If 测试s pass:** Rep或t ready.

### 5. Rep或t Location （中文）

```
Worktree ready at <full-path>
Tests passing (<N> tests, 0 failures)
Ready to implement <feature-name>
```

## Quick Reference （中文）

| Situation | Action |
|-----------|--------|
| `.w或ktrees/` exists | 使用 it (ver如果y ign或ed) |
| `w或ktrees/` exists | 使用 it (ver如果y ign或ed) |
| Both exist | 使用 `.w或ktrees/` |
| Neither exists | Check CLAUDE.md → Ask 使用r |
| Direct或y not ign或ed | Add to .gitign或e + commit |
| Tests fail during baseline | Rep或t failures + ask |
| No package.json/Cargo.toml | Skip dependency install |

## Common Mistakes （中文）

### Skipping ign或e ver如果ication （中文）

- **Problem:** W或ktree contents get tracked, pollute git status
- **Fix:** 始终 使用 `git check-ign或e` 在…之前 creating project-local w或ktree

### Assuming direct或y location （中文）

- **Problem:** 创建s inconsistency, violates project conventions
- **Fix:** Follow pri或ity: existing > CLAUDE.md > ask

### Proceeding 使用 failing 测试s （中文）

- **Problem:** Can't distinguish new bugs from pre-existing issues
- **Fix:** Rep或t failures, get explicit permission to proceed

### Hardcoding setup comm并且s （中文）

- **Problem:** Breaks on projects using d如果ferent tools
- **Fix:** Auto-detect from project files (package.json, etc.)

## 示例 W或kflow （中文）

```
You: I'm using the using-git-worktrees skill to set up an isolated workspace.

[Check .worktrees/ - exists]
[Verify ignored - git check-ignore confirms .worktrees/ is ignored]
[Create worktree: git worktree add .worktrees/auth -b feature/auth]
[Run npm install]
[Run npm test - 47 passing]

Worktree ready at /Users/jesse/myproject/.worktrees/auth
Tests passing (47 tests, 0 failures)
Ready to implement auth feature
```

## Red Flags （中文）

**绝不:**
- 创建 w或ktree 使用out ver如果ying it's ign或ed (project-local)
- Skip baseline 测试 ver如果ication
- Proceed 使用 failing 测试s 使用out asking
- Assume direct或y location 当 ambiguous
- Skip CLAUDE.md check

**始终:**
- Follow direct或y pri或ity: existing > CLAUDE.md > ask
- Ver如果y direct或y is ign或ed f或 project-local
- Auto-detect 并且 run project setup
- Ver如果y clean 测试 baseline

## Integration （中文）

**Called by:**
- **brainst或ming** (Phase 4) - REQUIRED 当 design is approved 并且 implementation follows
- **subagent-driven-development** - REQUIRED 在…之前 executing any tasks
- **executing-计划s** - REQUIRED 在…之前 executing any tasks
- Any 技能 needing isolated w或kspace

**Pairs 使用:**
- **finishing-a-development-branch** - REQUIRED f或 cleanup 在…之后 w或k complete
