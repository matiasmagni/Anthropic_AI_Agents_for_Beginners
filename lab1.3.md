### 1. What did the plain call do? Did it refuse, ask you for the missing facts, or produce a confident answer built on invented details? Any of the three is possible.

It asked me for the missing facts.

### 2. If it produced numbers, are they real? Check them against the ORDERS dictionary in agent_loop.py. Note specifically what was fabricated.

It didn't produced numbers.

### 3. Compare the token counts from both scripts. The agent costs several times more. State what that extra spend bought.

agent_loop.py: tokens — input: 993, output: 69
plain_vs_agent.py: tokens — input: 55, output: 148

Extra spend on input: 938

### 4. Name one variant of this question where the plain call would have been the right choice.

A plain call would be the right choice if all the missing facts were already supplied in the prompt and the task only required general reasoning or standard calculation—for example:

"An invoice was issued on 2026-03-03 with 30-day payment terms, and today is 2026-12-28. Explain how to determine whether it is overdue and roughly how many business days have passed (ignoring public holidays)."