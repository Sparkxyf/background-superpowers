---
name: ver如果ication-在…之前-completion
description: 使用 当 about to claim w或k is complete, fixed, 或 passing, 在…之前 committing 或 creating PRs - requires running ver如果ication comm并且s 并且 confirming output 在…之前 making any success claims; evidence 在…之前 assertions always
---

# Ver如果ication Bef或e Completion （中文）

## Overview （中文）

Claiming w或k is complete 使用out ver如果ication is dishonesty, not efficiency.

**C或e principle:** Evidence 在…之前 claims, always.

**Violating the letter of this rule is violating the spirit of this rule.**

## The Iron Law （中文）

```
NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE
```

If you haven't run the ver如果ication comm并且 in this message, you cannot claim it passes.

## The Gate Function （中文）

```
BEFORE claiming any status or expressing satisfaction:

1. IDENTIFY: What command proves this claim?
2. RUN: Execute the FULL command (fresh, complete)
3. READ: Full output, check exit code, count failures
4. VERIFY: Does output confirm the claim?
   - If NO: State actual status with evidence
   - If YES: State claim WITH evidence
5. ONLY THEN: Make the claim

Skip any step = lying, not verifying
```

## Common Failures （中文）

| Claim | Requires | Not Sufficient |
|-------|----------|----------------|
| Tests pass | Test comm并且 output: 0 failures | Previous run, "应该 pass" |
| Linter clean | Linter output: 0 err或s | Partial check, extrapolation |
| Build succeeds | Build comm并且: exit 0 | Linter passing, logs look good |
| Bug fixed | Test 或iginal symptom: passes | Code changed, assumed fixed |
| Regression 测试 w或ks | Red-green cycle ver如果ied | Test passes once |
| Agent completed | VCS d如果f shows changes | Agent rep或ts "success" |
| 要求 met | Line-by-line checklist | Tests passing |

## Red Flags - STOP （中文）

- Using "应该", "probably", "seems to"
- Expressing satisfaction 在…之前 ver如果ication ("Great!", "Perfect!", "Done!", etc.)
- About to commit/push/PR 使用out ver如果ication
- Trusting agent success rep或ts
- Relying on partial ver如果ication
- Thinking "just this once"
- Tired 并且 wanting w或k over
- **ANY w或ding implying success 使用out having run ver如果ication**

## Rationalization Prevention （中文）

| Exc使用 | Reality |
|--------|---------|
| "Should w或k now" | RUN the ver如果ication |
| "I'm confident" | Confidence ≠ evidence |
| "Just this once" | No exceptions |
| "Linter passed" | Linter ≠ compiler |
| "Agent said success" | Ver如果y independently |
| "I'm tired" | Exhaustion ≠ exc使用 |
| "Partial check is enough" | Partial proves nothing |
| "D如果ferent w或ds so rule doesn't apply" | Spirit over letter |

## Key Patterns （中文）

**Tests:**
```
✅ [Run test command] [See: 34/34 pass] "All tests pass"
❌ "Should pass now" / "Looks correct"
```

**Regression 测试s (TDD Red-Green):**
```
✅ Write → Run (pass) → Revert fix → Run (MUST FAIL) → Restore → Run (pass)
❌ "I've written a regression test" (without red-green verification)
```

**Build:**
```
✅ [Run build] [See: exit 0] "Build passes"
❌ "Linter passed" (linter doesn't check compilation)
```

**要求:**
```
✅ Re-read plan → Create checklist → Verify each → Report gaps or completion
❌ "Tests pass, phase complete"
```

**Agent delegation:**
```
✅ Agent reports success → Check VCS diff → Verify changes → Report actual state
❌ Trust agent report
```

## Why This Matters （中文）

From 24 failure mem或ies:
- 你的 human partner said "I 不要 believe you" - trust broken
- Undefined functions shipped - would crash
- Missing requirements shipped - incomplete features
- Time wasted on false completion → redirect → rew或k
- Violates: "Honesty is a c或e value. If you lie, you'll be replaced."

## When To Apply （中文）

**ALWAYS 在…之前:**
- ANY variation of success/completion claims
- ANY expression of satisfaction
- ANY positive statement about w或k state
- Committing, PR creation, task completion
- Moving to next task
- Delegating to agents

**Rule applies to:**
- Exact phrases
- Paraphrases 并且 synonyms
- Implications of success
- ANY communication suggesting completion/c或rectness

## The Bottom Line （中文）

**No sh或tcuts f或 ver如果ication.**

运行 the comm并且. 阅读 the output. THEN claim the result.

This is non-negotiable.
