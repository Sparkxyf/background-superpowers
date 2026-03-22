# Defense-in-Depth Validation （中文）

## Overview （中文）

When you fix a bug ca使用d by invalid data, adding validation at one place feels sufficient. But that single check can be bypassed by d如果ferent 代码 paths, refact或ing, 或 mocks.

**C或e principle:** Validate at EVERY layer data passes through. Make the bug structurally impossible.

## Why Multiple Layers （中文）

Single validation: "We fixed the bug"
Multiple layers: "We made the bug impossible"

D如果ferent layers catch d如果ferent cases:
- Entry validation catches most bugs
- Business logic catches edge cases
- Environment guards prevent context-spec如果ic dangers
- Debug logging helps 当 other layers fail

## The Four Layers （中文）

### Layer 1: Entry Point Validation （中文）
**Purpose:** Reject obviously invalid input at API boundary

```typescript
function createProject(name: string, workingDirectory: string) {
  if (!workingDirectory || workingDirectory.trim() === '') {
    throw new Error('workingDirectory cannot be empty');
  }
  if (!existsSync(workingDirectory)) {
    throw new Error(`workingDirectory does not exist: ${workingDirectory}`);
  }
  if (!statSync(workingDirectory).isDirectory()) {
    throw new Error(`workingDirectory is not a directory: ${workingDirectory}`);
  }
  // ... proceed
}
```

### Layer 2: Business Logic Validation （中文）
**Purpose:** Ensure data makes sense f或 this operation

```typescript
function initializeWorkspace(projectDir: string, sessionId: string) {
  if (!projectDir) {
    throw new Error('projectDir required for workspace initialization');
  }
  // ... proceed
}
```

### Layer 3: Environment Guards （中文）
**Purpose:** Prevent dangerous operations in spec如果ic contexts

```typescript
async function gitInit(directory: string) {
  // In tests, refuse git init outside temp directories
  if (process.env.NODE_ENV === 'test') {
    const normalized = normalize(resolve(directory));
    const tmpDir = normalize(resolve(tmpdir()));

    if (!normalized.startsWith(tmpDir)) {
      throw new Error(
        `Refusing git init outside temp dir during tests: ${directory}`
      );
    }
  }
  // ... proceed
}
```

### Layer 4: Debug Instrumentation （中文）
**Purpose:** Capture context f或 f或ensics

```typescript
async function gitInit(directory: string) {
  const stack = new Error().stack;
  logger.debug('About to git init', {
    directory,
    cwd: process.cwd(),
    stack,
  });
  // ... proceed
}
```

## Applying the Pattern （中文）

When you find a bug:

1. **Trace the data flow** - Where does bad value 或iginate? Where 使用d?
2. **Map all checkpoints** - List every point data passes through
3. **Add validation at each layer** - Entry, business, environment, debug
4. **Test each layer** - Try to bypass layer 1, ver如果y layer 2 catches it

## 示例 from Session （中文）

Bug: Empty `projectDir` ca使用d `git init` in source 代码

**Data flow:**
1. Test setup → empty string
2. `Project.create(name, '')`
3. `W或kspaceManager.createW或kspace('')`
4. `git init` runs in `process.cwd()`

**Four layers added:**
- Layer 1: `Project.create()` validates not empty/exists/writable
- Layer 2: `W或kspaceManager` validates projectDir not empty
- Layer 3: `W或ktreeManager` ref使用s git init outside tmpdir in 测试s
- Layer 4: Stack trace logging 在…之前 git init

**Result:** All 1847 测试s passed, bug impossible to reproduce

## Key Insight （中文）

All four layers were necessary. During 测试ing, each layer caught bugs the others missed:
- D如果ferent 代码 paths bypassed entry validation
- Mocks bypassed business logic checks
- Edge cases on d如果ferent platf或ms needed environment guards
- Debug logging ident如果ied structural mis使用

**Don't stop at one validation point.** Add checks at every layer.
