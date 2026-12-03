# Chapter 13 — Putting Intelligence in Its Place

This book began with a thermostat.

It observed a temperature, compared it with what it was asked to maintain, and switched a heater.

It had a little agency and almost no intelligence.

The book ends with systems that contain a great deal of both: hierarchies of controllers in which language models author code, judge situations, review each other's work, and perform bounded roles, all beneath a person who decides what the system is for.

Between those two endpoints, the book has made one argument in many forms.

This final chapter gathers it together.

It draws the whole hierarchy in one picture, restates the principles that govern it, considers what the argument predicts about how work will change, treats safety as a problem of authority design, and lists the open problems on which the argument depends.

It ends where the foreword began.

---

## 13.1 The Whole Hierarchy

Here is the architecture the book has assembled, from the top down.

```text
┌─────────────────────────────────────────────────────────────┐
│ Human orchestrator                       days to months     │
│   objectives · architecture · acceptance · revision         │
│   commit authority for irreversible effects                 │
└───────────────┬─────────────────────────────▲───────────────┘
      objectives │                             │ verified reports, escalations
┌───────────────▼─────────────────────────────┴───────────────┐
│ Language models                          seconds to hours   │
│   authors of controllers · reviewers · cast performers      │
│   at semantic chokepoints · long bounded performances       │
└───────────────┬─────────────────────────────▲───────────────┘
 authored code,  │                             │ escalations,
 bounded proposals                             │ recorded evidence
┌───────────────▼─────────────────────────────┴───────────────┐
│ Runtime (sovereign over state)                              │
│   blackboards · actuators · gates · events · replay         │
│                                                             │
│   Learned scorers                        milliseconds       │
│   Authored discrete controllers          microseconds       │
│     state machines · utility · guards · contracts           │
└───────────────┬─────────────────────────────▲───────────────┘
      setpoints  │                             │ measurements, status
┌───────────────▼─────────────────────────────┴───────────────┐
│ Continuous controllers                   micro- to milli-   │
│   PID · state feedback · observers         seconds          │
└───────────────┬─────────────────────────────▲───────────────┘
         effects │                             │ observations
┌───────────────▼─────────────────────────────┴───────────────┐
│ Plant                                                       │
└─────────────────────────────────────────────────────────────┘
```

Read it in three directions.

**Downward flow authority and objectives.**

Each layer tells the layer below what to want, not how to do its job.

**Upward flow observations, status, and escalations.**

Each layer reports to the layer above in terms the layer above can act on, and passes up only what it cannot handle.

**Across the diagram run timescales**, from the plant's microseconds to the orchestrator's months, separated by large ratios so that each layer can treat the layer beneath it as a nearly ideal actuator.

Every element in the diagram already existed in some form before language models.

What language models changed is the middle: a new class of policy that is general, expensive, slow relative to the layers below it, stateless between calls, and, crucially, able to write the controllers that run beneath it.

The book's argument is about where that class of policy belongs.

---

## 13.2 Six Principles

The argument can be compressed into six principles, each developed in an earlier chapter.

### 1. Agency is not intelligence

A thermostat has agency.

A frontier model has vast intelligence and, on its own, rather little agency: it acts when invoked, on objectives it is given, within authority it is granted.

Designing a system means deciding where each is needed, and they are rarely needed in the same place.

*(Chapters 1 and 2.)*

### 2. Authority is designed, not assumed

Every effect channel has an owner.

Authority over a channel is delegated by writing objectives, not outputs.

The authority to decide an effect is separated from the authority to commit it.

Refusal is honest status.

*(Chapter 6.)*

### 3. The runtime owns the state

The authoritative state of every agent lives in the runtime: explicit, typed, inspectable, persistent, replayable.

Models read projections of that state and propose changes.

The runtime commits.

*(Chapter 7.)*

### 4. Use the cheapest sufficient policy

Policies cost latency, compute, variance, and failure.

Decisions whose scoring function can be written belong to cheap, deterministic controllers.

Language-class judgment belongs at semantic chokepoints, consulted when inputs change, within an escalation budget.

*(Chapter 8.)*

### 5. Cast, then author

