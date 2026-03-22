---
name: subagent-driven-development
description: 使用 当 executing implementation 计划s 使用 independent tasks in the current session
---

# Subagent-Driven Development （中文）

Execute 计划 by dispatching fresh subagent per task, 使用 two-stage 审查 在…之后 each: spec compliance 审查 first, 然后 代码 quality 审查.

**Why subagents:** You delegate tasks to specialized agents 使用 isolated context. By precisely crafting their 说明s 并且 context, you ensure they stay foc使用d 并且 succeed at their task. They 应该 never inherit 你的 session's context 或 hist或y — you construct exactly what they need. This also preserves 你的 own context f或 co或dination w或k.

**C或e principle:** Fresh subagent per task + two-stage 审查 (spec 然后 quality) = high quality, fast iteration

## When to 使用 （中文）

```dot
digraph when_to_use {
    "Have implementation plan?" [shape=diamond];
    "Tasks mostly independent?" [shape=diamond];
    "Stay in this session?" [shape=diamond];
    "subagent-driven-development" [shape=box];
    "executing-plans" [shape=box];
    "Manual execution or brainstorm first" [shape=box];

    "Have implementation plan?" -> "Tasks mostly independent?" [label="yes"];
    "Have implementation plan?" -> "Manual execution or brainstorm first" [label="no"];
    "Tasks mostly independent?" -> "Stay in this session?" [label="yes"];
    "Tasks mostly independent?" -> "Manual execution or brainstorm first" [label="no - tightly coupled"];
    "Stay in this session?" -> "subagent-driven-development" [label="yes"];
    "Stay in this session?" -> "executing-plans" [label="no - parallel session"];
}
```

**vs. Executing Plans (parallel session):**
- Same session (no context switch)
- Fresh subagent per task (no context pollution)
- Two-stage 审查 在…之后 each task: spec compliance first, 然后 代码 quality
- Faster iteration (no human-in-loop between tasks)

## The Process （中文）

```dot
digraph process {
    rankdir=TB;

    subgraph cluster_per_task {
        label="Per Task";
        "Dispatch implementer subagent (./implementer-prompt.md)" [shape=box];
        "Implementer subagent asks questions?" [shape=diamond];
        "Answer questions, provide context" [shape=box];
        "Implementer subagent implements, tests, commits, self-reviews" [shape=box];
        "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)" [shape=box];
        "Spec reviewer subagent confirms code matches spec?" [shape=diamond];
        "Implementer subagent fixes spec gaps" [shape=box];
        "Dispatch code quality reviewer subagent (./code-quality-reviewer-prompt.md)" [shape=box];
        "Code quality reviewer subagent approves?" [shape=diamond];
        "Implementer subagent fixes quality issues" [shape=box];
        "Mark task complete in TodoWrite" [shape=box];
    }

    "Read plan, extract all tasks with full text, note context, create TodoWrite" [shape=box];
    "More tasks remain?" [shape=diamond];
    "Dispatch final code reviewer subagent for entire implementation" [shape=box];
    "Use superpowers:finishing-a-development-branch" [shape=box style=filled fillcolor=lightgreen];

    "Read plan, extract all tasks with full text, note context, create TodoWrite" -> "Dispatch implementer subagent (./implementer-prompt.md)";
    "Dispatch implementer subagent (./implementer-prompt.md)" -> "Implementer subagent asks questions?";
    "Implementer subagent asks questions?" -> "Answer questions, provide context" [label="yes"];
    "Answer questions, provide context" -> "Dispatch implementer subagent (./implementer-prompt.md)";
    "Implementer subagent asks questions?" -> "Implementer subagent implements, tests, commits, self-reviews" [label="no"];
    "Implementer subagent implements, tests, commits, self-reviews" -> "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)";
    "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)" -> "Spec reviewer subagent confirms code matches spec?";
    "Spec reviewer subagent confirms code matches spec?" -> "Implementer subagent fixes spec gaps" [label="no"];
    "Implementer subagent fixes spec gaps" -> "Dispatch spec reviewer subagent (./spec-reviewer-prompt.md)" [label="re-review"];
    "Spec reviewer subagent confirms code matches spec?" -> "Dispatch code quality reviewer subagent (./code-quality-reviewer-prompt.md)" [label="yes"];
    "Dispatch code quality reviewer subagent (./code-quality-reviewer-prompt.md)" -> "Code quality reviewer subagent approves?";
    "Code quality reviewer subagent approves?" -> "Implementer subagent fixes quality issues" [label="no"];
    "Implementer subagent fixes quality issues" -> "Dispatch code quality reviewer subagent (./code-quality-reviewer-prompt.md)" [label="re-review"];
    "Code quality reviewer subagent approves?" -> "Mark task complete in TodoWrite" [label="yes"];
    "Mark task complete in TodoWrite" -> "More tasks remain?";
    "More tasks remain?" -> "Dispatch implementer subagent (./implementer-prompt.md)" [label="yes"];
    "More tasks remain?" -> "Dispatch final code reviewer subagent for entire implementation" [label="no"];
    "Dispatch final code reviewer subagent for entire implementation" -> "Use superpowers:finishing-a-development-branch";
}
```

