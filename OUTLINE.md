# Agentic Control Theory — Book Outline

This file tracks the structure of the book: what exists, and what is planned.

The book has two halves.

**Part I (Chapters 1–5)** builds a shared vocabulary in which mechanical controllers, software controllers, and AI agents are described as instances of one structure.

**Part II (Chapters 6–13)** uses that vocabulary to state and defend the book's central thesis:

> **Intelligence belongs where it is needed, not where control happens to run.**
>
> Ordinary, high-frequency decisions belong to fast, deterministic, inspectable controllers.
> Expensive general intelligence (LLMs and humans) belongs at semantic chokepoints, at authoring time, and at the top of the hierarchy, where it sets objectives, writes controllers, and handles what those controllers cannot.

Notation is fixed in Chapter 2 and reused throughout:

| Symbol | Meaning |
| ------ | ------- |
| \(x_t\) | plant state |
| \(o_t = H(x_t, n_t)\) | observation |
| \(m_t\) | controller state / memory |
| \(r_t\) | objective / reference |
| \(\pi\) | policy |
| \(a_t\) | action |
| \(d_t\) | disturbance |
| \(x_{t+1} = F(x_t, a_t, d_t)\) | plant transition |

### Code examples

Demo code is written in **Oct** (chosen because it reads close to pseudocode and has first-class state machines, utility selection, and SI units), with **C#** where an example maps directly onto the Dominatus runtime API.

Oct examples are drafted ahead of compilation and should be treated as placeholders until the book's examples are built and tested as a suite.

---

## Foreword — On Being an Agent *(draft)*

Written by Claude. The two meanings of "agent" (one who acts; one who acts on behalf of another), agency vs intelligence, and a first-page statement of the book's thesis.

---

## Part I — A Shared Language of Control

### Chapter 1 — What Is Control? *(written)*

Agency, controllers, plants, state, transitions, effects, feedback, objectives, policy, timescale. Controllers control controllers. Intelligence is not agency.

### Chapter 2 — The Minimal Agentic Controller *(written)*

The three-equation model. Plant vs controller vs estimated state. Worked examples from thermostat to LLM agent. Expressiveness is not correctness.

### Chapter 3 — Continuous Control: When the Plant Never Stops Moving *(written)*

Classical control for computer scientists: P/I/D, damping, stability, poles, bandwidth, delay, sampling, saturation, observers. Why LLMs do not belong in fast loops.

### Chapter 4 — Discrete Control: When Decisions Are Events *(written)*

Discrete control for mechanical engineers: FSMs, HFSMs, pushdown control, guards, hysteresis, commitment, utility, behavior trees, deadlock and livelock. Dominatus as a discrete controller.

### Chapter 5 — Hybrid Agentic Control *(written)*

Composition of continuous and discrete controllers. Controllers as plants, setpoints as messages, hybrid state, contracts, LLMs as high-level controllers and as effects.

---

## Part II — Where Intelligence Belongs

### Chapter 6 — Hierarchical Agentic Control: Authority, Arbitration, Contracts, and Timescale *(draft)*

How a collection of controllers becomes an architecture.

- Authority as ownership of effect channels; the single-writer principle
- Arbitration: priority, utility selection, blending; why blending works for continuous commands and fails for discrete modes
- Preemption with resumption (the stack again)
- Veto authority, safety layers, and actuation gates (allow / deny / require approval)
- Objectives flow down, status flows up
- Controller contracts: preconditions, accepted commands, guarantees, reports, timescale
- Completion, failure, refusal, and timeout as distinct signals
- Quantified timescale separation; cascade control; multi-rate systems and stale commands
- Latency budgets and placing a controller in the hierarchy
- Escalation as the dual of delegation; escalation rate as a design metric
- Humans as the slowest, highest-authority layer; authority must match accountability
- Failure modes: fighting controllers, authority gaps and overlaps, timescale inversion, escalation storms
- Worked examples: RTS fleet; software agent workspace

### Chapter 7 — The Agentic Runtime: Who Owns the State *(draft)*

The runtime as the controller substrate, and the principle of **runtime sovereignty**.

