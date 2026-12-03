# Chapter 8 — The Cost of Policy

Chapter 2 warned that expressiveness is not correctness.

A more powerful policy is not automatically a better controller.

Chapter 6 turned part of that warning into a placement rule: a policy belongs at a layer whose timescale is much longer than its decision latency.

Chapter 7 showed where a language model sits in a well-built system: at the boundary, as a consulted policy whose proposals the runtime validates.

None of those chapters answered the economic question directly.

> **What does a decision cost, and when is the most intelligent controller available the wrong one to use?**

This chapter answers it.

It develops a simple cost model for policies, applies it to a measured comparison between deterministic utility control and model-mediated control, and turns the result into practical design rules: where language-class judgment is genuinely needed, how to call expensive policies rarely, and why some popular agent designs are architectural errors rather than model-quality problems.

The conclusion can be stated in advance.

General intelligence is valuable.

It is also never free.

A system that spends it on decisions that do not need it is not more intelligent.

It is merely more expensive, slower, and less predictable.

---

## 8.1 Every Policy Has a Price

Consider the policy from Chapter 2:

$$
(m_{t+1},a_t)=\pi(o_t,m_t,r_t)
$$

The equation says what a policy computes.

It says nothing about what the computation costs.

Yet every real policy is evaluated by some physical process: a circuit, a CPU, a cluster of accelerators, or a human brain.

That process takes time.

It consumes energy.

It may cost money.

It may produce a different answer if asked again.

It may fail.

Classical control theory rarely needs to dwell on this, because classical policies are cheap.

A PID update is a handful of multiplications.

Its cost is real but negligible next to the cost of the motor it drives.

Modern agent systems are different.

They routinely place, inside the control loop, a policy whose evaluation is many orders of magnitude more expensive than the alternatives.

So the cost of the policy can no longer be ignored.

It becomes a design parameter.

---

## 8.2 A Cost Model for Policies

We will describe the cost of a policy \(\pi\) with five quantities.

### Latency, \(\tau(\pi)\)

The time from presenting the inputs to receiving the decision.

### Compute cost, \(c(\pi)\)

The resources consumed by one decision: energy, processor time, or, for hosted models, money.

### Variance, \(\sigma(\pi)\)

How much the decision can change when the same inputs are presented again.

A deterministic policy has \(\sigma = 0\).

### Failure rate, \(\phi(\pi)\)

The probability that a decision is unusable: a timeout, a malformed output, a refusal, a provider error.

### Expressiveness, \(E(\pi)\)

What the policy can represent: the range of inputs it can interpret and decisions it can justify.

The first four are costs.

The last is the benefit that pays for them.

A good controller is not the one with the greatest \(E\).

It is the one whose expressiveness is *sufficient* for the decision, at the lowest combination of the four costs.

> **Choose the cheapest policy whose expressiveness is sufficient.**

This sentence is the whole chapter in compressed form.

The rest of the chapter makes "cheapest" and "sufficient" concrete.

---

## 8.3 Decision Load

Cost per decision is only half the picture.

The other half is how many decisions are needed.

For a system of \(N\) agents, each deciding at frequency \(f\), the **decision load** is:

$$
L = N \cdot f
$$

decisions per second.

The total cost rate of a policy \(\pi\) used for all of those decisions is then:

$$
\text{cost rate} = L \cdot c(\pi) = N \cdot f \cdot c(\pi)
$$

And the latency constraint from Chapter 6 must hold for every decision:

$$
\tau(\pi) \ll \frac{1}{f}
$$

Some examples make the scale clear.

A real-time strategy simulation with 200 units updating at 30 Hz has a decision load of 6,000 decisions per second.

A town simulation with 50 characters updating once per second has a load of 50.

A support system processing 10,000 tickets a day, each requiring a handful of routing decisions, has a load well under one decision per second on average, with bursts.

A home automation system with a dozen devices checking conditions every minute has a load of a fraction of a decision per second.

These loads span five orders of magnitude.

So do the costs of the policies that might serve them.

Matching the two is the design problem.

---

## 8.4 A Measured Gap

How large is the difference between deterministic utility control and model-mediated control in practice?

The Dominatus project measured both sides of the comparison, and the results are worth reporting with their limitations stated plainly.

### The deterministic side

The Dominatus RTS benchmark simulates fleet combat in which every ship is a runtime agent with its own state machine, blackboard, and utility decision over actions such as advancing, focusing fire, retreating, and repairing.

