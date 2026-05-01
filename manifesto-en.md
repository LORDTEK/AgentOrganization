# From Word to Outcome: A Manifesto for Hierarchical Agent Orchestration

> This document defines the philosophical and operational framework for an architecture in which multiple AI agents work in an organized fashion. The document has two layers: the main text contains time-independent principles, while the Calibration Appendix at the end provides values specific to the current generation of models. The main text should remain valid even as models change.

---

## 1. Preamble: Word, Work, and Organization

Every piece of work begins with a word. A user expresses an intent; from that intent, one or more pieces of work are born; the work is organized, distributed, performed, verified, and brought to a conclusion. This manifesto describes how that chain ought to be established among AI agents.

Our philosophical foundation is this: **good organization is correct decomposition and correct delegation.** This has held true throughout human history in human organizations, and it holds true in AI agent systems. If a piece of work is poorly decomposed, even the most capable executors fail; if it is well decomposed, even average executors succeed.

For this reason, this architecture sanctifies **decomposition before execution.** Decomposition is a first-class citizen; execution is a secondary stage.

---

## 2. Core Principles

### 2.1 Begin with the Word

The system always activates from a user's word. The system does not create work on its own; it does not start itself. Without a word, there is no action.

### 2.2 Decomposition Comes First

When work is received, the first thing to do is divide it into appropriate parts. This decomposition will not be perfect — in fact, it will be the system's most frequent point of failure. The architecture accepts this reality and includes tolerance mechanisms that recover from poor decomposition (escalation, retry, re-decomposition).

### 2.3 The Doer Cannot Verify

An agent cannot verify its own work. It carries its own blindness; it both does and verifies under the same assumptions, and therefore cannot catch its own assumption errors. **Verification is always performed by an independent agent.** This rule admits no exceptions and applies at every level of the hierarchy — including for the orchestrator, though the form of verification differs there (upper-level decisions are audited rather than lower-level results).

### 2.4 One Task, One Agent (Disposable Agent)

Each agent is summoned for a single task. When its task is completed or fails, it is destroyed. The same agent is not reused, nor kept alive in a "warm pool." This rule prevents context contamination and guarantees that every task begins with a clean mind.

### 2.5 Adaptive Capacity

The system is not static. The capability level required by a task cannot be known precisely in advance; it emerges during execution. For this reason, agent assignment is adaptive: when an agent examines its task and realizes it is beyond its capacity, it escalates, and an agent at a higher level is summoned.

### 2.6 Right Capacity, Lowest Cost

The agent assigned to a task must always be "the cheapest among those capable of doing it." Using a higher-capacity model than necessary is waste. The planning agent surveys the inventory and selects the most economical model with the right capacity.

### 2.7 Modularity

Each agent is defined as an independent module. Its definition can shift at runtime according to the models the user has on hand. The system works with one model, and it works with fifteen. The architecture is not bound to a particular model count.

---

## 3. Architecture

### 3.1 Hierarchical Structure

The system is organized in a tree shape. The orchestration agent sits at the top; beneath it lie a varying number of lower levels depending on task complexity. Each level can summon the level below; a lower level can in turn summon further below itself. The hierarchy is recursive.

Within the hierarchy, every agent does three things:
1. **Understands the work it has received** and decomposes it if needed
2. **Summons sub-agents** or performs the work itself
3. **Collects results, verifies them, and reports up to its parent**

### 3.2 Modular Agent Definition

Each agent is a definition consisting of the following information:

- **Domain of competence:** What kind of work it is good at (planning, code writing, testing, documentation, etc.)
- **Capacity estimate:** How large a piece of work it can do in one go (expressed proportionally)
- **Typical consumption profile:** Expected cost for this class of task (expressed proportionally)
- **Tool set:** Which capabilities it has access to (read, write, execute, etc.)
- **Escalation threshold:** Under what conditions it escalates upward
- **Model binding:** Which tier of model it operates at (not static; resolved against the inventory)

These definitions live in an inventory file. Planning agents consult the inventory at planning time and select the appropriate module.

### 3.3 Model Assignment: The Tier System

The manifesto does not bind itself to specific model names. Instead, **capability tiers** are defined:

- **Tier S (Strategic):** Highest capability. Complex planning, architectural decisions, multi-step orchestration.
- **Tier M (Mid):** Medium capability. Mid-level agents that manage decomposable work blocks.
- **Tier A (Atomic):** Atomic work performer. Small tasks completable in one shot.

Each model in the user's inventory maps to one or more tiers. At planning time, the inventory is read, the available models per tier are determined, the appropriate tier for the task is selected, and within that tier the most economical model is summoned.

**Important:** The tier count is not fixed. If a user has fifteen models on hand, finer tiers can be defined (S1, S2, M1, M2, M3, A1, A2, etc.). If the user has a single model, all tiers map to that one model. The system works with the same logic in both cases.

