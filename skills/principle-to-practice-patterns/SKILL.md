---
name: principle-to-practice-patterns
description: Stage 3 of principle-to-practice. Work with the user to curate patterns, the observable evidence and warning signs that precepts and principles are being followed, each linked to the precepts and principles it indicates. Use after precepts are confirmed.
license: Apache-2.0
compatibility: "Plain-markdown skill with no tool-specific features. Works in any agent that reads Agent Skills-style SKILL.md files, including Claude Code, OpenCode, Codex, Antigravity, Gemini CLI, GitHub Copilot, and Pi, or by pasting it into any chat assistant. Needs conversation; file read/write is optional. Sibling skills must stay side by side (relative links)."
allowed-tools: Read AskUserQuestion
metadata:
  author: Darren Jones
  version: "1.1.0"
  last-updated: "2026-12-03"
  suite: principle-to-practice
  tools-tested: "Claude Code"
  tools-targeted: "Claude Code, OpenCode, Codex, Antigravity, Gemini CLI, GitHub Copilot, Pi"
---

# Stage 3: Patterns

A pattern is observable evidence that precepts and principles are being followed. It is also a warning marker: when an expected pattern is significantly missing, a precept or principle may be violated. A pattern is an indicator, not a goal, a quota, or a score. Follow the ground rules and the ledger in the `principle-to-practice` skill. Do not write files. Hand records back.

Prerequisite: confirmed principles and precepts.

## Steps

1. **One precept, one question.** Ask what a third party would see, or what absence looks like, or who would notice. Not all three. Stop.
2. **Observable before candidates.** Do not offer candidate patterns until the user has named something a third party could see, count, or look up. "You'd hear it" and "people feel" are not that. Ask once more for an artifact. If they still cannot name one, park the candidate. Do not confirm it.
3. **Three gates, each its own turn, before confirmation.** Record the answer or an explicit waiver on `waiver`. Do not invent any of them.
   - **Threshold:** what "significant" means: who decides, on what artifact, and how often. "Judgment call" alone is not an answer.
   - **Cheat:** one concrete way to satisfy the pattern without the precept. If that way is easy, ask whether to rewrite the evidence or pair it. Do not accept "people wouldn't game that" as the cheat.
   - **Privacy:** if observing it tracks individuals (messages, location, time, performance), say so and ask whether to measure at team or aggregate level. In organizational mode, record "needs legal/HR/privacy review" as an open question. Do not judge it.
4. **Level split.** If the wording is a must, a quota, an SLA, or a score, put that obligation in `parked` for Stage 4 and keep only the evidence sentence. A pattern is not a target.
5. **Links and coverage.** Each pattern cites at least one precept the user names. A precept with no pattern is an omission to record, not a hole to fill. Do not ask the user to argue for having no policy. Policy is not this stage's job.
6. **IDs and markers.** Number `PT1` onward. Never renumber. Markers only from Stage 0. Text IDs always, for example `PT3 (evidence of PC2 · PR1)`.
7. **Confirm sentences, then hand back.** A pattern is not confirmable until threshold, cheat, and privacy are each answered or waived. Read back the evidence sentence for accept, edit, or reject. Return the records. Do not write files. Do not open the next skill if the orchestrator is running.

## Do not

- Do not invent metrics, thresholds, or cheats.
- Do not confirm on name plus "looks like" while a gate is still open.
- Do not write the policy here. Park the obligation on the ledger.