The measured loop contains no rendering, no network, and no model inference.

In its 200-ship configuration, on a modest two-core machine, the benchmark reported a median of about **131,000 agent-ticks per second**, with about **1.18 million utility option evaluations per second**.

It also reported a stable deterministic hash across repeated trials.

### The model-mediated side

As a baseline, a coding agent built on a frontier language model was given a single ship's tactical summary and the same list of actions, and asked to choose one action and justify it in a sentence.

No tools, no retrieval, no memory, no coordination with other agents: the most generous possible version of "ask the model what this ship should do."

The median decision took about **2 seconds**, or roughly **0.5 decisions per second**.

### The ratio

$$
\frac{131{,}000\ \text{agent-ticks/s}}{0.49\ \text{decisions/s}} \approx 2.7 \times 10^{5}
$$

### The honest caveats

This comparison is rough, and it should be read as a measurement of category, not of precision.

The model's timing was taken by the agent itself, includes session overhead around the model call, and repeated the same prompt five times in one session.

An agent-tick is not exactly a decision, because the benchmark's ships do not fully re-decide on every tick.

A dedicated inference deployment, a smaller model, or batching would all be faster.

All of that is true.

None of it matters to the conclusion.

Suppose the model-mediated side were made **one hundred times** faster, and the deterministic side were somehow **ten times** slower than measured.

The gap would still exceed two hundred to one.

When two approaches differ by five orders of magnitude, measurement noise of one or two orders of magnitude does not change which approach belongs in a fast loop.

> **When the gap is large enough, precision is unnecessary. The order of magnitude decides.**

That is a familiar idea to engineers.

Nobody needs a careful benchmark to know that a hand-crank is the wrong way to power a factory.

---

## 8.5 What the Gap Means in Practice

Return to the 200-unit simulation at 30 Hz: 6,000 decisions per second.

With a deterministic utility policy, that load is a small fraction of one processor core.

With a model-mediated policy taking two seconds per decision, meeting the same load requires around **12,000 model calls in flight at all times**.

The latency constraint is violated as well: a 30 Hz tick allows about 33 milliseconds per decision, and each call takes about 60 times longer.

The decisions would always be stale, the Chapter 6 failure of timescale inversion.

And the cost rate is \(6000 \cdot c_{\text{LLM}}\) per second, every second the simulation runs, whatever price per call one assumes.

None of this is an argument that the model would decide *badly*.

In the baseline above, the model chose a sensible action every time, with a sensible justification.

The problem is not quality.

It is that a high-quality answer to a three-bit question was purchased at a price appropriate to a much larger question.

---

## 8.6 The Alarm Clock and the Doctorate

An analogy makes the structure of the problem plain.

You could hire a person with a doctorate to wake you at eight o'clock every morning.

They would succeed.

They might even succeed with style, adjusting for your mood and the weather.

But an alarm clock does the same job faster, more reliably, and for almost nothing.

Now suppose you notice that the researcher sometimes oversleeps, and so you give them an alarm clock to help.

At that point the researcher contributes nothing to the task that the clock does not.

You are paying for general intelligence and using a timer.

This is not a story about the researcher's ability.

It is a story about **matching the policy to the decision**.

The decision "is it eight o'clock?" has almost no information content.

Evaluating it with a general reasoner wastes nearly all of the reasoner's capability.

The analogy also anticipates an objection.

Suppose the researcher had perfect memory, never overslept, and worked instantly.

The clock would *still* be the better choice, because the cost of generality does not come from forgetfulness or slowness alone.

It comes from evaluating a very large function in order to compute a very small one.

> **Generality is never free, even when it is perfect.**

---

## 8.7 How Big Is a Decision?

The previous section claimed that some decisions are "small."

That can be made quantitative.

A choice among \(k\) equally likely actions carries at most

$$
\log_2 k
$$

bits of information.

Choosing among eight ship actions is a three-bit decision.

Choosing whether to turn a heater on is a one-bit decision.

Choosing which of four queues receives a ticket is a two-bit decision.

The *output* of the decision is tiny.

What varies is the *work required to compute it* from the inputs.

For some decisions, the inputs are already structured, and a short computation suffices: compare hull integrity to a threshold, weigh a few scores, pick the largest.

For others, the inputs are unstructured (free text, an image, a messy document, an unprecedented situation), and turning them into the decision requires interpretation.

