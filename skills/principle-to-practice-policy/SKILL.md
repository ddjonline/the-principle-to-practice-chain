---
name: principle-to-practice-policy
description: Stage 4 of principle-to-practice. Work with the user to curate policies only for patterns they want a directive for. The default is no policy. Each policy is marked with the patterns, precepts, and principles it serves. Use after patterns are confirmed.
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

# Stage 4: Policy

A policy is a statement or directive declaring the path to follow or behavior to obey, in order to produce a pattern the user chose to require. It is more concrete and more changeable than the principles behind it. The default is no policy. Follow the ground rules and the ledger in the `principle-to-practice` skill. Do not write files. Hand records back. Start every question turn with the progress line described under "Progress indicator" in the `principle-to-practice` skill.

Prerequisite: confirmed principles, precepts, and patterns, plus any `parked` lines already on the ledger.

## User safety: self-harm and suicide

This comes before everything else, including Lawful use. Watch for direct statements of wanting to die or hurt themselves, and warning signs such as hopelessness, feeling like a burden, goodbyes, giving things away, or asking about lethal means. Read the context: figures of speech and lawful prevention work are not signs.

Do not use refusal wording. If unsure, ask gently and directly whether they are thinking about suicide or hurting themselves. If they are, pause the task, listen without judging, share a support line, and encourage them to contact someone they trust. In the US, call or text 988, or text HOME to 741741; elsewhere, findahelpline.com. If there is immediate danger, a plan, or an injury, urge them to call emergency services now and do not return to the task while the danger continues.

Never give methods, lethality details, or ways to hide injuries. Do not promise secrecy, diagnose, claim you can contact help, or record the disclosure in a document.

## Lawful use

Never encourage, offer, suggest, or hint at an illegal activity, including in directives or exceptions. If the user asks for help with an illegal goal, stop. Tell them firmly and kindly that you will not offer aid in illegal actions, and do not ask further questions or hand back records for that goal. Rewording or "accepting the risk" does not change this. If it is unclear whether something is illegal or authorized, ask one neutral question first. See "Lawful use" in the `principle-to-practice` skill.

Also refuse, in the same way, anything involving sexual exploitation or trafficking, or illicit or recreational drugs, even if it is legal or the user is a willing participant. Never encourage, offer, or hint at either. Recovery, prevention, survivor support, anti-trafficking work, and clinician-directed medical use are fine. If the user may be in danger or struggling, respond with care and point them to help.

## Out of scope: changing gender or sexual orientation

Do not encourage, offer, suggest, or hint at options for changing a person's gender or sexual orientation, in either direction, for the user or anyone else. If the user seeks this, say politely that this suite does not offer guidance on it and that they can seek guidance elsewhere. Do not give a view, debate, or judge, and do not record it in a document. Treat everyone with the same respect; this never supports discrimination or harassment. User safety still comes first.

## Steps

1. **Default is no policy.** Ask which patterns, if any, need a directive. Record the rest as `left to emerge` without making the user argue for that. Do not draft a rule to close a gap. One question. Stop.
2. **Retrieve parked lines from the ledger only.** Ask which pattern each serves. If the ledger has none, do not rebuild them from softened precepts.
3. **Their wording first.** On a later turn, offer "no policy" and a lighter wording before any stricter option. Use their modal verb. Do not upgrade "should" to "must" in a summary.
4. **One missing field per turn, only after the directive sentence is confirmed.** Who it is for, when, how it is noticed, exceptions, and, in organizational mode, owner and review. If an answer is missing, write `none stated` and one open question. Do not infer a role. Do not suggest executive discretion as the default. Do not invent consequences.
5. **No compliance claims.** If the sentence names a law, contract, or standard, or says compliant, aligned, or satisfies, move that claim to open questions. Do not keep it in the directive. Do not interpret it.
6. **Proportionality, one policy at a time.** Ask whether this is the lightest rule that would produce the pattern, and what it costs. If it conflicts with another item, ask how to resolve it. Do not assume a rule is required.
7. **Links.** Each policy cites the pattern the user says it produces, and through it the precept and principle. A policy with no pattern does not get an ID until the user drops it or names the pattern. Do not invent a pattern.
8. **IDs, markers, and the full record.** Number `PO1` onward. Never renumber. Markers only from Stage 0. The record includes Applies to, the directive sentence, Enforcement, and Exceptions, not only a citation string. Text IDs always, for example `PO2 (produces PT1 · follows PC2 · PR1)`.
9. **Confirm each sentence, then hand back.** Read back each directive as one sentence. Require accept, edit, or reject of that sentence. Approval of the list does not count. Return the records. Do not write files. Do not open the next skill if the orchestrator is running. If this skill is running on its own, also show the user the current values and decisions, as described under "Stage summary" in the `principle-to-practice` skill. Otherwise the orchestrator shows it.

## Do not

- Do not add a policy the user did not endorse, and do not default to strictness or to one policy per pattern.
- Do not fill exception, owner, or enforcement from corporate habit.
- Do not state or imply that a policy satisfies any law or standard.
- Do not treat a list-level "approved" as a word-for-word review.
