# The Principle-to-Practice Chain, Explained

The Principle-to-Practice Chain, also called the 5 P's, is a way to turn what you value into what you do, and to check that it's working. This document explains the idea first in overview, then each layer in depth. Every layer has a personal example (household finances) and a professional example (a small software team running services in production). The numbers in the examples are illustrative.

For how to build your own set with the AI skills, see the [README](README.md). For complete worked sets, see the [demo](demo/) folder.

**Contents**

- [Part 1: Overview](#part-1-overview): the idea, how the layers relate, and why the order matters
- [Part 2: In depth](#part-2-in-depth): each layer, with tests, common mistakes, a useful shape, and examples
- [Part 3: Putting it together](#part-3-putting-it-together): full chains, weak-to-strong rewrites, and diagnosing problems
- [Part 4: Keeping it alive](#part-4-keeping-it-alive): getting started, maintenance, questions, and terms

---

## Part 1: Overview

### The idea in one minute

Doing what is right is usually simple, but not always easy. Most people already know what they should do. The hard part is doing it on a bad Tuesday, under pressure, when no one is watching. The chain doesn't make the answer more complicated. It makes the simple thing easier to do.

Most guidance fails in one of two ways. It stays too abstract ("be responsible") and nobody knows what to do on Tuesday. Or it is all rules with no reasons, so people follow them mechanically, resent them, or stop when the rules don't fit.

The chain connects the abstract to the concrete in layers, and each layer has a different job:

| Layer | Question it answers | In one sentence |
|---|---|---|
| **Principles** | What do we value? | The core goals everything else serves. |
| **Precepts** | How does that value apply here? | Specific guidance that turns a principle into something you can check a decision against. |
| **Patterns** | How would we know it's working? | Observable evidence, and warning signs when it isn't. |
| **Policy** | What must be done? | Directives that produce the patterns. |
| **Practice** | How do we get good at it? | Exercises that teach people to follow the policy. |

### How the layers relate

```mermaid
flowchart TD
    P1["<b>Principles</b><br/>What we value"]
    P2["<b>Precepts</b><br/>How principles apply in context"]
    P3["<b>Policy</b><br/>What must be done"]
    P4["<b>Practice</b><br/>How we learn to do it"]
    PT["<b>Patterns</b><br/>Evidence it's working"]

    P1 --> P2 --> P3 --> P4
    PT -. checks .-> P1
    PT -. checks .-> P2
    P3 -. produces .-> PT
```

Read it top to bottom. Each layer is more concrete and easier to change than the one above it. Principles change rarely and carefully. Practices can change whenever they stop teaching well.

Patterns sit beside the chain, not in it. Policy exists to produce them, and they show whether the principles and precepts are being honored. If you only remember one thing: **a policy without a pattern is a rule nobody can tell is working, and a principle without a pattern is a hope nobody can check.**

### Why this order

- **Starting with policy** produces rules with no reasons. People follow them until the rules stop making sense, then ignore them.
- **Starting with principles and stopping** produces posters. Nobody knows what to do differently.
- **Skipping patterns** means you never find out whether any of it works.
- **Skipping practice** means people are told what to do but never get better at doing it.

**Why patterns come before policy.** The diagram shows the chain of authority, from values down to activities. The names are listed in the order you *build* them: principles, precepts, patterns, policy, practice. Patterns come third on purpose. Decide what evidence would show a precept is being honored, then write only the rules needed to produce that evidence. Writing policy first tends to produce rules that are easy to check rather than rules that matter.

### Simple, not easy

The chain separates what is simple from what is hard:

- **Principles and precepts are the simple part.** They say what is right and how it applies here. Most people could write them in an afternoon.
- **Patterns show where it is hard.** When an expected pattern is missing, the gap is usually not ignorance. It is the point where doing the right thing costs something.
- **Policy removes the need for willpower.** An automatic 10% transfer on payday means no one has to decide, again, to save.
- **Practice makes it easier by rehearsal.** The monthly money date and the quarterly game day exist because people do hard things better when they have done them before the pressure arrives.

So when a chain isn't working, don't ask "do we know what's right?" first. Ask "what makes it hard, and which layer could make it easier?"

### Traceability

Every item should be able to answer "why do we do this?" by pointing up the chain:

> Practice → teaches → Policy → produces → Pattern → is evidence of → Precept → embodies → Principle

If an item can't point up, it's an orphan. Either it isn't justified, or a layer above it is missing. The principle-to-practice skills mark these links with IDs (`PR1`, `PC1`, `PT1`, `PO1`, `PX1`) so you can see them.

### Two worked chains at a glance

| | Personal (household finances) | Professional (team running services) |
|---|---|---|
| **Principle** | Resilience over optimization: a bad month never becomes a crisis. | Own what you ship: the team that builds a service runs it.[^vogels] |
| **Precept** | Pay the future first: money for later is set aside before we spend.[^clason] | Observable before production: a service goes live with the means for its owners to see its health and diagnose it. |
| **Pattern** | Savings cover at least three months of expenses, and no card balance is carried two months in a row. | Every production service has a dashboard, alerts, a runbook, and a named owner. |
| **Policy** | On payday, 10% moves automatically to savings. | No service goes to production until it meets the readiness checklist, signed off by the tech lead. |
| **Practice** | A 20-minute monthly "money date" that includes a "what if income stopped?" walkthrough. | A quarterly game day where the team diagnoses an injected failure using only the dashboard and runbook. |

---

## Part 2: In depth

### 1. Principles

**What they are.** Principles are the core, fundamental values and guides that serve as goals to obtain and curate over time. They are the highest-level commitments in the framework, and everything else traces back to them.

**What they are not.** A principle is not a law. A law is something that should never be deviated from. A principle is a stringent goal that someone with *executive discretion* can adjust. That distinction matters: when two principles collide, or circumstances change, a person with the authority to decide can adjust a principle on purpose. A law doesn't bend, so it is the wrong tool for values.

**How to tell a good one.**

- **A reasonable person could choose the opposite.** "Be good" fails this test: nobody picks "be bad". "Consistent over clever" passes: plenty of reasonable teams prefer the best tool per problem.
- **It costs something.** If honoring it never requires giving something up, it's decoration. "Safe by default" costs speed on small jobs.
- **It's a value, not a rule or a method.** "Never commit secrets" is a rule (policy). "Safe by default" is the value behind it.
- **It's short.** A name and one or two sentences.

**How many.** Between one and five. Fewer, sharper principles beat a long list, because every principle needs precepts, patterns, and policy behind it.

**Common mistakes.**

- Vague words ("quality", "excellence") with no explanation of what they mean here.
- Platitudes nobody would disagree with.
- Listing rules as principles.
- Not saying what happens when two principles conflict. Decide in advance which wins.

**A useful shape.** "**{Name}.** We value {X}, even when it costs {Y}." Or the "{X} over {Y}" form, which names the trade-off directly and is the form the Agile Manifesto uses:[^agile] *Resilience over optimization*, *Consistent over clever*.

| | Personal | Professional |
|---|---|---|
| **Example** | **Resilience over optimization.** We would rather have a buffer than squeeze out the last bit of return. | **Own what you ship.** The team that builds a service runs it and can diagnose it.[^vogels] |
| **What it costs** | Some growth we'd get by investing the buffer. | Time spent on dashboards and runbooks instead of features. |
| **What it is not** | Not hoarding, and not never spending. | Not blame: ownership means responsibility, not punishment. |
| **Who may adjust it** | The two of us, together. | The Development Manager. |

### 2. Precepts

**What they are.** Precepts are specific, actionable explanations of how a principle applies in a particular context. A principle says what good looks like in general. A precept says how to recognize and pursue it in a concrete situation. Think of a precept as a principle translated into the vocabulary of a situation.

**What they are not.** A precept is not a directive. It guides judgment and doesn't command behavior. "Pay the future first" tells you how to think about spending; it doesn't say how much, when, or what happens if you don't. That's policy.

**How to tell a good one.**

- **It traces to at least one principle.** If you can't say which, it may be a stray preference.
- **Two people would agree whether it was followed.** Specific enough to check a decision against, even though applying it still takes judgment.
- **It implies something observable.** If you can't imagine evidence, you can't build a pattern, and the precept is probably a principle in disguise.

**One principle, several precepts.** A principle usually gets a handful of precepts, one for each place it gets tested. One precept can serve several principles.

**Common mistakes.**

- Writing "must" and "shall" here. That's policy.
- Writing precepts so vague that they're principles again.
- Creating precepts to fill a quota. If a principle needs only one, one is fine.

**A useful shape.** "When {situation}, {how the principle shows up}." The situation is what makes it a precept. *When money comes in, the future gets paid before we decide what to spend.*

| | Personal | Professional |
|---|---|---|
| **Principle** | Resilience over optimization | Own what you ship |
| **Precept** | **Pay the future first.** Money for later is set aside before we decide how to spend what's left. | **Observable before production.** A service goes live with the means to see its health, behavior, and failures, and with an owner who can be reached. |
| **Why it's a precept** | It applies the principle to a context (monthly cash flow) and can be checked against any spending decision. | It applies the principle to a context (going live) and can be checked against any release. |
| **A second precept** | **Big purchases get a pause.** Larger buys wait long enough to weigh them. | **Every change gets a second pair of eyes.** (Serves a different principle, such as quality built in.) |

### 3. Patterns

**What they are.** Patterns are evidence and indicators that principles and precepts are being followed. They are also warning markers: when an expected pattern is missing in a significant way, a principle or precept may be being violated.

**What they are not.** A pattern is not a goal. If you start chasing the pattern itself, people find ways to satisfy it without honoring the precept behind it. Savings balances can be padded; coverage numbers can be gamed. Treat patterns as instruments, not scoreboards.

**How to tell a good one.**

- **It's observable.** Someone could see it, count it, or look it up. "People feel respected" isn't a pattern until you say what behavior or artifact would reveal it.
- **It has both sides.** What it looks like when things are working, and what its absence or violation looks like.
- **"Significant" is defined.** A threshold, a frequency, or an agreed judgment call.
- **It's hard to fake.** Ask: "How could someone satisfy this without honoring the precept?" If the answer is easy, rewrite it or pair it with a second pattern.
- **It says who looks and how.** Where does the evidence come from, and who reviews it?

**Patterns about people need care.** If a pattern is measured by tracking individuals (messages, location, time, performance), you risk surveillance and distrust. Prefer team-level or aggregate measures. In a workplace, such measures can have legal or privacy implications that vary by place, so they should be reviewed by the right owners.

**Common mistakes.**

- Writing aspirations ("everyone is engaged") instead of observations.
- Using a pattern as a target (Goodhart's law: when a measure becomes a target, it stops being a good measure[^goodhart]).
- Measuring individuals when the question is about the team.
- Having no pattern for a precept, so you can't tell whether it's followed.

**A useful shape.** "We see {evidence}. Warning sign: {absence or violation, with the threshold}. Reviewed by {who}, {how often}."

| | Personal | Professional |
|---|---|---|
| **Precept** | Pay the future first | Observable before production |
| **Pattern** | **Buffer and balance.** Savings cover at least three months of expenses, and no credit card balance is carried two months in a row. | **Seen and reachable.** Each production service has a dashboard, alerts, a runbook, and a named owner, and a newcomer can find all four. |
| **Looks like** | The buffer line on the monthly review is at or above target. | In an incident, the first diagnostic step uses the dashboard or runbook. |
| **Warning sign** | A balance carried two months running, or the buffer falling below two months. | An incident where nobody knows who owns the service, or where the first step is "add logging and redeploy". |
| **Used as** | An indicator, reviewed monthly. Not a score to beat. | An indicator, reviewed after each incident. |

### 4. Policy

**What it is.** Policy is a statement or directive that declares the path to follow or the behavior to be obeyed, in order to create the patterns that follow the precepts and principles. It's the first layer that directs rather than guides: precepts shape judgment, policy says what to do.

**What it is not.** A policy is not a principle. It's more concrete and more changeable than the values behind it. A policy that has outlived its usefulness should be changed or dropped without any drama, while the principle stays. If a policy conflicts with a principle, the policy loses.

**How to tell a good one.**

- **It produces a named pattern.** If you can't say which pattern a policy is meant to create, ask whether it belongs.
- **It's the lightest rule that works.** Every policy costs the people who follow it. Ask what it costs and whether something lighter would produce the same pattern.
- **It's unambiguous.** Use clear directive language: "must" and "must not" for requirements, "should" for recommendations, "may" for permissions, and say what each means to you.
- **It names who, what, when, and how often.**
- **It addresses enforcement and exceptions.** How is it noticed? Who may grant exceptions, and how are they recorded? In an organization, who owns the policy and how often is it reviewed?
- **It does not claim more than it can.** A policy doesn't make anything compliant with a law or standard on its own. That's for the right reviewers to confirm.

**Common mistakes.**

- Rules with no reason attached ("because that's the rule").
- Policy by accumulation: adding a rule after every incident and never removing any.
- No exceptions process, so people quietly route around the rule.
- Writing directive language into precepts, which blurs the layers.
- Frequent exceptions that nobody reviews. If the same exception keeps being granted, the policy (or the precept above it) is wrong.

**A useful shape.** "{Who} **must** / **should** / **may** {action} {when}. Noticed by {how}. Exceptions: {who grants them}, recorded {where}."

| | Personal | Professional |
|---|---|---|
| **Pattern it produces** | Buffer and balance | Seen and reachable |
| **Precepts it follows** | Pay the future first; Big purchases get a pause. (One policy can serve two precepts.) | Observable before production |
| **Policy** | **Automatic saving.** On payday, 10% of take-home pay **must** move to savings automatically. Purchases over $200 **should** wait 48 hours. | **Production readiness.** A service **must not** go to production until it has health endpoints, metrics, structured logs, a dashboard, alerts, a runbook, and a named owning team. |
| **Enforcement** | The automatic transfer is the enforcement. The pause is checked at the monthly review. | The tech lead signs off using a checklist in the repository. |
| **Exceptions** | Either partner may waive the 48-hour pause for a genuine emergency, noted at the next review. | The Development Manager may grant a time-boxed exception with a date to close each gap. |

### 5. Practice

**What it is.** Practices are katas, exercises, and drills that teach the pragmatic means of adhering to policy. They are repeatable activities that build skill, so people can follow the policy under pressure, not only in a calm moment.

**The three forms.**

- **Kata:** a small, repeatable routine done the same way each time. The term comes from martial arts and was brought into software and improvement work by others.[^kata]
- **Exercise:** a scenario or case worked through, often in a group.
- **Drill:** a short, timed repetition of one skill.

**What it is not.** A practice is not a policy. It doesn't mandate outcomes; it shows people how to reach them. "You must run a game day" is policy. "Here is how a game day works, and here's what good looks like" is practice. Practices are the most concrete and most changeable layer. If one stops teaching, change or retire it.

**How to tell a good one.**

- **It teaches a specific policy.** Name which one.
- **It's realistic for your time and people.** A 20-minute monthly practice that gets done beats a two-hour one that doesn't.
- **It has a scenario or trigger.** What are people practicing against?
- **It says what good looks like.** Ideally tied to a pattern, so you can tell it's sticking.
- **There are few of them.** One to three is enough. Choose the policies that are hardest to follow in the moment and teach those first.

**Common mistakes.**

- Mandates dressed as practices.
- Too many practices, which nobody does.
- No success criteria, so nobody knows if it worked.
- Leaving a hard policy untaught without noticing. (It's fine to leave one untaught on purpose, as long as you say so.)

**A useful shape.** "{Kata | exercise | drill}: {who}, {how long}, {how often}. Steps: {1, 2, 3}. Good looks like: {result, ideally a pattern}."

| | Personal | Professional |
|---|---|---|
| **Policy taught** | Automatic saving | Production readiness |
| **Practice** | **The monthly money date** (kata). Twenty minutes together to review accounts and walk through "what if income stopped for three months?" | **Game day** (drill). Quarterly, 60 minutes, in a non-production environment. |
| **How it runs** | 1. Review the buffer and card balances. 2. Pick one scenario. 3. Check what we'd cut, and in what order. 4. Adjust the plan. | 1. Inject a failure, such as a slow downstream service. 2. The on-call engineer diagnoses using only the dashboard and runbook. 3. Fix whatever slowed diagnosis. |
| **What good looks like** | We can say, without looking anything up, what we'd cut first and how long the buffer lasts. | Diagnosis in under 15 minutes without asking the author, and the runbook is updated afterward. |

---

## Part 3: Putting it together

### The full chain, one context each

**Personal: household finances**

```
Principle   Resilience over optimization
  └─ Precept   Pay the future first
       └─ Pattern   Buffer ≥ 3 months of expenses; no card balance carried two months running
            └─ Policy    10% of each paycheck moves to savings automatically on payday
                 └─ Practice  Monthly 20-minute money date with a "what if income stopped?" walkthrough
```

**Professional: a team running services**

```
Principle   Own what you ship
  └─ Precept   Observable before production
       └─ Pattern   Every production service has a dashboard, alerts, a runbook, and an owner
            └─ Policy    No production release until the readiness checklist is signed off
                 └─ Practice  Quarterly game day diagnosed from the dashboard and runbook alone
```

Real documents are richer than a single chain: one principle usually has several precepts, a pattern can indicate more than one precept, and a policy can produce several patterns. The layers and links stay the same.

### From weak to strong

Most first drafts fail in predictable ways. The same fix applies at every layer: make it specific to a situation, make it checkable, and say what it costs.

| Layer | Weak | Why it's weak | Stronger |
|---|---|---|---|
| **Principle** (professional) | "We value quality." | Nobody would choose the opposite, and it costs nothing. | "**Quality is built in, not inspected in.**[^deming] We prevent defects through review and tests on every change, not a testing phase at the end." |
| **Precept** (personal) | "Be careful with money." | No situation, and no way to tell whether it was followed. | "**Pay the future first.** Money for later is set aside before we decide how to spend what's left." |
| **Pattern** (professional) | "The team is engaged with code review." | An aspiration. Nobody can observe "engaged". | "Every merged change has an approving review from someone other than the author, and first review typically arrives within one working day. Measured at team level." |
| **Policy** (professional) | "Code should be reviewed appropriately." | "Should" and "appropriately" are undefined, and it says nothing about who, when, or how it's noticed. | "Changes to main **must** go through a pull request with one approval from someone other than the author and a passing build. Branch protection enforces it." |
| **Policy** (personal) | "We'll try to save more." | No amount, no timing, nothing to notice it by. | "On payday, 10% of take-home pay **must** move to savings automatically." |
| **Practice** (professional) | "Everyone must attend annual security training." | A mandate, with no scenario and no measure of success. | "**Break your own endpoint** (kata): 20 minutes monthly. Attack one endpoint, fix what gives way, add a regression test." |

### Using patterns to diagnose problems

When something goes wrong, patterns point you to the right layer to fix:

| What you see | Likely cause | Where to look |
|---|---|---|
| The pattern is missing, and nobody is following the rule | The policy is unclear, unenforced, or too costly | Policy, then practice |
| People follow the policy, but the pattern still doesn't appear | The policy doesn't actually produce the pattern | Policy |
| The pattern appears, but the real problem remains | The pattern is being gamed, or it measures the wrong thing | Pattern, then precept |
| Everyone follows everything, but outcomes still feel wrong | The precept doesn't capture the principle in this context | Precept, then principle |
| Two rules contradict each other | Two principles are in conflict, with no agreed winner | Principles |
| People know the rule but fail under pressure | They haven't practiced | Practice |

### Quick test: which layer is this?

If you aren't sure which layer a statement belongs to, ask:

| Question | If yes, it's probably a... |
|---|---|
| Could a thoughtful person reasonably choose the opposite, and does honoring it cost something? | **Principle** |
| Does it explain how a value applies to a particular situation, without commanding anything? | **Precept** |
| Could someone observe it, count it, or look it up to tell whether things are working? | **Pattern** |
| Does it say what must or must not be done, by whom, and when? | **Policy** |
| Does it describe an activity people repeat to get better at something? | **Practice** |

### Principles versus laws, and why it matters

Because principles can be adjusted by someone with executive discretion, they are meant to be revisited deliberately. That keeps the framework honest: values are held firmly but not frozen, and rules (policy) that no longer serve a value can be changed without a crisis. Where something must never bend, such as a legal requirement, it's a law or an external constraint, not a principle. Record it as a constraint the policies must fit within, and have the appropriate legal or compliance owners confirm that fit.

### Scale: personal versus organizational

The layers are the same at any size. What changes is the weight:

- **Personal:** short items, few fields, informal tone. The only decision-maker is you (or you and a partner). A small set of habits you'll actually keep matters more than completeness.
- **Organizational:** the same items, plus an owner, an approver, a review date, a classification, and an explicit exceptions process. Patterns about people need privacy and HR review, and nothing in the document claims legal or regulatory compliance.

---

## Part 4: Keeping it alive

### Getting started

- **Go deep before wide.** Take one principle all the way down to a practice before adding the next. One complete chain teaches more than five principles with nothing under them.
- **Prefer one pattern you'll look at** over five you won't.
- **Use your own words.** A principle in borrowed corporate language is easy to agree with and easy to ignore.
- **Write down the trade-offs.** When you decide which principle wins a conflict, or choose to leave a pattern without a policy, record the reason. Future you, or a new team member, will want it.

### How often each layer changes

The higher the layer, the less often it should change. These cadences are suggestions; pick what fits.

| Layer | Revisit when | Suggested cadence |
|---|---|---|
| **Principles** | Goals or ownership change; two principles keep colliding with no agreed winner. | Yearly, or after a major change |
| **Precepts** | A principle changes; a new kind of situation appears; policies are followed but outcomes still feel wrong. | Every few months |
| **Patterns** | Nobody looks at them; they're being gamed; they no longer tell you anything. | At each review |
| **Policy** | Patterns show it isn't working; exceptions pile up; its cost outweighs what it produces; an incident exposes a gap. | After incidents, and at the review date |
| **Practice** | It stops teaching; people skip it; new people join. | After each run, if needed |

### Changing things without breaking the chain

- **Check what cites it.** When you change an item, review everything below it that points to it. A changed precept may leave a pattern measuring the wrong thing.
- **Retire, don't renumber.** If you remove an item, keep its ID out of use so old references still make sense.
- **Treat exceptions as data.** One exception is judgment. The same exception every month is a policy that needs to change.
- **Record why.** A short note on each change, and in an organization, a change-log row with the date and who decided.

### Frequently asked questions

**Do I need all five layers?** No, you can stop early. But each skipped layer has a cost (see [Why this order](#why-this-order)). The smallest useful set is one principle, one precept, and one pattern you'll actually check.

**Can a pattern exist without a policy?** Yes. Some patterns emerge from good precepts alone, without any rule. Say so explicitly, so it's a recorded choice and not a gap.

**What if a policy conflicts with a principle?** The policy loses; change it. If the same conflict keeps coming back, two principles probably need an agreed winner.

**What if a principle conflicts with a law or contract?** The law or contract wins. Record it as a constraint the policies must fit within, and have the appropriate legal or compliance owners confirm that fit.

**How is this different from a values statement or a handbook?** A values statement usually stops at principles, and a handbook usually starts at policy. The chain connects the two, and adds the evidence (patterns) and the training (practice) that both tend to leave out.

**Who should be involved?** Personally: you and anyone who shares the responsibility, such as a partner. In an organization: the people who will follow it, a named owner who decides, and an approver. Everyone affected should be able to see the reasons, not only the rules.

### Key terms

| Term | Meaning |
|---|---|
| **Executive discretion** | The authority to adjust a principle on purpose. It's what makes a principle different from a law. |
| **Traceability** | The ability of every item to point up the chain to the principle it serves. |
| **Orphan** | An item with nothing above it. Either it isn't justified, or a layer above it is missing. |
| **Goodhart's law** | "When a measure becomes a target, it ceases to be a good measure." The reason patterns are indicators, not goals. This wording is Marilyn Strathern's summary of Charles Goodhart's observation.[^goodhart] |
| **Kata / exercise / drill** | The three forms of practice: a repeated routine, a worked scenario, and a short timed repetition. |
| **Runbook** | Written steps for operating or diagnosing a service, used in the professional examples. |
| **Game day** | A planned session where a team deliberately injects a failure to practice responding to it. |

### Go further

- **Build your own set** with the principle-to-practice skills. See the [README](README.md).
- **Read complete examples** in the [demo](demo/) folder:
  - [Personal: secure Java for a side gig](demo/personal-secure-java-freelancer.md), with its [conversation](demo/personal-secure-java-freelancer-conversation.md)
  - [Organizational: quality culture for a Spring Boot team](demo/organizational-spring-boot-quality-culture.md), with its [conversation](demo/organizational-spring-boot-quality-culture-conversation.md)

---

## Sources and attributions

The examples and numbers in this document are illustrative. The following phrases and ideas come from other people's work, and the footnotes mark where they appear.

[^vogels]: "You build it, you run it" is Werner Vogels's formulation of team ownership at Amazon. See "A Conversation with Werner Vogels," *ACM Queue* 4(4), May 2006.
[^clason]: The idea of setting money aside before spending, with about a tenth of income as the usual amount, echoes the "pay yourself first" advice associated with George S. Clason, *The Richest Man in Babylon* (1926).
[^agile]: The "X over Y" form follows the *Manifesto for Agile Software Development* (2001), for example "Individuals and interactions over processes and tools." https://agilemanifesto.org
[^goodhart]: The common wording, "When a measure becomes a target, it ceases to be a good measure," is Marilyn Strathern's summary, in "'Improving ratings': audit in the British University system," *European Review* 5(3), 1997, pp. 305-321. The original observation is Charles Goodhart's: "Problems of Monetary Management: The U.K. Experience," in *Papers in Monetary Economics*, Vol. I, Reserve Bank of Australia, 1975.
[^deming]: The idea of building quality in rather than inspecting for it is W. Edwards Deming's. His 14 points include "Cease dependence on inspection to achieve quality." See *Out of the Crisis* (MIT Center for Advanced Engineering Study, 1982).
[^kata]: For kata applied to software practice, see Dave Thomas's *Code Kata* (codekata.com). For kata applied to continuous improvement, see Mike Rother, *Toyota Kata* (McGraw-Hill, 2009).
