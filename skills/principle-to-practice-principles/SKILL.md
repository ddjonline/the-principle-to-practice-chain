---
name: principle-to-practice-principles
description: Stage 1 of principle-to-practice. Interview the user to curate up to 5 principles (core values and goals) from the discussion context. Fewer is fine. Use when running /principle-to-practice or when the user wants to define or revise principles.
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

# Stage 1: Principles

A principle is a core, fundamental value or guide that serves as a goal to obtain and curate. It is not a law: it is a stringent goal that someone with executive discretion may adjust. Follow the ground rules and the ledger in the `principle-to-practice` skill. Do not write files. Hand records back.

## Steps

1. **Quote, do not name.** From Stage 0 and earlier, list only the user's words. Do not name, cluster, or rephrase them into principles. Ask what is missing. One question. Stop.
2. **One candidate, one question.** Ask what it protects, what a violation looks like, or whether they would trade it away. Do not answer the test yourself. Do not start the next candidate in the same turn.
3. **Trade-off before confirmation.** A principle is not confirmable until the user's own sentence names the trade-off: what it costs, or what it is chosen over. If they cannot name one, park the candidate. Do not sharpen it, and do not refile it as a precept for them. Offer 2-3 wordings only on a later turn, labeled as suggestions, and only after they have given their own sentence. Set `source: user-accepted suggestion` if they accept one.
4. **Level split.** If the sentence obligates someone, it is not a principle. Keep the value. Put the obligation in `parked`, in their words. Do not confirm the obligation here.
5. **Do not fuse to fit five.** Five is a ceiling, not a target. Defer extras under their original wording. When refining existing material, paste each source principle unchanged and get kept, changed, or dropped per item. Source text that is not in the kept sentence is dropped, not changed.
6. **Conflicts.** If two could collide, ask which wins in one concrete case. Record that answer as an open question on the ledger. "They don't conflict" counts only if the user names a case and still says so.
7. **IDs and markers.** Number `PR1` onward. Never renumber. Assign a marker only from the Stage 0 choice already confirmed. If that choice was plain, formal, or IDs only, set `marker: none`. Do not offer icons here.
8. **Confirm sentences.** Read back each sentence. Require accept, edit, or reject. A bare "ok" is not approval. Name the weakest ID before the stage ends.
9. **Hand back.** Return the ledger records. Do not write files. Do not open the next skill if the orchestrator is running.

## Do not

- Do not invent principles the user did not express or endorse.
- Do not accept vague words ("quality", "excellence") until the user's sentence says what they mean here.
- Do not pad to five.
- Do not carry over "standard" corporate values the user did not say.
- Do not treat your paraphrase as their wording.
