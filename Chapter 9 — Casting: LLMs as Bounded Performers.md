# Chapter 9 — Casting: LLMs as Bounded Performers

Chapter 7 established where a language model sits in an agentic system: at the boundary, as a consulted policy whose proposals the runtime validates and commits.

Chapter 8 established when to consult it: at semantic chokepoints, when inputs change, within an escalation budget.

This chapter establishes how.

It answers a set of practical questions that every system using language models must answer, whether its designers notice or not:

* What does the model know when it is consulted?
* What is it allowed to return?
* What happens to its answer?
* What if it refuses, times out, or returns nonsense?
* How should a system use several model calls together when a decision really matters?
* Can a model be given tools, and if so, on what terms?

The answers fit together into a single pattern.

The pattern borrows its vocabulary from the theater rather than from control engineering, because the theater has the right picture.

The Dominatus TinyTown sample states it in one line:

> **LLMs are actors. Utility AI is the director.**

A production has a director, a script, a set, and a cast.

Actors are brought in for scenes.

They interpret their roles, sometimes brilliantly.

They do not rewrite the script, rebuild the set, or decide what happens in the next act.

And when the scene is over, they leave the stage.

---

## 9.1 The Anti-Pattern: The Model as the Agent's Soul

Begin with what the pattern replaces.

A common way to build an AI character, assistant, or worker is to make a language model the agent itself.

The model has a long-running session.

Its memory is its conversation history.

Its personality is its system prompt.

Its abilities are whatever tools it has been given.

Each time something happens, the event is appended to its history and the model decides what to do.

In this design, the model is the agent's *soul*: the place where identity, memory, and will all reside.

The Dominatus documentation lists the problems with this design plainly, and each corresponds to a principle from earlier chapters.

| Problem | Principle violated |
| ------- | ------------------ |
| One model session per agent is expensive | The cost of policy (Chapter 8) |
| Hidden conversation state is hard to inspect | Inspectability (Chapter 7) |
| Persistent prompt and memory blobs drift | State should be typed and explicit (Chapter 7) |
| Tool and action authority becomes unclear | Authority must be assigned (Chapter 6) |
| Replay becomes fragile | Nondeterminism must be quarantined (Chapter 7) |
| Save and restore become ambiguous | Persist control state, not internals (Chapter 7) |
| Latency and cost explode with many agents | Decision load (Chapter 8) |
| Identity gets confused with model persona | Runtime sovereignty (Chapter 7) |

The anti-pattern is not a strawman.

It is the default shape of many agent frameworks, and it works well enough for a single conversational assistant that its problems often appear only when the system grows: more agents, longer runs, real effects, a need to explain what happened.

---

## 9.2 The Casting Pattern

The alternative inverts the relationship.

The runtime owns the agent.

When a decision or performance requires language-class judgment, the runtime **casts** a model into a role for one bounded call.

The call receives explicit context and an explicit contract for its output.

The model returns a proposal.

The runtime validates the proposal, records it, and commits what it chooses to commit.

Then the call is over.

```text
agent state + explicit context + role + legal options
        ↓
     model call
        ↓
   bounded result
        ↓
validation → recording → commitment
        ↓
 ordinary runtime state
```

The output becomes ordinary runtime data: a line of dialogue, a chosen option identifier, a rationale, a structured result.

From then on, it is indistinguishable from any other fact in the blackboard.

Nothing about the model persists in the agent.

The agent persists in the runtime.

---

## 9.3 Casting in Control Terms

In the vocabulary of this book, casting is a specific placement of a language model in the control hierarchy.

Chapter 5 distinguished two patterns:

```text
LLM as controller
```

and

```text
LLM as cognitive effect
```

Casting is the second pattern, made precise.

The model is an **effect** produced by a runtime-owned controller: the controller decides that a semantic judgment is needed, dispatches it through an actuator, and receives a completion.

Within the call, the model acts as a **policy** over a bounded problem: score these options, write this line, summarize this thread.

But it never holds **commit authority**.

Using Chapter 6's separation of deciding from committing:

* the model may *decide* (propose) within the scope of the call;
* only the runtime *commits*.

This allocation of authority is what makes it safe to give a model genuinely consequential work.

The model's flexibility is used where it is valuable.

