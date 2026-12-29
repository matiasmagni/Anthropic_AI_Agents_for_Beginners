### 1. Triaging missed or ambiguous hits in a Spanish legal-notice RAG pipeline
* **Verdict:** Agent
* **Justification:** The sequence of steps cannot be written in advance because stemming gaps, exhaustive-query misses, and paginated auction-notice truncations only become visible after inspecting each retrieval output.
* **Biggest risk if it acts wrongly:** Fabricating or conflating legal-notice citations (or silently omitting a relevant auction entry) and presenting the result as grounded.
* **Reversibility-by-impact grid:** Medium-to-low reversibility (once a bad summary enters a review thread or downstream decision, it is hard to un-anchor reviewers) / high impact (compliance and factual integrity).
* **Concrete guardrail:** Restrict the agent to read-only retrieval and SQL/FTS inspection tools with mandatory `doc_id` + excerpt grounding, and block any automated index writes or external publishing without human approval.

### 2. Executing scheduled UI/API regression suites and collecting failure artifacts
* **Verdict:** Fixed workflow
* **Justification:** Every step—checking out the commit, restoring dependencies, running sharded Playwright or NUnit suites, uploading traces/reports, and posting status—is known in advance and governed by deterministic exit codes.

### 3. Explaining trade-offs between two SQL indexing strategies on a pasted schema
* **Verdict:** Plain call
* **Justification:** All necessary inputs are already present in the prompt, so no external lookups, branching state checks, or multi-turn tool loops are needed.

---

Two of the three tasks came out as something other than an agent (one plain call and one fixed workflow) leaving only the exploratory retrieval-audit task in an agent loop. That split matches how most real QA, security, and research pipelines behave in practice: deterministic execution belongs in pipelines, self-contained reasoning belongs in a single call, and agents should stay fenced inside ambiguous investigation loops where the next query genuinely depends on what the previous tool returned.