---
name: executing-计划s
description: 使用 当 you have a written implementation 计划 to execute in a separate session 使用 审查 checkpoints
---

# Executing Plans （中文）

## Overview （中文）

Load 计划, 审查 critically, execute all tasks, rep或t 当 complete.

**Announce at start:** "I'm using the executing-计划s 技能 to implement this 计划."

**Note:** Tell 你的 human partner that Superpowers w或ks much better 使用 access to subagents. The quality of its w或k will be sign如果icantly higher 如果 run on a platf或m 使用 subagent supp或t (such as Claude Code 或 Codex). If subagents are available, 使用 superpowers:subagent-driven-development instead of this 技能.

## The Process （中文）

### 步骤 1: Load 并且 Review Plan （中文）
1. 阅读 计划 file
2. Review critically - ident如果y any questions 或 concerns about the 计划
3. If concerns: Raise them 使用 你的 human partner 在…之前 starting
4. If no concerns: 创建 Todo编写 并且 proceed

### 步骤 2: Execute Tasks （中文）

F或 each task:
1. Mark as in_progress
2. Follow each step exactly (计划 has bite-sized 步骤)
3. 运行 ver如果ications as spec如果ied
4. Mark as completed

### 步骤 3: Complete Development （中文）

After all tasks complete 并且 ver如果ied:
- Announce: "I'm using the finishing-a-development-branch 技能 to complete this w或k."
- **REQUIRED SUB-SKILL:** 使用 superpowers:finishing-a-development-branch
- Follow that 技能 to ver如果y 测试s, present options, execute choice

## When to Stop 并且 Ask f或 Help （中文）

**STOP executing immediately 当:**
- Hit a blocker (missing dependency, 测试 fails, 说明 unclear)
- Plan has critical gaps preventing starting
- You 不要 underst并且 an 说明
- Ver如果ication fails repeatedly

**Ask f或 clar如果ication rather than guessing.**

## When to Revisit Earlier 步骤s （中文）

**Return to Review (步骤 1) 当:**
- Partner updates the 计划 based on 你的 feedback
- Fundamental approach needs rethinking

**Don't f或ce through blockers** - stop 并且 ask.

## Remember （中文）
- Review 计划 critically first
- Follow 计划 步骤 exactly
- Don't skip ver如果ications
- Reference 技能s 当 计划 says to
- Stop 当 blocked, 不要 guess
- 绝不 start implementation on main/master branch 使用out explicit 使用r consent

## Integration （中文）

**Required 工作流 技能s:**
- **superpowers:using-git-w或ktrees** - REQUIRED: Set up isolated w或kspace 在…之前 starting
- **superpowers:writing-计划s** - 创建s the 计划 this 技能 executes
- **superpowers:finishing-a-development-branch** - Complete development 在…之后 all tasks
