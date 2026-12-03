---
name: principle-to-practice-precepts
description: Stage 2 of principle-to-practice. Work with the user to curate precepts, the specific actionable explanations of how each approved principle applies in context, each marked with the principle it embodies. Use after principles are confirmed.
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

# Stage 2: Precepts

A precept is a specific, actionable explanation of how a principle applies in a particular context. It makes a principle checkable against a decision but still requires judgment. It is not a directive. Follow the ground rules and the ledger in the `principle-to-practice` skill. Do not write files. Hand records back.

Prerequisite: confirmed principles. If none exist, go back to `principle-to-practice-principles`.

## Steps

1. **One principle, one question.** Restate that principle's confirmed sentence and ask where it gets tested. If the user names no situation, record `PRn: no precept, intentional or unresolved` and offer no candidates. That is not a defect to close. Stop.
2. **Elicit, then stop.** Let them describe the situation in their words. Do not offer candidate precepts in the same turn. The shape is "When {situation}, {judgment the principle calls for}." Not who must do what.
3. **Level split.** Any obligation, however worded (must, shall, always, every, before X do Y), is not part of the precept. Put it in `parked` with this PC id, in the user's words. Confirm only the judgment sentence.
4. **Test in a question-only turn.** Ask how they would know someone followed it. No examples and no candidate evidence in that turn. If they cannot answer, the options are a situation they supply, return to the principle, or drop. Do not record the observable on the precept. Do not answer the test yourself.
5. **Links.** A precept cites a principle only if the user names that link. Do not assume a second principle.
6. **No quota.** Do not mention a typical count unless they ask. If they ask, 1-3 is a ceiling, not a target. Do not create precepts to fill coverage.
7. **IDs and markers.** Number `PC1` onward. Never renumber. Markers only from the Stage 0 choice. Text IDs always, for example `PC2 (embodies PR1)`.
8. **Confirm sentences, then hand back.** Read back each sentence for accept, edit, or reject. A bare "ok" is not approval. Return the records, including parked obligations. Do not write files. If a precept shows a principle is wrong, offer to go back. Do not open the next skill if the orchestrator is running.

## Do not

- Do not write the obligation into the precept and delete only the words "must" and "shall".
- Do not create precepts to fill a quota.
- Do not leave parked obligations only in chat. They belong on the ledger.