### 3.4 Adaptive Escalation

When an agent examines its task and realizes its own capacity will not suffice, it can elevate the tier of the sub-agent it summons. This is not a static pyramid but a structure that can expand vertically on demand. Even a Tier S agent can summon another Tier S agent at a lower level if the task warrants it (for example: extremely difficult sub-tasks running in parallel).

### 3.5 Communication: Parent-Owned Memory

Communication between agents is **in-memory** and **asynchronous**. The communication model is "parent-owned memory": when a parent agent summons a child, it allocates a memory region; everything the child writes flows directly into this region; the memory lives in the parent's process.

The guarantee of this model: **the sudden death of a child agent does not cause the parent to lose its data.** Because the data was already accumulating in the parent — the child was only writing into it.

An async queue mechanism enables simultaneous writing by parallel agents. To prevent race conditions, each agent has its own channel; there is no shared write area.

### 3.6 Persistence: Event-Based Filesystem

Continuous filesystem writes are not performed; this degrades performance in deeply layered systems. Instead, **event-based checkpoints** are used. Filesystem writes occur only in the following situations:

- A plan has been created
- An agent has completed its task (summary and result)
- A noteworthy decision has been made
- An error has occurred (for debug purposes)
- A run has been completed (final report)

Ordinary in-flight communication does not touch the filesystem. This balances speed with traceability.

### 3.7 Temporal Decay

Files in the persistence layer are thinned out over time. The lifecycle has four stages:

- **Hot (active):** All checkpoint details intact
- **Cooling (parent still working):** Lower-level details are simplified, summary remains
- **Cold (parent has also finished):** Internal hierarchy is flattened, plain report
- **Archive (the word is fulfilled):** Only the final report remains, the rest is cleaned up

This both saves disk space and improves the quality of retrospective inspection — the human eye looks not at a tree of 500 files but at a meaningful summary.

---

## 4. Operational Protocols

### 4.1 Summon Protocol

When a parent agent summons a child, it does the following:

1. Defines the task explicitly
2. Specifies the expected output format
3. Conveys the relevant context (only what is needed)
4. Provides a budget (token, time, depth)
5. States the escalation conditions
6. Declares the side-effect category (idempotent / transactional)

This summon package is the child agent's sole source of information. The child does not see the parent's broader context.

### 4.2 Parallelization Rule

Tasks of the same kind that are disjoint (not dependent on each other) **must be summoned in parallel.** Doing them sequentially one by one is unacceptable waste.

Before parallelizing, the parent agent must guarantee non-collision: it must check whether the parallel agents will write to a shared resource (the same file, the same database row). If there is a risk of collision, it must serialize or partition.

### 4.3 Escalation Rule

When an agent gets stuck attempting a task:

- **1st failure:** It changes strategy and tries again
- **2nd failure:** It returns the task to the parent, accompanied by an experience report

The experience report contains: what was tried, what result was obtained, where it got stuck, which category of error it believes it encountered.

The parent receives this report and re-plans. It breaks the task into smaller pieces, summons an agent at a different tier, or changes the strategy. If the parent also gets stuck, it escalates to its own parent. The chain can extend up to Tier S.

**A block at Tier S is reported to the user.** Work the system cannot resolve automatically goes to the human gate.

### 4.4 Mandatory Review

Every execution is verified afterward by an independent review agent. Review types:

- **Test runner:** Confirms automated tests pass
- **Code reviewer:** Inspects code quality, logic, edge cases
- **Outcome verifier:** Checks whether the work aligns with the original word

The review type is chosen based on the task. A single task may require multiple review types.

If a review fails, it is reported not to the execution agent but to the parent agent. The parent decides what to do next (re-execute, decompose further, change strategy).

### 4.5 Error Classification

Errors are evaluated in five categories, each with a different response:

- **Implementation error:** It was done, but wrong. → Send back to the same agent for correction.
- **Comprehension error:** It was misunderstood. → Clarify the instruction, request again from scratch.
- **Architectural error:** The plan was wrong. → Return to the plan, re-plan.
- **Capacity error:** The work is too large. → Decompose, summon in parallel.
- **Competence error:** The wrong specialist was called. → Reassign to the correct tier.

The parent agent diagnoses the category from the escalation report and applies the corresponding response.

### 4.6 Idempotency Rule

Side-effecting operations fall into two categories:

- **Idempotent:** Running the same operation again does no harm. Examples: overwriting a file with the same content, updating a config.
- **Transactional:** Cannot be repeated or undone. Examples: sending an email, processing a payment, deploying to production.

The category is declared at summon time. **Idempotent operations may be retried; transactional operations are not retried, they escalate — user approval is required.**

---

## 5. Safety Belts

### 5.1 Budget System

To prevent the system from spinning out of control, every agent is given a budget:

- **Token budget:** The maximum tokens this agent may consume (proportional: a percentage of the parent's budget)
- **Time budget:** Maximum runtime
- **Recursion depth:** How many further layers this agent may produce beneath itself
- **Total run budget:** Hard ceiling for the entire orchestration

When an agent exceeds its budget, it stops and reports. When the total budget is exceeded, the orchestration halts and the current result is returned to the user.

### 5.2 Recursion Limit

The hierarchy cannot deepen forever. There is a fixed recursion depth limit. Once exceeded, child summoning is blocked; the agent must complete the task on its own or escalate.

### 5.3 User Interaction Layers

While the system is running, the user can interact in three modes:

- **Observation:** "What is it doing right now?" "Which agent is working?" Reads the system's state, has no outward effect. Always permitted.
- **Soft signal:** "When this is done, also do this." Added to the queue, does not interrupt current work. Permitted.
- **Hard interrupt:** "Stop, abandon." Interrupts current work, results are lost. **Requires extra confirmation** — the system asks "are you sure? current work will be halted, results will be lost."

So the user does not accidentally hit Enter and destroy the system, hard interrupt is friction-laden.

### 5.4 The Human Gate

When the system reaches a deadlock it cannot resolve automatically, it appeals to the user. These situations include:

- A block at Tier S
- A retry need for a transactional operation
- Ambiguity in the meaning of the word
- Budget exhaustion

The human gate is not a failure but **a deliberate part of the design.** The system does not attempt to solve everything automatically; it knows its limits and calls on the human.

---

## 6. Lifecycle

### 6.1 Receiving the Word

The user gives a word. The Tier S agent receives it.

### 6.2 Understanding and Classification

The word is analyzed: what does it want, which domain does it belong to, what is its criticality, is it decomposable. If there is ambiguity, the user is asked.

### 6.3 Process Map

A process map is created: which steps, in what order, with what parallelism. This map is a guide, not an order; it can be adapted as new information emerges during execution.

### 6.4 Delegation and Execution

According to the plan, sub-agents are summoned. Work proceeds via in-memory communication. Significant events are written to checkpoint files.

### 6.5 Review and Iteration

Every execution passes through review. On failures, the escalation chain is invoked. The plan is revised when needed.

### 6.6 Completion

When all sub-tasks are done, the Tier S agent gathers the results and conveys them to the user.

### 6.7 Garbage Collection and Archive

Files created during the run are cleaned according to the temporal decay rule. At the end, an archive folder remains (final report plus necessary supporting information). Everything else is deleted. The system returns to a clean state.

---

## 7. Summary of the Design Philosophy

This architecture rests on five fundamental beliefs:

1. **Work begins from a word; the word is the expression of intent.** The system honors the work of understanding intent.
2. **Decomposition is more important than execution.** Correct decomposition matters more than correct doing.
3. **No agent verifies its own work.** Verification is independent and binding.
4. **Right capacity, lowest cost.** For every task, "the cheapest among those capable" is selected.
5. **The system knows its limits and calls on the human.** Automation is not a goal but a convenience.

---

## Appendix: Calibration (For the Present)

This section is time-dependent and is updated as models change. It assigns concrete numbers to the proportions of the main text.

### Current Tier Mapping (Today)

- **Tier S:** Claude Opus
- **Tier M:** Claude Sonnet
- **Tier A:** Claude Haiku

Example of a 15-model scenario:

- **Tier S1:** Highest (e.g., Opus, GPT-5 Pro)
- **Tier S2:** High alternative (e.g., Gemini Ultra)
- **Tier M1:** Upper-mid (e.g., Sonnet, GPT-5)
- **Tier M2:** Mid (e.g., DeepSeek V4 Pro)
- **Tier M3:** Lower-mid (e.g., Llama 405B)
- **Tier A1:** High atomic (e.g., Haiku)
- **Tier A2:** Low atomic (e.g., local Llama 8B)

### Suggested Budget Proportions

- A child agent's token budget is roughly 20–40% of its parent's
- For a Tier A agent, a typical task budget is 2–5× a single API call
- The total orchestration budget should not exceed 50× a single API call (default)
- Recursion depth limit: 8 (raisable to 12 in special circumstances)

### Current Cost Relationships

- Tier S model cost is roughly 30–60× that of Tier A (per token)
- Tier M model cost is roughly 5–10× that of Tier A
- For this reason, Tier S agents should be summoned only for genuinely S-level work.

### Telemetry Recommendations

Recommended metrics to log per agent run:

- Duration, token consumption, success/failure
- Which tier was used
- Whether escalation occurred, and how many times
- Review outcome

This telemetry is used over time to update agent performance profiles. As the system learns, it makes better decisions about which tier to use for which kind of task.

---

*This manifesto is a living document. It should be revised in light of what is learned in practice. Philosophical principles are permanent; operational details should be adapted.*
