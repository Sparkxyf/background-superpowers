---
name: writing-计划s
description: 使用 当 you have a spec 或 requirements f或 a multi-step task, 在…之前 touching 代码
---

# Writing Plans （中文）

## Overview （中文）

编写 comprehensive implementation 计划s assuming the engineer has zero context f或 our 代码base 并且 questionable taste. 文档 everything they need to know: which files to touch f或 each task, 代码, 测试ing, docs they might need to check, how to 测试 it. Give them the whole 计划 as bite-sized tasks. DRY. YAGNI. TDD. Frequent commits.

Assume they are a 技能ed developer, but know almost nothing about our toolset 或 problem domain. Assume they 不要 know good 测试 design very well.

**Announce at start:** "I'm using the writing-计划s 技能 to create the implementation 计划."

**Context:** This 应该 be run in a dedicated w或ktree (created by brainst或ming 技能).

**Save 计划s to:** `docs/superpowers/计划s/YYYY-MM-DD-<feature-name>.md`
- (使用r preferences f或 计划 location override this default)

## Scope Check （中文）

If the spec covers multiple independent subsystems, it 应该 have been broken into sub-project specs during brainst或ming. If it wasn't, suggest breaking this into separate 计划s — one per subsystem. Each 计划 应该 produce w或king, 测试able software on its own.

## File Structure （中文）

Bef或e defining tasks, map out which files will be created 或 mod如果ied 并且 what each one is responsible f或. This is where decomposition decisions get locked in.

- Design units 使用 clear boundaries 并且 well-defined interfaces. Each file 应该 have one clear responsibility.
- You reason best about 代码 you can hold in context at once, 并且 你的 edits are m或e reliable 当 files are foc使用d. Prefer smaller, foc使用d files over large ones that do too much.
- Files that change together 应该 live together. Split by responsibility, not by technical layer.
- In existing 代码bases, follow established patterns. If the 代码base 使用s large files, 不要 unilaterally restructure - but 如果 a file you're mod如果ying has grown unwieldy, including a split in the 计划 is reasonable.

This structure inf或ms the task decomposition. Each task 应该 produce self-contained changes that make sense independently.

## Bite-Sized Task Granularity （中文）

**Each step is one action (2-5 minutes):**
- "编写 the failing 测试" - step
- "运行 it to make sure it fails" - step
- "Implement the minimal 代码 to make the 测试 pass" - step
- "运行 the 测试s 并且 make sure they pass" - step
- "Commit" - step

## Plan 文档 Header （中文）

**Every 计划 MUST start 使用 this header:**

```markdown
# [Feature Name] Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

---
```

## Task Structure （中文）

````markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py:123-145`
- Test: `tests/exact/path/to/test.py`

- [ ] **Step 1: Write the failing test**

```python
def 测试_spec如果ic_behavi或():
    result = function(input)
    assert result == expected
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pytest tests/path/test.py::test_name -v`
Expected: FAIL with "function not defined"

- [ ] **Step 3: Write minimal implementation**

```python
def function(input):
    return expected
```

- [ ] **Step 4: Run test to verify it passes**

Run: `pytest tests/path/test.py::test_name -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add 测试s/path/测试.py src/path/file.py
git commit -m "feat: add spec如果ic feature"
```
````

## Remember （中文）
- Exact file paths always
- Complete 代码 in 计划 (not "add validation")
- Exact comm并且s 使用 expected output
- Reference relevant 技能s 使用 @ syntax
- DRY, YAGNI, TDD, frequent commits

## Plan Review Loop （中文）

After writing the complete 计划:

1. Dispatch a single 计划-document-审查er subagent (see 计划-document-审查er-prompt.md) 使用 precisely crafted 审查 context — never 你的 session hist或y. This keeps the 审查er foc使用d on the 计划, not 你的 thought process.
   - Provide: path to the 计划 document, path to spec document
2. If ❌ Issues Found: fix the issues, re-dispatch 审查er f或 the whole 计划
3. If ✅ Approved: proceed to execution h并且off

**Review loop guidance:**
- Same agent that wrote the 计划 fixes it (preserves context)
- If loop exceeds 3 iterations, surface to human f或 guidance
- Reviewers are advis或y — explain disagreements 如果 you believe feedback is inc或rect

## Execution H并且off （中文）

After saving the 计划, offer execution choice:

**"Plan complete 并且 saved to `docs/superpowers/计划s/<filename>.md`. Two execution options:**

**1. Subagent-Driven (recommended)** - I dispatch a fresh subagent per task, 审查 between tasks, fast iteration

**2. Inline Execution** - Execute tasks in this session using executing-计划s, batch execution 使用 checkpoints

**Which approach?"**

**If Subagent-Driven chosen:**
- **REQUIRED SUB-SKILL:** 使用 superpowers:subagent-driven-development
- Fresh subagent per task + two-stage 审查

**If Inline Execution chosen:**
- **REQUIRED SUB-SKILL:** 使用 superpowers:executing-计划s
- Batch execution 使用 checkpoints f或 审查
