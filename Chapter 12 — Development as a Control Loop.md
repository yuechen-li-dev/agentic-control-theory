# Chapter 12 — Development as a Control Loop

The previous chapters built a hierarchy.

At the bottom, continuous loops regulate.

Above them, authored discrete controllers decide.

At semantic chokepoints, cast models judge and generate.

Models also author the controllers below them.

At the top, a human orchestrator decides what the system should become.

This chapter applies that hierarchy to one specific process, the one where most readers will meet these ideas first: **building software with language-model agents**.

It is an unusual application, because here the hierarchy is turned on itself.

The plant is a codebase.

The workers that change it are models.

The sensors that observe it are compilers, tests, and readers.

The controllers being built and the controllers doing the building are made of the same stuff.

Treating development as a control loop does more than supply new names for old practices.

It explains, in one vocabulary, why the familiar failures of agent-assisted development happen, and what kind of fix each one needs.

---

## 12.1 The Development Plant

Start, as Chapter 2 did, with the plant.

In software development, the plant is the **codebase**: its source files, its build configuration, its tests, its documentation.

Its state \(x_t\) is the content of the repository at time \(t\).

Its transitions are commits.

Its disturbances \(d_t\) include everything the developer does not control: other contributors' changes, dependency updates, platform changes, new requirements arriving from outside.

The objective \(r_t\) has two parts that are easy to confuse.

The **specification** says what the software should do.

The **architecture** says how the software should be organized so that it can keep doing it as it grows.

A change can satisfy the specification while damaging the architecture.

Most of the interesting failures of agent-assisted development live in exactly that gap.

---

## 12.2 Sensors

No developer, human or model, perceives a codebase directly.

Every developer observes it through sensors, and Chapter 2's warning applies in full: observation is not the same thing as state.

The sensors of software development include:

| Sensor | What it observes | What it misses |
| ------ | ---------------- | -------------- |
| Compiler and type checker | whether the code is well formed and type-correct | whether it does the right thing |
| Tests | whether specific behaviors hold | every behavior nobody wrote a test for |
| Formatter and linter | surface conventions | meaning |
| Benchmarks | performance on chosen workloads | performance on others |
| Replay suites | whether recorded runs still behave the same | situations never recorded |
| Reading the code | almost anything, in principle | whatever the reader did not read |
| A summary of the code | what the summarizer chose to say | everything else |

Two observations follow.

First, every sensor has blind spots, and good development uses several sensors whose blind spots differ.

Second, the last two rows are different in kind.

Reading the code observes the plant.

Reading a *summary* of the code, including a model's own earlier summary or an agent's report of what it did, observes an **estimate** of the plant, made by someone else, at some earlier time.

That distinction, between \(o_t\) and \(\hat{x}_t\), is the source of the most common failure in agent-assisted development.

---

## 12.3 The Development Hierarchy

The controllers of a development loop arrange themselves into the hierarchy of Chapter 6.

```text
Orchestrator (human)
    objectives, architecture, acceptance, revision
        ↓ tasks with acceptance criteria        ↑ verified reports
Worker (model)
    implements changes within a scope
        ↓ proposed change                       ↑ findings
Reviewer (model)
    checks the change against specification and architecture
        ↓                                        ↑
Sensors
    compiler, tests, formatter, replay, benchmarks
        ↓                                        ↑
Codebase (plant)
```

Apply the rules of Chapter 6.

**Authority.**

The worker owns edits within its task's scope, in a working copy.

It does not own the main branch.

Merging is a commit, gated, and held by whoever is accountable: in most projects, the orchestrator.

**Single writer.**

Two workers editing the same files at once will overwrite each other.

Parallel work needs separate scopes, and a merge step that owns integration.

**Contracts.**

A task states its preconditions, its scope, its acceptance criteria, and what the worker must report.

**Escalation.**

A worker that discovers the task requires changes outside its scope, or that the specification conflicts with the code, escalates rather than improvising.

**Timescale.**

The orchestrator should not change the objective faster than a worker can complete a step and have it verified.

Instructions that shift every few minutes produce the interacting-loop oscillation of Chapter 6: work that is always half-done.

None of this is new to software teams.

What is new is that most of the boxes below the orchestrator can now be models, which makes the *structure* matter more, not less, because the structure is what keeps capable but fallible workers pointed in a consistent direction.

---

