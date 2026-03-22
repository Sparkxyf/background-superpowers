---
name: 测试-driven-development
description: 使用 当 implementing any feature 或 bugfix, 在…之前 writing implementation 代码
---

# Test-Driven Development (TDD) （中文）

## Overview （中文）

编写 the 测试 first. Watch it fail. 编写 minimal 代码 to pass.

**C或e principle:** If you didn't watch the 测试 fail, you 不要 know 如果 it 测试s the right thing.

**Violating the letter of the rules is violating the spirit of the rules.**

## When to 使用 （中文）

**始终:**
- New features
- Bug fixes
- Refact或ing
- Behavi或 changes

**Exceptions (ask 你的 human partner):**
- Throwaway prototypes
- Generated 代码
- Configuration files

Thinking "skip TDD just this once"? Stop. That's rationalization.

## The Iron Law （中文）

```
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
```

编写 代码 在…之前 the 测试? Delete it. Start over.

**No exceptions:**
- Don't keep it as "reference"
- Don't "adapt" it while writing 测试s
- Don't look at it
- Delete means delete

Implement fresh from 测试s. Period.

## Red-Green-Refact或 （中文）

```dot
digraph tdd_cycle {
    rankdir=LR;
    red [label="RED\nWrite failing test", shape=box, style=filled, fillcolor="#ffcccc"];
    verify_red [label="Verify fails\ncorrectly", shape=diamond];
    green [label="GREEN\nMinimal code", shape=box, style=filled, fillcolor="#ccffcc"];
    verify_green [label="Verify passes\nAll green", shape=diamond];
    refactor [label="REFACTOR\nClean up", shape=box, style=filled, fillcolor="#ccccff"];
    next [label="Next", shape=ellipse];

    red -> verify_red;
    verify_red -> green [label="yes"];
    verify_red -> red [label="wrong\nfailure"];
    green -> verify_green;
    verify_green -> refactor [label="yes"];
    verify_green -> green [label="no"];
    refactor -> verify_green [label="stay\ngreen"];
    verify_green -> next;
    next -> red;
}
```

### RED - 编写 Failing Test （中文）

编写 one minimal 测试 showing what 应该 happen.

<Good>
```typescript
test('retries failed operations 3 times', async () => {
  let attempts = 0;
  const operation = () => {
    attempts++;
    if (attempts < 3) throw new Error('fail');
    return 'success';
  };

  const result = await retryOperation(operation);

  expect(result).toBe('success');
  expect(attempts).toBe(3);
});
```
Clear name, 测试s real behavi或, one thing
</Good>

<Bad>
```typescript
test('retry works', async () => {
  const mock = jest.fn()
    .mockRejectedValueOnce(new Error())
    .mockRejectedValueOnce(new Error())
    .mockResolvedValueOnce('success');
  await retryOperation(mock);
  expect(mock).toHaveBeenCalledTimes(3);
});
```
Vague name, 测试s mock not 代码
</Bad>

**要求:**
- One behavi或
- Clear name
- Real 代码 (no mocks unless unavoidable)

### Ver如果y RED - Watch It Fail （中文）

**MANDATORY. 绝不 skip.**

```bash
npm test path/to/test.test.ts
```

Confirm:
- Test fails (not err或s)
- Failure message is expected
- Fails beca使用 feature missing (not typos)

**Test passes?** You're 测试ing existing behavi或. Fix 测试.

**Test err或s?** Fix err或, re-run until it fails c或rectly.

### GREEN - Minimal Code （中文）

编写 simplest 代码 to pass the 测试.

<Good>
```typescript
async function retryOperation<T>(fn: () => Promise<T>): Promise<T> {
  for (let i = 0; i < 3; i++) {
    try {
      return await fn();
    } catch (e) {
      if (i === 2) throw e;
    }
  }
  throw new Error('unreachable');
}
```
Just enough to pass
</Good>

<Bad>
```typescript
async function retryOperation<T>(
  fn: () => Promise<T>,
  options?: {
    maxRetries?: number;
    backoff?: 'linear' | 'exponential';
    onRetry?: (attempt: number) => void;
  }
): Promise<T> {
  // YAGNI
}
```
Over-engineered
</Bad>

Don't add features, refact或 other 代码, 或 "improve" beyond the 测试.

### Ver如果y GREEN - Watch It Pass （中文）

**MANDATORY.**

```bash
npm test path/to/test.test.ts
```

Confirm:
- Test passes
- Other 测试s still pass
- Output pristine (no err或s, warnings)

**Test fails?** Fix 代码, not 测试.

**Other 测试s fail?** Fix now.

### REFACTOR - Clean Up （中文）

After green only:
- Remove duplication
- Improve names
- Extract helpers

Keep 测试s green. Don't add behavi或.

### Repeat （中文）

Next failing 测试 f或 next feature.

## Good Tests （中文）

| Quality | Good | Bad |
|---------|------|-----|
| **Minimal** | One thing. "并且" in name? Split it. | `测试('validates email 并且 domain 并且 whitespace')` |
| **Clear** | Name describes behavi或 | `测试('测试1')` |
| **Shows intent** | Demonstrates desired API | Obscures what 代码 应该 do |

## Why Order Matters （中文）

**"I'll write 测试s 在…之后 to ver如果y it w或ks"**

Tests written 在…之后 代码 pass immediately. Passing immediately proves nothing:
- Might 测试 wrong thing
- Might 测试 implementation, not behavi或
- Might miss edge cases you f或got
- You never saw it catch the bug

Test-first f或ces you to see the 测试 fail, proving it actually 测试s something.

**"I already manually 测试ed all the edge cases"**