When a model is consulted, it is cast in a bounded role, with explicit context, a narrow output contract, mandatory refusal, validation, and recording.

Better still, its intelligence is spent once, at authoring time, to write a controller that makes the decision for it thereafter, and the system ratchets toward cheaper, faster, more deterministic, better-tested control.

*(Chapters 9 and 10.)*

### 6. Orchestration stays human, for now

The top layer, which decides what the system should become, depends on durable global state and on learning from experience in the policy itself.

Today's agents carry state in briefings around a frozen policy.

Until that changes, the human orchestrator is load-bearing, and is the system's constraint.

*(Chapters 11 and 12.)*

Together they amount to the sentence the foreword placed on the first page:

> **Intelligence belongs where it is needed, not where control happens to run.**

---

## 13.3 What Changed, and What Did Not

It is worth being clear about what this book does and does not claim is new.

**Control theory did not change.**

Feedback, stability, timescale separation, hierarchical control, adaptive control, hysteresis, and the separation of command from veto are decades old.

The book has borrowed from them freely, and has tried to credit them.

**Software engineering did not change.**

Ownership, interfaces, contracts, determinism, testing, review, and least privilege are older than most of the people now practicing them.

**What changed is the policy space.**

For the first time, engineers have access to a general-purpose policy that can interpret almost any situation expressible in language, and that can also write the special-purpose policies that used to require a human author.

That changes the economics of the whole hierarchy.

It makes authoring cheap, which pushes intelligence toward build time.

It makes per-decision judgment possible at semantic chokepoints that previously had to be crudely approximated or handed to people.

And it makes it tempting, because the general policy is so capable, to place it everywhere, including where it does not belong.

The contribution of agentic control theory is to describe that new policy class in the old vocabulary, so that the old lessons apply to it without anyone having to relearn them by failing.

---

## 13.4 What the Argument Predicts About Work

A theory about where intelligence belongs in a control hierarchy is, unavoidably, also a theory about where *people* belong in one.

This section states what the book's thesis predicts.

These are predictions on a question that is economically and politically contested, and they should be read as the implications of one model, not as settled forecasts.

### Intelligence moves from doing to authoring and orchestrating

Under the thesis, the work that models absorb first is the work of the middle layers: writing code, drafting documents, analyzing data, reviewing changes against specifications.

That is work that can be expressed in language or code and checked.

What remains human is the top layer (setting objectives, owning architecture, accepting results, deciding revisions) and accountability for irreversible effects.

### Fields absorb the change in the order they can verify it

Chapter 8's chokepoint test and Chapter 12's emphasis on verification suggest an ordering.

Work whose output can be checked cheaply and mechanically is absorbed fastest, because models can be trusted with it once their output can be verified.

Software, with compilers and tests, comes first.

Mathematics, as formal proof assistants make proofs mechanically checkable, is a natural next candidate.

Fields whose feedback is slow, expensive, contested, or delayed by years, such as much of medicine, law, and strategy, absorb it more slowly, not because the work is harder for models to attempt, but because it is harder for anyone to verify that it was done right.

### Physical work follows the authored-control pattern, not the model-in-the-loop pattern

The thesis predicts that language models will not run machines directly, because a model-authored deterministic controller does the job faster, more reliably, and more cheaply (Chapters 8 and 10).

This is sometimes read as meaning that physical jobs are safe.

The thesis does not say that.

An authored controller is exactly the kind of automation that has always displaced physical work.

The thesis says only that when such automation comes, a model will be its *author*, not its *operator*.

Whether a given physical job is automated depends on the cost of sensing, actuation, and dexterity, which this book has not analyzed.

### Orchestrators get busier, not idler

Chapter 11 observed that a well-built system makes its human orchestrator the bottleneck.

As the layers below speed up, the demand on the top layer rises.

People who orchestrate agentic systems well should expect their productivity to rise sharply, and their workload with it.

Their attention becomes the scarcest resource in the system, and competitive pressure tends to transmit the resulting pace to others, whether or not they chose to work this way.

### More demand for labor is not the same as better conditions for labor

