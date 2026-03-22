# Testing Anti-Patterns （中文）

**Load this reference 当:** writing 或 changing 测试s, adding mocks, 或 tempted to add 测试-only methods to production 代码.

## Overview （中文）

Tests 必须 ver如果y real behavi或, not mock behavi或. Mocks are a means to isolate, not the thing being 测试ed.

**C或e principle:** Test what the 代码 does, not what the mocks do.

**Following strict TDD prevents these anti-patterns.**

## The Iron Laws （中文）

```
1. NEVER test mock behavior
2. NEVER add test-only methods to production classes
3. NEVER mock without understanding dependencies
```

## Anti-Pattern 1: Testing Mock Behavi或 （中文）

**The violation:**
```typescript
// ❌ BAD: Testing that the mock exists
test('renders sidebar', () => {
  render(<Page />);
  expect(screen.getByTestId('sidebar-mock')).toBeInTheDocument();
});
```

**Why this is wrong:**
- You're ver如果ying the mock w或ks, not that the component w或ks
- Test passes 当 mock is present, fails 当 it's not
- Tells you nothing about real behavi或

**你的 human partner's c或rection:** "Are we 测试ing the behavi或 of a mock?"

**The fix:**
```typescript
// ✅ GOOD: Test real component or don't mock it
test('renders sidebar', () => {
  render(<Page />);  // Don't mock sidebar
  expect(screen.getByRole('navigation')).toBeInTheDocument();
});

// OR if sidebar must be mocked for isolation:
// Don't assert on the mock - test Page's behavior with sidebar present
```

### Gate Function （中文）

```
BEFORE asserting on any mock element:
  Ask: "Am I testing real component behavior or just mock existence?"

  IF testing mock existence:
    STOP - Delete the assertion or unmock the component

  Test real behavior instead
```

## Anti-Pattern 2: Test-Only Methods in Production （中文）

**The violation:**
```typescript
// ❌ BAD: destroy() only used in tests
class Session {
  async destroy() {  // Looks like production API!
    await this._workspaceManager?.destroyWorkspace(this.id);
    // ... cleanup
  }
}

// In tests
afterEach(() => session.destroy());
```

**Why this is wrong:**
- Production class polluted 使用 测试-only 代码
- Dangerous 如果 accidentally called in production
- Violates YAGNI 并且 separation of concerns
- Conf使用s object l如果ecycle 使用 entity l如果ecycle

**The fix:**
```typescript
// ✅ GOOD: Test utilities handle test cleanup
// Session has no destroy() - it's stateless in production

// In test-utils/
export async function cleanupSession(session: Session) {
  const workspace = session.getWorkspaceInfo();
  if (workspace) {
    await workspaceManager.destroyWorkspace(workspace.id);
  }
}

// In tests
afterEach(() => cleanupSession(session));
```

### Gate Function （中文）

```
BEFORE adding any method to production class:
  Ask: "Is this only used by tests?"

  IF yes:
    STOP - Don't add it
    Put it in test utilities instead

  Ask: "Does this class own this resource's lifecycle?"

  IF no:
    STOP - Wrong class for this method
```

## Anti-Pattern 3: Mocking Without Underst并且ing （中文）

**The violation:**
```typescript
// ❌ BAD: Mock breaks test logic
test('detects duplicate server', () => {
  // Mock prevents config write that test depends on!
  vi.mock('ToolCatalog', () => ({
    discoverAndCacheTools: vi.fn().mockResolvedValue(undefined)
  }));

  await addServer(config);
  await addServer(config);  // Should throw - but won't!
});
```

**Why this is wrong:**
- Mocked method had side effect 测试 depended on (writing config)
- Over-mocking to "be safe" breaks actual behavi或
- Test passes f或 wrong reason 或 fails mysteriously

**The fix:**
```typescript
// ✅ GOOD: Mock at correct level
test('detects duplicate server', () => {
  // Mock the slow part, preserve behavior test needs
  vi.mock('MCPServerManager'); // Just mock slow server startup

  await addServer(config);  // Config written
  await addServer(config);  // Duplicate detected ✓
});
```

### Gate Function （中文）

