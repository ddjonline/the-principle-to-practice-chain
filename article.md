# Your values are probably fine. Your Tuesday is the problem.

*A five-layer framework, a book, and a set of AI skills for turning what you value into what you actually do.*

**Darren Jones** · 8 min read · Principle-to-Practice Chain

---

Most of us already know what the right thing is. Save before you spend. Own the service you ship. Check the input instead of trusting it. The hard part is doing it on a bad Tuesday, under deadline, when nobody is watching.

Guidance usually fails in one of two ways. It stays so abstract ("be responsible") that nobody knows what to do differently. Or it is a pile of rules with no reasons attached, so people follow them mechanically, resent them, and drop them the first time a rule doesn't fit.

I wrote a book about a way to fix that. It is called the *Principle-to-Practice Chain*, or the 5 P's, and the idea is to connect the abstract to the concrete in layers, where each layer has one job.

## The five layers

1. **Principles** — *What do we value?* The core goals everything else serves. Broadest, and the slowest to change.
2. **Precepts** — *How does that apply here?* Guidance that turns a value into something you can check a decision against.
3. **Patterns** — *Is it working?* Observable evidence, plus the warning signs when it is missing.
4. **Policy** — *What must be done?* Directives that produce the patterns you want to see.
5. **Practice** — *How do we get good at it?* Katas, exercises, and drills that teach people to follow the policy.

Here is what that looks like for a household. The principle is *resilience over optimization*: a bad month should never become a crisis. The precept is *pay the future first*, so money for later is set aside before we decide what to spend. The pattern is a buffer of at least three months of expenses, with no card balance carried two months running. The policy is that 10% of each paycheck moves to savings automatically on payday. The practice is a 20-minute monthly "money date" that includes a "what if income stopped?" walkthrough.

The same shape works for a software team. *Own what you ship* becomes *observable before production*, which shows up as a dashboard, alerts, a runbook, and a named owner for every service. The policy is a readiness checklist before launch. The practice is a quarterly game day where the team diagnoses an injected failure using only the dashboard and runbook.

## Why patterns come before policy

The names run top to bottom, but you build them in order: principles, precepts, patterns, policy, practice. Patterns come third on purpose. Decide what evidence would show a precept is being honored, then write only the rules needed to produce that evidence. If you write policy first, you tend to get rules that are easy to check instead of rules that matter.

> A policy without a pattern is a rule nobody can tell is working. A principle without a pattern is a hope nobody can check.

Patterns also make the chain diagnosable. If the pattern is missing and nobody follows the rule, look at the policy and the practice. If everyone follows the rules and outcomes still feel wrong, the precept probably doesn't capture the principle in this context. If people know the rule but fail under pressure, they haven't practiced. When something breaks, you know which layer to open first.

One more thing patterns do: they stay honest about being indicators. Once a pattern becomes a target, people find ways to hit it without honoring the precept behind it. That is Goodhart's law, and the book treats patterns as instruments, not scoreboards.

## What is in the book

The book covers the idea and then goes through each layer in depth. For every layer it gives a test for telling a good item from a weak one, the common mistakes, a useful shape to write it in, and a personal and a professional example. Later chapters show weak-to-strong rewrites ("Code should be reviewed appropriately" versus a policy with a who, a when, and an enforcement mechanism), how to diagnose a failing chain, and how to keep one alive through exceptions, incidents, and change.

It is deliberately simple. Principles and precepts are the easy part, and most people could draft them in an afternoon. The chain exists for the hard part: where doing right costs something, and which layer could make it cheaper.

## Building your own with AI skills

Reading about a framework and having one are different things, so the repository includes seven AI skills that interview you through the whole chain. They are plain markdown files, so they are not tied to one tool. I built and used them with Claude Code. I haven't tested other tools.

The assistant acts as a facilitator, not a ghostwriter. It asks a few questions at a time, restates your answers, and offers wording only as options after you have said it in your own words. Nothing goes into the document unless you stated or accepted it. A root skill runs setup and the five stages, and each stage has its own skill: up to five principles, precepts tied to principles, patterns tied to both, policies only for patterns you actually want a directive for, and up to three practices.

The output is a single cross-referenced markdown document. Every item carries an ID (`PR`, `PC`, `PT`, `PO`, `PX`) and names the items it comes from, so any rule traces back to a value and any value can be checked against evidence. There are two modes. Personal mode is short and informal. Organizational mode adds owner, approver, version, classification, and a change log, and anything you haven't provided stays `TBD`.

A separate reviewer skill then pressure-tests the finished document. It surfaces the most serious problems first and lets you fix, discuss, or accept each one.

To try it in Claude Code, link the skills folders and start the root skill:

```bash
mkdir -p ~/.claude/skills && ln -s "$PWD"/skills/* ~/.claude/skills/

# then, in a new session
/principle-to-practice
```

You can also skip installing and tell any assistant that can read your files to read `skills/principle-to-practice/SKILL.md` and follow it.

The repo has three worked demos: a freelancer building secure Java habits, a manager setting a quality culture for a new Spring Boot team, and an engineering student aiming for the top third without faking the rank. They were simulated runs where I played both the facilitator and the persona, so they show the format and flow, not real user feedback.

## Start small

My advice is to go deep before wide. Take one principle all the way down to a practice before you add a second. One complete chain teaches more than five principles with nothing underneath them. And use your own words, because a principle written in borrowed corporate language is easy to agree with and easy to ignore.

---

### Read it, run it

Everything is open source under Apache 2.0.

- **Book:** [The Principle-to-Practice Chain (PDF)](https://github.com/ddjonline/the-principle-to-practice-chain/blob/main/book/The-Principle-to-Practice-Chain.pdf)
- **GitHub repository:** [ddjonline/the-principle-to-practice-chain](https://github.com/ddjonline/the-principle-to-practice-chain), with the skills, demos, and a shorter written explainer

---

*Tags: Frameworks · Culture · AI Skills · Engineering Management · Personal Habits*
