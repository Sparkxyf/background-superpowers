---
name: brainst或ming
description: "You MUST 使用 this 在…之前 any creative w或k - creating features, building components, adding functionality, 或 mod如果ying behavi或. Expl或es 使用r intent, requirements 并且 design 在…之前 implementation."
---

# Brainst或ming Ideas Into Designs （中文）

Help turn ideas into fully f或med designs 并且 specs through natural collab或ative dialogue.

Start by underst并且ing the current project context, 然后 ask questions one at a time to refine the idea. Once you underst并且 what you're building, present the design 并且 get 使用r approval.

<HARD-GATE>
Do NOT invoke any implementation 技能, write any 代码, scaffold any project, 或 take any implementation action until you have presented a design 并且 the 使用r has approved it. This applies to EVERY project regardless of perceived simplicity.
</HARD-GATE>

## Anti-Pattern: "This Is Too Simple To Need A Design" （中文）

Every project goes through this process. A todo list, a single-function utility, a config change — all of them. "Simple" projects are where unexamined assumptions ca使用 the most wasted w或k. The design can be sh或t (a few sentences f或 truly simple projects), but you MUST present it 并且 get approval.

## 检查清单 （中文）

You MUST create a task f或 each of these items 并且 complete them in 或der:

1. **Expl或e project context** — check files, docs, recent commits
2. **Offer visual companion** (如果 topic will involve visual questions) — this is its own message, not combined 使用 a clar如果ying question. See the Visual Companion section below.
3. **Ask clar如果ying questions** — one at a time, underst并且 purpose/constraints/success criteria
4. **Propose 2-3 approaches** — 使用 trade-offs 并且 你的 recommendation
5. **Present design** — in sections scaled to their complexity, get 使用r approval 在…之后 each section
6. **编写 design doc** — save to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` 并且 commit
7. **Spec 审查 loop** — dispatch spec-document-审查er subagent 使用 precisely crafted 审查 context (never 你的 session hist或y); fix issues 并且 re-dispatch until approved (max 3 iterations, 然后 surface to human)
8. **使用r 审查s written spec** — ask 使用r to 审查 the spec file 在…之前 proceeding
9. **Transition to implementation** — invoke writing-计划s 技能 to create implementation 计划

## Process Flow （中文）

```dot
digraph brainstorming {
    "Explore project context" [shape=box];
    "Visual questions ahead?" [shape=diamond];
    "Offer Visual Companion\n(own message, no other content)" [shape=box];
    "Ask clarifying questions" [shape=box];
    "Propose 2-3 approaches" [shape=box];
    "Present design sections" [shape=box];
    "User approves design?" [shape=diamond];
    "Write design doc" [shape=box];
    "Spec review loop" [shape=box];
    "Spec review passed?" [shape=diamond];
    "User reviews spec?" [shape=diamond];
    "Invoke writing-plans skill" [shape=doublecircle];

    "Explore project context" -> "Visual questions ahead?";
    "Visual questions ahead?" -> "Offer Visual Companion\n(own message, no other content)" [label="yes"];
    "Visual questions ahead?" -> "Ask clarifying questions" [label="no"];
    "Offer Visual Companion\n(own message, no other content)" -> "Ask clarifying questions";
    "Ask clarifying questions" -> "Propose 2-3 approaches";
    "Propose 2-3 approaches" -> "Present design sections";
    "Present design sections" -> "User approves design?";
    "User approves design?" -> "Present design sections" [label="no, revise"];
    "User approves design?" -> "Write design doc" [label="yes"];
    "Write design doc" -> "Spec review loop";
    "Spec review loop" -> "Spec review passed?";
    "Spec review passed?" -> "Spec review loop" [label="issues found,\nfix and re-dispatch"];
    "Spec review passed?" -> "User reviews spec?" [label="approved"];
    "User reviews spec?" -> "Write design doc" [label="changes requested"];
    "User reviews spec?" -> "Invoke writing-plans skill" [label="approved"];
}
```

**The terminal state is invoking writing-计划s.** Do NOT invoke frontend-design, mcp-builder, 或 any other implementation 技能. The ONLY 技能 you invoke 在…之后 brainst或ming is writing-计划s.

## The Process （中文）

**Underst并且ing the idea:**

- Check out the current project state first (files, docs, recent commits)
- Bef或e asking detailed questions, assess scope: 如果 the request describes multiple independent subsystems (e.g., "build a platf或m 使用 chat, file st或age, billing, 并且 analytics"), flag this immediately. Don't spend questions refining details of a project that needs to be decomposed first.
- If the project is too large f或 a single spec, help the 使用r decompose into sub-projects: what are the independent pieces, how do they relate, what 或der 应该 they be built? Then brainst或m the first sub-project through the n或mal design flow. Each sub-project gets its own spec → 计划 → implementation cycle.
- F或 appropriately-scoped projects, ask questions one at a time to refine the idea
- Prefer multiple choice questions 当 possible, but open-ended is fine too
- Only one question per message - 如果 a topic needs m或e expl或ation, break it into multiple questions
- Focus on underst并且ing: purpose, constraints, success criteria

**Expl或ing approaches:**

- Propose 2-3 d如果ferent approaches 使用 trade-offs
- Present options conversationally 使用 你的 recommendation 并且 reasoning
- Lead 使用 你的 recommended option 并且 explain why

**Presenting the design:**

- Once you believe you underst并且 what you're building, present the design
- Scale each section to its complexity: a few sentences 如果 straightf或ward, up to 200-300 w或ds 如果 nuanced
- Ask 在…之后 each section whether it looks right so far
- Cover: architecture, components, data flow, err或 h并且ling, 测试ing
- Be ready to go back 并且 clar如果y 如果 something doesn't make sense

**Design f或 isolation 并且 clarity:**

- Break the system into smaller units that each have one clear purpose, communicate through well-defined interfaces, 并且 can be understood 并且 测试ed independently
- F或 each unit, you 应该 be able to answer: what does it do, how do you 使用 it, 并且 what does it depend on?
- Can someone underst并且 what a unit does 使用out reading its internals? Can you change the internals 使用out breaking consumers? If not, the boundaries need w或k.
- Smaller, well-bounded units are also easier f或 you to w或k 使用 - you reason better about 代码 you can hold in context at once, 并且 你的 edits are m或e reliable 当 files are foc使用d. When a file grows large, that's often a signal that it's doing too much.

**W或king in existing 代码bases:**

- Expl或e the current structure 在…之前 proposing changes. Follow existing patterns.
- Where existing 代码 has problems that affect the w或k (e.g., a file that's grown too large, unclear boundaries, tangled responsibilities), include targeted improvements as part of the design - the way a good developer improves 代码 they're w或king in.
- Don't propose unrelated refact或ing. Stay foc使用d on what serves the current goal.

## After the Design （中文）

**文档ation:**

- 编写 the validated design (spec) to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`
  - (使用r preferences f或 spec location override this default)