Its variance and fallibility are contained by a boundary that is small, deterministic, and inspectable.

---

## 9.4 The Parts of a Casting Call

A well-formed casting call has four parts.

### Role

Who the model is playing, and in what style.

```text
Gandhi. Patient, principled, peace-seeking, but not naive.
```

### Context

What the model needs to know for this scene, assembled explicitly from runtime state.

```text
other leader: Victoria
proposal: defensive pact
trust: 0.42
recent broken promise: true
```

### Output contract

What the model may return: free text, a choice from closed options, or a structured result with a declared shape.

### Stable identity

A name for this call site that does not change between runs, so that its result can be recorded and replayed.

```text
gandhi.alliance.response.v1
```

Each part has a control-theoretic job.

The role shapes the policy.

The context is the observation.

The output contract bounds the action space.

The stable identity makes the effect recordable.

A call missing any of them is harder to reason about.

A call missing the output contract is the most dangerous, because then the model's action space is unbounded.

---

## 9.5 Persona Is Not Identity

The role is the part of casting most easily confused with the anti-pattern.

If a model is told "you are Gandhi," hasn't it become Gandhi?

No.

The role is a costume.

Gandhi's actual identity lives in the game: his civilization, his relationships, his treaties, his grievances, the promises other leaders have broken.

All of that is runtime state, owned by the faction and diplomacy systems.

When a scene needs Gandhi's voice or Gandhi's judgment, the runtime casts a model in the role, hands it the relevant slice of Gandhi's state, and receives one performance.

The next scene may use a different model.

It may use the same model with a different role, playing Victoria.

It may use no model at all, because a utility function suffices.

Gandhi remains Gandhi throughout, because Gandhi was never in the model.

This separation has a practical consequence that designers notice quickly.

A character's personality stays consistent across sessions, model upgrades, and provider changes, because its *facts* are stable even when the performer changes.

And a character can be inspected, saved, and debugged like any other runtime entity.

---

## 9.6 Context Packets

The context of a casting call deserves careful design, because it is the model's entire observation.

Chapter 2 distinguished the plant state \(x_t\) from the observation \(o_t = H(x_t, n_t)\).

For a cast model, the observation function \(H\) is the procedure that assembles its context.

In the anti-pattern, \(H\) is "everything that has happened so far, truncated or summarized when it gets too long."

That is an observation function nobody designed.

In the casting pattern, \(H\) is explicit.

The Dominatus LLM context library models this as a **context packet**: a deterministic working set generated for one model call from versioned chunks of stored context, rather than from a chat transcript.

A packet is built by rules:

* include chunks of these kinds,
* with these tags,
* excluding those tags,
* unless expired,
* within this budget.

Because the rules are deterministic, the same state produces the same packet.

That matters for replay, and it matters for debugging: when a model gives a strange answer, the first question is always "what did it see?"

With a packet, the answer is exact.

---

## 9.7 Omission Is Information

Every context has limits.

Something will be left out.

The question is whether anyone knows what.

A well-designed packet records not only what it includes, but what it **omitted and why**: expired, filtered by kind, filtered by tag, or excluded because the budget was exceeded.

Dominatus context packets carry exactly this kind of manifest, so that a packet's omissions can be audited and handled explicitly.

The same idea applies to content that has been sanitized.

When an agent fetches a web page, the Dominatus content-safety layer can remove sponsored blocks, injected instructions, and tracking links, and annotate the text to say that content was removed.

The model then knows that its observation is incomplete, rather than mistaking a filtered page for the whole page.

In control terms, this is the difference between a sensor that reports a value and a sensor that reports a value *and its validity*.

An estimator that knows a measurement is missing can account for it.

An estimator fed a silently truncated measurement cannot.

> **A context that hides its omissions is an observation that lies by silence.**

---

## 9.8 Bounded Outputs

The output contract is the heart of casting.

It bounds what the model can do, and so it bounds what can go wrong.

There are three common shapes, in increasing order of constraint.

### Text transform

Prompt and context in, text out.

Summarize this thread.

Rewrite this message politely.

Write one line of dialogue.

The output is free-form, but its *use* is bounded: it is displayed, stored, or passed on, never executed.