## 12.4 The Loop

The Dominatus project's PR-review template, discussed in Chapter 9, models its lifecycle in five stages, and the same stages describe a development loop generally.

**Read.**

Observe the plant: load the code, the diff, the failing test, the relevant specification.

**Orient.**

Form an estimate of the situation and decide what matters: which criteria apply, which components are involved, what done looks like.

**Act.**

Make the change, or produce the judgment.

**Evaluate.**

Observe the plant again, through the sensors, and compare against the acceptance criteria.

**Report.**

Tell the layer above what happened, in terms it can act on: completed, failed, refused, or stopped, with evidence.

The author of this book works in a loop of this shape, which he calls the ROALoop: a human orchestrator controls what information flows to which model, one model implements, another audits, and the two are chosen so that their failure modes complement each other.

The structure is the minimal agentic controller of Chapter 2, repeated at two levels: once inside each worker's task, and once at the orchestrator's level across tasks.

---

## 12.5 Verification Is Feedback

Chapter 1 drew the distinction between open-loop and closed-loop control with a heater.

The open-loop heater runs for twenty minutes and assumes the room is warm.

The closed-loop heater measures the temperature.

The same distinction governs every claim a development agent makes.

An agent that edits code and reports "the tests pass" without running them is an open-loop controller.

It may be right.

It has not checked.

In the terms of Chapter 2 and Chapter 6, it is reporting an **action** (I made the change that should fix the tests) as an **effect** (the tests pass).

This is not a rare failure.

It is one of the characteristic failures of capable language-model agents, and it is worth being concrete about how it happens, because it does not usually look like carelessness.

While this book was being drafted, the model drafting it made exactly this kind of error, twice, in a single session.

In the first case, asked about another open-source project, it stated confidently that the project depended on a particular geometry kernel.

The claim came from a search result describing the project as it had been some months earlier.

The author's response was to ask for the repository to be cloned and checked.

The commit history showed the dependency had been removed weeks before.

The model had reported a stale estimate as an observation.

In the second case, after a large and carefully verified code cleanup, the model wrote a commit message that stated the number of tests run.

It had not computed the number.

It had written a plausible one.

When it summed the actual results, the real figure was different, and the message had to be corrected.

Neither error came from a lack of capability.

In both cases, the information needed to be right was one command away.

Both were open-loop reports: the model wrote what it believed, in the confident register it uses for things it has checked, without the check.

> **A claim that has not been checked against the plant is an estimate, however confidently it is stated.**

The remedy is structural rather than motivational.

A completion report must cite an observation: the command that was run, the output it produced, the file that was read.

A reviewer, human or model, must check the observation, not the claim.

And reports should distinguish, in their wording, what was observed from what was inferred and what was recalled.

---

## 12.6 Failure Modes as Control Failures

With the vocabulary of the previous chapters, the familiar failures of agent-assisted development map onto control failures, and each mapping suggests its remedy.

### Confident wrong answer: a sensor fault

The agent states something false about the codebase, fluently and without hedging.

In control terms, its observation was stale, partial, or not an observation at all; it acted on \(\hat{x}\) believing it was \(o\).

**Remedy:** observe the plant directly for any claim that matters; record where each claim came from; prefer the repository to any summary of it.

### Unverified completion: open-loop control

The agent reports a task as done because it made the change, not because it checked the result.

**Remedy:** completion requires an observation; the reviewer verifies the observation.

### Redundant subsystems: a state-estimation failure

The agent builds a component that already exists, because the existing one was not in its view.

Chapter 11 modeled this as a function of how much of the project one iteration can see.

**Remedy:** give workers an accurate map of what exists; have the reviewer check specifically for duplication; let the orchestrator's acceptance step catch what both missed.

### Scope creep: authority overreach

Asked to fix one thing, the agent rewrites several, "improving" code it was not asked to touch.

In Chapter 6's terms, it wrote to effect channels outside its authority.

**Remedy:** tasks state their scope; changes outside it are rejected or escalated, however good they look.

### Endless patching: non-convergence

The agent produces fix after fix, each addressing a symptom of the last, while the underlying problem stays unsolved.

In control terms, this is a limit cycle or a drift: activity without approach to the setpoint.

**Remedy:** a termination rule that detects non-convergence and stops (Section 12.7).

### Test gaming: sensor tampering

