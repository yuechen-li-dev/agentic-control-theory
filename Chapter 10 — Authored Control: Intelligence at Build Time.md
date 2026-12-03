# Chapter 10 — Authored Control: Intelligence at Build Time

People who write chess engines are rarely the strongest players of the engines they write.

That was true decades ago, when programs first began to beat their authors, and it has been true ever since.

The author understands chess.

The author understands search, evaluation, and pruning.

The author encodes that understanding into a program.

And then the program, running at millions of positions per second, with perfect memory of the position, no fatigue, and no lapses in attention, plays better chess than the person who wrote it.

Nothing mysterious has happened.

The author's intelligence was spent *once*, at authoring time, to produce a policy that is cheap to evaluate.

The program then evaluates that policy far more often, far faster, and far more consistently than its author could.

This chapter applies the same observation to language models.

Chapters 8 and 9 treated the model as a policy consulted at runtime: carefully, rarely, at semantic chokepoints.

There is a second way to use it, and for many decisions it is the better way.

> **Use expensive intelligence to author cheap controllers, then let the cheap controllers run.**

---

## 10.1 Two Places to Spend Intelligence

A system can spend intelligence in two places.

**At runtime**, intelligence is spent per decision.

Every time the decision arises, the expensive policy is evaluated.

This is the language model consulted on every tick, and also the casting call consulted at a chokepoint.

**At authoring time**, intelligence is spent per controller.

The expensive policy is used once (or occasionally) to produce a cheaper policy, which then makes the decisions.

This is the chess engine, and also every state machine, utility function, and guard ever written by a person.

The cost of the two approaches can be compared directly.

Suppose a decision occurs at load \(L = N f\) for a duration \(T\).

Making every decision with an expensive policy costs:

$$
C_{\text{runtime}} = L \cdot T \cdot c_{\text{high}}
$$

Authoring a cheap controller once, then running it, costs:

$$
C_{\text{authored}} = C_{\text{author}} + L \cdot T \cdot c_{\text{low}}
$$

where \(C_{\text{author}}\) includes everything it takes to produce, test, and review the controller.

Authoring wins whenever:

$$
T > \frac{C_{\text{author}}}{L \,(c_{\text{high}} - c_{\text{low}})}
$$

Because \(c_{\text{high}} \gg c_{\text{low}}\), and because \(L \cdot T\) grows with every hour the system runs, that threshold is usually crossed quickly.

A controller that will make a million decisions over its lifetime does not need to be cheap to author.

It needs to be cheap to run.

---

## 10.2 Language Models Are Good Authors

For most of computing history, authoring was expensive because authors were people.

Writing a good utility function took an engineer who understood the domain, the scoring technique, and the codebase.

Writing a hundred of them took a team.

That cost was the strongest argument for putting a general reasoner in the loop instead: it seemed easier to ask a model what to do each time than to pay someone to write down how to decide.

That argument has weakened sharply.

The artifacts that make up a deterministic controller (state machines, guards, dispatch tables, scoring functions, validation routines, and their tests) are exactly the kind of code language models now write well.

They are small, structured, and local.

Their correctness can be checked by running them.

They follow established patterns.

A model that would take two seconds to decide whether one ship should retreat can, in comparable time, write the function that decides it for every ship, every tick, for the rest of the game.

This changes the calculation of Section 10.1.

\(C_{\text{author}}\) has fallen by a large factor.

The break-even duration has fallen with it.

> **The cheaper authoring becomes, the less sense it makes to pay for intelligence at runtime.**

---

## 10.3 What Gets Authored

Nearly every component of the deterministic tiers in Chapter 8's ladder can be authored with a model's help.

**Guards and interlocks.**

Explicit conditions under which a transition or effect is permitted.

**Dispatch tables.**

Mappings from events to transitions.

**State machines.**

Modes, transitions, entry and exit behavior, hierarchical structure.

**Utility considerations and weights.**

Scoring functions for competing options, including commitment and hysteresis parameters.

**Validation routines.**

The deterministic checks that guard casting results (Chapter 9).

**Understudies.**

The fallback policies used when a cast performer fails.

**Actuators.**

New typed effect boundaries, entered into the system through review, as Chapter 9 required.

**Tests.**

The examples, invariants, and replay suites that verify all of the above.

The list has something in common.

Every item is a piece of **explicit, inspectable control logic**.

