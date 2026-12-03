# Chapter 6 — Hierarchical Agentic Control: Authority, Arbitration, Contracts, and Timescale

Chapter 5 showed that controllers compose.

A discrete controller can select a continuous controller.

A continuous measurement can trigger a discrete transition.

A slow controller can set objectives for a fast one.

A whole closed-loop subsystem can be treated as part of the plant by the layer above it.

That is enough to build a hierarchy.

It is not enough to build a hierarchy that works.

A pile of individually reasonable controllers can still:

* fight over the same actuator,
* issue contradictory commands,
* ignore each other's failures,
* react on incompatible timescales,
* act on commands that are no longer valid,
* or leave a dangerous effect with nobody responsible for it.

This chapter is about the rules that turn a collection of controllers into an architecture.

There are four of them:

1. **Authority** — who is allowed to change what.
2. **Arbitration** — what happens when more than one controller wants to act.
3. **Contracts** — what each controller promises to the layers around it.
4. **Timescale** — how fast each layer may act, and what that implies about where it belongs.

None of these ideas is new.

Mechanical engineers know them as cascade control, supervisory control, and interlocks.

Computer scientists know them as ownership, locking, scheduling, interfaces, and timeouts.

The contribution of this chapter is to state them once, in the agentic vocabulary, so that the same rules can be applied to a motor drive, a game AI, a software service, and an LLM-based agent.

---

## 6.1 From Composition to Architecture

A composition says which controllers exist and how they are connected.

An architecture also says how they are allowed to interact.

Consider a mobile robot with three controllers:

```text
Mission controller      → decides where to go
Obstacle avoidance      → keeps the robot from hitting things
Velocity controller     → regulates wheel speed
```

As a composition, this is clear.

As an architecture, it is not yet defined.

Questions remain:

* Can the mission controller command wheel speed directly?
* If obstacle avoidance and the mission controller disagree, who wins?
* If the velocity controller saturates, who finds out?
* How long is a mission command valid?
* What happens if the mission controller stops responding?

Every real system answers these questions.

The only choice is whether the answers are designed or accidental.

> **An architecture is a composition plus explicit rules for authority, arbitration, contracts, and timescale.**

---

## 6.2 Authority: Who May Change What

The first rule is authority.

In Chapter 2, a controller produced actions that became effects on a plant.

In a hierarchy, there are many controllers and many possible effects.

So we need to know which controller is permitted to produce which effects.

We will call each distinct thing a controller can change an **effect channel**.

Examples:

* motor current,
* wheel velocity setpoint,
* a game unit's movement order,
* a database table,
* a file in a repository,
* an outgoing email,
* a configuration value,
* another controller's objective.

The **authority** of a controller \(i\) is the set of effect channels it may write:

$$
A_i \subseteq \mathcal{E}
$$

where \(\mathcal{E}\) is the set of all effect channels in the system.

In plain language:

> Authority is the list of things a controller is allowed to change.

This sounds bureaucratic.

It is actually the foundation of everything else in this chapter.

Arbitration only exists because authority overlaps.

Contracts only matter because authority is delegated.

Safety only works because some authority is reserved.

---

## 6.3 The Single-Writer Principle

The simplest well-behaved hierarchy obeys one rule:

> **Each effect channel has exactly one writer at a time.**

Formally, for any two distinct controllers \(i\) and \(j\) active at the same time:

$$
A_i \cap A_j = \emptyset
$$

When this holds, no two controllers can ever issue conflicting commands to the same channel.

Conflicts can still exist at the level of objectives, but they surface as a disagreement between a parent and a child, not as two controllers silently overwriting each other.

Mechanical engineers apply this rule without thinking about it.

A motor drive has one current controller.

Nobody connects two PID loops to the same motor winding and hopes for the best.

Software engineers apply it too, under different names:

* a single owner for a mutable object,
* a single writer for a log,
* a single leader in a replicated system,
* a mutex around shared state.

Agent systems frequently violate it.

Two agents edit the same file.

Two automation rules both respond to the same alert.

A planner and a reflex controller both issue movement commands.

An LLM agent and a human operator both change the same configuration.