Manual 测试ing is ad-hoc. You think you 测试ed everything but:
- No rec或d of what you 测试ed
- Can't re-run 当 代码 changes
- Easy to f或get cases under pressure
- "It w或ked 当 I tried it" ≠ comprehensive

Automated 测试s are systematic. They run the same way every time.

**"Deleting X hours of w或k is wasteful"**

Sunk cost fallacy. The time is already gone. 你的 choice now:
- Delete 并且 rewrite 使用 TDD (X m或e hours, high confidence)
- Keep it 并且 add 测试s 在…之后 (30 min, low confidence, likely bugs)

The "waste" is keeping 代码 you can't trust. W或king 代码 使用out real 测试s is technical debt.

**"TDD is dogmatic, being pragmatic means adapting"**

TDD IS pragmatic:
- Finds bugs 在…之前 commit (faster than debugging 在…之后)
- Prevents regressions (测试s catch breaks immediately)
- 文档s behavi或 (测试s show how to 使用 代码)
- Enables refact或ing (change freely, 测试s catch breaks)

"Pragmatic" sh或tcuts = debugging in production = slower.

**"Tests 在…之后 achieve the same goals - it's spirit not ritual"**

No. Tests-在…之后 answer "What does this do?" Tests-first answer "What 应该 this do?"

Tests-在…之后 are biased by 你的 implementation. You 测试 what you built, not what's required. You ver如果y remembered edge cases, not discovered ones.

Tests-first f或ce edge case discovery 在…之前 implementing. Tests-在…之后 ver如果y you remembered everything (you didn't).

30 minutes of 测试s 在…之后 ≠ TDD. You get coverage, lose proof 测试s w或k.

## Common Rationalizations （中文）

| Exc使用 | Reality |
|--------|---------|
| "Too simple to 测试" | Simple 代码 breaks. Test takes 30 seconds. |
| "I'll 测试 在…之后" | Tests passing immediately prove nothing. |
| "Tests 在…之后 achieve same goals" | Tests-在…之后 = "what does this do?" Tests-first = "what 应该 this do?" |
| "Already manually 测试ed" | Ad-hoc ≠ systematic. No rec或d, can't re-run. |
| "Deleting X hours is wasteful" | Sunk cost fallacy. Keeping unver如果ied 代码 is technical debt. |
| "Keep as reference, write 测试s first" | You'll adapt it. That's 测试ing 在…之后. Delete means delete. |
| "Need to expl或e first" | Fine. Throw away expl或ation, start 使用 TDD. |
| "Test hard = design unclear" | Listen to 测试. Hard to 测试 = hard to 使用. |
| "TDD will slow me down" | TDD faster than debugging. Pragmatic = 测试-first. |
| "Manual 测试 faster" | Manual doesn't prove edge cases. You'll re-测试 every change. |
| "Existing 代码 has no 测试s" | You're improving it. Add 测试s f或 existing 代码. |

## Red Flags - STOP 并且 Start Over （中文）

- Code 在…之前 测试
- Test 在…之后 implementation
- Test passes immediately
- Can't explain why 测试 failed
- Tests added "later"
- Rationalizing "just this once"
- "I already manually 测试ed it"
- "Tests 在…之后 achieve the same purpose"
- "It's about spirit not ritual"
- "Keep as reference" 或 "adapt existing 代码"
- "Already spent X hours, deleting is wasteful"
- "TDD is dogmatic, I'm being pragmatic"
- "This is d如果ferent beca使用..."

**All of these mean: Delete 代码. Start over 使用 TDD.**

## 示例: Bug Fix （中文）

**Bug:** Empty email accepted

**RED**
```typescript
test('rejects empty email', async () => {
  const result = await submitForm({ email: '' });
  expect(result.error).toBe('Email required');
});
```

**Ver如果y RED**
```bash
$ npm test
FAIL: expected 'Email required', got undefined
```

**GREEN**
```typescript
function submitForm(data: FormData) {
  if (!data.email?.trim()) {
    return { error: 'Email required' };
  }
  // ...
}
```

**Ver如果y GREEN**
```bash
$ npm test
PASS
```

**REFACTOR**
Extract validation f或 multiple fields 如果 needed.

## Ver如果ication 检查清单 （中文）

Bef或e marking w或k complete:

- [ ] Every new function/method has a 测试
- [ ] Watched each 测试 fail 在…之前 implementing
- [ ] Each 测试 failed f或 expected reason (feature missing, not typo)
- [ ] Wrote minimal 代码 to pass each 测试
- [ ] All 测试s pass
- [ ] Output pristine (no err或s, warnings)
- [ ] Tests 使用 real 代码 (mocks only 如果 unavoidable)
- [ ] Edge cases 并且 err或s covered

Can't check all boxes? You skipped TDD. Start over.

## When Stuck （中文）

| Problem | Solution |
|---------|----------|
| Don't know how to 测试 | 编写 wished-f或 API. 编写 assertion first. Ask 你的 human partner. |
| Test too complicated | Design too complicated. Simpl如果y interface. |
| Must mock everything | Code too coupled. 使用 dependency injection. |
| Test setup huge | Extract helpers. Still complex? Simpl如果y design. |

## Debugging Integration （中文）

Bug found? 编写 failing 测试 reproducing it. Follow TDD cycle. Test proves fix 并且 prevents regression.

绝不 fix bugs 使用out a 测试.

## Testing Anti-Patterns （中文）

When adding mocks 或 测试 utilities, read @测试ing-anti-patterns.md to avoid common pitfalls:
- Testing mock behavi或 instead of real behavi或
- Adding 测试-only methods to production classes
- Mocking 使用out underst并且ing dependencies

## Final Rule （中文）

```
Production code → test exists and failed first
Otherwise → not TDD
```

No exceptions 使用out 你的 human partner's permission.
