# Chapter 7 — The Agentic Runtime: Who Owns the State

Chapter 6 described the rules that turn a collection of controllers into an architecture.

Authority.

Arbitration.

Contracts.

Timescale.

Every one of those rules quietly assumed that the information they depend on lives somewhere.

Authority must be recorded.

Commands must be stored, along with their expiry.

Effects must be proposed, checked, and either committed or rejected.

Status must be reported and remembered.

Each controller's memory, the \(m_t\) of Chapter 2, must be kept from one decision to the next.

In a mechanical system, much of this is implicit.

The wiring records authority: a motor is connected to exactly one drive.

A register in the drive stores the setpoint.

The physical plant stores its own state, whether anyone writes it down or not.

In software, and especially in AI-based systems, none of this happens by itself.

Somebody has to decide where the state of an agent lives.

This chapter argues that the answer matters more than almost any other architectural decision, and that the right answer is not the one most AI agent systems currently choose.

---

## 7.1 Where Does the Agent Live?

Return to the minimal agentic controller:

$$
(m_{t+1},a_t)=\pi(o_t,m_t,r_t)
$$

The policy \(\pi\) is a function.

It receives memory \(m_t\) and produces the next memory \(m_{t+1}\).

Between decisions, \(m_{t+1}\) has to be kept somewhere, so that it can be handed back to the policy next time.

That place is where the agent *lives*.

For a thermostat, the agent lives in one bit of hardware: heating on or off.

For a PID controller, it lives in a few registers: the integral term and the previous error.

For a game AI, it lives in variables: current state, current target, cooldown timers.

For an LLM-based agent, there are three common candidates.

### In the model

The model's weights hold general knowledge, but they do not change during a task.

They cannot hold this agent's memory.

### In the transcript