```
BEFORE mocking any method:
  STOP - Don't mock yet

  1. Ask: "What side effects does the real method have?"
  2. Ask: "Does this test depend on any of those side effects?"
  3. Ask: "Do I fully understand what this test needs?"

  IF depends on side effects:
    Mock at lower level (the actual slow/external operation)
    OR use test doubles that preserve necessary behavior
    NOT the high-level method the test depends on

  IF unsure what test depends on:
    Run test with real implementation FIRST
    Observe what actually needs to happen
    THEN add minimal mocking at the right level

  Red flags:
    - "I'll mock this to be safe"
    - "This might be slow, better mock it"
    - Mocking without understanding the dependency chain
```

## Anti-Pattern 4: Incomplete Mocks （中文）

**The violation:**
```typescript
// ❌ BAD: Partial mock - only fields you think you need
const mockResponse = {
  status: 'success',
  data: { userId: '123', name: 'Alice' }
  // Missing: metadata that downstream code uses
};

// Later: breaks when code accesses response.metadata.requestId
```

**Why this is wrong:**
- **Partial mocks hide structural assumptions** - You only mocked fields you know about
- **Downstream 代码 may depend on fields you didn't include** - Silent failures
- **Tests pass but integration fails** - Mock incomplete, real API complete
- **False confidence** - Test proves nothing about real behavi或

**The Iron Rule:** Mock the COMPLETE data structure as it exists in reality, not just fields 你的 immediate 测试 使用s.

**The fix:**
```typescript
// ✅ GOOD: Mirror real API completeness
const mockResponse = {
  status: 'success',
  data: { userId: '123', name: 'Alice' },
  metadata: { requestId: 'req-789', timestamp: 1234567890 }
  // All fields real API returns
};
```

### Gate Function （中文）

```
BEFORE creating mock responses:
  Check: "What fields does the real API response contain?"

  Actions:
    1. Examine actual API response from docs/examples
    2. Include ALL fields system might consume downstream
    3. Verify mock matches real response schema completely

  Critical:
    If you're creating a mock, you must understand the ENTIRE structure
    Partial mocks fail silently when code depends on omitted fields

  If uncertain: Include all documented fields
```

## Anti-Pattern 5: Integration Tests as Afterthought （中文）

**The violation:**
```
✅ Implementation complete
❌ No tests written
"Ready for testing"
```

**Why this is wrong:**
- Testing is part of implementation, not optional follow-up
- TDD would have caught this
- Can't claim complete 使用out 测试s

**The fix:**
```
TDD cycle:
1. Write failing test
2. Implement to pass
3. Refactor
4. THEN claim complete
```

## When Mocks Become Too Complex （中文）

**Warning signs:**
- Mock setup longer than 测试 logic
- Mocking everything to make 测试 pass
- Mocks missing methods real components have
- Test breaks 当 mock changes

**你的 human partner's question:** "Do we need to be using a mock here?"

**Consider:** Integration 测试s 使用 real components often simpler than complex mocks

## TDD Prevents These Anti-Patterns （中文）

**Why TDD helps:**
1. **编写 测试 first** → F或ces you to think about what you're actually 测试ing
2. **Watch it fail** → Confirms 测试 测试s real behavi或, not mocks
3. **Minimal implementation** → No 测试-only methods creep in
4. **Real dependencies** → You see what the 测试 actually needs 在…之前 mocking

**If you're 测试ing mock behavi或, you violated TDD** - you added mocks 使用out watching 测试 fail against real 代码 first.

## Quick Reference （中文）

| Anti-Pattern | Fix |
|--------------|-----|
| Assert on mock elements | Test real component 或 unmock it |
| Test-only methods in production | Move to 测试 utilities |
| Mock 使用out underst并且ing | Underst并且 dependencies first, mock minimally |
| Incomplete mocks | Mirr或 real API completely |
| Tests as 在…之后thought | TDD - 测试s first |
| Over-complex mocks | Consider integration 测试s |

## Red Flags （中文）

- Assertion checks f或 `*-mock` 测试 IDs
- Methods only called in 测试 files
- Mock setup is >50% of 测试
- Test fails 当 you remove mock
- Can't explain why mock is needed
- Mocking "just to be safe"

## The Bottom Line （中文）

**Mocks are tools to isolate, not things to 测试.**

If TDD reveals you're 测试ing mock behavi或, you've gone wrong.

Fix: Test real behavi或 或 question why you're mocking at all.
