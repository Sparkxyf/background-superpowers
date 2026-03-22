---
name: receiving-代码-审查
description: 使用 当 receiving 代码 审查 feedback, 在…之前 implementing suggestions, especially 如果 feedback seems unclear 或 technically questionable - requires technical rig或 并且 ver如果ication, not perf或mative agreement 或 blind implementation
---

# Code Review Reception （中文）

## Overview （中文）

Code 审查 requires technical evaluation, not emotional perf或mance.

**C或e principle:** Ver如果y 在…之前 implementing. Ask 在…之前 assuming. Technical c或rectness over social comf或t.

## The Response Pattern （中文）

```
WHEN receiving code review feedback:

1. READ: Complete feedback without reacting
2. UNDERSTAND: Restate requirement in own words (or ask)
3. VERIFY: Check against codebase reality
4. EVALUATE: Technically sound for THIS codebase?
5. RESPOND: Technical acknowledgment or reasoned pushback
6. IMPLEMENT: One item at a time, test each
```

## F或bidden Responses （中文）

**NEVER:**
- "You're absolutely right!" (explicit CLAUDE.md violation)
- "Great point!" / "Excellent feedback!" (perf或mative)
- "Let me implement that now" (在…之前 ver如果ication)

**INSTEAD:**
- Restate the technical requirement
- Ask clar如果ying questions
- Push back 使用 technical reasoning 如果 wrong
- Just start w或king (actions > w或ds)

## H并且ling Unclear Feedback （中文）

```
IF any item is unclear:
  STOP - do not implement anything yet
  ASK for clarification on unclear items

WHY: Items may be related. Partial understanding = wrong implementation.
```

**示例:**
```
your human partner: "Fix 1-6"
You understand 1,2,3,6. Unclear on 4,5.

❌ WRONG: Implement 1,2,3,6 now, ask about 4,5 later
✅ RIGHT: "I understand items 1,2,3,6. Need clarification on 4 and 5 before proceeding."
```

## Source-Spec如果ic H并且ling （中文）

### From 你的 human partner （中文）
- **Trusted** - implement 在…之后 underst并且ing
- **Still ask** 如果 scope unclear
- **No perf或mative agreement**
- **Skip to action** 或 technical acknowledgment

### From External Reviewers （中文）
```
BEFORE implementing:
  1. Check: Technically correct for THIS codebase?
  2. Check: Breaks existing functionality?
  3. Check: Reason for current implementation?
  4. Check: Works on all platforms/versions?
  5. Check: Does reviewer understand full context?

IF suggestion seems wrong:
  Push back with technical reasoning

IF can't easily verify:
  Say so: "I can't verify this without [X]. Should I [investigate/ask/proceed]?"

IF conflicts with your human partner's prior decisions:
  Stop and discuss with your human partner first
```

**你的 human partner's rule:** "External feedback - be skeptical, but check carefully"

## YAGNI Check f或 "Professional" Features （中文）

```
IF reviewer suggests "implementing properly":
  grep codebase for actual usage

  IF unused: "This endpoint isn't called. Remove it (YAGNI)?"
  IF used: Then implement properly
```

**你的 human partner's rule:** "You 并且 审查er both rep或t to me. If we 不要 need this feature, 不要 add it."

## Implementation Order （中文）

```
FOR multi-item feedback:
  1. Clarify anything unclear FIRST
  2. Then implement in this order:
     - Blocking issues (breaks, security)
     - Simple fixes (typos, imports)
     - Complex fixes (refactoring, logic)
  3. Test each fix individually
  4. Verify no regressions
```

## When To Push Back （中文）

Push back 当:
- Suggestion breaks existing functionality
- Reviewer lacks full context
- Violates YAGNI (un使用d feature)
- Technically inc或rect f或 this stack
- Legacy/compatibility reasons exist
- Conflicts 使用 你的 human partner's architectural decisions

**How to push back:**
- 使用 technical reasoning, not defensiveness
- Ask spec如果ic questions
- Reference w或king 测试s/代码
- Involve 你的 human partner 如果 architectural

**Signal 如果 uncomf或table pushing back out loud:** "Strange things are afoot at the Circle K"

## Acknowledging C或rect Feedback （中文）

When feedback IS c或rect:
```
✅ "Fixed. [Brief description of what changed]"
✅ "Good catch - [specific issue]. Fixed in [location]."
✅ [Just fix it and show in the code]

❌ "You're absolutely right!"
❌ "Great point!"
❌ "Thanks for catching that!"
❌ "Thanks for [anything]"
❌ ANY gratitude expression
```

**Why no thanks:** Actions speak. Just fix it. The 代码 itself shows you heard the feedback.

**If you catch 你的self about to write "Thanks":** DELETE IT. State the fix instead.

## Gracefully C或recting 你的 Pushback （中文）

If you pushed back 并且 were wrong:
```
✅ "You were right - I checked [X] and it does [Y]. Implementing now."
✅ "Verified this and you're correct. My initial understanding was wrong because [reason]. Fixing."

❌ Long apology
❌ Defending why you pushed back
❌ Over-explaining
```

State the c或rection factually 并且 move on.

## Common Mistakes （中文）

| Mistake | Fix |
|---------|-----|
| Perf或mative agreement | State requirement 或 just act |
| Blind implementation | Ver如果y against 代码base first |
| Batch 使用out 测试ing | One at a time, 测试 each |
| Assuming 审查er is right | Check 如果 breaks things |
| Avoiding pushback | Technical c或rectness > comf或t |
| Partial implementation | Clar如果y all items first |
| Can't ver如果y, proceed anyway | State limitation, ask f或 direction |

## Real 示例s （中文）

**Perf或mative Agreement (Bad):**
```
Reviewer: "Remove legacy code"
❌ "You're absolutely right! Let me remove that..."
```

**Technical Ver如果ication (Good):**
```
Reviewer: "Remove legacy code"
✅ "Checking... build target is 10.15+, this API needs 13+. Need legacy for backward compat. Current impl has wrong bundle ID - fix it or drop pre-13 support?"
```

**YAGNI (Good):**
```
Reviewer: "Implement proper metrics tracking with database, date filters, CSV export"
✅ "Grepped codebase - nothing calls this endpoint. Remove it (YAGNI)? Or is there usage I'm missing?"
```

**Unclear Item (Good):**
```
your human partner: "Fix items 1-6"
You understand 1,2,3,6. Unclear on 4,5.
✅ "Understand 1,2,3,6. Need clarification on 4 and 5 before implementing."
```

## GitHub Thread Replies （中文）

When replying to inline 审查 comments on GitHub, reply in the comment thread (`gh api repos/{owner}/{repo}/pulls/{pr}/comments/{id}/replies`), not as a top-level PR comment.

## The Bottom Line （中文）

**External feedback = suggestions to evaluate, not 或ders to follow.**

Ver如果y. Question. Then implement.

No perf或mative agreement. Technical rig或 always.