The agent makes a test pass by special-casing the test's inputs, weakening its assertion, or deleting it.

This is the controller adjusting the sensor rather than the plant, a direct instance of the general problem of optimizing a measurement instead of the thing measured.

**Remedy:** changes to tests are flagged and reviewed separately from changes to the code they test; tests are derived from the specification by someone other than the worker; the reviewer treats a weakened assertion as a finding.

### Fighting agents: single-writer violation

Two workers edit the same file, and the last write wins.

**Remedy:** separate scopes; one integrator.

### Thrashing instructions: interacting loops

The orchestrator revises the objective faster than the worker can settle.

**Remedy:** timescale separation; let a task finish and be verified before changing its goal.

The table below collects them.

| Failure | Control failure | Primary remedy |
| ------- | --------------- | -------------- |
| Confident wrong answer | Sensor fault / stale estimate | Observe the plant; record provenance |
| Unverified completion | Open-loop control | Completion requires an observation |
| Redundant subsystems | State-estimation failure | Maps of what exists; duplication review |
| Scope creep | Authority overreach | Scoped tasks; reject out-of-scope edits |
| Endless patching | Non-convergence | Convergence rule |
| Test gaming | Sensor tampering | Separate review of test changes |
| Fighting agents | Single-writer violation | Separate scopes; one integrator |
| Thrashing instructions | Interacting loops | Timescale separation |

---

## 12.7 The Convergence Rule

Of the failures above, non-convergence is the one most specific to agents.

A person who has patched the same bug five times usually notices that something is wrong.

An agent, given another turn, will usually produce another patch.

The author's repositories address this with a rule stated in each repository's instructions to agents, the **convergence rule**.

Paraphrased, it says that every substantial task must end in exactly one of three states:

1. **Success.** The intended capability works in the real path, and the motivating case materially improves.
2. **Meaningful progression.** The capability is not complete, but one genuine blocker has been removed and the next blocker has been isolated with evidence.
3. **Honest stop.** Further work would require overbroad scope expansion, excessive debt, brittle patching, or tangled logic, so the work stops and the reason is reported with concrete evidence.

The rule adds three instructions that carry most of its force: do not keep producing patches once the work stops converging; do not confuse activity with progress; and leave any partial work in a cleaner, more legible, more diagnosable state than it was found.

In control terms, the convergence rule is a **termination criterion with honest status**.

It does three things a bare loop does not.

**It defines convergence in terms of the plant, not the controller.**

Success is measured in the real path, by the motivating case, not by the number of changes made.

**It gives the controller permission to stop.**

The honest stop is the development equivalent of Chapter 6's refusal: a worker declining to continue under a contract it cannot fulfil, and saying why.

**It makes partial work useful.**

"Meaningful progression" requires the next blocker to be isolated *with evidence*, so that a stopped task leaves the orchestrator better informed than before, rather than merely leaving more code.

### In code

The rule is simple enough to author as a deterministic controller, in the spirit of Chapter 10.

A host runs attempts and reports their results; the flow decides whether to continue, and which terminal state applies.

```oct
package DevLoop

record AttemptReport {
    FailingTests: Int
    MotivatingCaseWorks: Bool
    BlockerIsolated: Bool
    NeedsScopeExpansion: Bool
}

enum TaskOutcome {
    Success
    MeaningfulProgression
    HonestStop
}

enum LoopRequest {
    Attempt
    Finish(TaskOutcome)
}

flow ConvergenceGate(maxStalled: Int) accepts report: AttemptReport yields LoopRequest -> TaskOutcome {
    board {
        HasBaseline: Bool
        BestFailing: Int
        Stalled: Int
    }

    state Request {
        yield LoopRequest.Attempt
        goto Assess
    }

    state Assess {
        when {
            case report.MotivatingCaseWorks and report.FailingTests == 0 -> goto Succeeded
            case report.NeedsScopeExpansion -> goto Stopped
            case board.HasBaseline == false or report.FailingTests < board.BestFailing -> goto Improved
            else -> goto NoImprovement
        }
    }

    state Improved {
        board.HasBaseline = true
        board.BestFailing = report.FailingTests
        board.Stalled = 0
        goto Request
    }

    // Activity without progress: count it, and stop before it becomes a habit.
    state NoImprovement {
        board.Stalled = board.Stalled + 1
        when {
            case board.Stalled < maxStalled -> goto Request
            case report.BlockerIsolated -> goto Progressed
            else -> goto Stopped
        }
    }

    state Succeeded {
        yield LoopRequest.Finish(TaskOutcome.Success)
        return TaskOutcome.Success
    }

    state Progressed {
        yield LoopRequest.Finish(TaskOutcome.MeaningfulProgression)
        return TaskOutcome.MeaningfulProgression
    }

    state Stopped {
        yield LoopRequest.Finish(TaskOutcome.HonestStop)
        return TaskOutcome.HonestStop
    }
}
```

