# Anthropic AI Agents for Beginners: Foundations

This repository contains my completed exercises for **Day 1 - Foundations** of
Anthropic's *AI Agents for Beginners* course. The labs compare plain model calls
with tool-using agents and introduce the Reason-Act-Observe loop, planning,
replanning, reflection, and task-routing decisions.

The implementation uses [Ollama](https://ollama.com/) through a small Anthropic-compatible
shim, so the agent exercises can run with a local model instead of a paid API.

## Repository contents

| File | Purpose |
| --- | --- |
| `lab1.1.md` | Plain-call versus agent analysis for a three-day trip planning task |
| `lab1.2_agent_loop.py` | Minimal agent loop with order lookup, current-date, and business-day tools |
| `lab1.3_plain_vs_agent.py` | Plain model call for comparison with the agent loop |
| `lab1.3.md` | Plain-call and agent comparison observations |
| `lab1.4.md` | ReAct, planning, replanning, reflection, and pattern-selection design |
| `lab1.5.md` | Decision checklist applied to three real work-study tasks |
| `ollama_shim.py` | Local Ollama compatibility layer shaped like the Anthropic SDK surface |

## Lab summary

### Lab 1.1: Plain call versus agent

Analyzes a trip-planning request to identify the model's knowledge ceiling,
missing facts, tools, loop behavior, and the value and risk added by agency.

### Lab 1.2: Agent loop

Implements a bounded Reason-Act-Observe loop that:

1. Looks up invoice and payment-term data.
2. Gets the current date.
3. Counts weekdays between the invoice-due date and today.
4. Stops when the model decides no more tools are needed.
5. Captures an informative error for unknown orders.

The loop has a hard `MAX_STEPS` ceiling and appends tool results to the
conversation before continuing.

### Lab 1.3: Plain call comparison

Runs the same invoice question without tools and compares behavior, grounding,
and token usage with the agent implementation.

### Lab 1.4: Pattern design

Designs a bounded research brief workflow using ReAct, a sharpened upfront
plan, replanning after a discovery invalidates assumptions, and checkable
self-reflection questions.

### Lab 1.5: Practical task routing

Applies the decision checklist to three tasks:

- **Agent:** ambiguous legal-notice RAG investigation
- **Fixed workflow:** scheduled UI/API regression execution
- **Plain call:** SQL indexing strategy trade-offs on a complete pasted schema

## Requirements

- Python 3.9 or newer
- Ollama
- A tool-capable local model

## Run with Ollama

Install Ollama and start it:

```bash
ollama serve
```

In another terminal, pull a tool-capable model:

```bash
ollama pull qwen2.5:7b
```

Run the labs:

```bash
python lab1.2_agent_loop.py
python lab1.3_plain_vs_agent.py
```

The scripts default to `http://localhost:11434`. To use another model or host,
change the `OllamaAnthropic` constructor in the scripts or `ollama_shim.py`.

## Run with the Anthropic API

For the hosted implementation, install the SDK and set an API key:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -U anthropic
export ANTHROPIC_API_KEY="sk-ant-..."
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
setx ANTHROPIC_API_KEY "sk-ant-..."
```

The scripts can then be changed from `OllamaAnthropic` to
`anthropic.Anthropic()` and point `MODEL` at an available Anthropic model.

## Key observations

- Tool descriptions are behavioral instructions. A vague description can prevent
  the model from using a tool or from grounding a result in an external fact.
- An informative tool error lets the model stop or ask for a valid identifier
  instead of inventing an answer.
- `MAX_STEPS` is a latency, cost, and blast-radius guardrail, even when it
  occasionally interrupts a task that could otherwise have succeeded.
- An agent's extra token usage buys tool grounding and conditional
  investigation, not merely a more elaborate response.
- Planning is most useful for contracts and exit criteria; rigid step sequences
  should not replace replanning when tool results invalidate assumptions.
- Self-reflection can catch missed grounding or inconsistent analysis, but it
  cannot detect a bias shared by the original rubric and the reflection prompt.

## Recommended reading order

1. `lab1.1.md`
2. `lab1.2_agent_loop.py`
3. `lab1.3_plain_vs_agent.py`
4. `lab1.3.md`
5. `lab1.4.md`
6. `lab1.5.md`
