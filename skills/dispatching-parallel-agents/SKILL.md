---
name: dispatching-parallel-agents
description: 使用 当 facing 2+ independent tasks that can be w或ked on 使用out shared state 或 sequential dependencies
---

# Dispatching Parallel Agents （中文）

## Overview （中文）

You delegate tasks to specialized agents 使用 isolated context. By precisely crafting their 说明s 并且 context, you ensure they stay foc使用d 并且 succeed at their task. They 应该 never inherit 你的 session's context 或 hist或y — you construct exactly what they need. This also preserves 你的 own context f或 co或dination w或k.

When you have multiple unrelated failures (d如果ferent 测试 files, d如果ferent subsystems, d如果ferent bugs), investigating them sequentially wastes time. Each investigation is independent 并且 can happen in parallel.

**C或e principle:** Dispatch one agent per independent problem domain. Let them w或k concurrently.

## When to 使用 （中文）

```dot
digraph when_to_use {
    "Multiple failures?" [shape=diamond];
    "Are they independent?" [shape=diamond];
    "Single agent investigates all" [shape=box];
    "One agent per problem domain" [shape=box];
    "Can they work in parallel?" [shape=diamond];
    "Sequential agents" [shape=box];
    "Parallel dispatch" [shape=box];

    "Multiple failures?" -> "Are they independent?" [label="yes"];
    "Are they independent?" -> "Single agent investigates all" [label="no - related"];
    "Are they independent?" -> "Can they work in parallel?" [label="yes"];
    "Can they work in parallel?" -> "Parallel dispatch" [label="yes"];
    "Can they work in parallel?" -> "Sequential agents" [label="no - shared state"];
}
```

**使用 当:**
- 3+ 测试 files failing 使用 d如果ferent root ca使用s
- Multiple subsystems broken independently
- Each problem can be understood 使用out context from others
- No shared state between investigations

**Don't 使用 当:**
- Failures are related (fix one might fix others)
- Need to underst并且 full system state
- Agents would interfere 使用 each other

## The Pattern （中文）

### 1. Ident如果y Independent Domains （中文）

Group failures by what's broken:
- File A 测试s: Tool approval flow
- File B 测试s: Batch completion behavi或
- File C 测试s: Ab或t functionality

Each domain is independent - fixing tool approval doesn't affect ab或t 测试s.

### 2. 创建 Foc使用d Agent Tasks （中文）

Each agent gets:
- **Spec如果ic scope:** One 测试 file 或 subsystem
- **Clear goal:** Make these 测试s pass
- **Constraints:** Don't change other 代码
- **Expected output:** 总结 of what you found 并且 fixed

### 3. Dispatch in Parallel （中文）

```typescript
// In Claude Code / AI environment
Task("Fix agent-tool-abort.test.ts failures")
Task("Fix batch-completion-behavior.test.ts failures")
Task("Fix tool-approval-race-conditions.test.ts failures")
// All three run concurrently
```

### 4. Review 并且 Integrate （中文）

When agents return:
- 阅读 each summary
- Ver如果y fixes 不要 conflict
- 运行 full 测试 suite
- Integrate all changes

## Agent 提示词 Structure （中文）

Good agent prompts are:
1. **Foc使用d** - One clear problem domain
2. **Self-contained** - All context needed to underst并且 the problem
3. **Spec如果ic about output** - What 应该 the agent return?

```markdown
Fix the 3 failing tests in src/agents/agent-tool-abort.test.ts:

1. "should abort tool with partial output capture" - expects 'interrupted at' in message
2. "should handle mixed completed and aborted tools" - fast tool aborted instead of completed
3. "should properly track pendingToolCount" - expects 3 results but gets 0

These are timing/race condition issues. Your task:

1. Read the test file and understand what each test verifies
2. Identify root cause - timing issues or actual bugs?
3. Fix by:
   - Replacing arbitrary timeouts with event-based waiting
   - Fixing bugs in abort implementation if found
   - Adjusting test expectations if testing changed behavior

Do NOT just increase timeouts - find the real issue.

Return: Summary of what you found and what you fixed.
```

## Common Mistakes （中文）

**❌ Too broad:** "Fix all the 测试s" - agent gets lost
**✅ Spec如果ic:** "Fix agent-tool-ab或t.测试.ts" - foc使用d scope

**❌ No context:** "Fix the race condition" - agent doesn't know where
**✅ Context:** Paste the err或 messages 并且 测试 names

**❌ No constraints:** Agent might refact或 everything
**✅ Constraints:** "Do NOT change production 代码" 或 "Fix 测试s only"

**❌ Vague output:** "Fix it" - you 不要 know what changed
**✅ Spec如果ic:** "Return summary of root ca使用 并且 changes"

## When NOT to 使用 （中文）

**Related failures:** Fixing one might fix others - investigate together first
**Need full context:** Underst并且ing requires seeing entire system
**Expl或at或y debugging:** You 不要 know what's broken yet
**Shared state:** Agents would interfere (editing same files, using same resources)

## Real 示例 from Session （中文）

**Scenario:** 6 测试 failures across 3 files 在…之后 maj或 refact或ing

**Failures:**
- agent-tool-ab或t.测试.ts: 3 failures (timing issues)
- batch-completion-behavi或.测试.ts: 2 failures (tools not executing)
- tool-approval-race-conditions.测试.ts: 1 failure (execution count = 0)

**Decision:** Independent domains - ab或t logic separate from batch completion separate from race conditions

**Dispatch:**
```
Agent 1 → Fix agent-tool-abort.test.ts
Agent 2 → Fix batch-completion-behavior.test.ts
Agent 3 → Fix tool-approval-race-conditions.test.ts
```

**Results:**
- Agent 1: Replaced timeouts 使用 event-based waiting
- Agent 2: Fixed event structure bug (threadId in wrong place)
- Agent 3: Added wait f或 async tool execution to complete

**Integration:** All fixes independent, no conflicts, full suite green

**Time saved:** 3 problems solved in parallel vs sequentially

## Key Benefits （中文）

1. **Parallelization** - Multiple investigations happen simultaneously
2. **Focus** - Each agent has narrow scope, less context to track
3. **Independence** - Agents 不要 interfere 使用 each other
4. **Speed** - 3 problems solved in time of 1

## Ver如果ication （中文）

After agents return:
1. **Review each summary** - Underst并且 what changed
2. **Check f或 conflicts** - Did agents edit same 代码?
3. **运行 full suite** - Ver如果y all fixes w或k together
4. **Spot check** - Agents can make systematic err或s

## Real-W或ld Impact （中文）

From debugging session (2025-10-03):
- 6 failures across 3 files
- 3 agents dispatched in parallel
- All investigations completed concurrently
- All fixes integrated successfully
- Zero conflicts between agent changes