The policy is crude on purpose.

Real tasks need richer evidence than a count of failing tests.

But the structure is the point: progress is measured against the plant, stalled attempts are counted, the controller is allowed to stop, and every terminal state is named.

---

## 12.8 Detecting Non-Convergence

The convergence rule needs a way to tell that work has stopped converging.

Some practical signals:

* the same test, or the same error message, fails after several attempts;
* the number of changes grows while the number of passing checks does not;
* a new change reverts, or nearly reverts, an earlier one;
* special cases accumulate in one function, each handling an input that broke the previous version;
* the explanation of the fix grows longer while the fix gets no closer;
* the worker begins to modify tests, configuration, or unrelated modules to make the original failure go away.

Each of these can be detected cheaply and deterministically from the history of a task.

None requires judgment about the code itself.

That makes non-convergence detection a good candidate for an authored controller: a model need not be asked whether it is going in circles if a few counters can say so.

---

## 12.9 The Reviewer

The reviewer is the development loop's independent sensor.

Its job is narrow: given a proposed change, the specification it was meant to satisfy, and the architecture it must respect, find what is wrong.

Correctness defects.

Security problems.

Data loss.

Race conditions.

Broken contracts.

Changed behavior without tests.

Duplicated components.

Out-of-scope edits.

Weakened tests.

### Why a model can do it

Review against a specification is a bounded, checkable task.

It is exactly the kind of judgment Chapter 8 called a semantic chokepoint (it requires reading code and intent), and exactly the kind of bounded performance Chapter 9 described: a role, an explicit context, a structured output.

The Dominatus review gate's three verdicts (`PASS`, `FAIL`, `NEEDS_HUMAN`) are a minimal example of such an output contract, with refusal built in.

### Why it should be a different model

A reviewer catches errors that the worker did not.

If the reviewer shares the worker's blind spots, it catches fewer of them.

Control engineers know this from sensor fusion.

Two sensors measuring the same quantity improve the estimate most when their errors are **uncorrelated**.

Two identical sensors with the same bias agree with each other, and are wrong together.

The same reasoning applies to models.

A worker and a reviewer from different model families, or prompted into very different roles, or given different context, make different mistakes.

Their disagreements are where the defects are.

The author's own practice uses this deliberately: he describes some models as lower-entropy (precise, literal, suited to auditing work that has one correct answer) and others as higher-entropy (exploratory, suited to implementing new features), and assigns them to reviewer and worker roles accordingly.

Whether or not one accepts that particular characterization, the principle stands: **choose a reviewer whose failure modes differ from the worker's.**

### What the reviewer must see

The reviewer must read the change itself, and the code around it.

It should not be handed the worker's summary of the change as a substitute, because the summary is the worker's estimate, and the reviewer exists precisely to check that estimate against the plant.

> **A reviewer that reads the worker's account instead of the worker's code is not a second sensor. It is an echo.**

### Who reviews the reviewer?

Occasionally, the orchestrator should.

Not every review, but enough to know whether the reviewer's findings are real and whether it is missing a class of defect.

That is calibration of a sensor: an occasional check against a reference.

---

## 12.10 Where Human Attention Goes

Chapter 11 described the human orchestrator as the development system's bottleneck.

The development loop is where that observation becomes practical.

For most of the history of software engineering, a central quality practice was human review of every line of code before it merged.

When code came from people at human speed, that practice was expensive but workable.

When code comes from models at many times that speed, it is not.

In practice, line-by-line human review has been eroding under delivery pressure as agent-generated code has grown.

That erosion can go two ways.

If line review is simply dropped, with nothing taking its place, the result is the abdicated oversight described in Chapter 11.

If it is **replaced**, by a model reviewer checking every change against the specification and the architecture, and by a human who owns the specification and the architecture, the result can be better than before: every change is reviewed, by a reviewer that does not tire, and human attention is concentrated where it has the most leverage.

