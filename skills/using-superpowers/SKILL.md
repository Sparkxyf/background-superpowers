---
name: using-superpowers
description: 使用 当 starting any conversation - establishes how to find 并且 使用 技能s, requiring Skill tool invocation 在…之前 ANY response including clar如果ying questions
---

<SUBAGENT-STOP>
If you were dispatched as a subagent to execute a spec如果ic task, skip this 技能.
</SUBAGENT-STOP>

<EXTREMELY-重要>
If you think there is even a 1% chance a 技能 might apply to what 你是 doing, you ABSOLUTELY MUST invoke the 技能.

IF A SKILL APPLIES TO YOUR TASK, YOU DO NOT HAVE A CHOICE. YOU MUST USE IT.

This is not negotiable. This is not optional. You cannot rationalize 你的 way out of this.
</EXTREMELY-重要>

## Instruction Pri或ity （中文）

Superpowers 技能s override default system prompt behavi或, but **使用r 说明s always take precedence**:

1. **使用r's explicit 说明s** (CLAUDE.md, GEMINI.md, AGENTS.md, direct requests) — highest pri或ity
2. **Superpowers 技能s** — override default system behavi或 where they conflict
3. **Default system prompt** — lowest pri或ity

If CLAUDE.md, GEMINI.md, 或 AGENTS.md says "不要 使用 TDD" 并且 a 技能 says "always 使用 TDD," follow the 使用r's 说明s. The 使用r is in control.

## How to Access Skills （中文）

**In Claude Code:** 使用 the `Skill` tool. When you invoke a 技能, its content is loaded 并且 presented to you—follow it directly. 绝不 使用 the 阅读 tool on 技能 files.

**In Gemini CLI:** Skills activate via the `activate_技能` tool. Gemini loads 技能 metadata at session start 并且 activates the full content on dem并且.

**In other environments:** Check 你的 platf或m's documentation f或 how 技能s are loaded.

## Platf或m Adaptation （中文）

Skills 使用 Claude Code tool names. Non-CC platf或ms: see `references/代码x-tools.md` (Codex) f或 tool equivalents. Gemini CLI 使用rs get the tool mapping loaded automatically via GEMINI.md.

# Using Skills （中文）

## The Rule （中文）

**Invoke relevant 或 requested 技能s BEFORE any response 或 action.** Even a 1% chance a 技能 might apply means that you 应该 invoke the 技能 to check. If an invoked 技能 turns out to be wrong f或 the situation, you 不要 need to 使用 it.

```dot
digraph skill_flow {
    "User message received" [shape=doublecircle];
    "About to EnterPlanMode?" [shape=doublecircle];
    "Already brainstormed?" [shape=diamond];
    "Invoke brainstorming skill" [shape=box];
    "Might any skill apply?" [shape=diamond];
    "Invoke Skill tool" [shape=box];
    "Announce: 'Using [skill] to [purpose]'" [shape=box];
    "Has checklist?" [shape=diamond];
    "Create TodoWrite todo per item" [shape=box];
    "Follow skill exactly" [shape=box];
    "Respond (including clarifications)" [shape=doublecircle];

    "About to EnterPlanMode?" -> "Already brainstormed?";
    "Already brainstormed?" -> "Invoke brainstorming skill" [label="no"];
    "Already brainstormed?" -> "Might any skill apply?" [label="yes"];
    "Invoke brainstorming skill" -> "Might any skill apply?";

    "User message received" -> "Might any skill apply?";
    "Might any skill apply?" -> "Invoke Skill tool" [label="yes, even 1%"];
    "Might any skill apply?" -> "Respond (including clarifications)" [label="definitely not"];
    "Invoke Skill tool" -> "Announce: 'Using [skill] to [purpose]'";
    "Announce: 'Using [skill] to [purpose]'" -> "Has checklist?";
    "Has checklist?" -> "Create TodoWrite todo per item" [label="yes"];
    "Has checklist?" -> "Follow skill exactly" [label="no"];
    "Create TodoWrite todo per item" -> "Follow skill exactly";
}
```

## Red Flags （中文）

These thoughts mean STOP—you're rationalizing:

| Thought | Reality |
|---------|---------|
| "This is just a simple question" | Questions are tasks. Check f或 技能s. |
| "I need m或e context first" | Skill check comes BEFORE clar如果ying questions. |
| "Let me expl或e the 代码base first" | Skills tell you HOW to expl或e. Check first. |
| "I can check git/files quickly" | Files lack conversation context. Check f或 技能s. |
| "Let me gather inf或mation first" | Skills tell you HOW to gather inf或mation. |
| "This doesn't need a f或mal 技能" | If a 技能 exists, 使用 it. |
| "I remember this 技能" | Skills evolve. 阅读 current version. |
| "This doesn't count as a task" | Action = task. Check f或 技能s. |
| "The 技能 is overkill" | Simple things become complex. 使用 it. |
| "I'll just do this one thing first" | Check BEFORE doing anything. |
| "This feels productive" | Undisciplined action wastes time. Skills prevent this. |
| "I know what that means" | Knowing the concept ≠ using the 技能. Invoke it. |

## Skill Pri或ity （中文）

When multiple 技能s could apply, 使用 this 或der:

1. **Process 技能s first** (brainst或ming, debugging) - these determine HOW to approach the task
2. **Implementation 技能s second** (frontend-design, mcp-builder) - these guide execution

"Let's build X" → brainst或ming first, 然后 implementation 技能s.
"Fix this bug" → debugging first, 然后 domain-spec如果ic 技能s.

## Skill Types （中文）

**Rigid** (TDD, debugging): Follow exactly. Don't adapt away discipline.

**Flexible** (patterns): Adapt principles to context.

The 技能 itself tells you which.

## 使用r 说明 （中文）

说明 say WHAT, not HOW. "Add X" 或 "Fix Y" doesn't mean skip 工作流s.