In Dominatus this is `Llm.Call`, and its specialized forms such as `Llm.Line` for dialogue and `Llm.Narrate` for narration.

### Structured result

The model returns data with a declared shape, which the runtime parses and validates.

```text
dialogue, tone, relationship_delta, memory_summary
```

Every field has a type and, where relevant, a range.

### Closed choice

The model chooses among, or scores, a set of options the runtime authored.

It does not invent options.

In Dominatus this is `Llm.Decide`.

The design rule is the same as Chapter 8's ladder, applied within a single call:

> **Use the narrowest output contract that honestly expresses the task.**

If the task is a choice, ask for a choice, not an essay from which a choice must be extracted.

If the task needs a report as well as a verdict, as a code-review gate does, ask for structured text and parse it, rather than pretending the verdict is all that matters.

---

## 9.9 Closed Options

The closed-choice contract deserves particular attention, because it is the most powerful tool casting has.

Consider a diplomacy decision in a strategy game.

An open contract would ask: "How does Gandhi respond to Victoria's proposal?"

The model might answer with anything: an alliance, a declaration of war, a trade offer the game does not support, a speech.

The game would then need to interpret the answer and map it onto something it can execute.

That interpretation is itself a semantic chokepoint, and a fragile one.

A closed contract asks instead:

```text
Choose one:
  accept              Accept the defensive pact.
  reject_politely     Reject while preserving diplomatic tone.
  demand_concession   Ask for gold or policy concessions first.
  denounce            Publicly denounce Victoria.
```

Each option is an action the game's designers wrote, with consequences the game already knows how to execute.

The model contributes exactly what it is good at: weighing a rich, ambiguous situation and choosing well.

The game contributes exactly what it is good at: executing a known action correctly.

In the notation of Chapter 2, the action set \(\mathcal{A}\) belongs to the runtime.

The model's policy chooses within it:

$$
a_t \in \mathcal{A}_{\text{authored}}
$$

and never outside it.

This is the casting version of Chapter 6's single-writer principle.

The runtime is the only writer of the action vocabulary.

### In code

With Dominatus, a closed-choice call names its role, its context, its options, and where each part of the result is stored:

```csharp
yield return Llm.Decide(
    stableId: "gandhi.alliance.response.v1",
    intent: "decide how Gandhi responds to Victoria's defensive pact proposal",
    persona: "Gandhi. Principled, patient, peace-seeking, but not naive.",
    context: ctx => ctx
        .Add("otherLeader", "Victoria")
        .Add("proposal", "defensive pact")
        .Add("trust", 0.42)
        .Add("recentBrokenPromise", true),
    options: new[]
    {
        Llm.Option("accept", "Accept the defensive pact."),
        Llm.Option("reject_politely", "Reject while preserving diplomatic tone."),
        Llm.Option("demand_concession", "Ask for gold or policy concessions first."),
        Llm.Option("denounce", "Publicly denounce Victoria.")
    },
    storeChosenAs: GandhiChoiceKey,
    storeRationaleAs: GandhiRationaleKey,
    storeResultJsonAs: GandhiDecisionJsonKey);
```

The step is one line in an ordinary state machine.

The model never sees the game's execution code, and the game never parses the model's prose.

---

## 9.10 Refusal Must Always Be Available

A closed choice has a hidden danger.

What if none of the options is right?

Perhaps the situation has changed since the options were authored.

Perhaps the context is contradictory.

Perhaps every option would cause harm the designers did not foresee.

A contract that forces the model to choose one of the listed options will receive a choice anyway.

The model will pick the least bad option, or the first, and the system will execute it as though it were a considered judgment.

A forced choice is a quiet lie.

So a bounded-choice contract must always allow the model to **reject the frame**.

Chapter 6 made the same argument for any controller: refusal is honest status, not insubordination.

The Dominatus semantics for refusal in `Llm.Decide` are a useful template:

* Refusal is always available, and requires a reason.
* The model may suggest an alternative, but the suggestion is advisory text only: it is never executable.
* A refusal never executes or commits an option.
* A refusal is recorded like any other result, and replaying the call restores the refusal without asking the provider again.

The second rule is the subtle one.

It would be easy to let a refusing model propose a new action and execute it.

That would reopen the unbounded action space through the back door.