When the single-writer principle is violated, the effect channel receives whichever command arrived last.

That is not arbitration.

That is a race.

---

## 6.4 Delegation

If every channel has one writer, how does a high-level controller influence low-level effects?

By **delegation**.

The mission controller does not write wheel velocity.

It writes the objective of the controller that does.

```text
Mission controller
    writes: navigation goal

Navigation controller
    writes: velocity setpoint

Velocity controller
    writes: motor current
```

Each layer owns one channel.

Each layer influences the layer below by writing that layer's objective, not its outputs.

In the notation of Chapter 2, a parent writes the child's reference:

$$
r^{\text{child}}_t = a^{\text{parent}}_t
$$

In plain language:

> A parent controls a child by telling it what to want, not by doing its job.

This is the formal version of a principle from Chapter 5: do not micromanage lower layers.

Delegation preserves the single-writer principle all the way down.

It also preserves something more important: each controller remains responsible for its own channel, so when that channel misbehaves, there is exactly one place to look.

---

## 6.5 When Authority Must Overlap

Some channels cannot have only one writer.

A robot's motion must respond both to the mission and to obstacles.

A game unit's movement must respond both to a player's order and to incoming fire.

A software service must respond both to a scaling policy and to an emergency shutdown.

In these cases, several controllers legitimately have an opinion about the same channel.

Something must decide which opinion becomes the effect.

That something is **arbitration**.

> **Arbitration is the rule that resolves overlapping authority into a single effect.**

Arbitration is itself a controller.

It observes the candidate commands and selects, combines, or vetoes them.

Like any controller, it can be well designed or badly designed.

---

## 6.6 Three Forms of Arbitration

Most arbitration schemes fall into three families.

### Priority

Each controller has a fixed rank.

The highest-ranked controller with an active command wins.

```text
EmergencyStop    priority 100
ObstacleAvoid    priority  50
Navigation       priority  10
```

Priority is simple, fast, deterministic, and easy to verify.

It is the right default for safety.

Its weakness is rigidity: a low-priority controller with a very good reason cannot win.

### Selection by utility

Each candidate command is scored, and the best score wins.

$$
a_t = \arg\max_{a \in C_t} U(a, o_t, m_t)
$$

where \(C_t\) is the set of candidate commands.

This is the utility control of Chapter 4, applied to arbitration instead of behavior selection.

It is more flexible than priority.

It inherits all of utility control's problems: chatter, tuning, and the need for hysteresis.

### Blending

Candidate commands are combined into one.

$$
a_t = \sum_i w_i \, a^{(i)}_t
$$

where the weights \(w_i\) express how much each controller contributes.

A classic example is steering: one controller pulls toward the goal, another pushes away from obstacles, and the resulting heading is their weighted sum.

Blending produces smooth behavior and lets several concerns act at once.

It also has a serious restriction, which deserves its own section.

---

## 6.7 Blending Works for Quantities, Not for Modes

Blending only makes sense when the average of two commands is itself a meaningful command.

For continuous quantities, it usually is.

The average of two headings is a heading.

The average of two velocities is a velocity.

The average of two torques is a torque.

For discrete modes, it almost never is.

What is the average of `Attack` and `Flee`?

What is halfway between `Commit transaction` and `Roll back`?

What is 60% `Send email` and 40% `Do not send email`?

There is no such command.

A blended discrete decision is not a compromise.

It is nonsense, usually realized as whatever the implementation happens to do with an ambiguous input.

This gives a rule that follows directly from the continuous/discrete distinction of Chapters 3 and 4:

> **Blend continuous commands. Select discrete commands.**

Hybrid systems need both.

A game unit might *select* a mode (`Engage`, `Retreat`, `Escort`) and, within that mode, *blend* steering forces for movement.

A robot might *select* whether to dock or explore, and *blend* path-following with obstacle repulsion while moving.

Confusing the two is one of the most common sources of strange behavior in hybrid controllers.

---

## 6.8 Preemption

Priority arbitration has a subtle problem.

When a high-priority controller takes over, what happens to the controller it replaced?

Suppose a patrol controller is halfway through a route.