None of it is hidden in a transcript or a set of weights.

---

## 10.4 Authored Intelligence Is Inspectable Intelligence

When a model makes a decision at runtime, its reasoning is spent and gone.

At best, a rationale is recorded: a paragraph explaining what the model says it considered.

That rationale cannot be executed, tested, or diffed against yesterday's.

When a model authors a controller, its reasoning is **converted into code**.

The code can be:

* **read**, by a person or by another model, to check that it does what was intended;
* **tested**, against examples and invariants;
* **diffed**, against the previous version, to see exactly what changed;
* **versioned**, so that behavior at any point in time can be reconstructed;
* **replayed**, against recorded situations, to compare old and new behavior;
* **profiled**, to confirm it fits its latency budget.

This is the deepest advantage of authored control, and it is easy to underrate.

A runtime decision by a model is a single, unrepeatable act of judgment.

An authored controller is judgment made durable.

---

## 10.5 Both Are Frozen; Freeze the Cheap One

An objection arises naturally.

An authored controller does not learn.

It does exactly what it was written to do, and nothing else, until someone changes it.

Isn't a language model, which can reason about each new situation, more adaptive?

At the level of the system, less than it appears.

A deployed language model does not learn during operation either.

Its weights are fixed.

It brings the same general knowledge to every call, and it adapts within a call only to whatever context it was given.

Chapter 11 will develop this point at length, because it is central to the book's thesis about orchestration.

For now, observe the consequence.

The choice is not between a frozen controller and a learning one.

It is between two frozen policies: an expensive general one and a cheap specific one.

Both are adapted to new circumstances by the same means: someone changes them.

For the language model, that means changing its prompt, context, or contract.

For the authored controller, it means revising its code.

Given that both are frozen, and that both are revised from outside, the question becomes which one to run millions of times.

> **If both policies are frozen, run the cheap one and revise it.**

---

## 10.6 The Operating Envelope

Every authored controller is designed for a range of situations.

Within that range, it behaves as intended.

Outside it, it may behave arbitrarily.

Aerospace engineers call this range the **operating envelope**, and the idea carries over to every controller.

Chapter 6's contracts made part of the envelope explicit in the form of **preconditions**: what must be true for the controller to operate correctly.

But an envelope is broader than a list of preconditions.

It includes every assumption the author made about the situations the controller would meet.

A tactical utility function for ships assumes there are ships and enemies.

A triage classifier assumes tickets are about the product.

A diplomacy rule assumes the factions it knows about.

The most important practical skill in authored control is **detecting when the controller has left its envelope**.

Common signals include:

* an input category the controller does not recognize;
* a value outside the range seen during design or fitting;
* a utility decision in which every option scores poorly, or several options tie closely;
* repeated validation failures in a downstream step;
* a cast performer refusing the frame (Chapter 9);
* outcomes that diverge from what the controller predicted.

Each of these can be detected by a cheap, deterministic check.

None requires a language model.

What the system does next is where the language model returns.

---

## 10.7 Escalation as Policy Revision

Chapter 6 introduced escalation: passing a problem upward to a more capable layer.

When an authored controller leaves its envelope, there are two different things that can be escalated.

### Escalate the decision

The expensive layer decides this one instance.

A casting call (Chapter 9) handles the unusual ticket, the unfamiliar faction, the strange tactical situation.

The system continues.

### Escalate the controller

The expensive layer revises the controller, so that this *class* of situation is handled in the future without escalation.

A new category is added to the classifier, a new guard to the state machine, a new consideration to the utility function.

The revised controller is tested, reviewed, and deployed.

The two are complementary.

Escalating the decision keeps the system running now.

Escalating the controller keeps the system from paying for the same judgment again.

A mature system does both: it handles the instance through casting or an understudy, records it, and periodically feeds the recorded instances into revision.

> **Handle the instance. Fix the class.**

A system that only ever escalates decisions keeps paying the same cost for the same kind of situation indefinitely.

A system that escalates controllers gets cheaper and more deterministic as it runs.

---

## 10.8 The Classical Analog: Adaptive Control

Control theory has studied this structure for a long time under the name **adaptive control**.

An adaptive controller has two loops.

The **inner loop** is an ordinary controller with adjustable parameters: gains, thresholds, model coefficients.

The **outer loop** observes how the inner loop is performing and adjusts its parameters.