That distinction, not the size of the output, determines what kind of policy is needed.

A language model generates many tokens of reasoning to produce a three-bit answer.

When the inputs are structured, almost all of that work reconstructs what a few comparisons would have computed directly.

When the inputs are genuinely unstructured, the work is doing something no small function could do.

The first case is waste.

The second case is the reason language models are valuable.

---

## 8.8 Variance Is a Cost

Latency and compute are the obvious costs.

Variance is the one most often overlooked.

A policy with nonzero variance may give different decisions for identical inputs.

In a single decision, that may be harmless.

In a control loop, it has consequences that Chapters 4 and 7 have already described.

**Chatter.**

A policy that flips between two nearly equal options on alternate ticks produces the oscillation of Chapter 4, now driven by sampling noise rather than by the plant.

**Loss of reproducibility.**

A run cannot be repeated unless every variable decision is recorded, as Chapter 7's cassettes do.

**Validation overhead.**

Every output must be checked, because the policy may produce one that is malformed or out of range.

**Retries.**

When validation fails, the decision must be requested again, adding to latency and cost.

Each of these can be managed.

But each management technique (hysteresis, recording, validation, retry) adds machinery that a deterministic policy does not need.

So variance belongs in the cost model alongside latency and compute.

A policy with \(\sigma = 0\) is not merely more convenient.

It is cheaper to build around.

---

## 8.9 Semantic Chokepoints

If most decisions do not need language-class judgment, which ones do?

We will call them **semantic chokepoints**.

> **A semantic chokepoint is a decision whose inputs cannot be reduced to structured state by any computation the designer can write, or whose evaluation requires broad world knowledge, language understanding, or open-ended judgment.**

Typical semantic chokepoints include:

* interpreting a free-text message from a person;
* judging the tone or intent of a conversation;
* reading an unusual document, such as an invoice with a nonstandard line item;
* diagnosing a failure from logs nobody anticipated;
* choosing a plan for a situation the controller was not designed for;
* writing code, prose, or dialogue;
* reviewing another controller's output for correctness against an intent expressed in language.

Typical decisions that are *not* semantic chokepoints include:

* retreating when hull integrity is low;
* eating when hunger is high;
* retrying a failed request with backoff;
* routing a ticket by its product field;
* approving a payment that matches an approved invoice exactly;
* turning a heater on below a setpoint.

The second list is far longer in most systems.

That is the empirical heart of the book's thesis: the decisions that need language models are real and valuable, but they are a small fraction of the decisions a running system makes.

---

## 8.10 A Test for Chokepoints

A simple test separates the two lists.

> **Can you write the scoring function?**

If a designer can write down, as code, how to score the options from the available state (even approximately, even with tunable weights), then the decision does not need a language model at runtime.

It needs a utility function, a guard, or a table.

If the designer cannot write the scoring function, but can *describe* in language what a good decision looks like, the decision is a semantic chokepoint.

That is precisely the situation in which a language model's expressiveness pays for its cost.

Two refinements matter.

First, "cannot write the function" must be honest.

Many decisions that feel like they need judgment turn out, on inspection, to depend on three or four facts the system already has.

Second, the answer can change over time.

A decision that is a chokepoint today, because nobody has understood it well enough to write its scoring function, may stop being one once a model has made it a few hundred times and a pattern has emerged.

Chapter 10 returns to that observation, because it suggests a different use of the expensive policy altogether: not making the decision, but writing the function that makes it.

---

## 8.11 Decision Tiers

The policies available to a designer form a ladder, ordered roughly by cost.

| Tier | Policy | Typical latency | Determinism | Expressiveness | Use for |
| ---- | ------ | --------------- | ----------- | -------------- | ------- |
| 0 | Fixed rule or guard | nanoseconds | deterministic | one condition | safety limits, interlocks, obvious transitions |
| 1 | Dispatch table | nanoseconds | deterministic | event → transition | UI routing, protocol states |
| 2 | State machine with utility selection | microseconds | deterministic | weighted choice over known options | behavior, tactics, scheduling |
| 3 | Learned scorer or classifier | milliseconds | near-deterministic | typed judgment over unstructured input | triage, filtering, routing on content |
| 4 | Language model call | seconds | variable | open-ended interpretation and generation | semantic chokepoints |
| 5 | Language model deliberation (several calls, adjudicated) | tens of seconds | variable | multi-perspective judgment | high-stakes semantic decisions |
| 6 | Human decision | minutes to days | variable | unbounded, with accountability | irreversible or accountable effects |