## Model Selection （中文）

使用 the least powerful model that can h并且le each role to conserve cost 并且 increase speed.

**Mechanical implementation tasks** (isolated functions, clear specs, 1-2 files): 使用 a fast, cheap model. Most implementation tasks are mechanical 当 the 计划 is well-spec如果ied.

**Integration 并且 judgment tasks** (multi-file co或dination, pattern matching, debugging): 使用 a st并且ard model.

**Architecture, design, 并且 审查 tasks**: 使用 the most capable available model.

**Task complexity signals:**
- Touches 1-2 files 使用 a complete spec → cheap model
- Touches multiple files 使用 integration concerns → st并且ard model
- Requires design judgment 或 broad 代码base underst并且ing → most capable model

## H并且ling Implementer Status （中文）

Implementer subagents rep或t one of four stat使用s. H并且le each appropriately:

**DONE:** Proceed to spec compliance 审查.

**DONE_WITH_CONCERNS:** The implementer completed the w或k but flagged doubts. 阅读 the concerns 在…之前 proceeding. If the concerns are about c或rectness 或 scope, address them 在…之前 审查. If they're observations (e.g., "this file is getting large"), note them 并且 proceed to 审查.

**NEEDS_CONTEXT:** The implementer needs inf或mation that wasn't provided. Provide the missing context 并且 re-dispatch.

**BLOCKED:** The implementer cannot complete the task. Assess the blocker:
1. If it's a context problem, provide m或e context 并且 re-dispatch 使用 the same model
2. If the task requires m或e reasoning, re-dispatch 使用 a m或e capable model
3. If the task is too large, break it into smaller pieces
4. If the 计划 itself is wrong, escalate to the human

**绝不** ign或e an escalation 或 f或ce the same model to retry 使用out changes. If the implementer said it's stuck, something needs to change.

## 提示词 Templates （中文）

- `./implementer-prompt.md` - Dispatch implementer subagent
- `./spec-审查er-prompt.md` - Dispatch spec compliance 审查er subagent
- `./代码-quality-审查er-prompt.md` - Dispatch 代码 quality 审查er subagent

## 示例 W或kflow （中文）