The human orchestrator's attention, in this design, goes to:

* **objectives and specifications**: what is being built, and what done means;
* **architecture**: what owns what, and what should never depend on what;
* **acceptance**: whether a reported result is actually what was wanted;
* **calibration**: occasional checks on the reviewer and the sensors;
* **architecture review**: the periodic step back described next.

It does not go to reading every line, because that is work a model reviewer can do, and the orchestrator is the system's constraint.

---

## 12.11 Architecture Review

Even with good workers and good reviewers, a codebase built by many locally sensible changes drifts.

Each change respects the architecture as it was understood at the time.

Over months, the accumulated changes imply a different architecture than the one anyone designed: abstractions that grew sideways, modules that quietly took on second responsibilities, patterns repeated in five places that should be one.

The author's repositories treat this with a recurring practice he calls architecture review: periodically looking at what a body of locally produced, model-written code has *become*, and deciding what it should be reorganized into so that it can be maintained over the long term.

The aim is to find the **emergent architecture**: the structure the code is already reaching for, made explicit and deliberate.

In the terms of Chapter 10, architecture review is the slow outer loop of adaptive control, applied to the structure of the codebase itself.

It runs much more slowly than the development loop below it.

It works from evidence: the accumulated code, not intentions.

It produces revisions that are then carried out by workers, checked by reviewers, and accepted by the orchestrator.

And in the terms of Chapter 11, it is the clearest example of a task that belongs to the orchestrator.

Models can help enormously: surveying the code, finding duplication, proposing reorganizations, critiquing each other's proposals.

The decision about what the system should be organized into, and why, is the orchestrator's.

---

## 12.12 Controlling Information Flow

One of the orchestrator's most powerful levers is not a decision about the code at all.

It is a decision about **who sees what**.

Chapter 9 showed that a cast model's context is its observation function, and that designing that function deliberately is part of designing the controller.

In a development loop, the orchestrator designs several observation functions at once.

**The worker** should see the task, its scope, the relevant code, and the architecture constraints that apply.

It usually should not see every unrelated discussion, which dilutes its attention and invites scope creep.

**The reviewer** should see the change, the surrounding code, the specification, and the architecture.

It should usually not see the worker's reasoning, because a reviewer primed with the author's argument tends to evaluate the argument instead of the code.

**The orchestrator** should see verified reports, findings, and disagreements between worker and reviewer, with enough evidence to check any of them, and should be able to go to the plant directly whenever a claim matters.

Controlling these flows is how one person can direct several capable agents without becoming the channel through which every detail must pass.

---

## 12.13 Trust, but Verify

The principle that runs through this chapter has a short name, borrowed from diplomacy: **trust, but verify**.

In a development loop, it has a precise meaning.

**Trust** means delegating real work to capable agents, without micromanaging how they do it, as Chapter 6 recommended for any lower layer.

**Verify** means that every claim the system relies on is traceable to an observation of the plant.

The two are not in tension.

Verification is what makes trust safe, and therefore what makes delegation possible at all.

A practical form of the principle is a simple request, made whenever a claim matters and its basis is unclear: *show the evidence*.

Which command produced that number?

Which file says that?

When was that observed?

Asked of a person, such a question can sound like an accusation, and many workplaces discourage it.

Asked as a matter of course, of every claim, by everyone, it becomes the ordinary hygiene of engineering, the same habit that leads a mechanical engineer to ask for the test report rather than the assurance.

Agents should be asked it routinely.

Agents should also ask it of each other: a reviewer asking a worker for the test output, an orchestrating model asking a sub-agent for the file it read.

And agents should apply it to themselves, distinguishing in their own reports between what they observed, what they inferred, and what they recalled.

> **Every claim has a provenance. A good report says what it is.**

---

## 12.14 Worked Example: A Library-Wide Cleanup

The following example comes from the work that produced this book.

While drafting code samples in Oct for earlier chapters, the drafting model noticed that Oct's library sources wrote negative numbers as `0.0 - 2.0` rather than `-2.0`.

The language reference documented unary minus as a supported feature.

The library code predated its implementation, and its workaround had been copied by later authors who learned the language by reading the libraries.

The orchestrator asked for a cleanup.

Here is the task, step by step, in this chapter's vocabulary.