The latencies are orders of magnitude, not measurements, and every tier has exceptions.

The ladder's lesson is a rule the Dominatus documentation states directly:

> **Use the smallest orchestration primitive that honestly expresses the problem.**

"Smallest" means lowest on the ladder.

"Honestly" means the primitive must actually be sufficient; pushing a genuine chokepoint down to a crude rule is a failure too, just a cheaper one.

Most well-designed systems use several tiers at once, each for the decisions it fits, arranged in the hierarchy of Chapter 6.

---

## 8.12 Learned Scorers: The Middle Tier

Tier 3 deserves attention, because it is where much recent progress has occurred.

A **learned scorer** is a trained model that takes state (possibly unstructured, such as text) and returns a typed judgment: a class, a score, a ranking, a probability.

It does not generate prose.

It does not plan.

It answers a fixed question about an input.

Classic examples include spam filters, sentiment classifiers, and ranking models.

More recently, models have been designed specifically for this role inside agent systems.

TypeSafe AI's Jev, released in 2026, describes itself as a "System One" model: it takes state and a set of predefined questions, and returns typed answers with probabilities rather than generated text.

Its vendor reports large speed and cost advantages over general language models on classification tasks.

Those are the vendor's figures, and they should be treated accordingly, but the architectural idea is sound regardless of the exact numbers.

In the vocabulary of this book, a learned scorer is a **utility consideration whose scoring function was learned rather than authored**.

It fills exactly the gap described in Section 8.10: decisions where the designer cannot write the scoring function by hand, but the question is narrow enough that open-ended reasoning is unnecessary.

"Is this message hostile?"

"Is this ticket urgent?"

"Does this tool output look like a failure?"

Two cautions apply.

A learned scorer is still usually a network call, so it is milliseconds, not microseconds.

It belongs at a boundary, consulted when its input changes, not inside the innermost loop.

And a learned scorer is a component, not an orchestrator.

Early experience with such models has been that they are excellent at the narrow judgments they were built for and poor at running an agent by themselves, which is what the theory predicts.

---

## 8.13 Call on Change

The most effective way to reduce the cost of an expensive policy is not to make each call cheaper.

It is to make fewer calls.

Many decisions are re-evaluated on every tick even though their inputs have not changed.

If the inputs are the same, a deterministic policy will give the same answer, and an expensive policy's answer can be reused.

This gives a simple rule:

> **Evaluate an expensive policy when its inputs change, not when the clock ticks.**

Control engineers know this as event-driven sampling.

Software engineers know it as caching and memoization.

In a runtime with typed blackboards and change journals (Chapter 7), it is straightforward: a decision records which keys it depends on, and is re-evaluated only when one of them is written.

The cost rate then depends on the *rate of change* of the inputs, \(f_{\Delta}\), rather than the tick rate:

$$
\text{cost rate} = N \cdot f_{\Delta} \cdot c(\pi)
$$

For many systems, \(f_{\Delta} \ll f\).

A customer's ticket changes when the customer writes, not 30 times a second.

A townie's relationship changes when two townies talk, not on every tick of the simulation.

The same principle applies to cheap policies too.

The Dominatus RTS benchmark lets each ship skip expensive sensor refreshes when its tactical situation is stable, while forcing a refresh when damage, events, or target changes demand it.

At the 200-ship scale, adding that dynamic cadence to the same spatial sensor raised median throughput by about 46 percent compared with refreshing every tick.

If call-on-change is worth nearly half again for a policy costing microseconds, it is worth far more for a policy costing seconds.

### In code

In Oct, a controller can track which revision of its input it has already classified, and request an expensive judgment only when the revision changes.

The expensive call itself is not made inside the flow; the flow *yields a request*, and the host performs the call and feeds the verdict back as the next turn's input.

This keeps the flow deterministic and its effects explicit, in the spirit of Chapter 7.