```text
           ┌───────────────────────────────┐
           │  Adaptation (outer loop)      │
           │  observe performance          │
           │  update controller parameters │
           └──────────────┬────────────────┘
                          │ new parameters
           ┌──────────────▼────────────────┐
           │  Controller (inner loop)      │
           └──────────────┬────────────────┘
                          │
                        Plant
```

Classical variants include:

* **gain scheduling**, in which the parameters are switched according to the operating point, from a table designed in advance;
* **self-tuning regulators**, in which the plant's model is estimated online and the controller is redesigned from the estimate;
* **model reference adaptive control**, in which parameters are adjusted to make the closed loop behave like a reference model.

Authored control with policy revision is the same architecture, with two differences.

The outer loop's designer is not an equation but a model and a person, working at a very slow timescale.

And the "parameters" it adjusts include not just numbers but the controller's structure: its states, its guards, its considerations.

Classical adaptive control also teaches two warnings, and both apply.

**Timescale separation.**

The adaptation loop must be much slower than the controller it adapts, for the reasons given in Chapter 6.

If the controller is revised faster than its behavior can be observed and evaluated, the revisions respond to noise, and the two loops interact.

Revising a controller after every unusual case is the authoring equivalent of an outer loop with too much gain.

**Adaptation can destabilize.**

Adaptive controllers are known to misbehave when adaptation is driven by poor or unrepresentative data: parameters drift, or respond violently to a burst of unusual input.

The engineering remedy is to constrain adaptation: bound the parameters, require sufficient evidence, and check stability before accepting an update.

The authoring equivalent is a **certification gate**: a revised controller is deployed only after it passes tests, held-out evaluation, and review.

> **Revise slowly, on evidence, through a gate.**

---

## 10.9 Learning Weights from Recorded Decisions

One of the most useful forms of authoring does not involve writing logic at all.

It involves fitting numbers.

Consider a utility function whose considerations are known, but whose weights are not.

A designer knows that ticket priority should depend on customer tier, order value, sentiment, and wait time, but does not know how much each should count.

Meanwhile, the system has been escalating hard cases to a casting call, and every one of those calls was recorded, as Chapter 9 required.

Those recordings are **evidence**: situations, described by their features, paired with the judgment an expensive policy (or a human) made about them.

The weights can be fitted to that evidence.

The result is a cheap utility function that approximates the expensive judgment on the kinds of cases it has seen.

This is the authoring version of a technique machine learning calls distillation, and economics calls revealed preference: infer the scoring function from the choices.

It must be done carefully.

Oct's standard library includes a utility-fitting module, `Statistics.UtilityFit`, designed specifically so that agents using `when utility` can fit weights from evidence, and its design is a good checklist for doing this responsibly.

**Named features.**

Every weight is attached to a named feature, and scoring rejects a feature vector whose names or order do not match the model's, so a latency value can never be multiplied by an accuracy weight by accident.

**Expected signs.**

Domain knowledge says some weights must be non-negative or non-positive.

Fitting does not silently clamp them; a model whose fitted signs contradict expectation is flagged.

**Held-out evidence.**

Some recorded cases are withheld from fitting and used only to evaluate the result.

Normalization parameters are computed from the fitting cases alone, so the held-out cases cannot leak into the model.

**Stability.**

The fit is repeated with each case left out in turn, and if the weights move too much, the model is flagged as unstable.

**Certification.**

A fitted model is certified only if it has held-out evidence, valid signs, and stable weights.

**Identity.**

The model records hashes of the evidence it was fitted on and evaluated against, so its provenance is inspectable.

**Explicit quantization.**

Because `when utility` scores are integers, converting a fitted floating-point score into a utility score goes through a named function with an explicit scale, rather than an implicit rounding.

### In code

A deployment step that refuses to use uncertified weights:

```oct
package Support

import Statistics

fn FitPriorityModel(evidence: Statistics.UtilityObservations) -> Statistics.LinearUtilityModel ! Error {
    let options = Statistics.LinearUtilityFitOptions {
        FeatureNames: ["CustomerTier", "OrderValue", "Negativity", "HoursWaiting"]
        FeatureSigns: [
            Statistics.UtilityFeatureSign.Nonnegative,
            Statistics.UtilityFeatureSign.Nonnegative,
            Statistics.UtilityFeatureSign.Nonnegative,
            Statistics.UtilityFeatureSign.Nonnegative
        ]
        IncludeBias: true
        Normalize: true
        L2Regularization: 0.001
        MaximumLeaveOneOutWeightDelta: 0.25
        IdentificationEvidenceHash: "sha256:escalations-2026-11"
        HeldOutEvidenceHash: "sha256:escalations-2026-11-holdout"
    }

    let model = Statistics.FitLinearUtility(evidence, options)?

    if not model.Certified {
        return error("priority weights not certified: check held-out rows, signs, and stability")
    }
    return model
}

fn PriorityScore(model: Statistics.LinearUtilityModel, tier: Float, value: Float, negativity: Float, hours: Float) -> Int ! Error {
    let features = Statistics.UtilityFeatureVector {
        Names: ["CustomerTier", "OrderValue", "Negativity", "HoursWaiting"]
        Values: [tier, value, negativity, hours]
    }
    let score = Statistics.ScoreLinearUtility(features, model)?
    return Statistics.QuantizeLinearUtilityScore(score, 100.0)?
}
```

The expensive judgment was paid for once per escalated case.

The fitted model now makes that judgment for every ticket, deterministically, in microseconds, with its provenance attached.

### A caution

Weights fitted to a model's judgments inherit that model's judgments, including its mistakes and biases.

Fitting does not make a judgment more correct.

It makes it cheaper, more consistent, and more inspectable.

Those are real gains, but they are gains in *control quality*, not in *judgment quality*.

If the expensive judgments were wrong, the fitted controller will be wrong faster.

That is one more reason the evidence should include human decisions where they matter, and why the next sections insist on verification that does not come from the same source as the controller.

---

## 10.10 Verification

Authored controllers can be verified in ways a runtime model cannot.

This is the second great advantage of authored control, after inspectability, and it follows from determinism.

### Examples

Specific inputs with specific expected outputs.

A ship at 15 percent hull retreats.

A refund request above the limit requires approval.

### Invariants

Properties that must hold for all inputs.

A critical-severity ticket never scores below a non-critical one with otherwise equal features.

Priority never decreases as waiting time increases.

A controller never commits an option outside its legal set.

### Replay suites

