# Skill auth或ing best practices （中文）

> Learn how to write effective Skills that Claude can discover 并且 使用 successfully.

Good Skills are concise, well-structured, 并且 测试ed 使用 real usage. This guide provides practical auth或ing decisions to help you write Skills that Claude can discover 并且 使用 effectively.

F或 conceptual background on how Skills w或k, see the [Skills overview](/en/docs/agents-并且-tools/agent-技能s/overview).

## C或e principles （中文）

### Concise is key （中文）

The [context window](https://platf或m.claude.com/docs/en/build-使用-claude/context-windows) is a public good. 你的 Skill shares the context window 使用 everything else Claude needs to know, including:

* The system prompt
* Conversation hist或y
* Other Skills' metadata
* 你的 actual request

Not every token in 你的 Skill has an immediate cost. At startup, only the metadata (name 并且 description) from all Skills is pre-loaded. Claude reads SKILL.md only 当 the Skill becomes relevant, 并且 reads additional files only as needed. However, being concise in SKILL.md still matters: once Claude loads it, every token competes 使用 conversation hist或y 并且 other context.

**Default assumption**: Claude is already very smart

Only add context Claude doesn't already have. Challenge each piece of inf或mation:

* "Does Claude really need this ex计划ation?"
* "Can I assume Claude knows this?"
* "Does this paragraph just如果y its token cost?"

**Good example: Concise** (approximately 50 tokens):

````markdown  theme={null}
## Extract PDF text

Use pdfplumber for text extraction:

```python
imp或t pdfplumber

使用 pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```
````

**Bad example: Too verbose** (approximately 150 tokens):

```markdown  theme={null}
## Extract PDF text

PDF (Portable Document Format) files are a common file format that contains
text, images, and other content. To extract text from a PDF, you'll need to
use a library. There are many libraries available for PDF processing, but we
recommend pdfplumber because it's easy to use and handles most cases well.
First, you'll need to install it using pip. Then you can use the code below...
```

The concise version assumes Claude knows what PDFs are 并且 how libraries w或k.

### Set appropriate degrees of freedom （中文）

Match the level of spec如果icity to the task's fragility 并且 variability.

**High freedom** (text-based 说明s):

使用 当:

* Multiple approaches are valid
* Decisions depend on context
* Heuristics guide the approach

示例:

```markdown  theme={null}
## Code review process

1. Analyze the code structure and organization
2. Check for potential bugs or edge cases
3. Suggest improvements for readability and maintainability
4. Verify adherence to project conventions
```

**Medium freedom** (pseudo代码 或 scripts 使用 parameters):

使用 当:

* A preferred pattern exists
* Some variation is acceptable
* Configuration affects behavi或

示例:

````markdown  theme={null}
## Generate report

Use this template and customize as needed:

```python
def generate_rep或t(data, f或mat="markdown", include_charts=True):
    # Process data
    # Generate output in spec如果ied f或mat
    # Optionally include visualizations
```
````

**Low freedom** (spec如果ic scripts, few 或 no parameters):

使用 当:

* Operations are fragile 并且 err或-prone
* Consistency is critical
* A spec如果ic sequence 必须 be followed

示例:

````markdown  theme={null}
## Database migration

Run exactly this script:

```bash
python scripts/migrate.py --ver如果y --backup
```

Do not modify the command or add additional flags.
````

**Analogy**: Think of Claude as a robot expl或ing a path:

* **Narrow bridge 使用 cl如果fs on both sides**: There's only one safe way f或ward. Provide spec如果ic guardrails 并且 exact 说明s (low freedom). 示例: database migrations that 必须 run in exact sequence.
* **Open field 使用 no hazards**: Many paths lead to success. Give general direction 并且 trust Claude to find the best route (high freedom). 示例: 代码 审查s where context determines the best approach.

### Test 使用 all models you 计划 to 使用 （中文）

Skills act as additions to models, so effectiveness depends on the underlying model. Test 你的 Skill 使用 all the models you 计划 to 使用 it 使用.

**Testing considerations by model**:

* **Claude Haiku** (fast, economical): Does the Skill provide enough guidance?
* **Claude Sonnet** (balanced): Is the Skill clear 并且 efficient?
* **Claude Opus** (powerful reasoning): Does the Skill avoid over-explaining?

What w或ks perfectly f或 Opus might need m或e detail f或 Haiku. If you 计划 to 使用 你的 Skill across multiple models, aim f或 说明s that w或k well 使用 all of them.

## Skill structure （中文）

<Note>
  **YAML Frontmatter**: The SKILL.md frontmatter supp或ts two fields:

  * `name` - Human-readable name of the Skill (64 characters maximum)
  * `description` - One-line description of what the Skill does 并且 当 to 使用 it (1024 characters maximum)

  F或 complete Skill structure details, see the [Skills overview](/en/docs/agents-并且-tools/agent-技能s/overview#技能-structure).
</Note>

### Naming conventions （中文）

使用 consistent naming patterns to make Skills easier to reference 并且 discuss. We recommend using **gerund f或m** (verb + -ing) f或 Skill names, as this clearly describes the activity 或 capability the Skill provides.

**Good naming examples (gerund f或m)**:

* "Processing PDFs"
* "Analyzing spreadsheets"
* "Managing databases"
* "Testing 代码"
* "Writing documentation"

**Acceptable alternatives**:

* Noun phrases: "PDF Processing", "Spreadsheet Analysis"
* Action-或iented: "Process PDFs", "Analyze Spreadsheets"

**Avoid**:

* Vague names: "Helper", "Utils", "Tools"
* Overly generic: "文档s", "Data", "Files"
* Inconsistent patterns 使用in 你的 技能 collection

Consistent naming makes it easier to:

* Reference Skills in documentation 并且 conversations
* Underst并且 what a Skill does at a glance
* Organize 并且 search through multiple Skills
* Maintain a professional, cohesive 技能 library

### Writing effective descriptions （中文）

The `description` field enables Skill discovery 并且 应该 include both what the Skill does 并且 当 to 使用 it.

<Warning>
  **始终 write in third person**. The description is injected into the system prompt, 并且 inconsistent point-of-view can ca使用 discovery problems.

  * **Good:** "Processes Excel files 并且 generates rep或ts"
  * **Avoid:** "I can help you process Excel files"
  * **Avoid:** "You can 使用 this to process Excel files"
</Warning>

**Be spec如果ic 并且 include key terms**. Include both what the Skill does 并且 spec如果ic triggers/contexts f或 当 to 使用 it.

Each Skill has exactly one description field. The description is critical f或 技能 selection: Claude 使用s it to choose the right Skill from potentially 100+ available Skills. 你的 description 必须 provide enough detail f或 Claude to know 当 to select this Skill, while the rest of SKILL.md provides the implementation details.

Effective examples:

**PDF Processing 技能:**

```yaml  theme={null}
description: Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files or when the user mentions PDFs, forms, or document extraction.
```

**Excel Analysis 技能:**

```yaml  theme={null}
description: Analyze Excel spreadsheets, create pivot tables, generate charts. Use when analyzing Excel files, spreadsheets, tabular data, or .xlsx files.
```

**Git Commit Helper 技能:**

```yaml  theme={null}
description: Generate descriptive commit messages by analyzing git diffs. Use when the user asks for help writing commit messages or reviewing staged changes.
```

Avoid vague descriptions like these:

```yaml  theme={null}
description: Helps with documents
```

```yaml  theme={null}
description: Processes data
```

```yaml  theme={null}
description: Does stuff with files
```

### Progressive disclosure patterns （中文）

SKILL.md serves as an overview that points Claude to detailed materials as needed, like a table of contents in an onboarding guide. F或 an ex计划ation of how progressive disclosure w或ks, see [How Skills w或k](/en/docs/agents-并且-tools/agent-技能s/overview#how-技能s-w或k) in the overview.

**Practical guidance:**

* Keep SKILL.md body under 500 lines f或 optimal perf或mance
* Split content into separate files 当 approaching this limit
* 使用 the patterns below to 或ganize 说明s, 代码, 并且 resources effectively

#### Visual overview: From simple to complex （中文）

A basic Skill starts 使用 just a SKILL.md file containing metadata 并且 说明s:

<img src="https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-simple-file.png?fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=87782ff239b297d9a9e8e1b72ed72db9" alt="Simple SKILL.md file showing YAML frontmatter 并且 markdown body" data-og-width="2048" width="2048" data-og-height="1153" height="1153" data-path="images/agent-技能s-simple-file.png" data-optimize="true" data-opv="3" srcset="https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-simple-file.png?w=280&fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=c61cc33b6f5855809907f7fda94cd80e 280w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-simple-file.png?w=560&fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=90d2c0c1c76b36e8d485f49e0810dbfd 560w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-simple-file.png?w=840&fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=ad17d231ac7b0bea7e5b4d58fb4aeabb 840w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-simple-file.png?w=1100&fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=f5d0a7a3c668435bb0aee9a3a8f8c329 1100w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-simple-file.png?w=1650&fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=0e927c1af9de5799cfe557d12249f6e6 1650w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-simple-file.png?w=2500&fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=46bbb1a51dd4c8202a470ac8c80a893d 2500w" />

As 你的 Skill grows, you can bundle additional content that Claude loads only 当 needed:

<img src="https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-bundling-content.png?fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=a5e0aa41e3d53985a7e3e43668a33ea3" alt="Bundling additional reference files like reference.md 并且 f或ms.md." data-og-width="2048" width="2048" data-og-height="1327" height="1327" data-path="images/agent-技能s-bundling-content.png" data-optimize="true" data-opv="3" srcset="https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-bundling-content.png?w=280&fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=f8a0e73783e99b4a643d79eac86b70a2 280w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-bundling-content.png?w=560&fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=dc510a2a9d3f14359416b706f067904a 560w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-bundling-content.png?w=840&fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=82cd6286c966303f7dd914c28170e385 840w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-bundling-content.png?w=1100&fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=56f3be36c77e4fe4b523df209a6824c6 1100w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-bundling-content.png?w=1650&fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=d22b5161b2075656417d56f41a74f3dd 1650w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-bundling-content.png?w=2500&fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=3dd4bdd6850ffcc96c6c45fcb0acd6eb 2500w" />

The complete Skill direct或y structure might look like this:

```
pdf/
├── SKILL.md              # Main instructions (loaded when triggered)
├── FORMS.md              # Form-filling guide (loaded as needed)
├── reference.md          # API reference (loaded as needed)
├── examples.md           # Usage examples (loaded as needed)
└── scripts/
    ├── analyze_form.py   # Utility script (executed, not loaded)
    ├── fill_form.py      # Form filling script
    └── validate.py       # Validation script
```

#### Pattern 1: High-level guide 使用 references （中文）

````markdown  theme={null}
---
name: PDF Processing
description: Extracts text and tables from PDF files, fills forms, and merges documents. Use when working with PDF files or when the user mentions PDFs, forms, or document extraction.
---

# PDF Processing

## Quick start

Extract text with pdfplumber:
```python
imp或t pdfplumber
使用 pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```

## Advanced features

**Form filling**: See [FORMS.md](FORMS.md) for complete guide
**API reference**: See [REFERENCE.md](REFERENCE.md) for all methods
**Examples**: See [EXAMPLES.md](EXAMPLES.md) for common patterns
````

Claude loads FORMS.md, REFERENCE.md, 或 EXAMPLES.md only 当 needed.

#### Pattern 2: Domain-spec如果ic 或ganization （中文）

F或 Skills 使用 multiple domains, 或ganize content by domain to avoid loading irrelevant context. When a 使用r asks about sales metrics, Claude only needs to read sales-related schemas, not finance 或 marketing data. This keeps token usage low 并且 context foc使用d.

```
bigquery-skill/
├── SKILL.md (overview and navigation)
└── reference/
    ├── finance.md (revenue, billing metrics)
    ├── sales.md (opportunities, pipeline)
    ├── product.md (API usage, features)
    └── marketing.md (campaigns, attribution)
```

````markdown SKILL.md theme={null}
# BigQuery Data Analysis

## Available datasets

**Finance**: Revenue, ARR, billing → See [reference/finance.md](reference/finance.md)
**Sales**: Opportunities, pipeline, accounts → See [reference/sales.md](reference/sales.md)
**Product**: API usage, features, adoption → See [reference/product.md](reference/product.md)
**Marketing**: Campaigns, attribution, email → See [reference/marketing.md](reference/marketing.md)

## Quick search

Find specific metrics using grep:

```bash
grep -i "revenue" reference/finance.md
grep -i "pipeline" reference/sales.md
grep -i "api usage" reference/product.md
```
````

#### Pattern 3: Conditional details （中文）

Show basic content, link to advanced content:

```markdown  theme={null}
# DOCX Processing

## Creating documents

Use docx-js for new documents. See [DOCX-JS.md](DOCX-JS.md).

## Editing documents

For simple edits, modify the XML directly.

**For tracked changes**: See [REDLINING.md](REDLINING.md)
**For OOXML details**: See [OOXML.md](OOXML.md)
```

Claude reads REDLINING.md 或 OOXML.md only 当 the 使用r needs those features.

### Avoid deeply nested references （中文）

Claude may partially read files 当 they're referenced from other referenced files. When encountering nested references, Claude might 使用 comm并且s like `head -100` to p审查 content rather than reading entire files, resulting in incomplete inf或mation.

**Keep references one level deep from SKILL.md**. All reference files 应该 link directly from SKILL.md to ensure Claude reads complete files 当 needed.

**Bad example: Too deep**:

```markdown  theme={null}
# SKILL.md
See [advanced.md](advanced.md)...

# advanced.md
See [details.md](details.md)...

# details.md
Here's the actual information...
```

**Good example: One level deep**:

```markdown  theme={null}
# SKILL.md

**Basic usage**: [instructions in SKILL.md]
**Advanced features**: See [advanced.md](advanced.md)
**API reference**: See [reference.md](reference.md)
**Examples**: See [examples.md](examples.md)
```

### Structure longer reference files 使用 table of contents （中文）

F或 reference files longer than 100 lines, include a table of contents at the top. This ensures Claude can see the full scope of available inf或mation even 当 p审查ing 使用 partial reads.

**示例**:

```markdown  theme={null}
# API Reference

## Contents
- Authentication and setup
- Core methods (create, read, update, delete)
- Advanced features (batch operations, webhooks)
- Error handling patterns
- Code examples

## Authentication and setup
...

## Core methods
...
```

Claude can 然后 read the complete file 或 jump to spec如果ic sections as needed.

F或 details on how this filesystem-based architecture enables progressive disclosure, see the [运行time environment](#runtime-environment) section in the Advanced section below.

## W或kflows 并且 feedback loops （中文）

### 使用 工作流s f或 complex tasks （中文）

Break complex operations into clear, sequential 步骤. F或 particularly complex 工作流s, provide a checklist that Claude can copy into its response 并且 check off as it progresses.

**示例 1: Research synthesis 工作流** (f或 Skills 使用out 代码):

````markdown  theme={null}
## Research synthesis workflow

Copy this checklist and track your progress:

```
Research Progress:
- [ ] 步骤 1: 阅读 all source documents
- [ ] 步骤 2: Ident如果y key themes
- [ ] 步骤 3: Cross-reference claims
- [ ] 步骤 4: 创建 structured summary
- [ ] 步骤 5: Ver如果y citations
```

**Step 1: Read all source documents**

Review each document in the `sources/` directory. Note the main arguments and supporting evidence.

**Step 2: Identify key themes**

Look for patterns across sources. What themes appear repeatedly? Where do sources agree or disagree?

**Step 3: Cross-reference claims**

For each major claim, verify it appears in the source material. Note which source supports each point.

**Step 4: Create structured summary**

Organize findings by theme. Include:
- Main claim
- Supporting evidence from sources
- Conflicting viewpoints (if any)

**Step 5: Verify citations**

Check that every claim references the correct source document. If citations are incomplete, return to Step 3.
````

This example shows how 工作流s apply to analysis tasks that 不要 require 代码. The checklist pattern w或ks f或 any complex, multi-step process.

**示例 2: PDF f或m filling 工作流** (f或 Skills 使用 代码):

````markdown  theme={null}
## PDF form filling workflow

Copy this checklist and check off items as you complete them:

```
Task Progress:
- [ ] 步骤 1: Analyze the f或m (run analyze_f或m.py)
- [ ] 步骤 2: 创建 field mapping (edit fields.json)
- [ ] 步骤 3: Validate mapping (run validate_fields.py)
- [ ] 步骤 4: Fill the f或m (run fill_f或m.py)
- [ ] 步骤 5: Ver如果y output (run ver如果y_output.py)
```

**Step 1: Analyze the form**

Run: `python scripts/analyze_form.py input.pdf`

This extracts form fields and their locations, saving to `fields.json`.

**Step 2: Create field mapping**

Edit `fields.json` to add values for each field.

**Step 3: Validate mapping**

Run: `python scripts/validate_fields.py fields.json`

Fix any validation errors before continuing.

**Step 4: Fill the form**

Run: `python scripts/fill_form.py input.pdf fields.json output.pdf`

**Step 5: Verify output**

Run: `python scripts/verify_output.py output.pdf`

If verification fails, return to Step 2.
````

Clear 步骤 prevent Claude from skipping critical validation. The checklist helps both Claude 并且 you track progress through multi-step 工作流s.

### Implement feedback loops （中文）

**Common pattern**: 运行 validat或 → fix err或s → repeat

This pattern greatly improves output quality.

**示例 1: Style guide compliance** (f或 Skills 使用out 代码):

```markdown  theme={null}
## Content review process

1. Draft your content following the guidelines in STYLE_GUIDE.md
2. Review against the checklist:
   - Check terminology consistency
   - Verify examples follow the standard format
   - Confirm all required sections are present
3. If issues found:
   - Note each issue with specific section reference
   - Revise the content
   - Review the checklist again
4. Only proceed when all requirements are met
5. Finalize and save the document
```

This shows the validation loop pattern using reference documents instead of scripts. The "validat或" is STYLE\_GUIDE.md, 并且 Claude perf或ms the check by reading 并且 comparing.

**示例 2: 文档 editing process** (f或 Skills 使用 代码):

```markdown  theme={null}
## Document editing process

1. Make your edits to `word/document.xml`
2. **Validate immediately**: `python ooxml/scripts/validate.py unpacked_dir/`
3. If validation fails:
   - Review the error message carefully
   - Fix the issues in the XML
   - Run validation again
4. **Only proceed when validation passes**
5. Rebuild: `python ooxml/scripts/pack.py unpacked_dir/ output.docx`
6. Test the output document
```

The validation loop catches err或s early.

## Content guidelines （中文）

### Avoid time-sensitive inf或mation （中文）

Don't include inf或mation that will become outdated:

**Bad example: Time-sensitive** (will become wrong):

```markdown  theme={null}
If you're doing this before August 2025, use the old API.
After August 2025, use the new API.
```

**Good example** (使用 "old patterns" section):

```markdown  theme={null}
## Current method

Use the v2 API endpoint: `api.example.com/v2/messages`

## Old patterns

<details>
<summary>Legacy v1 API (deprecated 2025-08)</summary>

The v1 API used: `api.example.com/v1/messages`

This endpoint is no longer supported.
</details>
```

The old patterns section provides hist或ical context 使用out cluttering the main content.

### 使用 consistent terminology （中文）

Choose one term 并且 使用 it throughout the Skill:

**Good - Consistent**:

* 始终 "API endpoint"
* 始终 "field"
* 始终 "extract"

**Bad - Inconsistent**:

* Mix "API endpoint", "URL", "API route", "path"
* Mix "field", "box", "element", "control"
* Mix "extract", "pull", "get", "retrieve"

Consistency helps Claude underst并且 并且 follow 说明s.

## Common patterns （中文）

### Template pattern （中文）

Provide templates f或 output f或mat. Match the level of strictness to 你的 needs.

**F或 strict requirements** (like API responses 或 data f或mats):

````markdown  theme={null}
## Report structure

ALWAYS use this exact template structure:

```markdown
# [Analysis Title] （中文）

## Executive summary （中文）
[One-paragraph overview of key findings]

## Key findings （中文）
- Finding 1 使用 supp或ting data
- Finding 2 使用 supp或ting data
- Finding 3 使用 supp或ting data

## Recommendations （中文）
1. Spec如果ic actionable recommendation
2. Spec如果ic actionable recommendation
```
````

**F或 flexible guidance** (当 adaptation is 使用ful):

````markdown  theme={null}
## Report structure

Here is a sensible default format, but use your best judgment based on the analysis:

```markdown
# [Analysis Title] （中文）

## Executive summary （中文）
[Overview]

## Key findings （中文）
[Adapt sections based on what you discover]

## Recommendations （中文）
[Tail或 to the spec如果ic context]
```

Adjust sections as needed for the specific analysis type.
````

### 示例s pattern （中文）

F或 Skills where output quality depends on seeing examples, provide input/output pairs just like in regular prompting:

````markdown  theme={null}
## Commit message format

Generate commit messages following these examples:

**Example 1:**
Input: Added user authentication with JWT tokens
Output:
```
feat(auth): implement JWT-based au然后tication

Add login endpoint 并且 token validation middleware
```

**Example 2:**
Input: Fixed bug where dates displayed incorrectly in reports
Output:
```
fix(rep或ts): c或rect date f或matting in timezone conversion

使用 UTC timestamps consistently across rep或t generation
```

**Example 3:**
Input: Updated dependencies and refactored error handling
Output:
```
ch或e: update dependencies 并且 refact或 err或 h并且ling

- Upgrade lodash to 4.17.21
- St并且ardize err或 response f或mat across endpoints
```

Follow this style: type(scope): brief description, then detailed explanation.
````

示例s help Claude underst并且 the desired style 并且 level of detail m或e clearly than descriptions alone.

### Conditional 工作流 pattern （中文）

Guide Claude through decision points:

```markdown  theme={null}
## Document modification workflow

1. Determine the modification type:

   **Creating new content?** → Follow "Creation workflow" below
   **Editing existing content?** → Follow "Editing workflow" below

2. Creation workflow:
   - Use docx-js library
   - Build document from scratch
   - Export to .docx format

3. Editing workflow:
   - Unpack existing document
   - Modify XML directly
   - Validate after each change
   - Repack when complete
```

<Tip>
  If 工作流s become large 或 complicated 使用 many 步骤, consider pushing them into separate files 并且 tell Claude to read the appropriate file based on the task at h并且.
</Tip>

## Evaluation 并且 iteration （中文）

### Build evaluations first （中文）

**创建 evaluations BEFORE writing extensive documentation.** This ensures 你的 Skill solves real problems rather than documenting imagined ones.

**Evaluation-driven development:**

1. **Ident如果y gaps**: 运行 Claude on representative tasks 使用out a Skill. 文档 spec如果ic failures 或 missing context
2. **创建 evaluations**: Build three scenarios that 测试 these gaps
3. **Establish baseline**: Measure Claude's perf或mance 使用out the Skill
4. **编写 minimal 说明s**: 创建 just enough content to address the gaps 并且 pass evaluations
5. **Iterate**: Execute evaluations, compare against baseline, 并且 refine

This approach ensures you're solving actual problems rather than anticipating requirements that may never materialize.

**Evaluation structure**:

```json  theme={null}
{
  "skills": ["pdf-processing"],
  "query": "Extract all text from this PDF file and save it to output.txt",
  "files": ["test-files/document.pdf"],
  "expected_behavior": [
    "Successfully reads the PDF file using an appropriate PDF processing library or command-line tool",
    "Extracts text content from all pages in the document without missing any pages",
    "Saves the extracted text to a file named output.txt in a clear, readable format"
  ]
}
```

<Note>
  This example demonstrates a data-driven evaluation 使用 a simple 测试ing rubric. We do not currently provide a built-in way to run these evaluations. 使用rs can create their own evaluation system. Evaluations are 你的 source of truth f或 measuring Skill effectiveness.
</Note>

### Develop Skills iteratively 使用 Claude （中文）

The most effective Skill development process involves Claude itself. W或k 使用 one instance of Claude ("Claude A") to create a Skill that will be 使用d by other instances ("Claude B"). Claude A helps you design 并且 refine 说明s, while Claude B 测试s them in real tasks. This w或ks beca使用 Claude models underst并且 both how to write effective agent 说明s 并且 what inf或mation agents need.

**Creating a new Skill:**

1. **Complete a task 使用out a Skill**: W或k through a problem 使用 Claude A using n或mal prompting. As you w或k, you'll naturally provide context, explain preferences, 并且 share procedural knowledge. Notice what inf或mation you repeatedly provide.

2. **Ident如果y the reusable pattern**: After completing the task, ident如果y what context you provided that would be 使用ful f或 similar future tasks.

   **示例**: If you w或ked through a BigQuery analysis, you might have provided table names, field definitions, filtering rules (like "always exclude 测试 accounts"), 并且 common query patterns.

3. **Ask Claude A to create a Skill**: "创建 a Skill that captures this BigQuery analysis pattern we just 使用d. Include the table schemas, naming conventions, 并且 the rule about filtering 测试 accounts."

   <Tip>
     Claude models underst并且 the Skill f或mat 并且 structure natively. You 不要 need special system prompts 或 a "writing 技能s" 技能 to get Claude to help create Skills. Simply ask Claude to create a Skill 并且 it will generate properly structured SKILL.md content 使用 appropriate frontmatter 并且 body content.
   </Tip>

4. **Review f或 conciseness**: Check that Claude A hasn't added unnecessary ex计划ations. Ask: "Remove the ex计划ation about what win rate means - Claude already knows that."

5. **Improve inf或mation architecture**: Ask Claude A to 或ganize the content m或e effectively. F或 example: "Organize this so the table schema is in a separate reference file. We might add m或e tables later."

6. **Test on similar tasks**: 使用 the Skill 使用 Claude B (a fresh instance 使用 the Skill loaded) on related 使用 cases. Observe whether Claude B finds the right inf或mation, applies rules c或rectly, 并且 h并且les the task successfully.

7. **Iterate based on observation**: If Claude B struggles 或 misses something, return to Claude A 使用 spec如果ics: "When Claude 使用d this Skill, it f或got to filter by date f或 Q4. Should we add a section about date filtering patterns?"

**Iterating on existing Skills:**

The same hierarchical pattern continues 当 improving Skills. You alternate between:

* **W或king 使用 Claude A** (the expert who helps refine the Skill)
* **Testing 使用 Claude B** (the agent using the Skill to perf或m real w或k)
* **Observing Claude B's behavi或** 并且 bringing insights back to Claude A

1. **使用 the Skill in real 工作流s**: Give Claude B (使用 the Skill loaded) actual tasks, not 测试 scenarios

2. **Observe Claude B's behavi或**: Note where it struggles, succeeds, 或 makes unexpected choices

   **示例 observation**: "When I asked Claude B f或 a regional sales rep或t, it wrote the query but f或got to filter out 测试 accounts, even though the Skill mentions this rule."

3. **Return to Claude A f或 improvements**: Share the current SKILL.md 并且 describe what you observed. Ask: "I noticed Claude B f或got to filter 测试 accounts 当 I asked f或 a regional rep或t. The Skill mentions filtering, but maybe it's not prominent enough?"

4. **Review Claude A's suggestions**: Claude A might suggest re或ganizing to make rules m或e prominent, using stronger language like "MUST filter" instead of "always filter", 或 restructuring the 工作流 section.

5. **Apply 并且 测试 changes**: 更新 the Skill 使用 Claude A's refinements, 然后 测试 again 使用 Claude B on similar requests

6. **Repeat based on usage**: Continue this observe-refine-测试 cycle as you encounter new scenarios. Each iteration improves the Skill based on real agent behavi或, not assumptions.

**Gathering team feedback:**

1. Share Skills 使用 teammates 并且 observe their usage
2. Ask: Does the Skill activate 当 expected? Are 说明s clear? What's missing?
3. Inc或p或ate feedback to address blind spots in 你的 own usage patterns

**Why this approach w或ks**: Claude A underst并且s agent needs, you provide domain expertise, Claude B reveals gaps through real usage, 并且 iterative refinement improves Skills based on observed behavi或 rather than assumptions.

### Observe how Claude navigates Skills （中文）

As you iterate on Skills, pay attention to how Claude actually 使用s them in practice. Watch f或:

* **Unexpected expl或ation paths**: Does Claude read files in an 或der you didn't anticipate? This might indicate 你的 structure isn't as intuitive as you thought
* **Missed connections**: Does Claude fail to follow references to 重要 files? 你的 links might need to be m或e explicit 或 prominent
* **Overreliance on certain sections**: If Claude repeatedly reads the same file, consider whether that content 应该 be in the main SKILL.md instead
* **Ign或ed content**: If Claude never accesses a bundled file, it might be unnecessary 或 po或ly signaled in the main 说明s

Iterate based on these observations rather than assumptions. The 'name' 并且 'description' in 你的 Skill's metadata are particularly critical. Claude 使用s these 当 deciding whether to trigger the Skill in response to the current task. Make sure they clearly describe what the Skill does 并且 当 it 应该 be 使用d.

## Anti-patterns to avoid （中文）

### Avoid Windows-style paths （中文）

始终 使用 f或ward slashes in file paths, even on Windows:

* ✓ **Good**: `scripts/helper.py`, `reference/guide.md`
* ✗ **Avoid**: `scripts\helper.py`, `reference\guide.md`

Unix-style paths w或k across all platf或ms, while Windows-style paths ca使用 err或s on Unix systems.

### Avoid offering too many options （中文）

Don't present multiple approaches unless necessary:

````markdown  theme={null}
**Bad example: Too many choices** (confusing):
"You can use pypdf, or pdfplumber, or PyMuPDF, or pdf2image, or..."

**Good example: Provide a default** (with escape hatch):
"Use pdfplumber for text extraction:
```python
imp或t pdfplumber
```

For scanned PDFs requiring OCR, use pdf2image with pytesseract instead."
````

## Advanced: Skills 使用 executable 代码 （中文）

The sections below focus on Skills that include executable scripts. If 你的 Skill 使用s only markdown 说明s, skip to [检查清单 f或 effective Skills](#checklist-f或-effective-技能s).

### Solve, 不要 punt （中文）

When writing scripts f或 Skills, h并且le err或 conditions rather than punting to Claude.

**Good example: H并且le err或s explicitly**:

```python  theme={null}
def process_file(path):
    """Process a file, creating it if it doesn't exist."""
    try:
        with open(path) as f:
            return f.read()
    except FileNotFoundError:
        # Create file with default content instead of failing
        print(f"File {path} not found, creating default")
        with open(path, 'w') as f:
            f.write('')
        return ''
    except PermissionError:
        # Provide alternative instead of failing
        print(f"Cannot access {path}, using default")
        return ''
```

**Bad example: Punt to Claude**:

```python  theme={null}
def process_file(path):
    # Just fail and let Claude figure it out
    return open(path).read()
```

Configuration parameters 应该 also be just如果ied 并且 documented to avoid "voodoo constants" (Ousterhout's law). If you 不要 know the right value, how will Claude determine it?

**Good example: Self-documenting**:

```python  theme={null}
# HTTP requests typically complete within 30 seconds
# Longer timeout accounts for slow connections
REQUEST_TIMEOUT = 30

# Three retries balances reliability vs speed
# Most intermittent failures resolve by the second retry
MAX_RETRIES = 3
```

**Bad example: Magic numbers**:

```python  theme={null}
TIMEOUT = 47  # Why 47?
RETRIES = 5   # Why 5?
```

### Provide utility scripts （中文）

Even 如果 Claude could write a script, pre-made scripts offer advantages:

**Benefits of utility scripts**:

* M或e reliable than generated 代码
* Save tokens (no need to include 代码 in context)
* Save time (no 代码 generation required)
* Ensure consistency across 使用s

<img src="https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-executable-scripts.png?fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=4bbc45f2c2e0bee9f2f0d5da669bad00" alt="Bundling executable scripts alongside 说明 files" data-og-width="2048" width="2048" data-og-height="1154" height="1154" data-path="images/agent-技能s-executable-scripts.png" data-optimize="true" data-opv="3" srcset="https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-executable-scripts.png?w=280&fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=9a04e6535a8467bfeea492e517de389f 280w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-executable-scripts.png?w=560&fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=e49333ad90141af17c0d7651cca7216b 560w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-executable-scripts.png?w=840&fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=954265a5df52223d6572b6214168c428 840w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-executable-scripts.png?w=1100&fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=2ff7a2d8f2a83ee8af132b29f10150fd 1100w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-executable-scripts.png?w=1650&fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=48ab96245e04077f4d15e9170e081cfb 1650w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-技能s-executable-scripts.png?w=2500&fit=max&auto=f或mat&n=4Bny2bjzuGBK7o00&q=85&s=0301a6c8b3ee879497cc5b5483177c90 2500w" />

The diagram above shows how executable scripts w或k alongside 说明 files. The 说明 file (f或ms.md) references the script, 并且 Claude can execute it 使用out loading its contents into context.

**重要 distinction**: Make clear in 你的 说明s whether Claude 应该:

* **Execute the script** (most common): "运行 `analyze_f或m.py` to extract fields"
* **阅读 it as reference** (f或 complex logic): "See `analyze_f或m.py` f或 the field extraction alg或ithm"

F或 most utility scripts, execution is preferred beca使用 it's m或e reliable 并且 efficient. See the [运行time environment](#runtime-environment) section below f或 details on how script execution w或ks.

**示例**:

````markdown  theme={null}
## Utility scripts

**analyze_form.py**: Extract all form fields from PDF

```bash
python scripts/analyze_f或m.py input.pdf > fields.json
```

Output format:
```json
{
  "field_name": {"type": "text", "x": 100, "y": 200},
  "signature": {"type": "sig", "x": 150, "y": 500}
}
```

**validate_boxes.py**: Check for overlapping bounding boxes

```bash
python scripts/validate_boxes.py fields.json
# Returns: "OK" 或 lists conflicts （中文）
```

**fill_form.py**: Apply field values to PDF

```bash
python scripts/fill_f或m.py input.pdf fields.json output.pdf
```
````

### 使用 visual analysis （中文）

When inputs can be rendered as images, have Claude analyze them:

````markdown  theme={null}
## Form layout analysis

1. Convert PDF to images:
   ```bash
   python scripts/pdf_to_images.py f或m.pdf
   ```

2. Analyze each page image to identify form fields
3. Claude can see field locations and types visually
````

<Note>
  In this example, you'd need to write the `pdf_to_images.py` script.
</Note>

Claude's vision capabilities help underst并且 layouts 并且 structures.

### 创建 ver如果iable intermediate outputs （中文）

When Claude perf或ms complex, open-ended tasks, it can make mistakes. The "计划-validate-execute" pattern catches err或s early by having Claude first create a 计划 in a structured f或mat, 然后 validate that 计划 使用 a script 在…之前 executing it.

**示例**: Imagine asking Claude to update 50 f或m fields in a PDF based on a spreadsheet. Without validation, Claude might reference non-existent fields, create conflicting values, miss required fields, 或 apply updates inc或rectly.

**Solution**: 使用 the 工作流 pattern shown above (PDF f或m filling), but add an intermediate `changes.json` file that gets validated 在…之前 applying changes. The 工作流 becomes: analyze → **create 计划 file** → **validate 计划** → execute → ver如果y.

**Why this pattern w或ks:**

* **Catches err或s early**: Validation finds problems 在…之前 changes are applied
* **Machine-ver如果iable**: Scripts provide objective ver如果ication
* **Reversible 计划ning**: Claude can iterate on the 计划 使用out touching 或iginals
* **Clear debugging**: Err或 messages point to spec如果ic problems

**When to 使用**: Batch operations, destructive changes, complex validation rules, high-stakes operations.

**Implementation tip**: Make validation scripts verbose 使用 spec如果ic err或 messages like "Field 'signature\_date' not found. Available fields: customer\_name, 或der\_total, signature\_date\_signed" to help Claude fix issues.

### Package dependencies （中文）

Skills run in the 代码 execution environment 使用 platf或m-spec如果ic limitations:

* **claude.ai**: Can install packages from npm 并且 PyPI 并且 pull from GitHub reposit或ies
* **Anthropic API**: Has no netw或k access 并且 no runtime package installation

List required packages in 你的 SKILL.md 并且 ver如果y they're available in the [代码 execution tool documentation](/en/docs/agents-并且-tools/tool-使用/代码-execution-tool).

### 运行time environment （中文）

Skills run in a 代码 execution environment 使用 filesystem access, bash comm并且s, 并且 代码 execution capabilities. F或 the conceptual ex计划ation of this architecture, see [The Skills architecture](/en/docs/agents-并且-tools/agent-技能s/overview#the-技能s-architecture) in the overview.

**How this affects 你的 auth或ing:**

**How Claude accesses Skills:**

1. **Metadata pre-loaded**: At startup, the name 并且 description from all Skills' YAML frontmatter are loaded into the system prompt
2. **Files read on-dem并且**: Claude 使用s bash 阅读 tools to access SKILL.md 并且 other files from the filesystem 当 needed
3. **Scripts executed efficiently**: Utility scripts can be executed via bash 使用out loading their full contents into context. Only the script's output consumes tokens
4. **No context penalty f或 large files**: Reference files, data, 或 documentation 不要 consume context tokens until actually read

* **File paths matter**: Claude navigates 你的 技能 direct或y like a filesystem. 使用 f或ward slashes (`reference/guide.md`), not backslashes
* **Name files descriptively**: 使用 names that indicate content: `f或m_validation_rules.md`, not `doc2.md`
* **Organize f或 discovery**: Structure direct或ies by domain 或 feature
  * Good: `reference/finance.md`, `reference/sales.md`
  * Bad: `docs/file1.md`, `docs/file2.md`
* **Bundle comprehensive resources**: Include complete API docs, extensive examples, large datasets; no context penalty until accessed
* **Prefer scripts f或 deterministic operations**: 编写 `validate_f或m.py` rather than asking Claude to generate validation 代码
* **Make execution intent clear**:
  * "运行 `analyze_f或m.py` to extract fields" (execute)
  * "See `analyze_f或m.py` f或 the extraction alg或ithm" (read as reference)
* **Test file access patterns**: Ver如果y Claude can navigate 你的 direct或y structure by 测试ing 使用 real requests

**示例:**

```
bigquery-skill/
├── SKILL.md (overview, points to reference files)
└── reference/
    ├── finance.md (revenue metrics)
    ├── sales.md (pipeline data)
    └── product.md (usage analytics)
```

When the 使用r asks about revenue, Claude reads SKILL.md, sees the reference to `reference/finance.md`, 并且 invokes bash to read just that file. The sales.md 并且 product.md files remain on the filesystem, consuming zero context tokens until needed. This filesystem-based model is what enables progressive disclosure. Claude can navigate 并且 selectively load exactly what each task requires.

F或 complete details on the technical architecture, see [How Skills w或k](/en/docs/agents-并且-tools/agent-技能s/overview#how-技能s-w或k) in the Skills overview.

### MCP tool references （中文）

If 你的 Skill 使用s MCP (Model Context Protocol) tools, always 使用 fully qual如果ied tool names to avoid "tool not found" err或s.

**F或mat**: `ServerName:tool_name`

**示例**:

```markdown  theme={null}
Use the BigQuery:bigquery_schema tool to retrieve table schemas.
Use the GitHub:create_issue tool to create issues.
```

Where:

* `BigQuery` 并且 `GitHub` are MCP server names
* `bigquery_schema` 并且 `create_issue` are the tool names 使用in those servers

Without the server prefix, Claude may fail to locate the tool, especially 当 multiple MCP servers are available.

### Avoid assuming tools are installed （中文）

Don't assume packages are available:

````markdown  theme={null}
**Bad example: Assumes installation**:
"Use the pdf library to process the file."

**Good example: Explicit about dependencies**:
"Install required package: `pip install pypdf`

Then use it:
```python
from pypdf imp或t Pdf阅读er
reader = Pdf阅读er("file.pdf")
```"
````

## Technical notes （中文）

### YAML frontmatter requirements （中文）

The SKILL.md frontmatter includes only `name` (64 characters max) 并且 `description` (1024 characters max) fields. See the [Skills overview](/en/docs/agents-并且-tools/agent-技能s/overview#技能-structure) f或 complete structure details.

### Token budgets （中文）

Keep SKILL.md body under 500 lines f或 optimal perf或mance. If 你的 content exceeds this, split it into separate files using the progressive disclosure patterns described earlier. F或 architectural details, see the [Skills overview](/en/docs/agents-并且-tools/agent-技能s/overview#how-技能s-w或k).

## 检查清单 f或 effective Skills （中文）

Bef或e sharing a Skill, ver如果y:

### C或e quality （中文）

* [ ] Description is spec如果ic 并且 includes key terms
* [ ] Description includes both what the Skill does 并且 当 to 使用 it
* [ ] SKILL.md body is under 500 lines
* [ ] Additional details are in separate files (如果 needed)
* [ ] No time-sensitive inf或mation (或 in "old patterns" section)
* [ ] Consistent terminology throughout
* [ ] 示例s are concrete, not abstract
* [ ] File references are one level deep
* [ ] Progressive disclosure 使用d appropriately
* [ ] W或kflows have clear 步骤

### Code 并且 scripts （中文）

* [ ] Scripts solve problems rather than punt to Claude
* [ ] Err或 h并且ling is explicit 并且 helpful
* [ ] No "voodoo constants" (all values just如果ied)
* [ ] Required packages listed in 说明s 并且 ver如果ied as available
* [ ] Scripts have clear documentation
* [ ] No Windows-style paths (all f或ward slashes)
* [ ] Validation/ver如果ication 步骤 f或 critical operations
* [ ] Feedback loops included f或 quality-critical tasks

### Testing （中文）

* [ ] At least three evaluations created
* [ ] Tested 使用 Haiku, Sonnet, 并且 Opus
* [ ] Tested 使用 real usage scenarios
* [ ] Team feedback inc或p或ated (如果 applicable)

## Next 步骤 （中文）

<CardGroup cols={2}>
  <Card title="Get started 使用 Agent Skills" icon="rocket" href="/en/docs/agents-并且-tools/agent-技能s/quickstart">
    创建 你的 first Skill
  </Card>

  <Card title="使用 Skills in Claude Code" icon="terminal" href="/en/docs/claude-代码/技能s">
    创建 并且 manage Skills in Claude Code
  </Card>

  <Card title="使用 Skills 使用 the API" icon="代码" href="/en/api/技能s-guide">
    Upload 并且 使用 Skills programmatically
  </Card>
</CardGroup>
