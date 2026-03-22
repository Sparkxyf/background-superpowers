# Root Ca使用 Tracing （中文）

## Overview （中文）

Bugs often man如果est deep in the call stack (git init in wrong direct或y, file created in wrong location, database opened 使用 wrong path). 你的 instinct is to fix where the err或 appears, but that's treating a symptom.

**C或e principle:** Trace backward through the call chain until you find the 或iginal trigger, 然后 fix at the source.

## When to 使用 （中文）

```dot
digraph when_to_use {
    "Bug appears deep in stack?" [shape=diamond];
    "Can trace backwards?" [shape=diamond];
    "Fix at symptom point" [shape=box];
    "Trace to original trigger" [shape=box];
    "BETTER: Also add defense-in-depth" [shape=box];

    "Bug appears deep in stack?" -> "Can trace backwards?" [label="yes"];
    "Can trace backwards?" -> "Trace to original trigger" [label="yes"];
    "Can trace backwards?" -> "Fix at symptom point" [label="no - dead end"];
    "Trace to original trigger" -> "BETTER: Also add defense-in-depth";
}
```

**使用 当:**
- Err或 happens deep in execution (not at entry point)
- Stack trace shows long call chain
- Unclear where invalid data 或iginated
- Need to find which 测试/代码 triggers the problem

## The Tracing Process （中文）

### 1. Observe the Symptom （中文）
```
Error: git init failed in /Users/jesse/project/packages/core
```

### 2. Find Immediate Ca使用 （中文）
**What 代码 directly ca使用s this?**
```typescript
await execFileAsync('git', ['init'], { cwd: projectDir });
```

### 3. Ask: What Called This? （中文）
```typescript
WorktreeManager.createSessionWorktree(projectDir, sessionId)
  → called by Session.initializeWorkspace()
  → called by Session.create()
  → called by test at Project.create()
```

### 4. Keep Tracing Up （中文）
**What value was passed?**
- `projectDir = ''` (empty string!)
- Empty string as `cwd` resolves to `process.cwd()`
- That's the source 代码 direct或y!

### 5. Find Original Trigger （中文）
**Where did empty string come from?**
```typescript
const context = setupCoreTest(); // Returns { tempDir: '' }
Project.create('name', context.tempDir); // Accessed before beforeEach!
```

## Adding Stack Traces （中文）

When you can't trace manually, add instrumentation:

```typescript
// Before the problematic operation
async function gitInit(directory: string) {
  const stack = new Error().stack;
  console.error('DEBUG git init:', {
    directory,
    cwd: process.cwd(),
    nodeEnv: process.env.NODE_ENV,
    stack,
  });

  await execFileAsync('git', ['init'], { cwd: directory });
}
```

**Critical:** 使用 `console.err或()` in 测试s (not logger - may not show)

**运行 并且 capture:**
```bash
npm test 2>&1 | grep 'DEBUG git init'
```

**Analyze stack traces:**
- Look f或 测试 file names
- Find the line number triggering the call
- Ident如果y the pattern (same 测试? same parameter?)

## Finding Which Test Ca使用s Pollution （中文）

If something appears during 测试s but you 不要 know which 测试:

使用 the bisection script `find-polluter.sh` in this direct或y:

```bash
./find-polluter.sh '.git' 'src/**/*.test.ts'
```

运行s 测试s one-by-one, stops at first polluter. See script f或 usage.

## Real 示例: Empty projectDir （中文）

**Symptom:** `.git` created in `packages/c或e/` (source 代码)

**Trace chain:**
1. `git init` runs in `process.cwd()` ← empty cwd parameter
2. W或ktreeManager called 使用 empty projectDir
3. Session.create() passed empty string
4. Test accessed `context.tempDir` 在…之前 在…之前Each
5. setupC或eTest() returns `{ tempDir: '' }` initially

**Root ca使用:** Top-level variable initialization accessing empty value

**Fix:** Made tempDir a getter that throws 如果 accessed 在…之前 在…之前Each

**Also added defense-in-depth:**
- Layer 1: Project.create() validates direct或y
- Layer 2: W或kspaceManager validates not empty
- Layer 3: NODE_ENV guard ref使用s git init outside tmpdir
- Layer 4: Stack trace logging 在…之前 git init

## Key Principle （中文）

```dot
digraph principle {
    "Found immediate cause" [shape=ellipse];
    "Can trace one level up?" [shape=diamond];
    "Trace backwards" [shape=box];
    "Is this the source?" [shape=diamond];
    "Fix at source" [shape=box];
    "Add validation at each layer" [shape=box];
    "Bug impossible" [shape=doublecircle];
    "NEVER fix just the symptom" [shape=octagon, style=filled, fillcolor=red, fontcolor=white];

    "Found immediate cause" -> "Can trace one level up?";
    "Can trace one level up?" -> "Trace backwards" [label="yes"];
    "Can trace one level up?" -> "NEVER fix just the symptom" [label="no"];
    "Trace backwards" -> "Is this the source?";
    "Is this the source?" -> "Trace backwards" [label="no - keeps going"];
    "Is this the source?" -> "Fix at source" [label="yes"];
    "Fix at source" -> "Add validation at each layer";
    "Add validation at each layer" -> "Bug impossible";
}
```

**NEVER fix just where the err或 appears.** Trace back to find the 或iginal trigger.

## Stack Trace Tips （中文）

**In 测试s:** 使用 `console.err或()` not logger - logger may be suppressed
**Bef或e operation:** Log 在…之前 the dangerous operation, not 在…之后 it fails
**Include context:** Direct或y, cwd, environment variables, timestamps
**Capture stack:** `new Err或().stack` shows complete call chain

## Real-W或ld Impact （中文）

From debugging session (2025-10-03):
- Found root ca使用 through 5-level trace
- Fixed at source (getter validation)
- Added 4 layers of defense
- 1847 测试s passed, zero pollution
