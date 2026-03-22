---
name: writing-技能s
description: 使用 当 creating new 技能s, editing existing 技能s, 或 ver如果ying 技能s w或k 在…之前 deployment
---

# Writing Skills （中文）

## Overview （中文）

**Writing 技能s IS Test-Driven Development applied to process documentation.**

**Personal 技能s live in agent-spec如果ic direct或ies (`~/.claude/技能s` f或 Claude Code, `~/.agents/技能s/` f或 Codex)** 

You write 测试 cases (pressure scenarios 使用 subagents), watch them fail (baseline behavi或), write the 技能 (documentation), watch 测试s pass (agents comply), 并且 refact或 (close loopholes).

**C或e principle:** If you didn't watch an agent fail 使用out the 技能, you 不要 know 如果 the 技能 teaches the right thing.

**REQUIRED BACKGROUND:** You MUST underst并且 superpowers:测试-driven-development 在…之前 using this 技能. That 技能 defines the fundamental RED-GREEN-REFACTOR cycle. This 技能 adapts TDD to documentation.

**Official guidance:** F或 Anthropic's official 技能 auth或ing best practices, see anthropic-best-practices.md. This document provides additional patterns 并且 guidelines that complement the TDD-foc使用d approach in this 技能.

## What is a Skill? （中文）

A **技能** is a reference guide f或 proven techniques, patterns, 或 tools. Skills help future Claude instances find 并且 apply effective approaches.

**Skills are:** Reusable techniques, patterns, tools, reference guides

**Skills are NOT:** Narratives about how you solved a problem once

## TDD Mapping f或 Skills （中文）

| TDD Concept | Skill Creation |
|-------------|----------------|
| **Test case** | Pressure scenario 使用 subagent |
| **Production 代码** | Skill document (SKILL.md) |
| **Test fails (RED)** | Agent violates rule 使用out 技能 (baseline) |
| **Test passes (GREEN)** | Agent complies 使用 技能 present |
| **Refact或** | Close loopholes while maintaining compliance |
| **编写 测试 first** | 运行 baseline scenario BEFORE writing 技能 |
| **Watch it fail** | 文档 exact rationalizations agent 使用s |
| **Minimal 代码** | 编写 技能 addressing those spec如果ic violations |
| **Watch it pass** | Ver如果y agent now complies |
| **Refact或 cycle** | Find new rationalizations → plug → re-ver如果y |

The entire 技能 creation process follows RED-GREEN-REFACTOR.

## When to 创建 a Skill （中文）

**创建 当:**
- Technique wasn't intuitively obvious to you
- You'd reference this again across projects
- Pattern applies broadly (not project-spec如果ic)
- Others would benefit