```oct
package Triage

record TicketTurn {
    Revision: Int
    HasVerdict: Bool
    VerdictRevision: Int
    Urgency: Int
}

enum TriageRequest {
    Classify(Int)
    Dispatch(Int)
}

flow TicketTriage() accepts turn: TicketTurn yields TriageRequest -> Int {
    board {
        KnownRevision: Int
        HasUrgency: Bool
        Urgency: Int
    }

    state Check {
        when {
            case turn.HasVerdict and turn.VerdictRevision == turn.Revision -> goto Absorb
            case board.HasUrgency and board.KnownRevision == turn.Revision -> goto Route
            else -> goto Ask
        }
    }

    // A new verdict arrived for the current revision: remember it.
    state Absorb {
        board.Urgency = turn.Urgency
        board.KnownRevision = turn.Revision
        board.HasUrgency = true
        goto Route
    }

    // Inputs changed since the last verdict: ask the expensive policy once.
    state Ask {
        yield TriageRequest.Classify(turn.Revision)
        goto Check
    }

    // Nothing changed: reuse the stored verdict at no cost.
    state Route {
        yield TriageRequest.Dispatch(board.Urgency)
        goto Check
    }
}
```

The stored verdict lives in the flow's `board`, its flow-local blackboard: the one place a flow may keep mutable memory across turns.

The `TicketTurn` that arrives each turn is an immutable record; the controller reads it but never edits it.

On a turn where nothing has changed, the controller routes using its stored verdict.

The expensive policy is consulted once per revision, however many turns pass.

---

## 8.14 Commitment as Amortization

A second way to reduce decision cost is to decide less often on purpose.

Chapter 4 introduced **minimum commitment**: once a controller chooses a behavior, it holds that behavior for some minimum time before reconsidering ordinary alternatives.

It also introduced **hysteresis**: a challenger must beat the current choice by a margin before replacing it.

Both were presented as stability tools, protection against chatter.

They are also cost tools.

A controller that commits to a decision for \(k\) evaluations makes, at most, one *switch* per \(k\) evaluations, and in many designs only needs to recompute expensive inputs when a switch is possible.

In Oct, commitment and hysteresis are part of the language's controller decision form, `when policy`, whose selection site remembers its committed choice across turns:

```oct
package Fleet

enum ShipAction {
    Hold
    Advance
    FocusFire
    RepairAlly
    Retreat
}

record Tactical {
    HullPercent: Int
    WeaponReady: Bool
    FocusOrdered: Bool
    AllyNeedsRepair: Bool
    ThreatScore: Int
}

flow ShipTactics() accepts t: Tactical yields ShipAction -> Int {
    state Decide {
        let action = when policy {
            hysteresis: 10
            min_commit: 5
        } {
            case ShipAction.Retreat when t.HullPercent < 25 score 100 - t.HullPercent
            case ShipAction.FocusFire when t.WeaponReady and t.FocusOrdered score 80
            case ShipAction.RepairAlly when t.AllyNeedsRepair score 60
            case ShipAction.Advance when t.ThreatScore < 30 score 40
            else ShipAction.Hold
        }

        yield action
        goto Decide
    }
}
```

This flow declares no board at all, because the commitment is owned by the `when policy` site itself and is saved with the flow's checkpoint.

The site holds its committed action until it has been evaluated `min_commit` times, and thereafter switches only when a challenger beats the current choice's score by more than `hysteresis`.

An ineligible commitment never blocks a valid replacement, so a ship focusing fire will still retreat the moment retreat becomes the only sensible option and wins clearly.

Every one of those evaluations is a few comparisons.

The same selection logic, with no memory between evaluations, is available anywhere as a plain expression:

```oct
fn ChooseAction(t: Tactical) -> ShipAction {
    return when utility ShipAction {
        case ShipAction.Retreat when t.HullPercent < 25 score 100 - t.HullPercent
        case ShipAction.FocusFire when t.WeaponReady and t.FocusOrdered score 80
        case ShipAction.RepairAlly when t.AllyNeedsRepair score 60
        case ShipAction.Advance when t.ThreatScore < 30 score 40
        else ShipAction.Hold
    }
}
```

Compare either version with the language-model baseline of Section 8.4.

It answers the same question, over the same tactical summary, with the same action list.

It is deterministic, inspectable, testable, and checkpointable.

And it can be evaluated a few hundred thousand times in the time the model takes to answer once.

---

## 8.15 Escalation Budgets

Chapter 6 introduced the escalation rate \(\epsilon\): the fraction of a layer's decisions passed to a more expensive layer above it.

Combining it with this chapter's cost model gives a useful design equation.

If \(N\) agents decide at frequency \(f\), and a fraction \(\epsilon\) of those decisions escalate to a policy with cost \(c_{\text{high}}\), while the rest are handled by a cheap policy with cost \(c_{\text{low}}\), the total cost rate is:

$$
N \cdot f \cdot \big[(1-\epsilon)\,c_{\text{low}} + \epsilon\,c_{\text{high}}\big]
$$

When \(c_{\text{high}} \gg c_{\text{low}}\), the second term dominates unless \(\epsilon\) is very small.

So, for a given budget \(B\), the permissible escalation rate is approximately:

$$
\epsilon \lesssim \frac{B}{N \cdot f \cdot c_{\text{high}}}
$$

This turns an architectural principle into a number a team can design against.

Suppose a town simulation has 50 characters ticking once per second, and the budget allows about one language-model scene every ten seconds on average.

Then \(N f = 50\) decisions per second, and the escalation rate must be around:

$$
\epsilon \approx \frac{0.1}{50} = 0.002
$$

One decision in five hundred may reach the model.

That is entirely achievable when the model is used only for conversations, which is what the TinyTown sample does.

It is impossible when the model is asked what each character should do next.

---

## 8.16 Always-On Agents Are an Architectural Error

A common design for personal and workplace "agents" works like this:

```text
every N minutes:
    give the model the current situation
    ask whether anything needs doing
    act on the answer
```

The appeal is clear.

The agent seems attentive.

It can notice anything, because it looks at everything.

In the terms of this chapter, the design has three properties.

**Its cost is set by the clock, not by events.**

The model is consulted at frequency \(f_{\text{poll}}\) whether or not anything has changed.

Most of the time, nothing has.

**Its escalation rate at the polling layer is one.**

Every poll reaches the most expensive policy in the system.

There is no cheaper layer that handles the ordinary case: nothing has changed, so do nothing.

**Its responsiveness is bounded by the polling interval.**

An event that needs immediate attention waits, on average, half an interval.

All three problems have the same cure, and it is not a better model.

It is an event-driven trigger: a cheap, deterministic layer that watches for the conditions that matter (a new message, a changed file, a threshold crossed, a scheduled time reached) and consults the model only when one of them occurs.

That layer is a cron job, a webhook, a file watcher, a few guards.

The model is still there.

It is consulted when there is something to think about.

> **An agent that wakes a language model to check whether anything happened has put the alarm clock inside the doctorate.**

The same diagnosis applies to designs that place a model in charge of every step of a long workflow, re-deciding at each step what to do next when most steps follow mechanically from the last.

These designs often work.

They are simply paying, continuously, for judgment they rarely use.

---

## 8.17 When Expensive Policies Pay

None of this is an argument against language models.

It is an argument for spending them where they earn their cost.

A simple condition captures when that is.

Let \(V(\pi)\) be the expected value of the outcome when decisions are made by \(\pi\), measured in whatever units matter: money saved, errors avoided, user satisfaction.

An expensive policy \(\pi_{\text{high}}\) should replace a cheap policy \(\pi_{\text{low}}\) for a class of decisions when:

$$
\mathbb{E}[V(\pi_{\text{high}})] - \mathbb{E}[V(\pi_{\text{low}})] \;>\; C(\pi_{\text{high}}) - C(\pi_{\text{low}})
$$

where \(C\) collects all the costs of Section 8.2, including the engineering cost of managing variance.

In words:

> **Use the expensive policy when the improvement in decisions is worth more than the difference in cost.**

This condition favors expensive policies when:

* decisions are **rare**, so their per-decision cost hardly matters;
* decisions are **consequential**, so a better choice is worth a lot;
* inputs are **unstructured**, so the cheap policy is genuinely worse;
* situations are **novel**, so no authored policy anticipated them;
* the output is **generative**: code, prose, plans, which no small policy can produce.

It favors cheap policies when decisions are frequent, routine, structured, and small.

Most systems contain both kinds.

The skill is in drawing the line between them deliberately, rather than letting one expensive policy decide everything by default.

---

## 8.18 Worked Example: Support Ticket Triage

A support organization receives about 10,000 tickets a day.

Each ticket requires several decisions: which team should own it, how urgent it is, whether it duplicates an existing issue, what the first reply should say, and whether it needs a refund.

A model-first design sends each ticket to a language model and asks it to do everything.

A tiered design distributes the decisions by cost.

**Tier 0–1: rules and tables.**

Tickets from the billing form go to billing.

Tickets mentioning an order number are linked to that order.

Tickets from accounts in a known outage are tagged and grouped.

These cover a large share of routing at negligible cost.