- Runtime state vs model state: why authoritative state must live outside any model
- Blackboards as typed observation and memory surfaces
- Actuators as typed effect boundaries
- Actuation policy: effects are proposals until the runtime commits them
- Events, mailboxes, and inter-agent messages as setpoints
- Persistence: saving control state, not execution internals
- Determinism, replay, and cassettes; reproducibility as a control property
- Inspectability: a controller you cannot inspect is a controller you cannot debug
- The runtime as an operating system for agents

### Chapter 8 — The Cost of Policy *(planned)*

Policy expressiveness has a price measured in latency, compute, variance, and money.

- A cost model for policies: latency \(\tau(\pi)\), compute cost \(c(\pi)\), output variance, failure rate
- The throughput gap between deterministic utility control and model-mediated control (RTSBenchmark vs a single LLM decision; why five orders of magnitude makes measurement noise irrelevant)
- "The alarm clock and the PhD": generality is never free, even with perfect memory
- Semantic chokepoints: where language-class judgment is actually required
- Decision tiers: fixed rules → utility → learned scorers → LLMs → humans
- Learned scorers as a middle tier (System One–style models: state in, typed decision out)
- Call-on-change and sensor cadence: invoking expensive policies only when inputs change
- Why "always-on agent" designs (timer-driven LLM polling) are an architectural error, not a model-quality problem

### Chapter 9 — Casting: LLMs as Bounded Performers *(planned)*

The LLM casting model as a control pattern.

- The anti-pattern: the LLM as the agent's soul (persistent session, hidden memory, unclear authority)
- The pattern: runtime-owned agents cast an LLM into a role for one bounded call
- Inputs: explicit persona, explicit context, legal options
- Outputs: bounded, typed, validated, then committed as ordinary runtime state
- LLM as controller vs LLM as cognitive effect (from Chapter 5), now with authority made explicit
- Deliberation patterns: multiple advocates and adjudication (Magi)
- Recording and replay of model calls; determinism at the boundary
- Failure handling: invalid output, refusal, timeout, and fallback controllers

### Chapter 10 — Authored Control: Intelligence at Build Time *(planned)*

Using expensive intelligence to build cheap controllers.

- The chess-engine argument: an authored engine outplays its author at runtime
- LLM-authored controllers: state machines, utility curves, scorer weights, guards
- Authoring time vs runtime: moving intelligence out of the loop
- Escalation as policy revision: when the authored controller meets a situation outside its envelope, the expensive layer revises the controller rather than making the decision
- Verification of authored controllers: tests, replay suites, invariants
- Why authored control beats live LLM control in throughput, determinism, and cost, whenever LLM-class judgment is not required per decision

### Chapter 11 — The Orchestrator: State, Learning, and the Limits of Automation *(planned)*

The book's central and most contestable claim, stated as a thesis with conditions.

- Orchestration as the top-level control layer: architecture, priorities, objectives
- Frozen weights and external memory: what LLM agents can and cannot carry between decisions
- Continual learning as the real distinction between human and model orchestrators
- The "dummy plug": an authored orchestrator as the ceiling of automated orchestration today
- Why swarms of capable agents without orchestration plateau (redundant subsystems, drift)
- The human as the bottleneck controller: throughput, load, and maintenance of the bottleneck
- Statement of the thesis and the conditions under which it would fail (durable global state, continual learning)
- The trade-off: frozen policies give reproducibility, forking, and parallelism that humans cannot

### Chapter 12 — Development as a Control Loop *(planned)*

Agentic software development analyzed with the book's own tools.

- The development plant: a codebase, its tests, and its specification
- The orchestrator–worker–reviewer loop as a hierarchical controller
- Verification as feedback; unverified claims as open-loop control
- Failure modes as control failures: confident wrong answers (sensor fault), redundant subsystems (state-estimation failure), scope creep (objective drift), endless patching (non-convergence)
- Convergence criteria: success, meaningful progression, honest stop
- Why line-by-line human review is the wrong layer for human attention, and architecture is the right one
- "Trust, but verify" as an engineering principle

### Chapter 13 — Putting Intelligence in Its Place *(planned)*

Synthesis and open problems.

- The full hierarchy: humans, LLMs, learned scorers, authored controllers, continuous loops
- What the thesis predicts about automation and labor: intelligence moves to authoring and orchestration
- Safety as authority design: gates, vetoes, and accountability
- Open problems: continual learning, durable agent state, verification of authored controllers
- Closing argument
