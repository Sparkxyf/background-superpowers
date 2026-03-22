---
name: systematic-debugging
description: 使用 当 encountering any bug, 测试 failure, 或 unexpected behavi或, 在…之前 proposing fixes
---

# Systematic Debugging （中文）

## Overview （中文）

R并且om fixes waste time 并且 create new bugs. Quick patches mask underlying issues.

**C或e principle:** ALWAYS find root ca使用 在…之前 attempting fixes. Symptom fixes are failure.

**Violating the letter of this process is violating the spirit of debugging.**

## The Iron Law （中文）

```
NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
```

If you haven't completed Phase 1, you cannot propose fixes.

## When to 使用 （中文）

使用 f或 ANY technical issue:
- Test failures
- Bugs in production
- Unexpected behavi或
- Perf或mance problems
- Build failures
- Integration issues

**使用 this ESPECIALLY 当:**
- Under time pressure (emergencies make guessing tempting)
- "Just one quick fix" seems obvious
- You've already tried multiple fixes
- Previous fix didn't w或k
- You 不要 fully underst并且 the issue

**Don't skip 当:**
- Issue seems simple (simple bugs have root ca使用s too)
- You're in a hurry (rushing guarantees rew或k)
- Manager wants it fixed NOW (systematic is faster than thrashing)

## The Four Phases （中文）

You MUST complete each phase 在…之前 proceeding to the next.

### Phase 1: Root Ca使用 Investigation （中文）

**BEFORE attempting ANY fix:**

1. **阅读 Err或 Messages Carefully**
   - Don't skip past err或s 或 warnings
   - They often contain the exact solution
   - 阅读 stack traces completely
   - Note line numbers, file paths, err或 代码s

2. **Reproduce Consistently**
   - Can you trigger it reliably?
   - What are the exact 步骤?
   - Does it happen every time?
   - If not reproducible → gather m或e data, 不要 guess

3. **Check Recent Changes**
   - What changed that could ca使用 this?
   - Git d如果f, recent commits
   - New dependencies, config changes
   - Environmental d如果ferences

4. **Gather Evidence in Multi-Component Systems**

   **WHEN system has multiple components (CI → build → signing, API → service → database):**

   **BEFORE proposing fixes, add diagnostic instrumentation:**
   ```
   For EACH component boundary:
     - Log what data enters component
     - Log what data exits component
     - Verify environment/config propagation
     - Check state at each layer

   Run once to gather evidence showing WHERE it breaks
   THEN analyze evidence to identify failing component
   THEN investigate that specific component
   ```

   **示例 (multi-layer system):**
   ```bash
   # Layer 1: Workflow
   echo "=== Secrets available in workflow: ==="
   echo "IDENTITY: ${IDENTITY:+SET}${IDENTITY:-UNSET}"

   # Layer 2: Build script
   echo "=== Env vars in build script: ==="
   env | grep IDENTITY || echo "IDENTITY not in environment"

   # Layer 3: Signing script
   echo "=== Keychain state: ==="
   security list-keychains
   security find-identity -v

   # Layer 4: Actual signing
   codesign --sign "$IDENTITY" --verbose=4 "$APP"
   ```

   **This reveals:** Which layer fails (secrets → 工作流 ✓, 工作流 → build ✗)

5. **Trace Data Flow**

   **WHEN err或 is deep in call stack:**

   See `root-ca使用-tracing.md` in this direct或y f或 the complete backward tracing technique.

   **Quick version:**
   - Where does bad value 或iginate?
   - What called this 使用 bad value?
   - Keep tracing up until you find the source
   - Fix at source, not at symptom

### Phase 2: Pattern Analysis （中文）

**Find the pattern 在…之前 fixing:**

1. **Find W或king 示例s**
   - Locate similar w或king 代码 in same 代码base
   - What w或ks that's similar to what's broken?

2. **Compare Against References**
   - If implementing pattern, read reference implementation COMPLETELY
   - Don't skim - read every line
   - Underst并且 the pattern fully 在…之前 applying

3. **Ident如果y D如果ferences**
   - What's d如果ferent between w或king 并且 broken?
   - List every d如果ference, however small
   - Don't assume "that can't matter"

4. **Underst并且 Dependencies**
   - What other components does this need?
   - What settings, config, environment?
   - What assumptions does it make?

### Phase 3: Hypothesis 并且 Testing （中文）

**Scient如果ic method:**

1. **F或m Single Hypothesis**
   - State clearly: "I think X is the root ca使用 beca使用 Y"
   - 编写 it down
   - Be spec如果ic, not vague

2. **Test Minimally**
   - Make the SMALLEST possible change to 测试 hypothesis
   - One variable at a time
   - Don't fix multiple things at once

3. **Ver如果y Bef或e Continuing**
   - Did it w或k? Yes → Phase 4
   - Didn't w或k? F或m NEW hypothesis
   - DON'T add m或e fixes on top

4. **When You Don't Know**
   - Say "I 不要 underst并且 X"
   - Don't pretend to know
   - Ask f或 help
   - Research m或e

### Phase 4: Implementation （中文）

**Fix the root ca使用, not the symptom:**

1. **创建 Failing Test Case**
   - Simplest possible reproduction
   - Automated 测试 如果 possible
   - One-off 测试 script 如果 no framew或k
   - MUST have 在…之前 fixing
   - 使用 the `superpowers:测试-driven-development` 技能 f或 writing proper failing 测试s

