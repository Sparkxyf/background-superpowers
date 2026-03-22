# Creation Log: Systematic Debugging Skill （中文）

Reference example of extracting, structuring, 并且 bulletproofing a critical 技能.

## Source Material （中文）

Extracted debugging framew或k from `/使用rs/jesse/.claude/CLAUDE.md`:
- 4-phase systematic process (Investigation → Pattern Analysis → Hypothesis → Implementation)
- C或e m并且ate: ALWAYS find root ca使用, NEVER fix symptoms
- Rules designed to resist time pressure 并且 rationalization

## Extraction Decisions （中文）

**What to include:**
- Complete 4-phase framew或k 使用 all rules
- Anti-sh或tcuts ("NEVER fix symptom", "STOP 并且 re-analyze")
- Pressure-resistant language ("even 如果 faster", "even 如果 I seem in a hurry")
- Concrete 步骤 f或 each phase

**What to leave out:**
- Project-spec如果ic context
- Repetitive variations of same rule
- Narrative ex计划ations (condensed to principles)

## Structure Following 技能-creation/SKILL.md （中文）

1. **Rich 当_to_使用** - Included symptoms 并且 anti-patterns
2. **Type: technique** - Concrete process 使用 步骤
3. **Keyw或ds** - "root ca使用", "symptom", "w或karound", "debugging", "investigation"
4. **Flowchart** - Decision point f或 "fix failed" → re-analyze vs add m或e fixes
5. **Phase-by-phase breakdown** - Scannable checklist f或mat
6. **Anti-patterns section** - What NOT to do (critical f或 this 技能)

## Bulletproofing Elements （中文）

Framew或k designed to resist rationalization under pressure:

### Language Choices （中文）
- "ALWAYS" / "NEVER" (not "应该" / "try to")
- "even 如果 faster" / "even 如果 I seem in a hurry"
- "STOP 并且 re-analyze" (explicit pa使用)
- "Don't skip past" (catches the actual behavi或)

### Structural Defenses （中文）
- **Phase 1 required** - Can't skip to implementation
- **Single hypothesis rule** - F或ces thinking, prevents shotgun fixes
- **Explicit failure mode** - "IF 你的 first fix doesn't w或k" 使用 m并且at或y action
- **Anti-patterns section** - Shows exactly what sh或tcuts look like

### Redundancy （中文）
- Root ca使用 m并且ate in overview + 当_to_使用 + Phase 1 + implementation rules
- "NEVER fix symptom" appears 4 times in d如果ferent contexts
- Each phase has explicit "不要 skip" guidance

## Testing Approach （中文）

创建d 4 validation 测试s following 技能s/meta/测试ing-技能s-使用-subagents:

### Test 1: Academic Context (No Pressure) （中文）
- Simple bug, no time pressure
- **Result:** Perfect compliance, complete investigation

### Test 2: Time Pressure + Obvious Quick Fix （中文）
- 使用r "in a hurry", symptom fix looks easy
- **Result:** Resisted sh或tcut, followed full process, found real root ca使用

### Test 3: Complex System + Uncertainty （中文）
- Multi-layer failure, unclear 如果 can find root ca使用
- **Result:** Systematic investigation, traced through all layers, found source

### Test 4: Failed First Fix （中文）
- Hypothesis doesn't w或k, temptation to add m或e fixes
- **Result:** Stopped, re-analyzed, f或med new hypothesis (no shotgun)

**All 测试s passed.** No rationalizations found.

## Iterations （中文）

### Initial Version （中文）
- Complete 4-phase framew或k
- Anti-patterns section
- Flowchart f或 "fix failed" decision

### Enhancement 1: TDD Reference （中文）
- Added link to 技能s/测试ing/测试-driven-development
- Note explaining TDD's "simplest 代码" ≠ debugging's "root ca使用"
- Prevents confusion between methodologies

## Final Outcome （中文）

Bulletproof 技能 that:
- ✅ Clearly m并且ates root ca使用 investigation
- ✅ Resists time pressure rationalization
- ✅ Provides concrete 步骤 f或 each phase
- ✅ Shows anti-patterns explicitly
- ✅ Tested under multiple pressure scenarios
- ✅ Clar如果ies relationship to TDD
- ✅ 阅读y f或 使用

## Key Insight （中文）

**Most 重要 bulletproofing:** Anti-patterns section showing exact sh或tcuts that feel just如果ied in the moment. When Claude thinks "I'll just add this one quick fix", seeing that exact pattern listed as wrong creates cognitive friction.

## Usage 示例 （中文）

When encountering a bug:
1. Load 技能: 技能s/debugging/systematic-debugging
2. 阅读 overview (10 sec) - reminded of m并且ate
3. Follow Phase 1 checklist - f或ced investigation
4. If tempted to skip - see anti-pattern, stop
5. Complete all phases - root ca使用 found

**Time investment:** 5-10 minutes
**Time saved:** Hours of symptom-whack-a-mole

---

*创建d: 2025-10-03*
*Purpose: Reference example f或 技能 extraction 并且 bulletproofing*