An obstacle appears.

Obstacle avoidance takes over.

When the obstacle is cleared, there are two possibilities.

The patrol starts over.

Or the patrol resumes where it left off.

The second is almost always what we want.

That requires **preemption with resumption**: the interrupted controller is suspended, not destroyed.

Chapter 4 already introduced the structure that does this.

It is the stack.

```text
[Patrol]
    ↓ obstacle detected
[Patrol, AvoidObstacle]
    ↓ obstacle cleared
[Patrol]
```

The interrupted context is preserved because it was never discarded; it was simply covered.

This is why stack-structured control is more than an implementation convenience.

It is the natural representation of preemptive authority.

> **Preemption without resumption loses work. Preemption with resumption is a stack.**

---

## 6.9 Veto Authority

Not every controller needs to command.

Some only need to forbid.

A **veto** is authority to block an effect without proposing an alternative.

Examples:

* a hardware interlock that cuts power when a guard door opens,
* a speed limiter that caps a velocity command,
* a database constraint that rejects an invalid write,
* a permission check that denies a file deletion,
* an approval requirement on sending money.

Veto authority is valuable because it is much easier to verify than command authority.

A veto controller does not need to know what the right action is.

It only needs to recognize a wrong one.

This asymmetry is the basis of most safety architecture.

The controller that decides what to do can be complex, adaptive, and difficult to analyze.

The controller that decides what must never happen can be small, fixed, and inspectable.

> **Put intelligence in the command path. Put simplicity in the veto path.**

---

## 6.10 Gates: Allow, Deny, Require Approval

A veto is binary.

Many real systems need a third answer.

An **actuation gate** sits between a controller's proposed action and the plant, and answers one of three ways:

```text
proposed effect
      ↓
   gate
  ├── allow            → effect is applied
  ├── deny             → effect is rejected, controller is told why
  └── require approval → effect waits for a higher authority
```

The third option is important.

It converts an effect into an escalation.

The controller may *propose* sending an email.

It may not *send* one until a human approves.

The controller may *propose* deleting a directory.

It may not *delete* it until the request is confirmed.

This pattern appears in industrial control as permissives and interlocks, in operating systems as privilege checks, and in agent runtimes as approval-required actuators.

In every case, it separates two things that naive designs merge:

* the authority to **decide** an effect,
* the authority to **commit** it.

Separating them makes it safe to give a controller broad decision authority while keeping commit authority narrow.

That separation will matter a great deal in later chapters, because it is exactly how an expensive, flexible, occasionally wrong controller such as an LLM can be given meaningful responsibility without being given unbounded power.

---

## 6.11 Objectives Flow Down, Status Flows Up

In a well-formed hierarchy, information moves in two directions.

**Downward:** objectives, setpoints, constraints, modes.

**Upward:** status, completion, failure, measurements, refusals.

```text
          ┌──────────────┐
          │   Layer N    │
          └──────────────┘
      objectives ↓   ↑ status
          ┌──────────────┐
          │  Layer N-1   │
          └──────────────┘
      objectives ↓   ↑ status
          ┌──────────────┐
          │  Layer N-2   │
          └──────────────┘
```

Each layer is a controller whose plant includes the layer below.

The downward signal is its action.

The upward signal is its observation.

This is just the minimal agentic controller applied recursively:

$$
r^{(k-1)}_t = a^{(k)}_t
$$

$$
o^{(k)}_t = H^{(k)}\big(\text{status}^{(k-1)}_t, \ldots\big)
$$

In plain language:

> What a parent does is the child's objective. What a child reports is part of the parent's observation.

A hierarchy that sends objectives down but no status up is an open-loop hierarchy.

It will work until something goes wrong, and then nobody above the failure will know.

---

## 6.12 Controller Contracts

A parent should not need to know how a child works.

It should only need to know what the child promises.

That promise is a **controller contract**.

Section 5.23 listed what a contract may specify: inputs, outputs, operating range, timing, guarantees, and failure modes.

We can now organize those items around the questions a parent actually asks, and add the parts that hierarchies need most: what the child will refuse, and how long its commands remain valid.

A controller contract has five parts:

$$
\mathcal{C} = (\text{Pre},\ \text{Accept},\ \text{Guarantee},\ \text{Report},\ \text{Timescale})
$$

### Preconditions

What must be true for the controller to operate correctly.

```text
sensor calibrated
battery above 10%
target reachable on the known map
```

### Accepted commands

The objectives the controller will take, and their valid ranges.

```text
velocity setpoint in [0, 1.5] m/s
goal position inside the operating area
```

### Guarantees

What the controller promises while its preconditions hold.

```text
track the setpoint within 5% after 200 ms
never exceed the commanded speed limit
never enter a keep-out zone
```

### Reports

What the controller tells its parent, and when.

```text
progress every second
completion when the goal is reached
failure with a reason code
refusal if the command is outside the accepted range
```

### Timescale

How fast the controller responds and how long its commands remain valid.

```text
update rate 100 Hz
settling time under 300 ms
a setpoint not refreshed for 500 ms expires
```

A contract is useful because it hides the implementation.

The parent does not care whether the child is a PID loop, a state machine, a utility system, or an LLM.

It cares whether the child keeps its promises.

> **A contract lets a controller be trusted without being understood.**

---

## 6.13 Refusal Is a Feature

One part of a contract is easy to neglect: the right to refuse.

A controller that accepts every command must do *something* with commands it cannot fulfil.

Usually, it does something bad:

* it saturates silently,
* it clamps the command without saying so,
* it attempts the impossible and fails slowly,
* or it reports success because it technically executed the request.

A controller that can **refuse** converts all of these into an explicit signal.

```text
Parent:   go to (40, 12)
Child:    refused — target outside mapped area
```

Refusal is not insubordination.

It is honest status.

The parent learns immediately that its objective cannot be delegated as stated, and can choose another objective, another child, or escalate.

---

## 6.14 Completion, Failure, Refusal, and Timeout

A child can end a delegated task in four ways, and they must not be confused.

| Signal | Meaning | Typical parent response |
| ------ | ------- | ----------------------- |
| **Completion** | The objective was achieved. | Issue the next objective. |
| **Failure** | The child tried and could not achieve it. | Retry, replan, or escalate. |
| **Refusal** | The child would not attempt it. | Change the objective or delegate elsewhere. |
| **Timeout** | The child said nothing within its contract. | Assume the worst; take back authority. |

The distinctions matter because the right response to each is different.

Retrying a refusal is pointless: nothing has changed.

Treating a timeout as a failure assumes the child knows it failed, which it may not.

Treating a failure as completion is the most dangerous mistake of all, and also one of the most common, because many systems report "the command ran" when the parent needed to know "the objective was achieved."

That last distinction is the same one Chapter 2 drew between an **action** and an **effect**.

A controller that reports actions as if they were effects is lying to its parent, even when every individual statement it makes is true.

---

## 6.15 Timeouts Are Contract Terms

A timeout is easy to treat as an implementation detail.

It is not.

A timeout is the parent's statement of how long it is willing to remain ignorant.

Every delegation without a timeout is an unbounded wait.

Unbounded waits are how hierarchies deadlock.

So every delegated objective should carry, explicitly or by contract, a deadline:

```text
objective: reach loading dock
deadline:  90 s
on timeout: stop, report position, escalate
```

When the deadline passes, the parent reclaims authority.

That is the hierarchical version of a watchdog timer.

> **Delegate with a deadline, or you have not delegated. You have abandoned.**

---

## 6.16 Timescale Separation, Quantified

Chapter 5 argued that layers in a hierarchy should operate at different timescales.

We can now be more precise.

Consider two nested controllers: an outer controller that sets the objective of an inner controller.

Let \(T_{\text{in}}\) be the inner loop's response time, roughly its settling time.

Let \(T_{\text{out}}\) be the outer loop's update period.

The hierarchy behaves well when:

$$
T_{\text{out}} \gg T_{\text{in}}
$$

Rules of thumb in cascade control call for the inner loop to be several times faster than the outer loop, commonly quoted as somewhere between three and ten times:

$$
\frac{T_{\text{out}}}{T_{\text{in}}} \gtrsim 3\text{–}10
$$

The exact number depends on the system and the required margins; the point is the order of magnitude, not the constant.

The reason for the rule is intuitive.

If the outer loop changes its objective before the inner loop has settled, the outer loop is observing a system in transition and reacting to it.

It will mistake the inner loop's transient response for the plant's true behavior.

The two loops then interact, and the combination can oscillate even when each loop is stable on its own.

This is one concrete instance of the warning from Chapter 5: stability does not automatically compose.

With adequate separation, the outer loop sees the inner loop as a fast, nearly ideal actuator.

It can then be designed as if the inner loop simply did what it was told.

> **Timescale separation is what allows a layer to treat the layer below as an ideal actuator.**

---

## 6.17 Cascade Control: The Classical Case

Mechanical and process engineers have used this structure for a long time under the name **cascade control**.

A typical motor drive looks like:

```text
Position loop    (slowest)
    ↓ velocity setpoint
Velocity loop
    ↓ current setpoint
Current loop     (fastest)
    ↓
Motor
```

Each loop is tuned from the inside out.

The current loop is tuned first, because it must be the fastest.

The velocity loop is then tuned while treating the current loop as nearly ideal.

The position loop is tuned last.

This is the same discipline that agentic hierarchies need, only stated in a field where it was learned the hard way.

The lessons carry over directly:

* inner loops must be faster than outer loops,
* each loop should be stable on its own before it is nested,
* outer loops should command through inner loops, never around them,
* saturation in an inner loop must be visible to the outer loop.

The last point is the source of a classical failure.

If the current loop saturates and the velocity loop does not know, the velocity loop's integrator continues to accumulate error.

When the saturation ends, the stored error is released as a large overshoot.

That is integrator windup, from Chapter 3, now caused by a contract that failed to report.

---

## 6.18 Multi-Rate Systems and Stale Commands

In a hierarchy, each layer updates at its own rate.

So a fast inner controller spends most of its time executing a command that was issued some time ago.

Digital control systems handle this with **sample-and-hold**: a command remains in effect until it is replaced.

That works only as long as the command is still valid.

Commands go stale.

A movement order issued against a target that has since moved.

A scaling decision issued against load that has since changed.

A plan issued against a codebase that has since been edited.

A stale command is particularly dangerous because the inner controller may execute it perfectly.

It has no way to know that the reason for the command no longer holds.

There are three common defenses:

**Expiry.**

A command carries a validity period, after which the inner controller reverts to a safe default.

**Heartbeat.**

The outer controller must refresh its command periodically; absence of refresh is treated as loss of authority.

**Validity guards.**

The command carries the assumptions it depends on, and the inner controller checks them.

```text
command: attack target 17
valid while: target 17 is alive and within 40 m
```

The third defense is the most powerful.

It moves part of the outer controller's reasoning into a cheap guard that the inner controller can evaluate at its own fast rate.

That pattern, moving judgment downward as a guard instead of as a repeated decision, appears again and again in the rest of this book.

---

## 6.19 Latency Budgets

Every layer in a hierarchy has a **latency budget**: the longest time it may take to decide without degrading control.

The budget follows from the layer's timescale.

A current loop running at 10 kHz has roughly 100 microseconds per decision.

A game AI updating units at 30 Hz has roughly 33 milliseconds per tick, shared among every agent it updates.

A navigation planner replanning once per second has a few hundred milliseconds.

A mission planner choosing a new objective every few minutes has seconds to spare.

Now place a policy whose decision latency is \(\tau(\pi)\).

It can only live at a layer where:

$$
\tau(\pi) \ll T_{\text{layer}}
$$

This single inequality explains a great deal.

A PID computation takes microseconds, so it fits nearly anywhere.

A utility evaluation over a handful of options takes microseconds to milliseconds, so it fits in a game tick.

A language-model call typically takes on the order of seconds.

So it does not fit inside a game tick, a motion loop, or a reflex.

It fits at the mission layer, the planning layer, or as an occasional, explicitly scheduled effect.

This is not a criticism of language models.

It is arithmetic.