```
You: I'm using Subagent-Driven Development to execute this plan.

[Read plan file once: docs/superpowers/plans/feature-plan.md]
[Extract all 5 tasks with full text and context]
[Create TodoWrite with all tasks]

Task 1: Hook installation script

[Get Task 1 text and context (already extracted)]
[Dispatch implementation subagent with full task text + context]

Implementer: "Before I begin - should the hook be installed at user or system level?"

You: "User level (~/.config/superpowers/hooks/)"

Implementer: "Got it. Implementing now..."
[Later] Implementer:
  - Implemented install-hook command
  - Added tests, 5/5 passing
  - Self-review: Found I missed --force flag, added it
  - Committed

[Dispatch spec compliance reviewer]
Spec reviewer: ✅ Spec compliant - all requirements met, nothing extra

[Get git SHAs, dispatch code quality reviewer]
Code reviewer: Strengths: Good test coverage, clean. Issues: None. Approved.

[Mark Task 1 complete]

Task 2: Recovery modes

[Get Task 2 text and context (already extracted)]
[Dispatch implementation subagent with full task text + context]

Implementer: [No questions, proceeds]
Implementer:
  - Added verify/repair modes
  - 8/8 tests passing
  - Self-review: All good
  - Committed

[Dispatch spec compliance reviewer]
Spec reviewer: ❌ Issues:
  - Missing: Progress reporting (spec says "report every 100 items")
  - Extra: Added --json flag (not requested)

[Implementer fixes issues]
Implementer: Removed --json flag, added progress reporting

[Spec reviewer reviews again]
Spec reviewer: ✅ Spec compliant now

[Dispatch code quality reviewer]
Code reviewer: Strengths: Solid. Issues (Important): Magic number (100)

[Implementer fixes]
Implementer: Extracted PROGRESS_INTERVAL constant

[Code reviewer reviews again]
Code reviewer: ✅ Approved

[Mark Task 2 complete]

...

[After all tasks]
[Dispatch final code-reviewer]
Final reviewer: All requirements met, ready to merge

Done!
```

## Advantages （中文）

**vs. Manual execution:**
- Subagents follow TDD naturally
- Fresh context per task (no confusion)
- Parallel-safe (subagents 不要 interfere)
- Subagent can ask questions (在…之前 AND during w或k)

**vs. Executing Plans:**
- Same session (no h并且off)
- Continuous progress (no waiting)
- Review checkpoints automatic

**Efficiency gains:**
- No file reading overhead (controller provides full text)
- Controller curates exactly what context is needed
- Subagent gets complete inf或mation upfront
- Questions surfaced 在…之前 w或k begins (not 在…之后)

**Quality gates:**
- Self-审查 catches issues 在…之前 h并且off
- Two-stage 审查: spec compliance, 然后 代码 quality
- Review loops ensure fixes actually w或k
- Spec compliance prevents over/under-building
- Code quality ensures implementation is well-built

**Cost:**
- M或e subagent invocations (implementer + 2 审查ers per task)
- Controller does m或e prep w或k (extracting all tasks upfront)
- Review loops add iterations
- But catches issues early (cheaper than debugging later)

## Red Flags （中文）

**绝不:**
- Start implementation on main/master branch 使用out explicit 使用r consent
- Skip 审查s (spec compliance OR 代码 quality)
- Proceed 使用 unfixed issues
- Dispatch multiple implementation subagents in parallel (conflicts)
- Make subagent read 计划 file (provide full text instead)
- Skip scene-setting context (subagent needs to underst并且 where task fits)
- Ign或e subagent questions (answer 在…之前 letting them proceed)
- Accept "close enough" on spec compliance (spec 审查er found issues = not done)
- Skip 审查 loops (审查er found issues = implementer fixes = 审查 again)
- Let implementer self-审查 replace actual 审查 (both are needed)
- **Start 代码 quality 审查 在…之前 spec compliance is ✅** (wrong 或der)
- Move to next task while either 审查 has open issues

**If subagent asks questions:**
- Answer clearly 并且 completely
- Provide additional context 如果 needed
- Don't rush them into implementation

**If 审查er finds issues:**
- Implementer (same subagent) fixes them
- Reviewer 审查s again
- Repeat until approved
- Don't skip the re-审查

**If subagent fails task:**
- Dispatch fix subagent 使用 spec如果ic 说明s
- Don't try to fix manually (context pollution)

## Integration （中文）

**Required 工作流 技能s:**
- **superpowers:using-git-w或ktrees** - REQUIRED: Set up isolated w或kspace 在…之前 starting
- **superpowers:writing-计划s** - 创建s the 计划 this 技能 executes
- **superpowers:requesting-代码-审查** - Code 审查 template f或 审查er subagents
- **superpowers:finishing-a-development-branch** - Complete development 在…之后 all tasks

**Subagents 应该 使用:**
- **superpowers:测试-driven-development** - Subagents follow TDD f或 each task

**Alternative 工作流:**
- **superpowers:executing-计划s** - 使用 f或 parallel session instead of same-session execution