The conversation so far (instructions, tool calls, tool results, the model's own previous outputs) is fed back to the model at each step.

The transcript *is* \(m_t\).

### In the runtime

The agent's state is kept in explicit, structured storage owned by the surrounding program.

The model receives a projection of that state when it is consulted, and proposes changes to it.

The program decides which changes are committed.

Most LLM agent systems today use the second option.

This book argues for the third.

---

## 7.2 The Transcript as State

It is worth taking the transcript approach seriously, because it is attractive for real reasons.

It requires no schema.

It accommodates anything: text, code, tool output, plans, reflections.

The model can read all of it, so nothing has to be designed in advance.

It is the fastest path from an idea to a working demo.

But as a representation of controller state, it has properties that a control engineer would find alarming.

### It grows without bound

Every step appends.

A controller whose memory grows with every decision eventually runs out of room, and must discard information by some rule.

When the rule is "summarize the old parts," the controller is now rewriting its own memory using a lossy, nondeterministic process.

### It is untyped

A fact in the transcript is a sentence.

There is no difference, structurally, between "the build passed" and "I expect the build to pass."

The controller cannot validate its own state, because its state has no shape to validate against.

### It conflates observation, memory, and belief

Chapter 2 separated plant state \(x_t\), observation \(o_t\), estimated state \(\hat{x}_t\), and controller state \(m_t\).

A transcript mixes all four in one stream of text.

A tool result (observation), the model's interpretation of it (estimate), and the model's plan (controller state) sit side by side, and nothing distinguishes them except the model's own reading.

### It cannot be queried cheaply

To answer "what is the agent currently doing?" a program must either parse the transcript or ask the model.

Both are expensive, and only the second is reliable.

### It cannot be partially saved or restored

The transcript is all or nothing.

There is no clean way to say "restore the agent's goals but not its stale observations."

### It belongs to no one

Who has authority to modify it?

The model writes to it.

The tools write to it.

The orchestration code may truncate or summarize it.

In the terms of Chapter 6, the agent's most important state violates the single-writer principle by design.

None of this means transcripts are useless.

A transcript is an excellent *record*.

It is a poor *state*.

---

## 7.3 Runtime Sovereignty

The alternative can be stated as a principle.

> **Runtime sovereignty: the authoritative state of every agent lives in the runtime, explicitly represented, typed, and inspectable. Models read projections of that state and propose changes to it. The runtime decides what is committed.**

Under this principle, the runtime owns:

* **identity**: which agent this is, and what it is for;
* **memory**: the agent's controller state, \(m_t\);
* **legality**: which actions are permitted, and under what conditions;
* **effects**: which proposed effects are dispatched, and how their results are recorded;
* **replay**: the ability to reproduce what happened.

The model owns none of these.

That does not make the model unimportant.

It makes the model replaceable, which is a different and much more useful property.

A model under runtime sovereignty is a policy, or part of a policy, consulted at well-defined points.

It is not the place where the agent lives.

The Dominatus runtime that motivates this book states the same idea in its documentation on LLM integration: the runtime owns identity, memory, legality, effects, and replay; the model does not.

The rest of this chapter describes the machinery a runtime needs in order to keep that promise, and why each piece exists in control-theoretic terms.

---

## 7.4 Mechanical Engineers Already Do This

To a controls engineer, runtime sovereignty is not a new idea.

It is how industrial control has always worked.

A programmable logic controller (PLC) keeps its state in memory it owns: input images, output images, timers, counters, internal flags.

An operator at a supervisory screen can request changes: a new setpoint, a mode change, a start or stop.

But the request does not *become* the state.

The PLC program evaluates it against interlocks and permissives and decides whether to accept it.

If the operator walks away, the plant keeps running on the PLC's state.

If the screen crashes, nothing is lost.

If an auditor asks what happened at 14:32 yesterday, the historian has a record.

The human operator in that picture is the most intelligent controller in the system.

Nobody stores the plant's state in the operator's head.

Runtime sovereignty applies the same discipline to LLM-based agents.

The model is the operator: intelligent, flexible, occasionally wrong, and not the place where state belongs.

---

## 7.5 Blackboards: Memory Made Explicit

The simplest structure for runtime-owned state is a **blackboard**: a key-value store that holds an agent's facts.

The name comes from early AI systems, in which several specialist components wrote partial results to a shared surface.

In an agentic runtime, the blackboard is simply the concrete form of \(m_t\), together with whatever estimated plant state \(\hat{x}_t\) the agent maintains.

```text
Agent.Health          = 42
Agent.CurrentTarget   = "SynapseCruiser-17"
Agent.Mode            = "Engage"
Agent.LastDamageTime  = 1281.5
Agent.IsAlerted       = true
```

A useful blackboard has three properties.

### Typed keys

Each key has a declared type.

`Agent.Health` is an integer.

`Agent.IsAlerted` is a boolean.

A program cannot write a string to a health value by accident.

In Dominatus, keys are declared as `BbKey<T>` values, so the type is checked by the compiler rather than discovered at runtime.

Typing is not bureaucracy.

It is how the runtime distinguishes "the build passed" (a boolean fact, written by the build system) from "I expect the build to pass" (a belief, which either lives under a different key or does not live in the blackboard at all).

### Scope

An agent has its own blackboard for local state.

A world, or session, has a shared blackboard for facts that several agents need.

The distinction mirrors Chapter 6's authority rule: local state has one writer, the agent; shared state needs an explicit owner or an explicit arbitration rule.

### Observability of the controller itself

A blackboard can be inspected at any time by any tool, without asking the agent.

That turns the controller's memory into something that can be watched, logged, and tested.

> **A blackboard is controller memory that the rest of the system can read.**

### In code

Oct's state-machine construct, the `flow`, separates these concerns in its syntax.

New information arrives each turn as a typed input (`accepts`), usually a record.

The flow's own memory lives in its `board`: a flow-local blackboard with a fixed, struct-like shape, declared up front.

What the controller publishes each turn is a typed `yield`.

```oct
package Fleet

record ShipObservation {
    HullPercent: Int
    TargetAlive: Bool
    TargetRange: Float<m>
}

enum ShipAction {
    FocusFire
    Retreat
    Search
}

enum ShipOutcome {
    Withdrawn
}

flow ShipController(weaponRange: Float<m>) accepts obs: ShipObservation yields ShipAction -> ShipOutcome {
    board {
        RetreatLatched: Bool
        TicksSinceContact: Int
    }

    // Each turn passes through a guard state, then yields from an action state.
    state Engage {
        when {
            case obs.HullPercent < 20 -> goto Retreat
            case obs.TargetAlive == false -> goto Search
            else -> goto Fire
        }
    }

    state Fire {
        board.TicksSinceContact = 0
        yield ShipAction.FocusFire
        goto Engage
    }

    state Retreat {
        board.RetreatLatched = true
        yield ShipAction.Retreat
        goto Retreat
    }

    state Search {
        board.TicksSinceContact = board.TicksSinceContact + 1
        when {
            case obs.TargetAlive and obs.TargetRange < weaponRange -> goto Engage
            case board.TicksSinceContact > 300 -> return ShipOutcome.Withdrawn
            else -> goto Scan
        }
    }

    state Scan {
        yield ShipAction.Search
        goto Search
    }
}
```

A host drives the controller one turn at a time:

```oct
let ship = ShipController(4000.0m)
Step(ship, ShipObservation { HullPercent: 64 TargetAlive: true TargetRange: 2500.0m })
let action = Yielded(ship)!      // ShipAction.FocusFire
let memory = BoardSnapshot(ship)! // read-only copy of the board
```

The board is the flow's blackboard.

Its fields are declared, typed, and default-initialized, and its shape cannot grow at runtime.

Only the flow's own states may write them, and the host can read a copy at any time with `BoardSnapshot`.

Everything else the flow touches is immutable.

Oct records are values: a field is never assigned in place, and changing record-shaped data means constructing a new value (`obs with { HullPercent: 50 }`).

So the observation that arrives as turn input cannot be quietly edited by the controller that reads it.

The only mutable memory a flow has is the memory it declared.

That is the split between \(m_t\) and \(o_t\), enforced by the language: observations arrive as immutable values, and controller memory lives in one declared, owned, inspectable place.

In C#, using Dominatus, the same idea is expressed with typed keys and an explicit split between agent-local and shared state:

```csharp
public static readonly BbKey<int>    CurrentTarget  = new("Ship.CurrentTarget");
public static readonly BbKey<int>    Mode           = new("Ship.Mode");
public static readonly BbKey<float>  LastDamageTime = new("Ship.LastDamageTime");

// Inside a node: ctx.Bb is this agent's blackboard,
// ctx.WorldBb is the shared world/session blackboard.
ctx.Bb.Set(CurrentTarget, targetId);
```

Neither version stores a belief as a sentence.

Each fact has a name, a type, and an owner.

---

## 7.6 Change Journals

It is useful to know not only what an agent's state *is*, but when and how it *changed*.

A runtime can attach a **change journal** to the blackboard: each write records the key, the new value, and when it happened.

In Dominatus, each agent carries a tracker wired to its blackboard's write notifications, which the persistence layer uses.

Change journals serve several purposes.

**Efficient reaction.**

A controller can re-evaluate only when the keys it depends on have changed.

This is the software equivalent of event-driven sampling: do not recompute a decision whose inputs are unchanged.

**Debugging.**

When an agent behaves strangely, the journal shows exactly which fact changed before the behavior did.

**Persistence.**

The runtime knows which state is dirty and needs saving.

**Auditing.**

For agents that act in the real world, the journal is the beginning of an audit trail.

In control terms, the change journal makes the evolution of \(m_t\) observable.

Chapter 3 introduced observability as a property of the plant: can the controller infer the plant's state from its measurements?

The same question applies to controllers themselves.

Can an engineer infer what a controller believed, and when, from what it records?

With a transcript, the answer is "only by reading everything."

With a journaled blackboard, the answer is "yes, directly."

---

## 7.7 Three Kinds of State, Made Concrete

Chapter 2 asked us to keep three things separate:

```text
actual plant state       x
observed information     o
estimated plant state    x̂
```

and, separately, the controller's own memory \(m\).

A runtime gives each of them a home.

| Concept | Where it lives in a runtime |
| ------- | --------------------------- |
| Plant state \(x_t\) | The world: the game simulation, the database, the file system, the physical machine. The runtime does not own it; it observes and affects it. |
| Observation \(o_t\) | Sensor reads, tool results, events, and messages arriving at the agent. |
| Estimated state \(\hat{x}_t\) | Blackboard entries that represent the agent's beliefs about the world, ideally with timestamps or expiry. |
| Controller state \(m_t\) | The agent's control structure (its active state or stack) plus blackboard entries for commitments, timers, and plans. |

The separation is not academic.

It is what prevents the most common failure of LLM agents: acting on a belief as though it were an observation.

When a model writes "the test suite passes" into a transcript, the statement is indistinguishable from a tool result that says the same thing.

When the runtime keeps tool results in one place and model beliefs in another, the difference is structural.

The runtime can then enforce a rule like:

> A completion report requires an observation, not an estimate.

That is the runtime-level version of Chapter 6's warning never to report an action as an effect.

---

## 7.8 Actuators: Typed Effect Boundaries

A controller influences its plant through effects.

In a runtime, every effect passes through an **actuator**.

Chapter 1 noted that "actuator" usually means a physical device: a motor, a valve, a hydraulic cylinder.

In an agentic runtime, an actuator is any boundary through which the runtime causes something outside itself to happen:

* writing a file,
* making an HTTP request,
* starting a process,
* creating a calendar event,
* sending a payment instruction,
* generating audio,
* moving a game unit,
* or calling a language model.

An actuator boundary has a specific shape.

```text
agent proposes command
        ↓
runtime evaluates policy
        ↓
handler executes command
        ↓
completion is reported back
        ↓
result enters agent state
```

Three features of this shape matter.

### Commands are typed

A command is a structured request (`SendEmail { To, Subject, Body }`), not a string of text.

The runtime can therefore inspect it, validate it, and refuse it before anything happens.

### Dispatch and completion are separate

Dispatching a command returns an identifier immediately.

The completion arrives later, as an event carrying a success or failure.

This is Chapter 2's distinction between action and effect, made structural.

The agent knows it *asked* for something.

It does not know whether the thing *happened* until a completion says so.

### In-flight effects are state

Between dispatch and completion, an effect is *in flight*.

The runtime records it.

In Dominatus, each agent keeps the set of commands it has dispatched but not yet seen completed.

That record answers questions a transcript cannot answer reliably: what is this agent waiting for, and what will happen if we restart it now?

> **An actuator turns "the agent did something" into "the agent requested X, and X completed with result Y."**

---

## 7.9 Actuation Policy: The Gate at the Boundary

Chapter 6 introduced gates that allow, deny, or require approval for an effect.

A runtime is where those gates live.

Before a command reaches its handler, the runtime evaluates a set of **actuation policies**.

In Dominatus, the actuator host evaluates registered policies in order, and the first denial wins: the command never reaches its handler, and a failed completion is reported to the agent immediately.

The design of that policy layer is worth studying, because it follows the veto-path principle from Chapter 6 exactly.

The policy layer is:

* **synchronous**: it decides now, without waiting on anything;
* **deterministic**: the same command in the same state always gets the same answer;
* **small**: a policy is a predicate or a score with a threshold;
* **handler-independent**: it does not know how the effect would be carried out;
* **model-independent**: it never calls a language model.

That last property is deliberate.

The gate that decides whether an effect may happen must be more reliable than the controller that proposed it.

If the gate were a language model, the system's safety would rest on the least predictable component in it.

A policy can still be expressive.

It can score a command using the same utility machinery the agent uses for decisions, and deny it below a threshold.

It can depend on blackboard state: an agent that has not been authorized cannot act.

It can block whole categories of command.

What it cannot do is improvise.

> **The command path may be clever. The gate must be boring.**

### In code

In Dominatus, policies are registered on the actuator host and composed from small, deterministic helpers:

```csharp
// The agent must be authorized before any command is dispatched.
host.AddPolicy(
    ActuationPolicies.When(
        Consideration.FromBool((world, agent) => agent.Bb.GetOrDefault(Authorized, false)),
        threshold: 1f,
        reason: "Agent is not authorized to act."));

// Payments are refused outright unless they pass a command-aware check.
host.AddPolicy(
    ActuationPolicies.Predicate(
        (ctx, command) => command is not SubmitPayment p || p.Amount <= PaymentLimit,
        reason: "Payment exceeds limit."));
```

The same gate written in Oct is an ordinary fallible function, which makes the "first denial wins" rule visible as plain control flow:

```oct
record PaymentCommand {
    PayeeId: Int
    AmountCents: Int
    InvoiceApproved: Bool
}

fn IsAllowedPayee(allowed: Int[], payee: Int) -> Bool {
    for i in 0..Len(allowed) {
        if allowed[i] == payee {
            return true
        }
    }
    return false
}

fn GatePayment(cmd: PaymentCommand, allowedPayees: Int[], limitCents: Int) -> PaymentCommand ! Error {
    if cmd.InvoiceApproved == false {
        return error("invoice not approved")
    }
    if cmd.AmountCents > limitCents {
        return error("payment exceeds limit")
    }
    if IsAllowedPayee(allowedPayees, cmd.PayeeId) == false {
        return error("payee not on allow-list")
    }
    return cmd
}
```

Neither gate calls a model.

Neither gate needs one.

---

## 7.10 Proposals and Commitments

Runtime sovereignty draws a line between two verbs.

A controller may **propose** a change.

Only the runtime **commits** it.

For deterministic controllers, the line is often invisible: the runtime commits nearly everything a state machine proposes, because the state machine was written to propose only legal things.

For language models, the line is essential.

A model asked to resolve a conversation between two game characters might return:

```text
dialogue: "You're late again." / "The cart broke. Again."
tone: irritated, affectionate
relationship_delta: -0.05
memory_summary: Theo was late; Maya teased him about the cart.
```

That is a proposal.

The runtime then checks it:

* Is the relationship delta within the permitted range?
* Are the fields present and of the right type?
* Does the summary refer only to characters who were present?

Only then is the delta applied to the blackboard and the summary stored.

Validation of a proposal is ordinary, deterministic code. In Oct:

```oct
record SceneProposal {
    SpeakerA: Int
    SpeakerB: Int
    RelationshipDelta: Float
    MemorySummary: String
}

fn ValidateScene(p: SceneProposal, presentA: Int, presentB: Int) -> SceneProposal ! Error {
    if p.SpeakerA != presentA or p.SpeakerB != presentB {
        return error("scene refers to characters who were not present")
    }
    if p.RelationshipDelta < -0.1 or p.RelationshipDelta > 0.1 {
        return error("relationship change outside permitted range")
    }
    return p
}
```

A proposal that fails validation is not partially applied.

It is rejected, recorded, and the scene falls back to a default outcome.

The TinyTown sample in Dominatus describes this division of labor in one line: the model may narrate consequences; the engine commits state.

The same pattern applies everywhere a model's output touches state.

A model may propose a diagnosis; the runtime records it as a hypothesis, not a fact.

A model may propose a file edit; the runtime applies it in a working copy, and the build system reports whether it compiles.

A model may propose an email; the runtime requires approval before it is sent.

This is not distrust of the model.

It is the same separation of deciding from committing that Chapter 6 recommended for any controller whose decisions are flexible and occasionally wrong.

---

## 7.11 Events and Mailboxes

Agents need to communicate: with each other, with the world, and with their own future selves.

In a runtime, communication is carried by **events** and **messages**.

An event is a typed notification that something happened:

```text
ActuationCompleted { Id = 4471, Success = true }
DamageTaken        { Amount = 12, Source = "NeedleDrone-42" }
FocusOrder         { Target = "SynapseCruiser-17", ValidWhile = ... }
```

A mailbox is a queue of messages addressed to an agent.

In control terms, messages between agents are the setpoints and status signals of Chapter 6.

A squad coordinator's focus order is a message.

A ship's refusal is a message.

A completion report is an event.

Making them typed and queued, rather than free text in a shared transcript, gives the hierarchy its contracts in concrete form.

A message has a sender, a recipient, a type, and a time.

It can be validated on arrival.

It can be delivered at a defined point in the runtime's cycle.

It can be recorded and replayed.

---

## 7.12 The Tick

A runtime needs a notion of time.

For deterministic agent runtimes, the most useful notion is the **tick**: a discrete step in which the runtime advances its clock, delivers pending completions and messages, and lets each agent decide.

```text
tick n:
    advance clock
    deliver completed effects
    deliver messages
    for each agent, in a defined order:
        observe
        decide
        propose effects
    resolve effects that complete within the tick
```

The tick is the agentic counterpart of the sample period from Chapter 3.

It defines when observations are taken and when decisions are made.

It also defines *order*.

If two agents act in the same tick, which goes first?

If a message and a completion arrive together, which is delivered first?

In a well-built runtime, the answers are fixed.

That fixed ordering is what makes the next property possible.

---

## 7.13 Determinism as a Control Property

A controller is **deterministic** if the same inputs, in the same state, always produce the same outputs.

For a runtime, determinism means more: the same initial state and the same sequence of external inputs always produce the same sequence of internal states and effects.

Control engineers rarely discuss determinism explicitly, because physical controllers mostly have it for free.

A PID loop computes the same arithmetic every time.

Software controllers do not get it for free.

Common sources of nondeterminism include:

* reading the wall clock,
* thread scheduling,
* iteration order of hash-based collections,
* uninitialized or shared mutable state,
* random number generators without fixed seeds,
* floating-point differences across platforms,
* network calls,
* and, most significantly for this book, language-model calls.

Why care?

Because determinism is what makes a controller **testable**.

If a behavior cannot be reproduced, it cannot be debugged.

If it cannot be debugged, it cannot be fixed with confidence.

If a fix cannot be checked against the original failure, the engineer is guessing.

Determinism is also what makes **verification by comparison** possible.

The Dominatus RTS benchmark, for instance, reports a deterministic hash of its final state, so that a run interrupted by a checkpoint and resumed can be checked against an uninterrupted run, and so that a parallel decision mode can be checked against the sequential one.

Without determinism, "the optimization did not change behavior" is a hope.

With determinism, it is a comparison of two numbers.

> **Determinism turns "it seems to work" into "it produces the same result."**

---

## 7.14 Quarantining Nondeterminism

A real agent system cannot be fully deterministic.

It reads real sensors.

It calls real services.

It consults language models.

The aim is not to eliminate nondeterminism, but to **confine it to the boundary**.

The rule is simple:

> **Everything nondeterministic enters the runtime as a recorded input.**

The wall clock is read once per tick and recorded as the tick's time.

A service response arrives as a completion event, and the event is recorded.

A model's output arrives as a completion event, and the event is recorded.

Inside the runtime, everything that happens is a deterministic function of the recorded inputs.

This is a familiar idea in other fields.

Event-sourced databases store the inputs and derive the state.

Deterministic lockstep networking in games sends inputs, not states, because every machine computes the same result from the same inputs.

Flight data recorders store sensor inputs so that the flight can be reconstructed.

An agentic runtime applies the same idea to agents.

---

## 7.15 Replay and Cassettes

Once every nondeterministic input is recorded, the runtime can **replay** a run: feed it the same recorded inputs, and it will reproduce the same sequence of states and decisions.

For language-model calls, the recorded input is sometimes called a **cassette**: the model's response to a particular call, stored so that the call can be replayed without contacting the model again.

Dominatus uses cassettes for its LLM calls, including model-scored decisions.

Replay gives an agent system capabilities that transcript-based systems struggle to provide:

**Exact reproduction of failures.**

A bug that occurred once, in production, involving a model's unusual answer, can be replayed in a test as many times as needed.

**Regression testing of controllers.**

Change the deterministic parts of the controller, replay the recorded inputs, and compare.

**Cheap testing.**

Replayed model calls cost nothing and take no time.

**Controlled experiments.**

Replay everything except one model call, substitute a new model's answer, and observe exactly what changes downstream.

That last capability deserves emphasis.

It is the agentic equivalent of a controlled experiment in a laboratory: hold everything constant except the variable under study.

Without runtime sovereignty and recorded boundaries, it is very difficult to do.

---

## 7.16 Persistence: Save Control State, Not Execution Internals

An agent that runs for a long time must be able to stop and resume: across a restart, a deployment, a crash, or a game's save and load.

What should be saved?

The tempting answer is "everything": capture the entire running program and restore it later.

That is fragile.

The internals of a running program (call stacks, iterator positions, closures, local variables) are artifacts of how the code was written today.

Change the code, and yesterday's saved internals may no longer mean anything.

The more robust answer is to save **control state**: the information a controller needs to continue, expressed in the controller's own terms.

For a hierarchical state machine, that means:

* which states are active, from the root to the current leaf;
* the contents of the blackboards;
* which events have already been consumed;
* which effects are in flight.

On restore, the runtime re-enters the saved states and lets them start fresh, reading their situation from the restored blackboard.

This is exactly how Dominatus checkpoints work: the checkpoint records the active state path, the blackboards, and event cursors, and restoring re-enters those states with fresh step logic rather than attempting to resume a suspended function in the middle.

The Dominatus documentation puts the idea memorably: save the spellbook, not the compiler's private iterator guts.

Oct reaches the same design from the language side.

An Oct flow's checkpoint contains its named state, construction values, board, resume slot, and the commitment of each `when policy` decision site.

It does not contain local variables, and the language enforces this: a state's locals do not survive a `yield`, so anything that must outlive a turn has to be written to the board or carried in construction state.

Checkpoints are taken only at turn boundaries, and the language's test fixtures check that continuing a machine in memory and restoring it from a checkpoint produce the same result for the deterministic, effect-free subset.

This design has a useful side effect.

It creates pressure to keep all important state in the blackboard, where it is typed, visible, journaled, and saved, rather than hidden in local variables where it would be lost on restore.

The persistence requirement thus enforces runtime sovereignty.

> **If it matters after a restart, it belongs in explicit state.**

---

## 7.17 Checkpoint at Boundaries

When can a checkpoint be taken safely?

Not in the middle of a decision.

Not while half of an agent's effects have been applied.

Not while a message is half-delivered.

Checkpoints should be taken at **boundaries**: points at which the runtime's state is consistent.

For a tick-based runtime, the natural boundary is the end of a tick:

* all decisions for the tick are complete,
* all effects resolved within the tick have been applied,
* all messages for the tick have been delivered,
* and no partial mutation is in progress.

A control engineer will recognize this as the same reason sampled-data systems update outputs at defined instants: consistency at known points in time is far easier to reason about than consistency at arbitrary moments.

---

## 7.18 Effects That Cross a Restart

One problem remains.

Some effects take longer than a tick.

A payment is submitted, and confirmation arrives seconds later.

A long-running process is started, and completes minutes later.

A request to an external service times out, and might or might not have been carried out.

Suppose the runtime checkpoints while such an effect is in flight, and later restores.

What should happen to the effect?

If the runtime simply re-runs the agent's logic, the agent may issue the command again.

For many effects, that is harmless.

For a payment, it is a double charge.

The solution has two parts.

### Stable operation identity

Each effect is issued from a named **operation site**, and the runtime records, durably, that the operation at that site has been dispatched along with its pending identifier.

On restore, the agent's logic re-enters, observes that the operation has already started, and waits for the existing completion instead of dispatching a new command.

Dominatus provides exactly this mechanism: an operation site has an explicit, stable identifier, its pending dispatch survives checkpoint and restore, and the restored agent does not redispatch.

### Idempotency at the effect boundary

The external system is given an idempotency key, so that even if the same request does arrive twice, it is carried out once.

Payment providers support this for exactly this reason.

Together, these make an important guarantee possible:

> **An effect is carried out at most once, even across a restart.**

This is a control property in the fullest sense.

It is about whether the controller's actions on the plant match its intentions, under disturbance.

A crash is simply a disturbance to the controller itself.

---

## 7.19 Inspectability

Throughout this book, one question has recurred:

> Can the controller's behavior be inspected and reproduced?

Runtime sovereignty is what makes the answer yes.

Because state is explicit, a tool can display it.

Because effects pass through actuators, a tool can list them.

Because policies are deterministic, a tool can explain a denial.

Because inputs are recorded, a tool can replay a run.

A runtime can therefore expose read-only views of its agents: their active states, their blackboards, their in-flight effects, their recent events.

Dominatus provides such inspection endpoints for building custom dashboards.

For a game developer, this is a debug overlay.

For an operations engineer, it is a monitoring dashboard.

For an auditor, it is evidence.

For an engineer reviewing an AI agent's behavior, it is the difference between reading the agent's account of what it did and seeing what it did.

> **A controller you cannot inspect is a controller you cannot debug, and a controller you cannot debug is one you should not trust with authority.**

---

## 7.20 The Runtime as an Operating System for Agents

The pieces described in this chapter have a familiar shape.

| Operating system | Agentic runtime |
| ---------------- | --------------- |
| Process | Agent |
| Process memory | Blackboard |
| Shared memory | World blackboard |
| System call | Actuator command |
| Permission check | Actuation policy |
| Inter-process communication | Messages and mailboxes |
| Scheduler | Tick and agent ordering |
| Hibernation and resume | Checkpoint and restore |
| Kernel log | Change journal and trace |

The analogy is not perfect, but it is instructive.

Operating systems exist because programs that share a machine need a neutral party that owns the hardware, enforces permissions, schedules work, and keeps programs from corrupting one another.

Agents that share a world need the same.

The prompt-chain approach to agents resembles running every program in the same address space with no kernel, and asking one particularly clever program to keep track of everything.

That arrangement works for a demonstration.

It does not scale to many agents, long runs, real effects, or adversarial input.

---

## 7.21 What the Model Is Left Holding

Under runtime sovereignty, the language model holds nothing durable.

Each time it is consulted, it receives an explicit projection of the relevant state: a context packet assembled by the runtime.

It returns a bounded proposal.

The runtime validates the proposal, records it, and decides what to commit.

Then the model is done.

This can sound like a demotion.

In practice it is liberating, for the system and arguably for the model.

**The model can be swapped.**

Nothing about the agent's identity or memory is tied to a particular model.

Changing providers is a configuration change, not a migration.

**Models can run in parallel.**

Because each call is independent, many calls can be made at once without contaminating each other's state.

**Calls can be replayed.**

Recorded responses make every model call reproducible.

**Context is deliberate.**

The runtime decides what the model sees, instead of the model seeing an ever-growing accumulation of everything that happened.

A model consulted this way is closer to what a language model actually is.

Chapter 11 will develop this point: today's large language models are, at the level of their weights, stateless between calls.

They do not learn from one call to the next.

A transcript-based design hides that fact by feeding the model its own history and hoping it behaves as though it remembers.

Runtime sovereignty works *with* the fact instead.

The state that the model does not keep is kept, explicitly, by something designed to keep it.

---

## 7.22 Objections

Three objections are common.

### "Language models need rich context to work well."

They do.

Runtime sovereignty does not starve the model of context; it makes context a designed projection rather than an accident of history.

A context packet can be as rich as the task requires: the relevant blackboard facts, recent events, relevant documents, prior conclusions.

What changes is that the runtime chooses it, and can explain what was included and why.

### "Isn't this just a framework?"

It is an allocation of authority.

A framework can implement it or violate it.

The principle is independent of any library: who holds the authoritative state, who may change it, and through which boundary effects pass.

### "Doesn't this sacrifice the flexibility that makes LLM agents useful?"

The model's flexibility is in what it can *propose*: plans, diagnoses, code, dialogue, judgments.

Runtime sovereignty does not limit proposals.

It limits *commitment*, which is exactly where flexibility becomes risk.

In practice, it also limits how often the model is consulted, and that is the subject of the next chapter.

---

## 7.23 Worked Example: A Conversation in a Town Simulation

The TinyTown sample in Dominatus is a small life simulation in which several townies go about their day.

The sample's own summary of its design is: *LLMs are actors. Utility AI is the director.*

Each townie is a runtime-owned agent.

Its stable identity (name, job, traits, schedule) is ordinary data.

Its mutable needs (hunger, energy, social, fun, hygiene) live in its blackboard as numbers between zero and one.

Every tick, a utility decision chooses among actions such as eating, sleeping, working, visiting a friend, or chatting.

No model is consulted to decide that a hungry townie should eat.

Hunger is state.

Eating is utility.

When the utility decision selects a chat between two townies, the runtime casts a language model into the role of narrator for that scene.

The runtime assembles the context: who is present, their traits, their relationship, recent shared events.

The model proposes a structured outcome: the dialogue, its tone, a change in relationship, and a short memory of what happened.

The runtime validates the outcome, applies the bounded relationship change, stores the memory in each townie's blackboard, and records the model's response so that the scene can be replayed.

Then the simulation continues, with no model in the loop, until the next scene that needs one.

Apply this chapter's vocabulary:

* **Where does each townie live?** In the runtime: its state machine and its blackboard.
* **What does the model hold?** Nothing durable. It performs one scene and returns a proposal.
* **Who commits?** The runtime, after validation.
* **Can the run be reproduced?** Yes; the model's response is recorded.
* **Can it be saved and resumed?** Yes; the active states and blackboards are the checkpoint.

---

## 7.24 Worked Example: An Agent That Spends Money

Now consider an agent that pays invoices.

The plant is a set of financial accounts and a payment provider.

The stakes are real, and mistakes are expensive.

Under runtime sovereignty:

**State.**

Each invoice's status (received, validated, approved, submitted, confirmed, failed) is a typed blackboard fact, not a sentence in a transcript.

**Judgment.**

A language model may be consulted to interpret an unusual invoice: is this line item consistent with the contract?

Its answer is a proposal, recorded as an assessment, not as approval.

**Policy.**

Deterministic actuation policies check every payment command before dispatch: the payee must be on an allow-list, the amount must be within limits, the invoice must be in the approved state.

**Approval.**

Payments above a threshold require a human approval event before the gate will allow them.

The human, who is accountable, holds commit authority, as Chapter 6 recommended.

**Idempotency.**

Each payment is issued from a stable operation site and carries an idempotency key.

If the runtime restarts while a payment is in flight, the restored agent waits for the existing confirmation instead of paying again.

**Completion.**

The provider's confirmation arrives as an event.

Only then does the invoice's status become *confirmed*.

The agent never reports a payment as made because it *sent* one.

**Audit.**

The change journal, the recorded model assessments, the policy decisions, and the approval events together form a complete account of why each payment happened.

Compare the transcript approach, in which a model reads invoices, decides, calls a payment tool, and summarizes what it did.

Each step may work.

But the authoritative record of what happened is the model's own summary, the gate is whatever the tool happens to check, and a restart in the middle of a payment leaves the question "did we pay?" to be answered by reading the transcript and hoping.

---

## 7.25 Summary

This chapter asked where the state of an agent lives.

### The transcript is a record, not a state

It grows without bound, has no types, mixes observation with belief, cannot be queried or partially restored, and has no single owner.

### Runtime sovereignty

The authoritative state of every agent lives in the runtime, explicit, typed, and inspectable.

The runtime owns identity, memory, legality, effects, and replay.

Models read projections and propose changes.

### The machinery

* **Blackboards** make controller memory explicit, typed, scoped, and readable.
* **Change journals** make the evolution of controller state observable.
* **Actuators** make effects typed, and separate dispatch from completion.
* **Actuation policies** gate effects with small, deterministic, model-free rules.
* **Proposals and commitments** keep flexible controllers away from direct authority over state.
* **Events and mailboxes** carry setpoints and status between agents as typed messages.
* **The tick** fixes time and order.

### The properties

* **Determinism**, with nondeterminism confined to recorded boundary inputs.
* **Replay**, including recorded model responses.
* **Persistence** of control state rather than execution internals.
* **At-most-once effects** across restarts, through stable operation identity and idempotency.
* **Inspectability**, which is the precondition for trust.

The model, in this design, holds nothing durable.

It is consulted, it proposes, and its proposals are checked.

That is not a limitation imposed on language models.

It is an architecture that matches what they are.

---

## 7.26 Where We Go Next

This chapter established where a language model sits in an agentic system: at the boundary, as a consulted policy whose proposals the runtime validates.

It did not establish *how often* it should be consulted.

A runtime can be perfectly sovereign and still consult a model on every tick.

It would then have all the safety of this chapter's machinery, and none of the economy.

The next chapter asks what a decision costs.

It develops a cost model for policies (latency, compute, variance, and price) and uses it to answer a question that has been implicit since Chapter 1:

> When is the most intelligent controller available the wrong one to use?