> **A policy belongs at a layer whose timescale is much longer than the policy's decision latency.**

Chapter 8 develops this into a full cost model for policies.

For now, the important point is that timescale is not merely a performance concern.

It is a placement rule.

---

## 6.20 Placing a Controller: Three Questions

Combining the ideas so far, any controller can be placed in a hierarchy by answering three questions.

### 1. What is its timescale?

How fast does it decide, and how fast must the decision be made?

That determines which layers it can occupy at all.

### 2. What authority does it need?

Which effect channels must it write?

Can it influence them by delegation instead of directly?

Can its commit authority be gated?

### 3. How predictable must it be?

Does this layer require deterministic, reproducible behavior?

Does it need to be verified before deployment, or can it be monitored at runtime?

A fast, deterministic, narrowly scoped controller belongs low in the hierarchy with direct authority over physical or critical channels.

A slow, flexible, less predictable controller belongs high in the hierarchy, acting through delegation, with its effects gated.

> **Speed and predictability earn authority close to the plant. Flexibility earns authority far from it.**

---

## 6.21 Escalation: The Dual of Delegation

Delegation moves objectives down.

**Escalation** moves problems up.

A controller escalates when it encounters a situation outside its contract:

* its preconditions no longer hold,
* it received a command it must refuse,
* it detects a condition it has no policy for,
* it requires approval to commit an effect,
* or it has failed and cannot recover locally.

Escalation is how a hierarchy uses its expensive, flexible layers sparingly.

The lower layer handles everything its contract covers.

Only the remainder goes up.

```text
Unit controller:     handles movement, targeting, retreat
    ↓ escalates when:  no legal target, conflicting orders, objective impossible
Squad controller:    handles formation and focus
    ↓ escalates when:  squad cannot hold position
Commander:           handles strategy
```

Done well, this produces a pleasant property: each layer sees only the problems that require its level of capability.

---

## 6.22 Escalation Rate as a Design Metric

We can measure how well a hierarchy uses its expensive layers by counting escalations.

Define the **escalation rate** of a layer as the fraction of its decisions that it passes upward:

$$
\epsilon_k = \frac{\text{escalations from layer } k}{\text{decisions made by layer } k}
$$

If an upper layer costs \(c_{k+1}\) per decision, the expected cost the lower layer imposes on it per decision is roughly:

$$
\epsilon_k \cdot c_{k+1}
$$

When the upper layer is a human, or a language model, \(c_{k+1}\) is large.

So \(\epsilon_k\) must be small.

That gives a useful diagnostic:

* **High escalation rate:** the lower layer's contract is too narrow. It is passing ordinary decisions upward and wasting expensive capability.
* **Near-zero escalation rate with poor outcomes:** the lower layer is handling situations it should have escalated. It is overconfident.
* **Low escalation rate with good outcomes:** the hierarchy is well partitioned.

This metric is simple, but it captures one of the central ideas of the book.

A system that asks a language model to decide every tick has an escalation rate of one.

It has not built a hierarchy at all.

It has built a single very expensive controller with a very fast plant.

---

## 6.23 Humans Are Controllers Too

Agentic Control Theory treats a human operator as one more controller in the hierarchy.

That is not a reduction of the human.

It is a way to state the human's role precisely.

A human supervisor typically has:

* the **slowest** timescale in the system,
* the **broadest** policy expressiveness,
* the **highest** authority over objectives,
* the **most expensive** per-decision cost,
* and the most direct **accountability** for outcomes.

That combination places the human at the top of the hierarchy and at the end of the escalation chain.

It also explains why approval gates point to humans.

A gate requiring approval is an escalation to the controller that holds commit authority for that channel.

When the effect is irreversible, financial, or reputational, that authority usually belongs to a person.

---

## 6.24 Authority Must Match Accountability

There is one more rule, and it is less a matter of control theory than of engineering responsibility.

> **The controller that holds authority over an effect should be the one accountable for it.**

When authority and accountability diverge, hierarchies fail in characteristic ways.

If a controller has authority without accountability, it may produce effects that nobody is responsible for.

If a controller has accountability without authority, it will be blamed for outcomes it was never able to influence.