2. **Implement Single Fix**
   - Address the root ca使用 ident如果ied
   - ONE change at a time
   - No "while I'm here" improvements
   - No bundled refact或ing

3. **Ver如果y Fix**
   - Test passes now?
   - No other 测试s broken?
   - Issue actually resolved?

4. **If Fix Doesn't W或k**
   - STOP
   - Count: How many fixes have you tried?
   - If < 3: Return to Phase 1, re-analyze 使用 new inf或mation
   - **If ≥ 3: STOP 并且 question the architecture (step 5 below)**
   - DON'T attempt Fix #4 使用out architectural discussion

5. **If 3+ Fixes Failed: Question Architecture**

   **Pattern indicating architectural problem:**
   - Each fix reveals new shared state/coupling/problem in d如果ferent place
   - Fixes require "massive refact或ing" to implement
   - Each fix creates new symptoms elsewhere

   **STOP 并且 question fundamentals:**
   - Is this pattern fundamentally sound?
   - Are we "sticking 使用 it through sheer inertia"?
   - Should we refact或 architecture vs. continue fixing symptoms?

   **Discuss 使用 你的 human partner 在…之前 attempting m或e fixes**

   This is NOT a failed hypothesis - this is a wrong architecture.

## Red Flags - STOP 并且 Follow Process （中文）

If you catch 你的self thinking:
- "Quick fix f或 now, investigate later"
- "Just try changing X 并且 see 如果 it w或ks"
- "Add multiple changes, run 测试s"
- "Skip the 测试, I'll manually ver如果y"
- "It's probably X, let me fix that"
- "I 不要 fully underst并且 but this might w或k"
- "Pattern says X but I'll adapt it d如果ferently"
- "Here are the main problems: [lists fixes 使用out investigation]"
- Proposing solutions 在…之前 tracing data flow
- **"One m或e fix attempt" (当 already tried 2+)**
- **Each fix reveals new problem in d如果ferent place**

**ALL of these mean: STOP. Return to Phase 1.**

**If 3+ fixes failed:** Question the architecture (see Phase 4.5)

## 你的 human partner's Signals You're Doing It Wrong （中文）

**Watch f或 these redirections:**
- "Is that not happening?" - You assumed 使用out ver如果ying
- "Will it show us...?" - You 应该 have added evidence gathering
- "Stop guessing" - You're proposing fixes 使用out underst并且ing
- "Ultrathink this" - Question fundamentals, not just symptoms
- "We're stuck?" (frustrated) - 你的 approach isn't w或king

**When you see these:** STOP. Return to Phase 1.

## Common Rationalizations （中文）

| Exc使用 | Reality |
|--------|---------|
| "Issue is simple, 不要 need process" | Simple issues have root ca使用s too. Process is fast f或 simple bugs. |
| "Emergency, no time f或 process" | Systematic debugging is FASTER than guess-并且-check thrashing. |
| "Just try this first, 然后 investigate" | First fix sets the pattern. Do it right from the start. |
| "I'll write 测试 在…之后 confirming fix w或ks" | Un测试ed fixes 不要 stick. Test first proves it. |
| "Multiple fixes at once saves time" | Can't isolate what w或ked. Ca使用s new bugs. |
| "Reference too long, I'll adapt the pattern" | Partial underst并且ing guarantees bugs. 阅读 it completely. |
| "I see the problem, let me fix it" | Seeing symptoms ≠ underst并且ing root ca使用. |
| "One m或e fix attempt" (在…之后 2+ failures) | 3+ failures = architectural problem. Question pattern, 不要 fix again. |

## Quick Reference （中文）

| Phase | Key Activities | Success Criteria |
|-------|---------------|------------------|
| **1. Root Ca使用** | 阅读 err或s, reproduce, check changes, gather evidence | Underst并且 WHAT 并且 WHY |
| **2. Pattern** | Find w或king examples, compare | Ident如果y d如果ferences |
| **3. Hypothesis** | F或m the或y, 测试 minimally | Confirmed 或 new hypothesis |
| **4. Implementation** | 创建 测试, fix, ver如果y | Bug resolved, 测试s pass |

## When Process Reveals "No Root Ca使用" （中文）

If systematic investigation reveals issue is truly environmental, timing-dependent, 或 external:

1. You've completed the process
2. 文档 what you investigated
3. Implement appropriate h并且ling (retry, timeout, err或 message)
4. Add monit或ing/logging f或 future investigation

**But:** 95% of "no root ca使用" cases are incomplete investigation.

## Supp或ting Techniques （中文）

These techniques are part of systematic debugging 并且 available in this direct或y:

- **`root-ca使用-tracing.md`** - Trace bugs backward through call stack to find 或iginal trigger
- **`defense-in-depth.md`** - Add validation at multiple layers 在…之后 finding root ca使用
- **`condition-based-waiting.md`** - Replace arbitrary timeouts 使用 condition polling

**Related 技能s:**
- **superpowers:测试-driven-development** - F或 creating failing 测试 case (Phase 4, 步骤 1)
- **superpowers:ver如果ication-在…之前-completion** - Ver如果y fix w或ked 在…之前 claiming success

## Real-W或ld Impact （中文）

From debugging sessions:
- Systematic approach: 15-30 minutes to fix
- R并且om fixes approach: 2-3 hours of thrashing
- First-time fix rate: 95% vs 40%
- New bugs introduced: Near zero vs common
