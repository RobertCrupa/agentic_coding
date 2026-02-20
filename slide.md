# Agent-Assisted Coding: Beyond Copilot
## Solving Hard Problems in Complex Codebases

---

# The Problem: The "Slop" Factory
* Most AI coding today results in **rework and codebase churn**.
* Works great for Greenfield projects.
* Fails in **Brownfield codebases** (often 10+ years old).
* **Goal:** High-leverage AI that solves complex problems without generating technical debt.

---

# Concept 1: The "Dumb Zone"
* LLMs are stateless; performance depends entirely on the current context.
* **The 40% Rule:** Performance often starts to degrade once you hit ~40% of the context window.
* If you fill your context with noise (MCP JSON, UIDs, irrelevant files), you are working in the **Dumb Zone**.
* **Strategy:** Avoid the Dumb Zone through **Intentional Compaction**.

---

# Concept 2: Intentional Compaction
* Don't let your chat history grow indefinitely.
* **Compress** existing context into a concise Markdown file.
* Use **Sub-agents** to "fork" context:
    * Parent agent stays clean.
    * Sub-agent searches/reads/explores in a new window.
    * Sub-agent returns only the **succinct truth** to the parent.
![subagents](subagent-execution-flow.png)

Example prompt used by me:
```
There is a logic error in this codebase #file:CCLEDState.c
Use subagents to:
1. Find logic errors
2. Review error handling consistency
3. Check edge cases
```
---

# The Framework: RPI
### Research -> Plan -> Implement

1. **Research:** Understand the system, find files, stay objective.
2. **Plan:** Outline exact steps, file names, and line snippets.
3. **Implement:** Execute the plan with low context and high reliability.

*This structure keeps you in the "Smart Zone".*

---

# RPI Deep Dive: Research & Planning
* **Research:** A snapshot of "Truth" based on actual code.
* **Planning is Leverage:** It is the compression of **intent**.
* A good plan includes:
    * Exact file names and line numbers.
    * Explicit test steps for every change.
    * **Code snippets** of what will change.

---

# GitHub Copilot: Instruction Hierarchy
* In Copilot Chat, **custom instructions** are persistent guidance for how the agent should work.
* Use **always-on instructions** at repo scope:
    * `.github/copilot-instructions.md`
    * `AGENTS.md`
* Use **targeted instruction files** with `.instructions.md` + `applyTo` patterns for file-specific behavior.
* Keep instructions concise and opinionated: architecture, coding standards, testing expectations.

---

# GitHub Copilot: AGENTS.md Strategy
* `AGENTS.md` gives Copilot a shared, always-on operating contract.
* Best use cases:
    * Multi-agent workflows across planning, implementation, and review.
    * Large brownfield repos that need strict guardrails.
* Put only stable rules in `AGENTS.md`:
    * Non-negotiable constraints.
    * Repo-specific architecture boundaries.
    * Definition of done and verification policy.
* Keep volatile, task-level specifics in prompts or `.instructions.md` files.

---

# GitHub Copilot: Reusable Prompts
* Reusable prompts are standardized templates for recurring tasks.
* Use them to enforce consistent outputs for:
    * Writing and refactoring 
    * Test failure triage
    * PR review summaries
* Practical rule: prefer reusable prompts for repeatable workflows; customize only the task-specific inputs.

---

# GitHub Copilot Skills
* **Skills** package repeatable workflows so Copilot can load the right capability on demand.
* A skill can bundle:
    * Instructions (`SKILL.md`)
    * Supporting scripts and resources
* Skills reduce prompt sprawl by turning tribal knowledge into reusable execution units.
* Practical pattern: create separate skills for **debugging**, **test triage**, and **migration tasks**.
* Use skills for repeatability; use prompts for one-off nuance.

---

# GitHub Copilot Sub-agents (Execution Pattern)
* In agent mode, sub-agents let Copilot delegate tasks into isolated contexts.
* Parent agent = coordinator; sub-agent = focused researcher/implementer.
* Ideal uses:
    * Parallel code investigation.
    * Independent validation of edge cases and error handling.
    * Fast synthesis of findings without polluting parent context.
    * Explore multiple solutions:
```
I need to implement caching for this API. Run three subagents in parallel to:
1. Design a Redis-based caching solution
2. Design an in-memory caching solution with LRU eviction
3. Design a hybrid approach with tiered caching

Compare the results and recommend the best approach for our use case.
```


---

# Don't Outsource the Thinking
* AI is not magic; it is a **multiplier** for your thinking (or lack thereof).
* A bad line of research leads to a bad plan, which leads to 100 lines of bad code.
* **Senior Role:** Review the Research and Plan *before* implementation starts. 
* Human-in-the-loop is the filter for "Slop".

---

# Takeaways
* **Stop "Vibe Coding":** If the agent is failing, don't yell at it — restart the context.
* **Context Engineering:** You are a "Harness Engineer" now.
* **Repetition:** It takes "reps" to know how much context is enough for a task.