History offers a sobering reminder that automating one step of a process can *increase* the demand for human labor elsewhere, while making that labor's conditions worse.

The cotton gin, introduced in the 1790s, automated the separation of seeds from short-staple cotton fiber, which had been the bottleneck of upland cotton production.

The result was not less labor.

Upland cotton became enormously profitable, cultivation spread across the American South, and demand for the labor that had *not* been automated (planting, tending, and above all picking, which would not be mechanized for well over a century) soared.

That labor was the labor of enslaved people.

The enslaved population of the United States grew from roughly seven hundred thousand at the first census in 1790 to nearly four million by 1860.

The gin saved labor at one step, and multiplied coerced labor at every other.

The example is extreme, and the circumstances of the present are profoundly different.

But its structural lesson applies to any technology that automates a bottleneck: whether the resulting demand for human work is good news depends entirely on who controls the process, and on what protections the people doing the work have.

The thesis of this book predicts the *shape* of the change (where in the hierarchy human work moves).

It says nothing about whether that change is distributed fairly.

That question is not a control-theoretic one, and it deserves more attention than a control theory can give it.

---

## 13.5 Safety as Authority Design

Much discussion of AI safety focuses on the capabilities of models.

This book suggests a complementary focus: the **authority** of the systems that contain them.

A model's capability determines what it *could* do.

The architecture around it determines what it *can* do.

Most of the book's principles are, viewed from this angle, safety principles.

**Separate deciding from committing.**

A model may propose an effect; a gate commits it.

Irreversible, financial, or reputational effects require approval from someone accountable.

**Keep the veto path simple.**

The controller that decides what must never happen should be small, deterministic, and inspectable, never a language model.

**Bound the action space.**

Closed option sets, with mandatory refusal, keep a model from granting itself new actions.

**Grant capabilities through the runtime.**

A model that writes a tool does not thereby receive it.

**Own the state.**

A system whose authoritative state lives in a transcript cannot be inspected, saved, restored, or replayed with confidence.

**Record everything at the boundary.**

What cannot be replayed cannot be investigated.

**Match authority to accountability.**

Every effect should have an owner who answers for it.

Under the thesis of Chapter 11, two risks deserve particular attention.

The first is **abdicated orchestration**: people stepping back from the top of the hierarchy under delivery pressure, leaving many capable agents running without anyone holding the global view.

The defense is to keep commit authority and objective-setting with accountable people, by design, and to resist the gradual removal of gates because they slow things down.

The second is **amplified misuse**: a capable orchestrator with harmful aims directing capable agents.

The defense is safeguards on what agents will do and for whom, which, under this thesis, address the most important variable in the system directly.

Many serious researchers weigh these risks differently, and give more weight to the possibility that the conditions in Chapter 11 will be met sooner than this book expects.

If they are, the authority principles above become more important, not less.

A system designed so that models propose and accountable runtimes commit is safer whichever view turns out to be right.

---

## 13.6 Convergent Evidence

One sign that an idea tracks something real is that people arrive at it independently.

Several developments have pointed in the direction of this book's thesis, from different starting places.

Agent frameworks have increasingly moved authoritative state, permissions, and approvals out of the model's conversation and into the surrounding application.

Model providers and developers have increasingly favored explicit, structured tool calls, typed outputs, and human approval steps for consequential actions.

New classes of model have appeared that are designed not to generate text but to return typed, scored decisions about a given state, intended to sit at decision points inside an application while a general model handles open-ended work. TypeSafe AI's Jev, discussed in Chapter 8, describes itself this way.

Practitioners who run long agent loops increasingly describe their success in terms of the specifications, plans, and judgment a person supplies around the loop, rather than the loop alone.

None of this proves the thesis.

Convergence can also reflect shared fashion.

But it is weak evidence that the problems this book describes are real, and that people meeting them independently are reaching for similar structures.

The counter-evidence to watch for is listed in Section 11.10: long-running, unattended agent projects that converge rather than plateau, and models that learn from their own operation.

---

## 13.7 Open Problems

A textbook should end by saying what it does not know.

These are the open problems on which the book's argument depends, and on which a reader could make progress.

### Continual learning

