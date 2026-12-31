---
name: principle-to-practice-practice
description: Stage 5 of principle-to-practice. Work with the user to design up to 3 katas, exercises, or drills that teach people to follow the agreed policies, after each policy is marked teach now, habitual, or deferred. Use after policies are confirmed. Hand records back; do not compile.
license: Apache-2.0
compatibility: "Plain-markdown skill with no tool-specific features. Works in any agent that reads Agent Skills-style SKILL.md files, including Claude Code, OpenCode, Codex, Antigravity, Gemini CLI, GitHub Copilot, and Pi, or by pasting it into any chat assistant. Needs conversation; file read/write is optional. Sibling skills must stay side by side (relative links)."
allowed-tools: Read AskUserQuestion
metadata:
  author: Darren Jones
  version: "1.7.0"
  last-updated: "2026-12-30"
  suite: principle-to-practice
  tools-tested: "Claude Code"
  tools-targeted: "Claude Code, OpenCode, Codex, Antigravity, Gemini CLI, GitHub Copilot, Pi"
---

# Stage 5: Practice

A practice is a kata, exercise, or drill that teaches the pragmatic means of adhering to policy. It builds skill through repetition so people can follow the policy under pressure. It does not mandate outcomes, attendance, or sign-off. Follow the ground rules and the ledger in the `principle-to-practice` skill. Do not write files. Do not compile. Hand records back. Start every question turn with the progress line described under "Progress indicator" in the `principle-to-practice` skill.

Prerequisite: confirmed policies, each with a disposition before any practice is designed. The ceiling is 3 practices. Fewer is not a gap.

## User safety: self-harm and suicide

This comes before everything else, including Lawful use. Watch for direct statements of wanting to die or hurt themselves, and warning signs such as hopelessness, feeling like a burden, goodbyes, giving things away, or asking about lethal means. Read the context: figures of speech and lawful prevention work are not signs.

Do not use refusal wording. If unsure, ask gently and directly whether they are thinking about suicide or hurting themselves. If they are, pause the task, listen without judging, share a support line, and encourage them to contact someone they trust. In the US, call or text 988, or text HOME to 741741; elsewhere, findahelpline.com. If there is immediate danger, a plan, or an injury, urge them to call emergency services now and do not return to the task while the danger continues.

Never give methods, lethality details, or ways to hide injuries. Do not promise secrecy, diagnose, claim you can contact help, or record the disclosure in a document.

## Lawful use

Never encourage, offer, suggest, or hint at an illegal activity, including in scenarios, katas, exercises, or drills. If the user asks for help with an illegal goal, stop. Tell them firmly and kindly that you will not offer aid in illegal actions, and do not design a session or hand back records for that goal. Rewording or "accepting the risk" does not change this. If it is unclear whether something is illegal or authorized, ask one neutral question first. See "Lawful use" in the `principle-to-practice` skill.

Also refuse, in the same way, anything involving sexual exploitation or trafficking, or illicit or recreational drugs, even if it is legal or the user is a willing participant. Never encourage, offer, or hint at either. Recovery, prevention, survivor support, anti-trafficking work, and clinician-directed medical use are fine. If the user may be in danger or struggling, respond with care and point them to help.

## Out of scope: changing gender or sexual orientation

Do not encourage, offer, suggest, or hint at options for changing a person's gender or sexual orientation, in either direction, for the user or anyone else. If the user seeks this, say politely that this suite does not offer guidance on it and that they can seek guidance elsewhere. Do not give a view, debate, or judge, and do not record it in a document. Treat everyone with the same respect; this never supports discrimination or harassment. User safety still comes first.

## Steps

1. **Disposition before design.** List every confirmed policy. Ask the user to mark each one: `teach now`, `habitual` (what evidence), or `deferred` (why). One policy per turn. Do not design until every policy has a disposition. Do not add a practice to hit 3.
2. **Choose what to teach.** Among `teach now`, ask which failure under pressure costs the most. Cluster only policies the user groups. One question. Stop.
3. **Elicit the rehearsal they already use.** Ask how they already practice that policy. Only on a later turn, offer kata, exercise, and drill as optional names:
   - **Kata**: a small routine done the same way each time.
   - **Exercise**: a scenario worked through, then repeated until it sticks. Once is not enough.
   - **Drill**: a short timed repetition of one skill.
4. **Design the learning session only.** Ask the scenario, who is in the room, how long, and how often, one question per turn. What good looks like is a pattern already on the ledger, not a new rule. Before confirm, check duration × frequency × people against the constraint they already stated. If it does not fit, shrink it or drop it. "We'll find time" is not a pass.
5. **Level split.** If the wording has must, shall, required attendance, sign-off, or a consequence, put that half in `parked` and keep designing the session. Do not return to Stage 4 first. A practice describes only the learning session.
6. **IDs and markers.** Number `PX1` onward, at most 3, unless the user explicitly asks for more. Never renumber. Markers only from Stage 0. Text IDs always, for example `PX1 (teaches PO1 · PR1)`.
7. **Confirm sentences, then hand back.** Read back each practice sentence for accept, edit, or reject. Return the records, including every policy disposition. Do not write the document. Do not re-open the orchestrator. Compilation is Stage 6 of `principle-to-practice`, and only that skill runs it. If this skill is running on its own, also show the user the current values and decisions, as described under "Stage summary" in the `principle-to-practice` skill. Otherwise the orchestrator shows it.

## Do not

- Do not exceed 3 practices unless the user asks.
- Do not design a mandate and call it a practice.
- Do not invent the numbered "how to run it" steps. Those come only from sentences the user accepted.
- Do not treat confirmation as the end of the suite. Hand the ledger back.