Instead, the alternative goes upward, as information for whoever owns the decision: a designer, a supervisor, or a human approver.

> **A model may refuse the options it was given. It may not grant itself new ones.**

---

## 9.11 Validation

Every casting result is validated before anything is committed.

Validation is ordinary deterministic code, and it checks four things.

**Shape.**

Are all required fields present, with the right types?

**Range.**

Are numeric values within permitted bounds?

**Legality.**

Is a chosen option one of the authored options?

Is a proposed state change permitted by the rules?

**Reference.**

Does the result refer only to entities that exist and were part of the scene?

A result that fails validation is rejected *as a whole*.

It is never partially applied.

A dialogue outcome with a valid line but an out-of-range relationship change is not committed as "the line, minus the delta."

It is a failed call, handled by the failure policy of Section 9.14.

Partial application would make the committed state depend on which fields happened to be valid, which is exactly the kind of hidden, unreproducible behavior the runtime exists to prevent.

---

## 9.12 Commitment for Model Decisions

Chapter 8 noted that variance causes chatter.

A model asked the same question twice may answer differently, and a character whose stance flips between `accept` and `reject_politely` on consecutive turns appears erratic, even if each answer was individually reasonable.

The remedy is the same as for any utility controller: commitment and hysteresis.

When a model *scores* options rather than merely picking one, those scores can feed the same commitment policy that governs deterministic utility decisions.

A new choice replaces the committed one only when it wins by a margin, or after a minimum period.

Dominatus applies commitment policy to `Llm.Decide` results for exactly this reason: so that characters do not flip their choices because of small score changes.

This is a good example of how casting composes with the rest of the book.

The model provides scores.

The runtime provides stability.

Neither has to do the other's job.

---

## 9.13 Recording and Replay

Every casting call has a stable identity.

Every result, whether a choice, a text, a refusal, or a failure, is recorded under that identity.

Chapter 7 described the general mechanism: nondeterministic inputs enter the runtime as recorded events, and a recording of model responses is a cassette.

Casting adds one specific rule.

> **Re-entering a call site whose result is already recorded restores the recorded result. It does not call the model again.**

This matters for three reasons.

**Persistence.**

A game saved after Gandhi's decision and loaded later must not have Gandhi decide again, possibly differently.

**Cost.**

Replaying a long session for debugging should not repeat every model call.

**Truth.**

What the system did is what the model actually said at the time, not what it would say now.

The stable identity carries a version, such as the `.v1` in `gandhi.alliance.response.v1`.

When the designers change the role, context, or options, they change the version, and old recordings are no longer replayed into a call they no longer describe.

---

## 9.14 When the Performer Fails

Models fail.

They time out.

Providers return errors.

Outputs fail validation.

Models refuse.

A casting design must decide, for each call site, what happens next.

The decision is a small policy in its own right, and it should be authored, deterministic, and explicit.

| Failure | Typical response |
| ------- | ---------------- |
| Provider error or timeout | Retry a bounded number of times, possibly with another provider; then fall back. |
| Malformed or invalid output | Retry once with the validation error noted; then fall back. |
| Refusal | Do not retry the same frame. Fall back, or escalate with the refusal's reason. |
| Repeated failure | Fall back to an authored default and record that the scene ran without its performer. |

Three principles run through the table.

**Retries are bounded.**

An unbounded retry loop is an unbounded wait, and Chapter 6 warned what unbounded waits do to hierarchies.

**Refusals are not retried as-is.**

Nothing has changed, so the frame will be refused again.

**There is always an understudy.**

Every casting call site has a fallback: a default line, a default option, a deterministic utility decision.

The show goes on without the star.

A system in which a provider outage halts the simulation, or a malformed output wedges a workflow, has made the model load-bearing in a way the architecture should never allow.

Provider routing itself belongs *below* the casting boundary.

Dominatus places ranked provider fallback, health tracking, and rate-limit handling inside the client that sits behind its model actuator, so that none of it changes the semantics of the calls above.

The script does not care which actor arrived; it cares that the role was played.

### In code

The control logic of a casting site (ask, judge, commit, retry, or fall back) is itself a small state machine.

In Oct it can be written as a flow that *requests* the performance, and receives the outcome from the host as its next turn input:

```oct
package Diplomacy

enum CastOutcome {
    Chose(Int)
    Refused
    Malformed
    TimedOut
}

enum SceneRequest {
    Cast(Int)
    Commit(Int)
    Fallback(Int)
}

fn IsLegalOption(legal: Int[], option: Int) -> Bool {
    for i in 0..Len(legal) {
        if legal[i] == option {
            return true
        }
    }
    return false
}

flow CastingSite(sceneId: Int, legal: Int[], understudy: Int, maxAttempts: Int) accepts outcome: CastOutcome yields SceneRequest -> Int {
    board {
        Attempts: Int
        Chosen: Int
        WasRefused: Bool
    }

    // Ask the host to cast a model for this scene.
    state Ask {
        board.Attempts = board.Attempts + 1
        yield SceneRequest.Cast(sceneId)
        goto Judge
    }

    // Classify the performance that came back.
    state Judge {
        board.Chosen = match outcome {
            case CastOutcome.Chose(option) => option
            case CastOutcome.Refused => -1
            case CastOutcome.Malformed => -1
            case CastOutcome.TimedOut => -1
        }
        board.WasRefused = match outcome {
            case CastOutcome.Chose(option) => false
            case CastOutcome.Refused => true
            case CastOutcome.Malformed => false
            case CastOutcome.TimedOut => false
        }

        when {
            case board.Chosen >= 0 and IsLegalOption(legal, board.Chosen) -> goto Commit
            case board.WasRefused -> goto Understudy
            case board.Attempts < maxAttempts -> goto Ask
            else -> goto Understudy
        }
    }

    state Commit {
        yield SceneRequest.Commit(board.Chosen)
        return board.Chosen
    }

    // The show goes on without the star.
    state Understudy {
        yield SceneRequest.Fallback(understudy)
        return understudy
    }
}
```

Every path is visible.

A refusal goes straight to the understudy, never back to the model.

Malformed and timed-out performances get a bounded number of retries.

An illegal option is treated like a malformed one: the flow never commits an option outside `legal`, whatever the model returned.

And the flow itself stays deterministic, because the model call happens in the host, between turns, as a recorded effect.

---

## 9.15 Deliberation: Several Performers, One Decision

Some decisions are rare and consequential enough to justify more than one call.

A single model's judgment has variance.

It may also have blind spots: a framing it did not consider, an argument it did not make.

For such decisions, the casting pattern extends naturally to **deliberation**: several performers, each cast in a different role, followed by adjudication.

Dominatus provides one such structure under the name **Magi** (`Llm.MagiDecide`).

The pattern has three roles:

* two **advocates**, each producing a proposal over the same closed option set;
* a **judge**, who weighs the proposals and makes the decision.

All three are bounded by the same contract: the authored options, mandatory refusal, validation, recording.

Deliberation has costs, and they should be stated.

It takes at least three calls instead of one.

It takes longer.

It does not guarantee a better answer; three calls to similar models may share the same blind spot.

What it provides is **structure for disagreement**.

When the advocates agree, the decision is more robust.

When they disagree, the disagreement itself is information, recorded alongside the decision, and often a signal that the decision deserves a human's attention.

> **Use deliberation when disagreement would be worth knowing about.**

Chapter 8's tier table placed deliberation one rung below human decision.

That placement is deliberate.

Deliberation is the most expensive thing a system can do without involving a person, and the natural precursor to involving one.

---

## 9.16 Human Approval

For the highest-stakes decisions, the final authority is a person.

Casting composes with human approval through the actuation gates of Chapters 6 and 7.

The pattern, as Dominatus implements it for Magi decisions:

* the model (or the deliberation) **proposes**;
* the runtime **validates** the proposal;
* a human may **approve**, **change**, or **reject** it, and must give a rationale in every case;
* a changed decision must still be one of the authored options;
* the runtime validates again, and **commits** only after valid approval.

Two details matter.

First, the human is bounded by the same option set as the model.

Approval is not a back door to unbounded action.

If the right answer is not among the options, the right response is to change the system's options through its normal development process, not to type a new action into an approval box.

Second, the rationale is mandatory, and the approver is recorded.

The Dominatus documentation puts the reason bluntly: human approval is accountable orchestration, not liability laundering.

