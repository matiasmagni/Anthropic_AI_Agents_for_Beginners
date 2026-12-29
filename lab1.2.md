## What to observe

### 1. How many steps did it take, and which tools did it call in which order? Write out the sequence.

Step 1: lookup_order({"order_id": "4471"})
Step 2: get_today({})
Step 3: lookup_order({"order_id": "4471"})
Step 4: count_business_days({"start": "2026-04-02", "end": "2026-12-28"})
Step 5: no tool call, final answer = 190 days

### 2. Find the dependency. Identify one tool call whose arguments could not have been known before an earlier tool returned. This is the concrete proof that a fixed workflow could not have done this job.

count_business_days({"start": "2026-04-02", "end": "2026-12-28"})

### 3. Who decided to stop? Point at the line in the code where the stopping decision is read, and say who made it.

Line 163:
```python
    if response.stop_reason != "tool_use":
        final = "".join(b.text for b in response.content if b.type == "text")
        print(f"\n{'*' * 60}\nFINAL ANSWER\n{'*' * 60}\n{final.strip()}")
        return final.strip()
```

`return final.strip()` breaks the agent loop.

### 4. Run it twice. Does it take the same path both times? Agents are non-deterministic; noticing that now will save you confusion on Day 3 when you learn to evaluate them.

It took the same path twice, 5 steps, same steps.

## Required modifications

### (a) Break a tool description. Change the get_today description to just "Returns a date." — vague and unhelpful. Run it. Does the model still call it at the right moment, or does it guess today's date instead? This is the single most common cause of bad agent behavior, and the fix is almost always in the description, not the code.

No, it called it at the step 4 and stopped at step 8 hitting the limit without reaching an answer.

### (b) Force the error path. Change the goal to ask about order #9999, which does not exist. Run it. Read what the agent does after lookup_order returns an error. Does it recover sensibly, invent an answer, or loop? This is why tools must fail informatively.

It recovered sensibly. It didn't invent an order status, didn't retry lookup_order("9999") in a loop, and stopped right after reporting the error.

What happened
- Informative failure: Instead of returning a vague error like "404" or null, lookup_order returned a clear reason (No order with id 9999) plus actionable context (Known ids: ['4471', '4472']).
- Grounded response: Because the tool gave concrete facts, the agent repeated them accurately and asked the user which valid ID to check instead of hallucinating or guessing.

### (c) Starve the loop. Set MAX_STEPS = 2. Run it. You should hit the ceiling. Now explain in one sentence why a production agent needs this limit even though it prevented a correct answer here.

A production agent needs MAX_STEPS as a hard circuit breaker to bound latency, token cost, and blast radius when a model gets stuck in retry loops, tool failures, or runaway reasoning.