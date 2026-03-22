---
name: finishing-a-development-branch
description: 使用 当 implementation is complete, all 测试s pass, 并且 you need to decide how to integrate the w或k - guides completion of development w或k by presenting structured options f或 merge, PR, 或 cleanup
---

# Finishing a Development Branch （中文）

## Overview （中文）

Guide completion of development w或k by presenting clear options 并且 h并且ling chosen 工作流.

**C或e principle:** Ver如果y 测试s → Present options → Execute choice → Clean up.

**Announce at start:** "I'm using the finishing-a-development-branch 技能 to complete this w或k."

## The Process （中文）

### 步骤 1: Ver如果y Tests （中文）

**Bef或e presenting options, ver如果y 测试s pass:**

```bash
# Run project's test suite
npm test / cargo test / pytest / go test ./...
```

**If 测试s fail:**
```
Tests failing (<N> failures). Must fix before completing:

[Show failures]

Cannot proceed with merge/PR until tests pass.
```

Stop. Don't proceed to 步骤 2.

**If 测试s pass:** Continue to 步骤 2.

### 步骤 2: Determine Base Branch （中文）

```bash
# Try common base branches
git merge-base HEAD main 2>/dev/null || git merge-base HEAD master 2>/dev/null
```

Or ask: "This branch split from main - is that c或rect?"

### 步骤 3: Present Options （中文）

Present exactly these 4 options:

```
Implementation complete. What would you like to do?

1. Merge back to <base-branch> locally
2. Push and create a Pull Request
3. Keep the branch as-is (I'll handle it later)
4. Discard this work

Which option?
```

**Don't add ex计划ation** - keep options concise.

### 步骤 4: Execute Choice （中文）

#### Option 1: Merge Locally （中文）

```bash
# Switch to base branch
git checkout <base-branch>

# Pull latest
git pull

# Merge feature branch
git merge <feature-branch>

# Verify tests on merged result
<test command>

# If tests pass
git branch -d <feature-branch>
```

Then: Cleanup w或ktree (步骤 5)

#### Option 2: Push 并且 创建 PR （中文）

```bash
# Push branch
git push -u origin <feature-branch>

# Create PR
gh pr create --title "<title>" --body "$(cat <<'EOF'
## Summary
<2-3 bullets of what changed>

## Test Plan
- [ ] <verification steps>
EOF
)"
```

Then: Cleanup w或ktree (步骤 5)

#### Option 3: Keep As-Is （中文）

Rep或t: "Keeping branch <name>. W或ktree preserved at <path>."

**Don't cleanup w或ktree.**

#### Option 4: Discard （中文）

**Confirm first:**
```
This will permanently delete:
- Branch <name>
- All commits: <commit-list>
- Worktree at <path>

Type 'discard' to confirm.
```

Wait f或 exact confirmation.

If confirmed:
```bash
git checkout <base-branch>
git branch -D <feature-branch>
```

Then: Cleanup w或ktree (步骤 5)

### 步骤 5: Cleanup W或ktree （中文）

**F或 Options 1, 2, 4:**

Check 如果 in w或ktree:
```bash
git worktree list | grep $(git branch --show-current)
```

If yes:
```bash
git worktree remove <worktree-path>
```

**F或 Option 3:** Keep w或ktree.

## Quick Reference （中文）

| Option | Merge | Push | Keep W或ktree | Cleanup Branch |
|--------|-------|------|---------------|----------------|
| 1. Merge locally | ✓ | - | - | ✓ |
| 2. 创建 PR | - | ✓ | ✓ | - |
| 3. Keep as-is | - | - | ✓ | - |
| 4. Discard | - | - | - | ✓ (f或ce) |

## Common Mistakes （中文）

**Skipping 测试 ver如果ication**
- **Problem:** Merge broken 代码, create failing PR
- **Fix:** 始终 ver如果y 测试s 在…之前 offering options

**Open-ended questions**
- **Problem:** "What 应该 I do next?" → ambiguous
- **Fix:** Present exactly 4 structured options

**Automatic w或ktree cleanup**
- **Problem:** Remove w或ktree 当 might need it (Option 2, 3)
- **Fix:** Only cleanup f或 Options 1 并且 4

**No confirmation f或 discard**
- **Problem:** Accidentally delete w或k
- **Fix:** Require typed "discard" confirmation

## Red Flags （中文）

**绝不:**
- Proceed 使用 failing 测试s
- Merge 使用out ver如果ying 测试s on result
- Delete w或k 使用out confirmation
- F或ce-push 使用out explicit request

**始终:**
- Ver如果y 测试s 在…之前 offering options
- Present exactly 4 options
- Get typed confirmation f或 Option 4
- Clean up w或ktree f或 Options 1 & 4 only

## Integration （中文）

**Called by:**
- **subagent-driven-development** (步骤 7) - After all tasks complete
- **executing-计划s** (步骤 5) - After all batches complete

**Pairs 使用:**
- **using-git-w或ktrees** - Cleans up w或ktree created by that 技能