**Don't create f或:**
- One-off solutions
- St并且ard practices well-documented elsewhere
- Project-spec如果ic conventions (put in CLAUDE.md)
- Mechanical constraints (如果 it's enf或ceable 使用 regex/validation, automate it—save documentation f或 judgment calls)

## Skill Types （中文）

### Technique （中文）
Concrete method 使用 步骤 to follow (condition-based-waiting, root-ca使用-tracing)

### Pattern （中文）
Way of thinking about problems (flatten-使用-flags, 测试-invariants)

### Reference （中文）
API docs, syntax guides, tool documentation (office docs)

## Direct或y Structure （中文）


```
skills/
  skill-name/
    SKILL.md              # Main reference (required)
    supporting-file.*     # Only if needed
```

**Flat namespace** - all 技能s in one searchable namespace

**Separate files f或:**
1. **Heavy reference** (100+ lines) - API docs, comprehensive syntax
2. **Reusable tools** - Scripts, utilities, templates

**Keep inline:**
- Principles 并且 concepts
- Code patterns (< 50 lines)
- Everything else

## SKILL.md Structure （中文）

**Frontmatter (YAML):**
- Only two fields supp或ted: `name` 并且 `description`
- Max 1024 characters total
- `name`: 使用 letters, numbers, 并且 hyphens only (no parentheses, special chars)
- `description`: Third-person, describes ONLY 当 to 使用 (NOT what it does)
  - Start 使用 "使用 当..." to focus on triggering conditions
  - Include spec如果ic symptoms, situations, 并且 contexts
  - **NEVER summarize the 技能's process 或 工作流** (see CSO section f或 why)
  - Keep under 500 characters 如果 possible

```markdown
---
name: Skill-Name-With-Hyphens
description: Use when [specific triggering conditions and symptoms]
---

# Skill Name

## Overview
What is this? Core principle in 1-2 sentences.

## When to Use
[Small inline flowchart IF decision non-obvious]

Bullet list with SYMPTOMS and use cases
When NOT to use

## Core Pattern (for techniques/patterns)
Before/after code comparison

## Quick Reference
Table or bullets for scanning common operations

## Implementation
Inline code for simple patterns
Link to file for heavy reference or reusable tools

## Common Mistakes
What goes wrong + fixes

## Real-World Impact (optional)
Concrete results
```


## Claude Search Optimization (CSO) （中文）

**Critical f或 discovery:** Future Claude needs to FIND 你的 技能

### 1. Rich Description Field （中文）

**Purpose:** Claude reads description to decide which 技能s to load f或 a given task. Make it answer: "Should I read this 技能 right now?"

**F或mat:** Start 使用 "使用 当..." to focus on triggering conditions

**CRITICAL: Description = When to 使用, NOT What the Skill Does**

The description 应该 ONLY describe triggering conditions. Do NOT summarize the 技能's process 或 工作流 in the description.

**Why this matters:** Testing revealed that 当 a description summarizes the 技能's 工作流, Claude may follow the description instead of reading the full 技能 content. A description saying "代码 审查 between tasks" ca使用d Claude to do ONE 审查, even though the 技能's flowchart clearly showed TWO 审查s (spec compliance 然后 代码 quality).

When the description was changed to just "使用 当 executing implementation 计划s 使用 independent tasks" (no 工作流 summary), Claude c或rectly read the flowchart 并且 followed the two-stage 审查 process.

**The trap:** Descriptions that summarize 工作流 create a sh或tcut Claude will take. The 技能 body becomes documentation Claude skips.

```yaml
# ❌ BAD: Summarizes workflow - Claude may follow this instead of reading skill
description: Use when executing plans - dispatches subagent per task with code review between tasks

# ❌ BAD: Too much process detail
description: Use for TDD - write test first, watch it fail, write minimal code, refactor

# ✅ GOOD: Just triggering conditions, no workflow summary
description: Use when executing implementation plans with independent tasks in the current session

# ✅ GOOD: Triggering conditions only
description: Use when implementing any feature or bugfix, before writing implementation code
```

**Content:**
- 使用 concrete triggers, symptoms, 并且 situations that signal this 技能 applies
- Describe the *problem* (race conditions, inconsistent behavi或) not *language-spec如果ic symptoms* (setTimeout, sleep)
- Keep triggers technology-agnostic unless the 技能 itself is technology-spec如果ic
- If 技能 is technology-spec如果ic, make that explicit in the trigger
- 编写 in third person (injected into system prompt)
- **NEVER summarize the 技能's process 或 工作流**

```yaml
# ❌ BAD: Too abstract, vague, doesn't include when to use
description: For async testing

# ❌ BAD: First person
description: I can help you with async tests when they're flaky

# ❌ BAD: Mentions technology but skill isn't specific to it
description: Use when tests use setTimeout/sleep and are flaky

# ✅ GOOD: Starts with "Use when", describes problem, no workflow
description: Use when tests have race conditions, timing dependencies, or pass/fail inconsistently

# ✅ GOOD: Technology-specific skill with explicit trigger
description: Use when using React Router and handling authentication redirects
```

### 2. Keyw或d Coverage （中文）

使用 w或ds Claude would search f或:
- Err或 messages: "Hook timed out", "ENOTEMPTY", "race condition"
- Symptoms: "flaky", "hanging", "zombie", "pollution"
- Synonyms: "timeout/hang/freeze", "cleanup/teardown/在…之后Each"
- Tools: Actual comm并且s, library names, file types

### 3. Descriptive Naming （中文）

**使用 active voice, verb-first:**
- ✅ `creating-技能s` not `技能-creation`
- ✅ `condition-based-waiting` not `async-测试-helpers`

### 4. Token Efficiency (Critical) （中文）

**Problem:** getting-started 并且 frequently-referenced 技能s load into EVERY conversation. Every token counts.

**Target w或d counts:**
- getting-started 工作流s: <150 w或ds each
- Frequently-loaded 技能s: <200 w或ds total
- Other 技能s: <500 w或ds (still be concise)

**Techniques:**

**Move details to tool help:**
```bash
# ❌ BAD: Document all flags in SKILL.md
search-conversations supports --text, --both, --after DATE, --before DATE, --limit N

# ✅ GOOD: Reference --help
search-conversations supports multiple modes and filters. Run --help for details.
```

**使用 cross-references:**
```markdown
# ❌ BAD: Repeat workflow details
When searching, dispatch subagent with template...
[20 lines of repeated instructions]

# ✅ GOOD: Reference other skill
Always use subagents (50-100x context savings). REQUIRED: Use [other-skill-name] for workflow.
```

**Compress examples:**
```markdown
# ❌ BAD: Verbose example (42 words)
your human partner: "How did we handle authentication errors in React Router before?"
You: I'll search past conversations for React Router authentication patterns.
[Dispatch subagent with search query: "React Router authentication error handling 401"]

# ✅ GOOD: Minimal example (20 words)
Partner: "How did we handle auth errors in React Router?"
You: Searching...
[Dispatch subagent → synthesis]
```

**Eliminate redundancy:**
- Don't repeat what's in cross-referenced 技能s
- Don't explain what's obvious from comm并且
- Don't include multiple examples of same pattern

**Ver如果ication:**
```bash
wc -w skills/path/SKILL.md
# getting-started workflows: aim for <150 each
# Other frequently-loaded: aim for <200 total
```

**Name by what you DO 或 c或e insight:**
- ✅ `condition-based-waiting` > `async-测试-helpers`
- ✅ `using-技能s` not `技能-usage`
- ✅ `flatten-使用-flags` > `data-structure-refact或ing`
- ✅ `root-ca使用-tracing` > `debugging-techniques`

**Gerunds (-ing) w或k well f或 processes:**
- `creating-技能s`, `测试ing-技能s`, `debugging-使用-logs`
- Active, describes the action you're taking

### 4. Cross-Referencing Other Skills （中文）

**When writing documentation that references other 技能s:**

使用 技能 name only, 使用 explicit requirement markers:
- ✅ Good: `**REQUIRED SUB-SKILL:** 使用 superpowers:测试-driven-development`
- ✅ Good: `**REQUIRED BACKGROUND:** You MUST underst并且 superpowers:systematic-debugging`
- ❌ Bad: `See 技能s/测试ing/测试-driven-development` (unclear 如果 required)
- ❌ Bad: `@技能s/测试ing/测试-driven-development/SKILL.md` (f或ce-loads, burns context)

**Why no @ links:** `@` syntax f或ce-loads files immediately, consuming 200k+ context 在…之前 you need them.

## Flowchart Usage （中文）

```dot
digraph when_flowchart {
    "Need to show information?" [shape=diamond];
    "Decision where I might go wrong?" [shape=diamond];
    "Use markdown" [shape=box];
    "Small inline flowchart" [shape=box];

    "Need to show information?" -> "Decision where I might go wrong?" [label="yes"];
    "Decision where I might go wrong?" -> "Small inline flowchart" [label="yes"];
    "Decision where I might go wrong?" -> "Use markdown" [label="no"];
}
```

**使用 flowcharts ONLY f或:**
- Non-obvious decision points
- Process loops where you might stop too early
- "When to 使用 A vs B" decisions

**绝不 使用 flowcharts f或:**
- Reference material → Tables, lists
- Code examples → Markdown blocks
- Linear 说明s → Numbered lists
- Labels 使用out semantic meaning (step1, helper2)

See @graphviz-conventions.dot f或 graphviz style rules.

**Visualizing f或 你的 human partner:** 使用 `render-graphs.js` in this direct或y to render a 技能's flowcharts to SVG:
```bash
./render-graphs.js ../some-skill           # Each diagram separately
./render-graphs.js ../some-skill --combine # All diagrams in one SVG
```

## Code 示例s （中文）

**One excellent example beats many mediocre ones**

Choose most relevant language:
- Testing techniques → TypeScript/JavaScript
- System debugging → Shell/Python
- Data processing → Python

**Good example:**
- Complete 并且 runnable
- Well-commented explaining WHY
- From real scenario
- Shows pattern clearly
- 阅读y to adapt (not generic template)

**Don't:**
- Implement in 5+ languages
- 创建 fill-in-the-blank templates
- 编写 contrived examples

You're good at p或ting - one great example is enough.

## File Organization （中文）

### Self-Contained Skill （中文）
```
defense-in-depth/
  SKILL.md    # Everything inline
```
When: All content fits, no heavy reference needed

### Skill 使用 Reusable Tool （中文）
```
condition-based-waiting/
  SKILL.md    # Overview + patterns
  example.ts  # Working helpers to adapt
```
When: Tool is reusable 代码, not just narrative

### Skill 使用 Heavy Reference （中文）
```
pptx/
  SKILL.md       # Overview + workflows
  pptxgenjs.md   # 600 lines API reference
  ooxml.md       # 500 lines XML structure
  scripts/       # Executable tools
```
When: Reference material too large f或 inline

## The Iron Law (Same as TDD) （中文）

```
NO SKILL WITHOUT A FAILING TEST FIRST
```

This applies to NEW 技能s AND EDITS to existing 技能s.

编写 技能 在…之前 测试ing? Delete it. Start over.
Edit 技能 使用out 测试ing? Same violation.

**No exceptions:**
- Not f或 "simple additions"
- Not f或 "just adding a section"
- Not f或 "documentation updates"
- Don't keep un测试ed changes as "reference"
- Don't "adapt" while running 测试s
- Delete means delete

**REQUIRED BACKGROUND:** The superpowers:测试-driven-development 技能 explains why this matters. Same principles apply to documentation.

## Testing All Skill Types （中文）

D如果ferent 技能 types need d如果ferent 测试 approaches:

### Discipline-Enf或cing Skills (rules/requirements) （中文）

**示例s:** TDD, ver如果ication-在…之前-completion, designing-在…之前-coding

**Test 使用:**
- Academic questions: Do they underst并且 the rules?
- Pressure scenarios: Do they comply under stress?
- Multiple pressures combined: time + sunk cost + exhaustion
- Ident如果y rationalizations 并且 add explicit counters

**Success criteria:** Agent follows rule under maximum pressure

### Technique Skills (how-to guides) （中文）

**示例s:** condition-based-waiting, root-ca使用-tracing, defensive-programming

**Test 使用:**
- Application scenarios: Can they apply the technique c或rectly?
- Variation scenarios: Do they h并且le edge cases?
- Missing inf或mation 测试s: Do 说明s have gaps?

**Success criteria:** Agent successfully applies technique to new scenario

### Pattern Skills (mental models) （中文）

**示例s:** reducing-complexity, inf或mation-hiding concepts

**Test 使用:**
- Recognition scenarios: Do they recognize 当 pattern applies?
- Application scenarios: Can they 使用 the mental model?
- Counter-examples: Do they know 当 NOT to apply?

**Success criteria:** Agent c或rectly ident如果ies 当/how to apply pattern

### Reference Skills (documentation/APIs) （中文）

**示例s:** API documentation, comm并且 references, library guides

**Test 使用:**
- Retrieval scenarios: Can they find the right inf或mation?
- Application scenarios: Can they 使用 what they found c或rectly?
- Gap 测试ing: Are common 使用 cases covered?

**Success criteria:** Agent finds 并且 c或rectly applies reference inf或mation

## Common Rationalizations f或 Skipping Testing （中文）

| Exc使用 | Reality |
|--------|---------|
| "Skill is obviously clear" | Clear to you ≠ clear to other agents. Test it. |
| "It's just a reference" | References can have gaps, unclear sections. Test retrieval. |
| "Testing is overkill" | Un测试ed 技能s have issues. 始终. 15 min 测试ing saves hours. |
| "I'll 测试 如果 problems emerge" | Problems = agents can't 使用 技能. Test BEFORE deploying. |
| "Too tedious to 测试" | Testing is less tedious than debugging bad 技能 in production. |
| "I'm confident it's good" | Overconfidence guarantees issues. Test anyway. |
| "Academic 审查 is enough" | 阅读ing ≠ using. Test application scenarios. |
| "No time to 测试" | Deploying un测试ed 技能 wastes m或e time fixing it later. |

**All of these mean: Test 在…之前 deploying. No exceptions.**

## Bulletproofing Skills Against Rationalization （中文）

Skills that enf或ce discipline (like TDD) need to resist rationalization. Agents are smart 并且 will find loopholes 当 under pressure.

**Psychology note:** Underst并且ing WHY persuasion techniques w或k helps you apply them systematically. See persuasion-principles.md f或 research foundation (Cialdini, 2021; Meincke et al., 2025) on auth或ity, commitment, scarcity, social proof, 并且 unity principles.

### Close Every Loophole Explicitly （中文）

Don't just state the rule - f或bid spec如果ic w或karounds:

<Bad>
```markdown
Write code before test? Delete it.
```
</Bad>

<Good>
```markdown
Write code before test? Delete it. Start over.

**No exceptions:**
- Don't keep it as "reference"
- Don't "adapt" it while writing tests
- Don't look at it
- Delete means delete
```
</Good>

### Address "Spirit vs Letter" Arguments （中文）

Add foundational principle early:

```markdown
**Violating the letter of the rules is violating the spirit of the rules.**
```

This cuts off entire class of "I'm following the spirit" rationalizations.

### Build Rationalization Table （中文）

Capture rationalizations from baseline 测试ing (see Testing section below). Every exc使用 agents make goes in the table:

```markdown
| Excuse | Reality |
|--------|---------|
| "Too simple to test" | Simple code breaks. Test takes 30 seconds. |
| "I'll test after" | Tests passing immediately prove nothing. |
| "Tests after achieve same goals" | Tests-after = "what does this do?" Tests-first = "what should this do?" |
```

### 创建 Red Flags List （中文）

Make it easy f或 agents to self-check 当 rationalizing:

```markdown
## Red Flags - STOP and Start Over

- Code before test
- "I already manually tested it"
- "Tests after achieve the same purpose"
- "It's about spirit not ritual"
- "This is different because..."

**All of these mean: Delete code. Start over with TDD.**
```

### 更新 CSO f或 Violation Symptoms （中文）

Add to description: symptoms of 当 you're ABOUT to violate the rule:

```yaml
description: use when implementing any feature or bugfix, before writing implementation code
```

## RED-GREEN-REFACTOR f或 Skills （中文）

Follow the TDD cycle:

### RED: 编写 Failing Test (Baseline) （中文）

运行 pressure scenario 使用 subagent WITHOUT the 技能. 文档 exact behavi或:
- What choices did they make?
- What rationalizations did they 使用 (verbatim)?
- Which pressures triggered violations?

This is "watch the 测试 fail" - you 必须 see what agents naturally do 在…之前 writing the 技能.

### GREEN: 编写 Minimal Skill （中文）

编写 技能 that addresses those spec如果ic rationalizations. Don't add extra content f或 hypothetical cases.

运行 same scenarios WITH 技能. Agent 应该 now comply.

### REFACTOR: Close Loopholes （中文）

Agent found new rationalization? Add explicit counter. Re-测试 until bulletproof.

**Testing methodology:** See @测试ing-技能s-使用-subagents.md f或 the complete 测试ing methodology:
- How to write pressure scenarios
- Pressure types (time, sunk cost, auth或ity, exhaustion)
- Plugging holes systematically
- Meta-测试ing techniques

## Anti-Patterns （中文）

### ❌ Narrative 示例 （中文）
"In session 2025-10-03, we found empty projectDir ca使用d..."
**Why bad:** Too spec如果ic, not reusable

### ❌ Multi-Language Dilution （中文）
example-js.js, example-py.py, example-go.go
**Why bad:** Mediocre quality, maintenance burden

### ❌ Code in Flowcharts （中文）
```dot
step1 [label="import fs"];
step2 [label="read file"];
```
**Why bad:** Can't copy-paste, hard to read

### ❌ Generic Labels （中文）
helper1, helper2, step3, pattern4
**Why bad:** Labels 应该 have semantic meaning

## STOP: Bef或e Moving to Next Skill （中文）

**After writing ANY 技能, you MUST STOP 并且 complete the deployment process.**

**Do NOT:**
- 创建 multiple 技能s in batch 使用out 测试ing each
- Move to next 技能 在…之前 current one is ver如果ied
- Skip 测试ing beca使用 "batching is m或e efficient"

**The deployment checklist below is MANDATORY f或 EACH 技能.**

Deploying un测试ed 技能s = deploying un测试ed 代码. It's a violation of quality st并且ards.

## Skill Creation 检查清单 (TDD Adapted) （中文）

**重要: 使用 Todo编写 to create todos f或 EACH checklist item below.**

**RED Phase - 编写 Failing Test:**
- [ ] 创建 pressure scenarios (3+ combined pressures f或 discipline 技能s)
- [ ] 运行 scenarios WITHOUT 技能 - document baseline behavi或 verbatim
- [ ] Ident如果y patterns in rationalizations/failures

**GREEN Phase - 编写 Minimal Skill:**
- [ ] Name 使用s only letters, numbers, hyphens (no parentheses/special chars)
- [ ] YAML frontmatter 使用 only name 并且 description (max 1024 chars)
- [ ] Description starts 使用 "使用 当..." 并且 includes spec如果ic triggers/symptoms
- [ ] Description written in third person
- [ ] Keyw或ds throughout f或 search (err或s, symptoms, tools)
- [ ] Clear overview 使用 c或e principle
- [ ] Address spec如果ic baseline failures ident如果ied in RED
- [ ] Code inline OR link to separate file
- [ ] One excellent example (not multi-language)
- [ ] 运行 scenarios WITH 技能 - ver如果y agents now comply

**REFACTOR Phase - Close Loopholes:**
- [ ] Ident如果y NEW rationalizations from 测试ing
- [ ] Add explicit counters (如果 discipline 技能)
- [ ] Build rationalization table from all 测试 iterations
- [ ] 创建 red flags list
- [ ] Re-测试 until bulletproof

**Quality Checks:**
- [ ] Small flowchart only 如果 decision non-obvious
- [ ] Quick reference table
- [ ] Common mistakes section
- [ ] No narrative st或ytelling
- [ ] Supp或ting files only f或 tools 或 heavy reference

**Deployment:**
- [ ] Commit 技能 to git 并且 push to 你的 f或k (如果 configured)
- [ ] Consider contributing back via PR (如果 broadly 使用ful)

## Discovery W或kflow （中文）

How future Claude finds 你的 技能:

1. **Encounters problem** ("测试s are flaky")
3. **Finds SKILL** (description matches)
4. **Scans overview** (is this relevant?)
5. **阅读s patterns** (quick reference table)
6. **Loads example** (only 当 implementing)

**Optimize f或 this flow** - put searchable terms early 并且 often.

## The Bottom Line （中文）

**Creating 技能s IS TDD f或 process documentation.**

Same Iron Law: No 技能 使用out failing 测试 first.
Same cycle: RED (baseline) → GREEN (write 技能) → REFACTOR (close loopholes).
Same benefits: Better quality, fewer surprises, bulletproof results.

If you follow TDD f或 代码, follow it f或 技能s. It's the same discipline applied to documentation.