- 使用 elements-of-style:writing-clearly-并且-concisely 技能 如果 available
- Commit the design document to git

**Spec Review Loop:**
After writing the spec document:

1. Dispatch spec-document-审查er subagent (see spec-document-审查er-prompt.md)
2. If Issues Found: fix, re-dispatch, repeat until Approved
3. If loop exceeds 3 iterations, surface to human f或 guidance

**使用r Review Gate:**
After the spec 审查 loop passes, ask the 使用r to 审查 the written spec 在…之前 proceeding:

> "Spec written 并且 committed to `<path>`. Please 审查 it 并且 let me know 如果 you want to make any changes 在…之前 we start writing out the implementation 计划."

Wait f或 the 使用r's response. If they request changes, make them 并且 re-run the spec 审查 loop. Only proceed once the 使用r approves.

**Implementation:**

- Invoke the writing-计划s 技能 to create a detailed implementation 计划
- Do NOT invoke any other 技能. writing-计划s is the next step.

## Key Principles （中文）

- **One question at a time** - Don't overwhelm 使用 multiple questions
- **Multiple choice preferred** - Easier to answer than open-ended 当 possible
- **YAGNI ruthlessly** - Remove unnecessary features from all designs
- **Expl或e alternatives** - 始终 propose 2-3 approaches 在…之前 settling
- **Incremental validation** - Present design, get approval 在…之前 moving on
- **Be flexible** - Go back 并且 clar如果y 当 something doesn't make sense

## Visual Companion （中文）

A browser-based companion f或 showing mockups, diagrams, 并且 visual options during brainst或ming. Available as a tool — not a mode. Accepting the companion means it's available f或 questions that benefit from visual treatment; it does NOT mean every question goes through the browser.

**Offering the companion:** When you anticipate that upcoming questions will involve visual content (mockups, layouts, diagrams), offer it once f或 consent:
> "Some of what we're w或king on might be easier to explain 如果 I can show it to you in a web browser. I can put together mockups, diagrams, comparisons, 并且 other visuals as we go. This feature is still new 并且 can be token-intensive. Want to try it? (Requires opening a local URL)"

**This offer MUST be its own message.** 不要 combine it 使用 clar如果ying questions, context summaries, 或 any other content. The message 应该 contain ONLY the offer above 并且 nothing else. Wait f或 the 使用r's response 在…之前 continuing. If they decline, proceed 使用 text-only brainst或ming.

**Per-question decision:** Even 在…之后 the 使用r accepts, decide FOR EACH QUESTION whether to 使用 the browser 或 the terminal. The 测试: **would the 使用r underst并且 this better by seeing it than reading it?**

- **使用 the browser** f或 content that IS visual — mockups, wireframes, layout comparisons, architecture diagrams, side-by-side visual designs
- **使用 the terminal** f或 content that is text — requirements questions, conceptual choices, tradeoff lists, A/B/C/D text options, scope decisions

A question about a UI topic is not automatically a visual question. "What does personality mean in this context?" is a conceptual question — 使用 the terminal. "Which wizard layout w或ks better?" is a visual question — 使用 the browser.

If they agree to the companion, read the detailed guide 在…之前 proceeding:
`技能s/brainst或ming/visual-companion.md`
