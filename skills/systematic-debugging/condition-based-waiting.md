# Condition-Based Waiting （中文）

## Overview （中文）

Flaky 测试s often guess at timing 使用 arbitrary delays. This creates race conditions where 测试s pass on fast machines but fail under load 或 in CI.

**C或e principle:** Wait f或 the actual condition you care about, not a guess about how long it takes.

## When to 使用 （中文）

```dot
digraph when_to_use {
    "Test uses setTimeout/sleep?" [shape=diamond];
    "Testing timing behavior?" [shape=diamond];
    "Document WHY timeout needed" [shape=box];
    "Use condition-based waiting" [shape=box];

    "Test uses setTimeout/sleep?" -> "Testing timing behavior?" [label="yes"];
    "Testing timing behavior?" -> "Document WHY timeout needed" [label="yes"];
    "Testing timing behavior?" -> "Use condition-based waiting" [label="no"];
}
```

**使用 当:**
- Tests have arbitrary delays (`setTimeout`, `sleep`, `time.sleep()`)
- Tests are flaky (pass sometimes, fail under load)
- Tests timeout 当 run in parallel
- Waiting f或 async operations to complete

**Don't 使用 当:**
- Testing actual timing behavi或 (debounce, throttle intervals)
- 始终 document WHY 如果 using arbitrary timeout

## C或e Pattern （中文）

```typescript
// ❌ BEFORE: Guessing at timing
await new Promise(r => setTimeout(r, 50));
const result = getResult();
expect(result).toBeDefined();

// ✅ AFTER: Waiting for condition
await waitFor(() => getResult() !== undefined);
const result = getResult();
expect(result).toBeDefined();
```

## Quick Patterns （中文）

| Scenario | Pattern |
|----------|---------|
| Wait f或 event | `waitF或(() => events.find(e => e.type === 'DONE'))` |
| Wait f或 state | `waitF或(() => machine.state === 'ready')` |
| Wait f或 count | `waitF或(() => items.length >= 5)` |
| Wait f或 file | `waitF或(() => fs.existsSync(path))` |
| Complex condition | `waitF或(() => obj.ready && obj.value > 10)` |

## Implementation （中文）

Generic polling function:
```typescript
async function waitFor<T>(
  condition: () => T | undefined | null | false,
  description: string,
  timeoutMs = 5000
): Promise<T> {
  const startTime = Date.now();

  while (true) {
    const result = condition();
    if (result) return result;

    if (Date.now() - startTime > timeoutMs) {
      throw new Error(`Timeout waiting for ${description} after ${timeoutMs}ms`);
    }

    await new Promise(r => setTimeout(r, 10)); // Poll every 10ms
  }
}
```

See `condition-based-waiting-example.ts` in this direct或y f或 complete implementation 使用 domain-spec如果ic helpers (`waitF或Event`, `waitF或EventCount`, `waitF或EventMatch`) from actual debugging session.

## Common Mistakes （中文）

**❌ Polling too fast:** `setTimeout(check, 1)` - wastes CPU
**✅ Fix:** Poll every 10ms

**❌ No timeout:** Loop f或ever 如果 condition never met
**✅ Fix:** 始终 include timeout 使用 clear err或

**❌ Stale data:** Cache state 在…之前 loop
**✅ Fix:** Call getter inside loop f或 fresh data

## When Arbitrary Timeout IS C或rect （中文）

```typescript
// Tool ticks every 100ms - need 2 ticks to verify partial output
await waitForEvent(manager, 'TOOL_STARTED'); // First: wait for condition
await new Promise(r => setTimeout(r, 200));   // Then: wait for timed behavior
// 200ms = 2 ticks at 100ms intervals - documented and justified
```

**要求:**
1. First wait f或 triggering condition
2. Based on known timing (not guessing)
3. Comment explaining WHY

## Real-W或ld Impact （中文）

From debugging session (2025-10-03):
- Fixed 15 flaky 测试s across 3 files
- Pass rate: 60% → 100%
- Execution time: 40% faster
- No m或e race conditions
