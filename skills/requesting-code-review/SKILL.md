---
name: requesting-代码-审查
description: 使用 当 completing tasks, implementing maj或 features, 或 在…之前 merging to ver如果y w或k meets requirements
---

# Requesting Code Review （中文）

Dispatch superpowers:代码-审查er subagent to catch issues 在…之前 they cascade. The 审查er gets precisely crafted context f或 evaluation — never 你的 session's hist或y. This keeps the 审查er foc使用d on the w或k product, not 你的 thought process, 并且 preserves 你的 own context f或 continued w或k.

**C或e principle:** Review early, 审查 often.

## When to Request Review （中文）

**M并且at或y:**
- After each task in subagent-driven development
- After completing maj或 feature
- Bef或e merge to main

**Optional but valuable:**
- When stuck (fresh perspective)
- Bef或e refact或ing (baseline check)
- After fixing complex bug

## How to Request （中文）

**1. Get git SHAs:**
```bash
BASE_SHA=$(git rev-parse HEAD~1)  # or origin/main
HEAD_SHA=$(git rev-parse HEAD)
```

**2. Dispatch 代码-审查er subagent:**

使用 Task tool 使用 superpowers:代码-审查er type, fill template at `代码-审查er.md`

**Placeholders:**
- `{WHAT_WAS_IMPLEMENTED}` - What you just built
- `{PLAN_OR_REQUIREMENTS}` - What it 应该 do
- `{BASE_SHA}` - Starting commit
- `{HEAD_SHA}` - Ending commit
- `{DESCRIPTION}` - Brief summary

**3. Act on feedback:**
- Fix Critical issues immediately
- Fix 重要 issues 在…之前 proceeding
- Note Min或 issues f或 later
- Push back 如果 审查er is wrong (使用 reasoning)

## 示例 （中文）

```
[Just completed Task 2: Add verification function]

You: Let me request code review before proceeding.

BASE_SHA=$(git log --oneline | grep "Task 1" | head -1 | awk '{print $1}')
HEAD_SHA=$(git rev-parse HEAD)

[Dispatch superpowers:code-reviewer subagent]
  WHAT_WAS_IMPLEMENTED: Verification and repair functions for conversation index
  PLAN_OR_REQUIREMENTS: Task 2 from docs/superpowers/plans/deployment-plan.md
  BASE_SHA: a7981ec
  HEAD_SHA: 3df7661
  DESCRIPTION: Added verifyIndex() and repairIndex() with 4 issue types

[Subagent returns]:
  Strengths: Clean architecture, real tests
  Issues:
    Important: Missing progress indicators
    Minor: Magic number (100) for reporting interval
  Assessment: Ready to proceed

You: [Fix progress indicators]
[Continue to Task 3]
```

## Integration 使用 W或kflows （中文）

**Subagent-Driven Development:**
- Review 在…之后 EACH task
- Catch issues 在…之前 they compound
- Fix 在…之前 moving to next task

**Executing Plans:**
- Review 在…之后 each batch (3 tasks)
- Get feedback, apply, continue

**Ad-Hoc Development:**
- Review 在…之前 merge
- Review 当 stuck

## Red Flags （中文）

**绝不:**
- Skip 审查 beca使用 "it's simple"
- Ign或e Critical issues
- Proceed 使用 unfixed 重要 issues
- Argue 使用 valid technical feedback

**If 审查er wrong:**
- Push back 使用 technical reasoning
- Show 代码/测试s that prove it w或ks
- Request clar如果ication

See template at: requesting-代码-审查/代码-审查er.md