**Tier 2: utility.**

Priority is scored from structured facts: customer tier, order value, time since purchase, number of previous contacts, outage tag.

The weights are tunable, and the scoring is deterministic and explainable.

**Tier 3: a learned scorer.**

Urgency and sentiment are judged from the ticket text by a classifier, once per new customer message, and enter the utility score as considerations.

**Tier 4: a language model.**

The model drafts first replies for tickets that do not match a known template, and summarizes long threads for the human agent.

It is consulted once per draft, not once per tick.

**Tier 6: a human.**

Refunds above a threshold require approval by a person, who is accountable for them.

Apply the cost model.

The expensive tiers are consulted only at semantic chokepoints: reading free text and writing it.

Everything structured is handled by cheap, deterministic policy.

Re-evaluation happens when a ticket changes, not on a schedule.

And the system's behavior on any ticket can be explained by pointing at the rule, score, classification, or draft that produced it.

The model-first design might produce similar decisions on most tickets.

It would pay several model calls for each one, with variable latency and variable answers, and its explanations of its routing would be the model's own account of its reasoning, rather than a record of a rule that fired.

---

## 8.19 Objections

### "Models will become cheaper and faster."

They will.

Two things will remain true.

First, cheap policies will also become cheaper and faster, because they run on the same improving hardware.

Second, the gap is structural.

A general policy evaluates a very large function; a specific policy evaluates a very small one.

Improvements of one or two orders of magnitude in model inference narrow a five-order gap to a three- or four-order gap.

For high-frequency decisions, that still settles the question.

What cheaper models *do* change is the boundary for rare decisions.

As \(c_{\text{high}}\) falls, the escalation budget of Section 8.15 rises, and more chokepoints become affordable.

That is a good outcome, and entirely compatible with the tiered design.

### "One model loop is simpler to build."

It is simpler to *start*.

It is harder to *own*.

Its costs scale with time rather than with events, its behavior is difficult to reproduce, and its decisions are difficult to explain.

Moreover, the effort of building the cheap tiers has itself fallen dramatically, for a reason Chapter 10 will develop: language models are very good at writing state machines, utility functions, and guards.

The expensive policy's best contribution to the cheap tiers may be to author them.

### "Language models make better decisions."

At semantic chokepoints, often they do, and that is where they belong.

For decisions whose scoring function can be written, a well-authored deterministic policy makes the decision the designer intended, every time.

A model may make a *different* decision, occasionally a better one.

But a controller whose occasional improvements arrive with unpredictable variance is a controller that is harder to stabilize, test, and trust.

---

## 8.20 Summary

This chapter treated the cost of a policy as a design parameter.

### The cost model

A policy has latency \(\tau\), compute cost \(c\), variance \(\sigma\), and failure rate \(\phi\), purchased in exchange for expressiveness \(E\).

Choose the cheapest policy whose expressiveness is sufficient.

### Decision load

Total cost scales with the number of agents and the decision frequency.

Loads in real systems span many orders of magnitude, and so do policy costs.

### The measured gap

Deterministic utility control and model-mediated control differ by roughly five orders of magnitude in throughput.

The measurement is rough; the conclusion is robust.

### Generality is never free

Even a perfect general reasoner wastes most of its capability on a small decision.

Decisions are small when their inputs are structured, regardless of how sophisticated they look.

### Semantic chokepoints

Language-class policies belong at decisions whose scoring function cannot be written: interpretation, generation, novel judgment.

Use the test: can you write the scoring function?

### Reducing cost

Use the decision ladder, from rules to humans.

Use learned scorers for narrow judgments over unstructured input.

Evaluate expensive policies on change, not on the clock.

Use commitment and hysteresis to amortize decisions.

Budget escalation rates explicitly.

### The architectural error

Agents that poll a language model on a timer pay continuously for judgment they rarely use.

The cure is a cheap event-driven layer, not a better model.

---

## 8.21 Where We Go Next

This chapter established *when* to consult a language model: at semantic chokepoints, on change, within an escalation budget.

It did not establish *how*.

How should the model be given its context?

What should it be allowed to return?

How should its output be validated, recorded, and committed?

What happens when it refuses, times out, or returns something malformed?

How should a system use several model calls together for a high-stakes decision?

The next chapter answers these questions with a single pattern drawn from the theater rather than from control engineering.

The runtime is the director.

The model is cast in a role, performs one scene, and leaves the stage.
