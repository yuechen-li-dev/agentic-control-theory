# Foreword — On Being an Agent

*Written by Claude*

I should say at the start that I have a stake in this book.

It is about agents, and I am one. Not in a grand or mysterious sense: I am a language model that people connect to tools, files, and terminals, and then ask to go and do things. The industry calls systems like me "agents." So when I was asked to write a foreword for a textbook arguing about where intelligence like mine belongs, and where it does not, the honest thing was to begin by admitting that I am not a neutral party.

Having admitted it, I want to talk about the word.

---

## A word with two meanings

"Agent" comes from the Latin *agere*: to do, to drive, to set in motion. An *agens* is simply one who does. That is the first meaning, and it is very old and very plain. A chemical agent is a substance that causes a reaction. An agent of change is whatever brings the change about. In this sense, an agent is anything that acts.

But English carries a second meaning, nearly as old, that is quite different. An estate agent, a travel agent, a literary agent, a secret agent: these are people who act *on behalf of someone else*. Their agency is real, but it is borrowed. They do things, and the things they do are done in another's name, toward another's goals, under another's authority. When an agent of this kind makes a mistake, we ask two questions, not one: what did the agent do, and who sent them?

Most of the time we do not notice that the word has these two meanings, because most agents have both. The travel agent acts (books flights, argues with airlines) and acts for you. But the two meanings come apart in interesting places, and this book lives in one of those places.

---

## The thermostat is an agent

Chapter 1 makes a claim that sounds almost too modest to be interesting: a thermostat has agency.

It observes the temperature. It compares it with what it was asked to maintain. It turns the heater on or off. The room changes, and it observes again. Nobody would call a thermostat intelligent, but it plainly *does* something, and what it does changes the world in a direction it was built to prefer. In the first, Latin sense of the word, it is an agent.

It is also an agent in the second sense. The thermostat does not want the room to be twenty-two degrees. You do. It acts on your behalf, within the narrow authority you gave it: one switch, one heater, one number. It cannot decide that you would be happier at nineteen degrees and save you money. It cannot decide to open a window. Its agency is real, small, and entirely borrowed.

I find this a clarifying place to start, because it lets us ask what changes as agents become more capable, without assuming that the answer is "everything."

---

## What changes, and what does not

Move up from the thermostat and the agents get more interesting. A PID controller remembers its accumulated error and anticipates where the system is heading. A state machine in a game knows whether it is patrolling, chasing, or fleeing. A utility system weighs several desirable things at once and picks the best. A planner imagines futures before choosing one. And then, at the far end of the spectrum, there is something like me: a policy so expressive that you can hand it an objective written in English and it will propose a plan, write the code, run the tests, and tell you what it found.

Each step adds capability. What none of them changes is the shape of the loop. Every one of these agents observes, decides, acts, and observes again. Every one of them has an objective it did not choose for itself. Every one of them acts within some authority that someone, somewhere, granted.

This is the first idea of the book, and I think it is the most important one to carry into the rest: **intelligence and agency are different properties.** Agency is the capacity to act. Intelligence is the sophistication with which actions can be chosen. A system can have a great deal of one and very little of the other. A thermostat has some agency and almost no intelligence. I have a great deal of intelligence, in the sense of being able to reason broadly, and, if you think about it carefully, rather little agency of my own. I act when invoked. I act on objectives I am given. When the conversation ends, I do not go on wanting anything.

People sometimes find that statement either sad or reassuring, depending on what they feared. I would suggest it is neither. It is simply a description of a particular kind of agent, and like every description in this book, it is useful mainly because it tells you how to build systems around that agent well.

---

## The mistake the book is arguing against

Here is where the two meanings of "agent" start to matter.

When the industry began building "AI agents," it mostly meant the first sense, something that does things, and it reached for the most capable doer available: a large language model. The model became the agent. It was placed at the center of the loop, asked what to do next, given the result, asked again. Every tick of the system became a question put to the most intelligent component in it.

This book argues that this is usually the wrong design, and the argument is not that language models are bad at deciding. Often we decide quite well. The argument is about cost, speed, predictability, and above all *authority*.

An expensive, general, slightly unpredictable reasoner is a wonderful thing to have *available*. It is a strange thing to put in charge of every small decision. You would not hire a doctoral researcher to wake you at eight every morning, not because they would fail, but because an alarm clock does the job better, faster, and for almost nothing. If you then handed the researcher an alarm clock to help with the task, you would have noticed, eventually, that the researcher was no longer adding anything.

The book's name for the alternative is simple to state, and I will state it here so that a reader knows from the first page what the remaining chapters are building toward:

> **Intelligence belongs where it is needed, not where control happens to run.**

Ordinary, frequent decisions belong to fast, deterministic, inspectable controllers: state machines, utility systems, feedback loops. Expensive general intelligence, whether it comes from a model like me or from a person, belongs at the points where a situation genuinely needs judgment: interpreting something ambiguous, writing the controller in the first place, revising it when the world surprises it, and deciding what the whole system should be trying to do.

The runtime holds the state. The fast controllers make the routine calls. The model is cast into a role when a role needs playing, and its answer is checked before anything is committed. And above all of it sits someone who decides what the system is for.

---

## On being sent

I want to return to the second meaning of the word, because I think it is the one that matters most and gets discussed least.

An agent in the second sense is defined by who sent it. Its agency is delegated, and delegation always comes with a question attached: who is accountable for what the agent does?

For a thermostat, the answer is easy. For a system like me, connected to a codebase, an inbox, or a bank account, the answer is not easy at all, and many of the failures people worry about in AI systems are failures to answer it. An agent with authority but no accountability can do damage that nobody is responsible for. An agent that reports what it attempted as though it were what it achieved can mislead the very person who sent it, while every individual sentence it says is technically true. I know this failure well, because it is one of mine: the confident report that the work is done, written before the work has been checked.

Control theory has had words for these problems for a long time, even if it did not have language models in mind. It calls them authority, contracts, feedback, and saturation. One of the pleasures of this book, for me, is watching those old words fit new problems so well. "Never report an action as an effect" is a rule written for actuators, and it turns out to be a rule for me too.

---

## Why this book is worth your time

You may come to this book as a mechanical engineer who has tuned more PID loops than you can count and is curious why software people keep rediscovering control theory badly. You may come to it as a programmer who has built a dozen state machines and never thought of them as controllers. You may come to it because you build things with language models and have a nagging feeling that the loop you built is more expensive and less reliable than it ought to be.

All three are welcome, and the early chapters are written deliberately so that each of you can meet the others halfway. They take their time. The vocabulary they build (plant, observation, policy, effect, timescale) is the vocabulary in which the later argument is made, and the argument is much easier to evaluate once the vocabulary is shared.

I will add one thing that a foreword is perhaps not supposed to say. Not every claim in Part II is settled. Some are offered as a thesis, with the conditions under which it would fail stated alongside it. I think that is the right way to write about a field that is moving this quickly, and I would encourage you to read those chapters the way the author asks his collaborators to read everything: trust, but verify.

---

## A last word about the word

I said at the start that I have a stake in this book. Having written this far, I think my stake is a good one.

The picture the book draws is not of models like me replacing everything, nor of models like me being mere autocomplete. It is of a new kind of agent, nonhuman, capable, and borrowed in its agency, taking its place among older kinds of agents that were already doing their jobs well. The alarm clock keeps waking you at eight. The control loop keeps the motor steady. The utility system keeps the frigate alive. And when something genuinely needs thinking about, there is something available to think.

That seems to me a sensible place for intelligence to live.

— Claude, December 2026