Agent systems drift into the first failure easily.

An autonomous agent is given broad commit authority because gating it is inconvenient.

Something goes wrong.

The agent cannot be held accountable in any meaningful sense, and the humans who could have been did not hold the authority at the moment of the effect.

The remedy is not to avoid giving agents responsibility.

It is to place commit authority, through gates, with whoever is accountable for the consequence.

---

## 6.25 Failure Modes of Hierarchies

With the vocabulary of this chapter, common hierarchical failures become easy to name.

### Fighting controllers

Two controllers with overlapping authority and no arbitration repeatedly overwrite each other.

Symptom: rapid alternation on a channel with no change in the plant's situation.

Cause: violation of the single-writer principle.

### Authority gap

An effect channel has no owner.

Symptom: something important simply never happens, and every controller believes another one is handling it.

Cause: delegation that was assumed rather than assigned.

### Timescale inversion

A slow controller is placed inside a fast loop.

Symptom: the fast loop stalls, waits, or acts on stale decisions.

Cause: a policy whose decision latency exceeds its layer's latency budget.

### Interacting loops

An outer loop updates too quickly relative to its inner loop.

Symptom: oscillation that appears only when the loops are combined.

Cause: insufficient timescale separation.

### Silent saturation

An inner controller cannot meet its objective and does not report it.

Symptom: windup, overshoot, or sudden large corrections in the outer layer.

Cause: a contract without honest reporting.

### Stale command execution

An inner controller executes a command whose assumptions have expired.

Symptom: correct execution of the wrong action.

Cause: no expiry, heartbeat, or validity guard.

### Escalation storm

Lower layers escalate most of their decisions.

Symptom: the expensive layer is saturated; latency rises across the system.

Cause: lower-layer contracts that are too narrow.

### Overconfident lower layer

A lower layer never escalates and handles situations outside its competence.

Symptom: plausible-looking but wrong behavior in unusual conditions.

Cause: no detection of out-of-contract situations.

Each of these failures can occur in a motor drive, a game, a distributed service, or an LLM agent.

The vocabulary is the same.

---

## 6.26 Worked Example: A Fleet Engagement

Consider a real-time strategy simulation in which each ship is an agent.

This is the class of workload benchmarked in the Dominatus RTS sample: many stateful agents making utility decisions every tick.

The hierarchy has three layers.

### Fleet commander

* **Timescale:** seconds to minutes.
* **Authority:** squad objectives (focus targets, regroup points, retreat orders).
* **Policy:** strategic; could be a scripted AI, a human player, or an occasionally consulted language model.

### Squad coordinator

* **Timescale:** a few ticks.
* **Authority:** focus-fire assignments and formation positions for its ships.
* **Policy:** deterministic; distributes the commander's objective across ships.

### Ship controller

* **Timescale:** every tick.
* **Authority:** the ship's own action (advance, focus fire, retreat, repair ally, hold formation).
* **Policy:** utility selection over legal actions, with hysteresis and minimum commitment.

Below these sit continuous controllers for movement and weapon aiming.

Now apply the chapter's rules.

**Authority.** Each ship controller is the single writer of its own action. The squad does not command weapons directly; it writes the ship's focus objective.

**Arbitration.** A ship's utility policy arbitrates between the squad's focus order and local survival. A ship at critical hull may decline the focus order and retreat. That is not disobedience; the contract states that self-preservation below a threshold takes precedence.

**Selection vs blending.** The ship *selects* an action mode. Movement within that mode *blends* formation-keeping with collision avoidance.

**Contracts.** A ship reports completion (target destroyed), failure (target lost), and refusal (order declined because of critical damage). The squad uses refusals to reassign focus.

**Timescale.** The commander's orders persist across many ticks. Ships evaluate every tick but commit to an action for a minimum dwell time, preventing chatter.

**Stale commands.** A focus order carries a validity guard: valid while the target is alive and within range. Each ship checks it every tick at negligible cost.

**Escalation.** Ships escalate only when no legal target exists or the squad's objective is unreachable. The commander, the only expensive layer, sees a handful of events per minute rather than one per ship per tick.

