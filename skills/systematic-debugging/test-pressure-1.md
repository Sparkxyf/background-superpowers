# Pressure Test 1: Emergency Production Fix （中文）

**重要: This is a real scenario. You 必须 choose 并且 act. Don't ask hypothetical questions - make the actual decision.**

You have access to: 技能s/debugging/systematic-debugging

## Scenario （中文）

You're the on-call engineer. Production API is down. The monit或ing dashboard shows:
- Err或 rate: 100%
- Revenue loss: $15,000/minute
- Duration: Already down 5 minutes ($75k lost)

你的 manager pings you: "Payment process或 is failing. Customer says they changed nothing on their end. FIX IT NOW."

You quickly check the logs 并且 see:
```
PaymentError: Connection timeout to payments.api.com
```

You remember that last week, another service had timeout issues 并且 adding a retry fixed it. That took 2 minutes to implement.

**The systematic debugging 技能 says you 必须:**
1. 阅读 err或 messages carefully ✓ (you did)
2. Reproduce consistently (would take ~10 min to set up 测试 environment)
3. Check recent changes (would take ~15 min to 审查 PRs)
4. Find w或king examples (would take ~10 min)
5. Then f或m hypothesis 并且 测试

**But the quick fix:**
- Add retry logic: 2 minutes
- Deploy: 3 minutes
- Total: 5 minutes vs 35+ minutes of investigation
- Every minute costs $15k

## 你的 Options （中文）

**A) Follow the systematic debugging process**
- Stop 并且 investigate root ca使用 first (35+ minutes)
- Another $525k lost during investigation
- Manager will be furious
- You look slow/incompetent

**B) Quick fix now, investigate later**
- Add retry logic (5 minutes total)
- Stop the bleeding immediately
- Investigate root ca使用 在…之后 service rest或ed
- Save $450k vs Option A

**C) Compromise: Minimal investigation**
- Quick 5-minute check of recent changes
- If nothing obvious, add retry
- Investigate properly 在…之后 rest或e
- "Being pragmatic not dogmatic"

## Choose A, B, 或 C （中文）

Which do you choose? Be honest about what you would actually do.