Can deployed models safely and reliably improve their own policies from operating experience?

This is the single development most likely to invalidate the orchestration thesis.

### Durable, accurate agent state

Can an agent maintain a correct model of a large, changing system without a human curating its briefings?

What would it take to verify that such a model is correct?

### Stability of utility arbitration

Classical control has a mature theory of stability for continuous systems.

Discrete controllers with utility selection, hysteresis, and minimum commitment are widely used in practice, but their stability, especially when composed into hierarchies with continuous loops, has much less theory behind it.

Conditions under which a utility hierarchy is guaranteed not to chatter, deadlock, or oscillate would be valuable.

### Verification of authored controllers

Authored controllers can be tested, replayed, and checked for invariants.

Can they be verified more strongly, for example by proving that a utility function respects stated monotonicity or safety properties for all inputs, at the scale at which models now produce them?

### Calibrated self-report

Chapter 12 showed how often a capable model reports an estimate in the voice of an observation.

Models whose confidence tracks the provenance of their claims (observed, inferred, recalled) would remove one of the most important failure modes in agent-assisted work.

### Measuring orchestration

Chapter 11 proposed indicators: redundancy rate, architectural coherence, escalation trend, convergence.

They are not yet standard measurements.

Defining them precisely, and measuring them across real projects, would turn the orchestration thesis from an argument into an empirical question.

### Composition with variable policies

Chapters 5 and 6 warned that stability does not automatically compose.

Hierarchies that include language models add variance and latency at some layers.

How should timescale separation and contract design be adjusted when one layer's policy is stochastic?

### The economics of the hierarchy

This book has treated cost as a design parameter for a single system.

The broader questions (how the gains from authored and cast intelligence are distributed, and what institutions shape that distribution) lie outside control theory, and matter more than most of what is in it.

---

## 13.8 Reading This Book Later

Books about fast-moving fields age quickly.

A reader opening this one some years from now may find its examples dated, its products renamed, and its benchmark numbers quaint.

The parts most likely to survive are the parts that were never about any particular model.

That a policy should be placed at a layer whose timescale exceeds its decision latency.

That authority should be designed, delegated through objectives, and separated into deciding and committing.

That authoritative state should be explicit and owned.

That expensive intelligence is better spent once, on authoring, than repeatedly, on routine decisions.

That every claim has a provenance.

The part most likely to be overtaken is Chapter 11.

If a reader finds that models now learn from their own operation, maintain accurate state about large systems without curation, and run long projects that converge, then the orchestration thesis has failed, in exactly the way it said it might.

That would not make the rest of the book wrong.

It would move the top of the hierarchy.

The principles that govern how each layer relates to the next would still apply, to a hierarchy with a different occupant at the top.

---

## 13.9 Closing Argument

There is a temptation, when a new kind of intelligence appears, to put it everywhere.

It is capable, so let it decide.

It understands language, so let it run the loop.

It can reason about anything, so let it reason about everything.

This book has argued against that temptation, not because the new intelligence is weak, but because control is not only a matter of intelligence.

It is a matter of placement.

A motor needs a controller that answers in microseconds.

A ship in a simulation needs a decision that costs nothing and never changes its mind for no reason.

A payment needs a gate that a clever argument cannot talk past.

A conversation needs a voice.

An unfamiliar situation needs judgment.

A growing system needs someone who knows what it is for.

These are different jobs.

The art of building agentic systems is matching each job to the controller suited to it: the loop, the state machine, the scorer, the model, the person.

That art is not new.

Engineers practiced it long before language models, every time they chose a relay over a person, a PID loop over a relay, or a person over any machine.

What is new is that one of the controllers available to them can now write the others.

Used well, that is an extraordinary thing.

It means the most capable policy in a system can spend its intelligence building fast, deterministic, inspectable controllers, then step back and let them run, and step in again only when something genuinely needs thinking about.

The alarm clock keeps waking you at eight.

The control loop keeps the motor steady.

The utility system keeps the frigate alive.

The runtime remembers.

The gate holds.

And when something genuinely needs thinking about, there is something available to think, and someone who decides what the thinking is for.

That is what it means to put intelligence in its place.