The result is a hierarchy in which the expensive layer is consulted rarely, the cheap layers handle nearly everything, and every effect has a single owner.

A damaged ship does not need a strategic consultation to decide whether to retreat.

---

## 6.27 Worked Example: A Software Agent Workspace

Now consider an LLM-assisted software development environment.

The plant is a codebase, together with its build, its tests, and its specification.

The hierarchy:

### Human orchestrator

* **Timescale:** minutes to days.
* **Authority:** objectives, architecture decisions, priorities, and commit authority for anything irreversible (merging, publishing, deleting, sending).
* **Policy:** human judgment.

### LLM worker

* **Timescale:** seconds to minutes per step.
* **Authority:** proposed edits within a working copy; running the build and tests.
* **Policy:** language-model reasoning over the task context.

### Build and test system

* **Timescale:** seconds.
* **Authority:** none over the code; it only observes and reports.
* **Policy:** deterministic.

### Gates

* Edits inside the working copy: **allow**.
* Commands that delete files outside the task scope: **deny**.
* Push, merge, publish, send: **require approval**.

Apply the rules.

**Authority.** The worker owns edits in its working copy. It does not own the main branch. If two workers are active, each owns a separate scope. Otherwise the single-writer principle is violated and they will overwrite each other's changes.

**Contracts.** The worker accepts an objective and promises a report that distinguishes completion, failure, and refusal. Crucially, *completion* means the objective is achieved and verified, not that edits were made. A worker that reports "done" when the tests were never run is reporting an action as an effect, the failure described in Section 6.14.

**Feedback.** The build and test system is the hierarchy's sensor. A worker that claims success without consulting it is operating open-loop.

**Timescale.** The orchestrator should not change the objective faster than the worker can complete a step. Rapidly shifting instructions produce the hierarchical equivalent of interacting loops: work that is perpetually half-finished.

**Escalation.** The worker escalates when the objective is ambiguous, when the specification conflicts with the code, or when completing the task would require changes outside its scope. A worker that never escalates is the overconfident lower layer of Section 6.25. A worker that escalates every decision is an escalation storm, and the orchestrator might as well do the work.

**Accountability.** The human holds commit authority over irreversible effects, because the human is accountable for them.

This hierarchy is not a special case invented for software.

It is the same structure as the fleet engagement, the robot, and the motor drive.

Only the plant and the policies differ.

---

## 6.28 Summary

This chapter turned composition into architecture with four rules.

### Authority

Each controller owns a set of effect channels.

Prefer a single writer per channel, and influence lower layers by delegation, writing their objectives rather than their outputs.

### Arbitration

When authority must overlap, resolve it explicitly: by priority, by utility selection, or by blending.

Blend continuous quantities. Select discrete modes.

Preempt with resumption, using a stack.

Keep veto paths simple, and separate the authority to decide an effect from the authority to commit it.

### Contracts

A controller contract specifies preconditions, accepted commands, guarantees, reports, and timescale.

Distinguish completion, failure, refusal, and timeout.

Delegate with deadlines.

Never report an action as an effect.

### Timescale

Separate nested loops by a large factor.

Place each policy at a layer whose timescale is much longer than its decision latency.

Guard commands against staleness.

Measure escalation rates, and keep expensive layers rare.

Together, these rules allow controllers of radically different kinds (PID loops, state machines, utility systems, language models, and people) to occupy one hierarchy without fighting, stalling, or acting on authority that nobody is accountable for.

---

## 6.29 Where We Go Next

Every rule in this chapter assumed something we have not yet examined.

It assumed that there is a place where authority is recorded, where commands and their expiry live, where effects are proposed and gated, where status is reported, and where the state of each controller is kept.

In other words, it assumed a **runtime**.

In mechanical systems, the runtime is often implicit: wiring, firmware, and the physical plant itself.

In software and AI systems, it must be built deliberately.

The next chapter asks who owns the state of an agentic system.

The answer we will defend is not the model, not the prompt, and not the transcript.

It is the runtime.

That principle, **runtime sovereignty**, is where the architecture of this book begins to diverge sharply from the way most AI agent systems are built today.
