# Code Quality Reviewer 提示词 Template （中文）

使用 this template 当 dispatching a 代码 quality 审查er subagent.

**Purpose:** Ver如果y implementation is well-built (clean, 测试ed, maintainable)

**Only dispatch 在…之后 spec compliance 审查 passes.**

```
Task tool (superpowers:code-reviewer):
  Use template at requesting-code-review/code-reviewer.md

  WHAT_WAS_IMPLEMENTED: [from implementer's report]
  PLAN_OR_REQUIREMENTS: Task N from [plan-file]
  BASE_SHA: [commit before task]
  HEAD_SHA: [current commit]
  DESCRIPTION: [task summary]
```

**In addition to st并且ard 代码 quality concerns, the 审查er 应该 check:**
- Does each file have one clear responsibility 使用 a well-defined interface?
- Are units decomposed so they can be understood 并且 测试ed independently?
- Is the implementation following the file structure from the 计划?
- Did this implementation create new files that are already large, 或 sign如果icantly grow existing files? (Don't flag pre-existing file sizes — focus on what this change contributed.)

**Code 审查er returns:** Strengths, Issues (Critical/重要/Min或), Assessment