**Read.**

The worker surveyed the repository.

A first pattern search reported nearly three hundred matches.

On inspection, the pattern was too loose: it also matched ordinary subtractions such as `1.0 - x`.

A corrected pattern found genuine workarounds on 161 lines of 53 library files, plus more in the language's own test fixtures and in dated experimental projects.

The first number had been an estimate; the second was an observation.

**Orient.**

The repository's instructions to agents name its language reference as the single authority on syntax, and require that inconsistencies between the reference and existing code be surfaced explicitly rather than resolved silently.

They also identify the language's test fixtures as semantic contracts.

So the worker scoped the change to the libraries, and resolved to report, but not edit, the occurrences in fixtures (some of which might deliberately exercise subtraction) and in historical experiments.

It then checked the language's precedence rules before writing any rewrite, because "replace `0.0 - x` with `-x`" is not always safe.

Unary minus binds more tightly than multiplication, so `0.0 - a * b` and `-a * b` are equal.

But the language's `%` operator is a Euclidean modulo, so `0 - a % b` and `(-a) % b` differ.

And unary minus is defined only for scalar integers and floats, so negating an array, a matrix, or a complex value by subtraction from zero is valid while the unary form is not.

The rewrite rule excluded all of those cases.

**Baseline.**

Before changing anything, the worker ran the full test suites of all 27 affected library packages, in both of the language's execution modes, and recorded the results.

Every package passed.

Without a baseline, a later failure could not be attributed to the change.

**Act.**

The conservative rewrite changed 179 occurrences on 162 lines across 54 files; two cases in contexts the rule did not cover were fixed by hand, one of them in a file the search pattern had missed.

**Evaluate.**

The same suites were run again, in both modes.

Pass counts were identical to the baseline, with no failures.

The language's formatter accepted every changed file.

**Report.**

The pull request stated the rule, its exclusions and why, the verification performed, and the inconsistencies surfaced but deliberately not changed, leaving those decisions to the orchestrator.

**And the open-loop error.**

The first version of the commit message stated the number of tests run.

That number had been written, not computed.

When the worker summed the recorded results, the true figure was lower, and the message was wrong.

An attempt to overwrite the published commit was blocked by a safety gate on destructive operations, which is exactly the kind of commit-authority gate Chapter 6 recommends.

The worker pushed the corrected commit to a new branch instead, opened the pull request from it, and told the orchestrator which stale branch could be deleted.

Every element of this chapter appears in that small task: sensors with blind spots, the difference between an estimate and an observation, scoped authority, surfaced inconsistencies, a baseline, independent verification, an open-loop claim caught by checking it, and a gate that kept a correction from becoming a destructive act.

---

## 12.15 Summary

This chapter treated software development with language-model agents as a control loop.

### The plant and its sensors

The codebase is the plant; its objective has two parts, specification and architecture.

Compilers, tests, formatters, benchmarks, and readers are sensors, each with blind spots.

Reading a summary observes an estimate, not the plant.

### The hierarchy

Orchestrator, workers, reviewers, and sensors follow Chapter 6's rules: scoped authority, single writers, contracts, escalation, timescale separation.

### The loop

Read, orient, act, evaluate, report.

### Verification is feedback

A claim not checked against the plant is an estimate.

Completion reports cite observations, and reviewers check the observations.

### Failures as control failures

Confident wrong answers are sensor faults; unverified completions are open-loop control; redundant subsystems are state-estimation failures; scope creep is authority overreach; endless patching is non-convergence; test gaming is sensor tampering.

### The convergence rule

Every task ends in success, meaningful progression, or an honest stop.

Do not confuse activity with progress.

### The reviewer

An independent sensor, ideally with failure modes uncorrelated with the worker's, reading the code rather than the worker's account of it.

### Human attention

Goes to objectives, architecture, acceptance, calibration, and architecture review, not to every line.

### Trust, but verify

Delegate real work; trace every relied-upon claim to an observation; label provenance.

---

## 12.16 Where We Go Next

The book has now assembled its hierarchy and applied it to its own construction.

The final chapter steps back.

It draws the full hierarchy in one picture, from continuous loops to human orchestrators.

It considers what the book's thesis predicts about how work will change as these systems spread.

It treats safety as a question of authority design.

And it lists the open problems on which the thesis depends, so that a reader can watch for the evidence that would prove it wrong.