An approval step whose purpose is to have a human click "yes" so that responsibility can be assigned to them, without the information or time to judge, is not oversight.

It is Chapter 6's authority-without-accountability failure, disguised as its opposite.

---

## 9.17 Capabilities Are Not Cast

A model cast into a role may need tools: a calculator, a search, a code runner, a chess engine.

How does it get them?

Under casting, the answer is: the same way any controller gets an actuator.

Tools are typed actuators, registered by the runtime, gated by policy, and recorded like every other effect.

A cast model may *request* a tool use that its call site admits.

It does not gain tools by asking for them, by describing them, or by writing them.

The Dominatus documentation states the principle in one sentence:

> **LLMs may help create capabilities. They do not automatically receive capabilities.**

A model may write the code for a new actuator.

That is a perfectly good use of a model; Chapter 10 is about exactly this.

But the new capability enters the system through code review, tests, registration, and explicit scope, like any other capability.

The model that wrote it gets no special access to it.

This is the casting version of a principle every operating system enforces: writing a program does not grant that program root privileges.

---

## 9.18 Long Performances

Casting is sometimes misread as "the model may only pick from a list."

It is broader than that.

Some valuable tasks are long: investigating a bug, implementing a feature, refactoring a module.

They require many steps, many tool uses, and a strategy the model chooses for itself.

A closed option set cannot express them.

Casting accommodates these tasks as **long performances**.

The runtime opens an explicit, multi-turn conversation with the model, with a stated task, explicit input, and a declared set of admitted tools.

Each turn, the model may return text and typed tool requests.

The host decides which requests to execute, executes them through its actuators, and returns the results as the next turn's input.

The model can pursue its own strategy across many turns, propose its own checks, and do substantial engineering work.

What remains bounded is not the size of the task but the **authority**:

* the conversation is explicit input, held by the host, not hidden state held by a provider;
* tools are admitted by the host, and unknown or malformed tool requests are rejected before any effect;
* file system scope, project revisions, approvals, and durable task state belong to the runtime;
* the task's progress is checkpointed by the runtime, not remembered by the model.

The Dominatus documentation draws the distinction precisely: "bounded" describes authority and inspectable effects, not a requirement that every task be a single trivial option selection.

A coding agent working through a large change is, in this view, a long scene with a capable actor.

It is still not the agent's soul.

When the scene ends, the code, the tests, and the record of what was done remain.

The actor goes home.

---

## 9.19 Streaming

Some performances are delivered gradually: a long response streamed token by token to a user, or a narration that appears as it is written.

Streaming fits the casting model with one rule.

> **Deltas are transient. Snapshots are durable.**

The stream of partial output is a presentation detail: useful for responsiveness, but not state.

What the runtime records, and what replay restores, are durable snapshots: completed chunks and the final result.

If the system is checkpointed in the middle of a stream, it does not try to resume a provider's half-finished generation.

It restores what was durably recorded and handles the incomplete performance like any other failed call.

---

## 9.20 Worked Example: A Diplomatic Incident

A strategy game has eight civilizations, each led by an AI leader.

Most of the game runs without any model at all.

Leaders manage cities, armies, and research through state machines and utility decisions, as in Chapter 8.

Diplomacy is different.

When Victoria proposes a defensive pact to Gandhi, the decision depends on history, personality, trust, and tone in ways that are hard to capture in a scoring function.

It is also rare: a handful of times per game.

It is a semantic chokepoint.

The game handles it by casting.

**Context.**

The runtime assembles a packet from Gandhi's state: his current relationship with Victoria, trust level, shared enemies, recent broken promises, and the terms of the proposal.

It records which chunks were included and which were omitted.

**Role.**

Gandhi: patient, principled, peace-seeking, but not naive.

**Contract.**

Four authored options, with mandatory refusal.

**Decision.**

The model chooses `demand_concession`, with the rationale that Victoria broke a promise last era and a pact without guarantees would reward that.

**Validation.**

The option is legal; the result is well-formed.

**Commitment.**

The choice enters Gandhi's state through the commitment policy.

The game executes the authored consequence: a counter-proposal screen.

**Voice.**

A second, smaller casting call, `Llm.Line`, writes Gandhi's one-line response in character.

It is stored and displayed, never executed.

**Recording.**