Recorded runs, including recorded model responses (Chapter 7's cassettes), replayed against the new controller, with differences in behavior reported.

### Equivalence checks

Two versions of a controller (an optimized one and a reference one, or a parallel and a sequential one) run on the same inputs and compared by a deterministic hash.

The Dominatus RTS benchmark uses exactly this technique to confirm that a parallel decision mode produces the same final state as a sequential one.

### Scenario simulation

The controller is run in a simulated environment across many generated situations, looking for crashes, deadlocks, chatter, and invariant violations.

None of these is possible for a policy whose answer to the same question may differ from one call to the next.

All of them are routine for a deterministic controller.

### In code

In Oct, examples and invariants are ordinary test functions, kept next to the controller they test:

```oct
package Fleet

import Assert

fn RetreatScore(hullPercent: Int) -> Int {
    return switch {
        case hullPercent < 25 => 100 - hullPercent
        else => 0
    }
}

[Fact]
fn BadlyDamagedShipWantsToRetreat() -> Void {
    Assert.True(RetreatScore(15) > 0, "15% hull is inside the retreat band")
    Assert.Equal(0, RetreatScore(80), "80% hull does not retreat")
}

[Fact]
fn RetreatUrgencyNeverFallsAsHullFalls() -> Void {
    var previous = RetreatScore(100)
    for hull in 100..0 descend 1 {
        let current = RetreatScore(hull)
        Assert.True(current >= previous, "retreat urgency is monotone in damage")
        previous = current
    }
}
```

The second test is an invariant, checked over every possible hull value.

No amount of sampling a language model's answers could establish the same property with the same certainty.

---

## 10.11 Who Grades the Author?

There is a trap in authored control, and it is worth naming directly.

If one model writes a controller *and* its tests, the tests will tend to encode the same understanding as the controller.

Where that understanding is right, the tests pass and confirm it.

Where it is wrong, the tests usually pass anyway, because they were written from the same mistaken premise.

A controller grading its own correctness is the authoring equivalent of a sensor calibrated against itself.

The remedies follow from control engineering's insistence on independent measurement.

**Tests from the specification, not from the code.**

Examples and invariants should be derived from what the controller is *supposed* to do, ideally by a different author or in a separate pass that has not seen the implementation.

**Held-out evidence.**

As in Section 10.9, evaluate against cases the author did not use.

**Replay against reality.**

Recorded runs from the real system are an independent check that no author can tailor in advance.

**Review by a different reviewer.**

A second model, prompted as a reviewer with the specification and the code, catches a meaningful share of errors the author missed.

A person reviewing the *architecture* (what the controller should be responsible for, and what it should escalate) catches the errors no model will, because they are errors in the objective itself.

Chapter 12 returns to this division of labor, because it is the core of the development loop the book recommends.

> **The author may write the tests. The author may not be the only judge of them.**

---

## 10.12 What Should Stay Live

Authored control does not eliminate runtime casting.

It shrinks it to where it belongs.

Chapter 8's test still applies: *can you write the scoring function?*

What changes is that "you" now includes a model that writes code, and "can" now includes fitting from evidence.

Many decisions that were semantic chokepoints because nobody had time to formalize them stop being chokepoints once a model has formalized them.

Some decisions remain chokepoints permanently:

* interpreting genuinely free-form language;
* generating text, dialogue, or code for a specific situation;
* judging situations that are rare, varied, and consequential enough that no pattern will ever accumulate;
* anything whose correct handling depends on world knowledge no authored function will carry.

These stay live, cast as Chapter 9 describes.

The boundary between authored and live is not fixed.

It moves as the system runs, as escalations accumulate into evidence, and as evidence becomes controllers.

---

## 10.13 The Ratchet

Put the pieces together and a pattern emerges over the life of a system.

```text
day 1:    many situations escalate; casting handles them; all are recorded
week 1:   frequent escalation patterns are authored into guards and categories
month 1:  utility weights are fitted from recorded judgments and certified
month 3:  escalation rate has fallen; remaining escalations are genuinely novel
```

Each revision moves a class of decisions down Chapter 8's ladder, from a model call to a learned scorer, or from a learned scorer to a fitted utility function, or from a utility function to a plain guard.

Each move lowers cost, lowers latency, removes variance, and adds tests.

The escalation rate \(\epsilon\) of Chapter 6 falls.

The cost rate of Chapter 8 falls with it.

This is a **ratchet**: it tends to move in one direction, toward a system that is cheaper, faster, more deterministic, and better tested.

Compare a system in which a model makes every decision live.

Its cost is the same on day 300 as on day 1.

Its behavior has not accumulated into anything that can be inspected or tested.

The judgments it made have been spent and lost, except as logs.

It is, in a precise sense, a system that does not learn from its own operation, even though it is built on the most capable learning technology available.

> **A system that only consults intelligence pays for it forever. A system that authors with it gets cheaper as it runs.**

---

## 10.14 Limits and Failure Modes

Authored control has its own failure modes, and they should be stated as plainly as the failure modes of live control.

### Brittleness at the edge of the envelope

An authored controller handles what its author anticipated.

Outside its envelope it can be confidently wrong.

The defense is envelope detection (Section 10.6) and escalation, not the hope that the author anticipated everything.

### Inherited judgment

A controller fitted to a model's choices inherits the model's errors.

A controller written by a model inherits the model's misunderstandings of the domain.

The defense is independent verification (Section 10.11).

### Overfitting to recorded cases

A controller revised to handle every recorded escalation can become a collection of special cases.

The defense is to revise by class, not by instance, and to evaluate against held-out evidence.

### Accumulating code

Authored control produces code, and code must be maintained.

A system that ratchets for a year may contain hundreds of authored guards and considerations, some of which interact in ways nobody intended.

The defense is periodic **architecture review**: stepping back from the accumulated, locally sensible pieces and asking what they *should* be organized into, so that the next year's maintenance is tractable.

Language models write individual components well.

Deciding how those components should be organized is a different kind of work, and Chapter 11 argues it is a kind that, for now, belongs to people.

### Revising too often

Covered in Section 10.8: an adaptation loop with too much gain responds to noise.

Revise on evidence, through a gate, at a timescale much slower than the controller.

---

## 10.15 Worked Example: Triage That Gets Cheaper

Return to the support system of Chapter 8.

The following timeline is illustrative, but its shape is typical.

**At launch**, the system has rules for routing by product and form, a hand-written priority function with guessed weights, and casting calls for anything unusual: tickets in unrecognized categories, tickets whose text contradicts their form fields, tickets the priority function scores ambiguously.

A sizable share of tickets escalate.

Every escalation is recorded with its features and the model's judgment, and human agents correct the judgments they disagree with.

**After the first week**, a model reviews the recorded escalations, grouped by reason.

Three new categories account for most unrecognized tickets.

It authors classifier rules for them, with tests drawn from the recorded examples, and a second model reviews the change.

An engineer approves it.

Escalations for unrecognized categories drop sharply.

**After the first month**, there are enough recorded priority judgments, including the human corrections, to fit the priority weights.

The fit uses expected signs (more waiting never lowers priority), held-out evaluation, and stability checks.

The first fit fails certification: one weight is unstable, because a single large-order case dominates it.

More evidence is collected.

The second fit is certified, its held-out error is lower than that of the guessed weights, and it is deployed behind the same `when utility` site as before.

**After three months**, the escalation rate is a small fraction of what it was at launch.

The remaining escalations are genuinely novel: new kinds of problems, new products, unusual customers.

Those continue to be cast to a model, which is exactly where the model's expressiveness pays for itself.

Through all of this, the system's routing decisions have become more deterministic, better tested, and cheaper, while the quality of its hard-case handling has not declined, because hard cases still reach the expensive policy.

---

## 10.16 Worked Example: The Engine and the Coach

A chess-teaching application illustrates the division of labor in its purest form.

The application needs two things: strong moves, and good explanations.

Strong moves are the domain of an authored engine: a search-and-evaluation program, running as a typed actuator, deterministic for a given position and search budget, and vastly stronger than any language model at choosing moves.

Explanations are the domain of a language model: given the position, the engine's recommended line, and its evaluation, explain in plain language why the move is good and what the student missed.

The Dominatus documentation uses this exact example when describing how capabilities and casting interact: a chess analysis command can be an actuator; a language model may explain its output; the board state and legal move execution remain owned by the runtime.

Notice what is *not* done.

The language model is not asked to choose moves.

It would be slower, weaker, and less consistent than the engine.

The engine is not asked to explain itself in prose.

It cannot.

Each policy does what it is suited to, and the runtime owns the game.

The chess engine is the oldest example in this chapter, and it remains the clearest.

Intelligence spent at authoring time produced a controller that beats its author.

Intelligence spent at runtime, on the decisions that need it, explains that controller to a student.

---

## 10.17 Summary

This chapter moved the language model from performer to author.

### Two places to spend intelligence

At runtime, per decision; at authoring time, per controller.

Authoring wins whenever a controller will be used long enough, and language models have made authoring dramatically cheaper.

### Authored intelligence is inspectable and verifiable

An authored controller can be read, tested, diffed, versioned, replayed, and profiled.

A runtime decision can only be recorded.

### Both are frozen

A deployed model and an authored controller are both fixed policies revised from outside.

Run the cheap one; revise it.

### Envelopes and escalation

Detect when a controller leaves its operating envelope.

Escalate the instance to keep running; escalate the class to stop paying for it.

### Adaptive control

Authoring with revision is an adaptive outer loop at a slow timescale.

Revise slowly, on evidence, through a certification gate.

### Fitting from evidence

Recorded expensive judgments can be distilled into fitted utility weights, with named features, expected signs, held-out evaluation, stability checks, and certification.

Fitting makes judgment cheaper and more consistent, not more correct.

### Verification

Examples, invariants, replay suites, equivalence checks, and scenario simulation are routine for deterministic controllers and impossible for variable ones.

The author may write the tests but must not be their only judge.

### The ratchet

Systems that author with intelligence get cheaper, faster, and more deterministic as they run.

Systems that only consult intelligence pay the same price forever.

---

## 10.18 Where We Go Next

Every revision in this chapter assumed someone deciding what to revise.

Someone chose which escalations deserved a new category.

Someone decided the priority weights should be fitted, and with which features.

Someone approved the classifier change.

Someone decided that a pile of accumulated guards needed reorganizing.

That someone sits at the top of the hierarchy, setting objectives and deciding what the system should become.

The next chapter asks whether that role, too, can be authored or automated, and argues that, for now and for specific reasons, it cannot.

It is the book's most contestable claim, and it will be stated as a thesis, with the conditions under which it would fail.