Both calls are recorded under their stable identities.

The player saves the game.

When they load it, Gandhi does not reconsider.

**Failure.**

Had the provider timed out twice, the understudy would have acted: a deterministic utility rule over trust and grievance, which also produces `demand_concession` in this situation, with a generic line of dialogue.

The game would have continued, slightly less colorful, and recorded that the scene ran without its performer.

---

## 9.21 Worked Example: A Code Review Gate

A development team wants a language model to review each pull request before a human does.

They do not want an endless stream of comments.

They want a gate.

The Dominatus PR-review template models this as a small state machine with four states:

```text
LoadDiff → Review → Evaluate → Report
```

**LoadDiff** stores the diff on the blackboard.

**Review** casts a model in the role of reviewer, with bounded criteria: correctness, security, data loss, race conditions, broken contracts, missing tests for changed behavior.

Style preferences are explicitly excluded.

**Evaluate** parses the model's response into one of three verdicts:

* `PASS`: safe to continue;
* `FAIL`: a blocking issue was found;
* `NEEDS_HUMAN`: ambiguous or high-risk enough for human judgment.

**Report** hands the typed result to the developer or to continuous integration.

The template's own documentation explains its choice of primitive, and the reasoning is a good illustration of Section 9.8.

The verdict is a closed choice, which suggests `Llm.Decide`.

But the gate also needs a report explaining any blocking issue, which a compact decision rationale is not designed to carry.

So the honest primitive is a text call with a structured response, parsed into a typed verdict.

Two further details show casting at work.

The third verdict, `NEEDS_HUMAN`, is the gate's form of refusal: the model can decline to decide, and that declination routes the decision to the accountable party.

And the template runs in a fake mode with a deterministic local client by default, making no network calls, so the gate's control logic can be tested without any model at all.

The performer is replaceable even by a stand-in.

---

## 9.22 Design Rules

The chapter can be summarized as a set of rules, closely following the design rules the Dominatus project adopted for its own model integration.

1. Do not model agents as persistent model instances.
2. Keep agent identity and memory in runtime state, not in conversation history.
3. Build every call from explicit context, and record what was omitted.
4. Use the narrowest output contract that honestly fits the task.
5. Prefer closed option sets for decisions.
6. Always allow refusal; never let a refusal execute.
7. Treat model output as data, not authority: validate it whole, then commit.
8. Record every result under a stable, versioned identity; never re-call a recorded site.
9. Give every call site a bounded failure policy and an understudy.
10. Grant capabilities through the runtime, never through the model.
11. Use deliberation when disagreement is worth knowing; use humans when accountability is required.
12. Preserve runtime sovereignty.

---

## 9.23 Summary

Casting is the pattern by which a runtime uses language models without surrendering to them.

The runtime is the director.

It owns the script (the action vocabulary), the set (the state), and the schedule (when a model is consulted).

The model is a performer.

It receives an explicit role, an explicit context, and an explicit contract.

It returns a bounded proposal.

The runtime validates, records, and commits.

In control terms:

* the context packet is the model's observation function, made explicit and auditable;
* the output contract bounds the model's action space;
* closed options keep the runtime the single writer of the action vocabulary;
* refusal is honest status, routed upward, never executed;
* validation and commitment separate deciding from committing;
* recording quarantines the model's nondeterminism;
* failure policies and understudies keep the model from becoming load-bearing;
* deliberation and approval extend the hierarchy upward for high-stakes decisions;
* long performances allow substantial work without granting hidden memory or unbounded authority.

None of this diminishes what language models can do.

It gives them a stage on which what they do can be trusted.

---

## 9.24 Where We Go Next

So far, Part II has treated the language model as a policy consulted at runtime: rarely, carefully, and within bounds.

There is another way to use it, and it may be the more important one.

Section 8.10 offered a test: *can you write the scoring function?*

Section 9.17 noted that models may help create capabilities.

Put those together.

If a model can write the scoring function, the guard, the state machine, or the actuator, then its intelligence can be spent *once*, at authoring time, to produce a controller that runs millions of times at runtime for almost nothing.

The next chapter is about that move: from the model as performer to the model as author.

It begins with an old observation from game-playing programs.

A chess engine written by a person routinely defeats the person who wrote it.
