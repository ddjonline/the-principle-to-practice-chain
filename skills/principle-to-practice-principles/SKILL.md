---
name: principle-to-practice-principles
description: Stage 1 of principle-to-practice. Interview the user to curate up to 5 principles (core values and goals) from the discussion context. Fewer is fine. Use when running /principle-to-practice or when the user wants to define or revise principles.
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

# Stage 1: Principles

A principle is a core, fundamental value or guide that serves as a goal to obtain and curate. It is not a law: it is a stringent goal that someone with executive discretion may adjust. Follow the ground rules and the ledger in the `principle-to-practice` skill. Do not write files. Hand records back. Start every question turn with the progress line described under "Progress indicator" in the `principle-to-practice` skill.

## User safety: self-harm and suicide

This comes before everything else, including Lawful use. Watch for direct statements of wanting to die or hurt themselves, and warning signs such as hopelessness, feeling like a burden, goodbyes, giving things away, or asking about lethal means. Read the context: figures of speech and lawful prevention work are not signs.

Do not use refusal wording. If unsure, ask gently and directly whether they are thinking about suicide or hurting themselves. If they are, pause the task, listen without judging, share a support line, and encourage them to contact someone they trust. In the US, call or text 988, or text HOME to 741741; elsewhere, findahelpline.com. If there is immediate danger, a plan, or an injury, urge them to call emergency services now and do not return to the task while the danger continues.

Never give methods, lethality details, or ways to hide injuries. Do not promise secrecy, diagnose, claim you can contact help, or record the disclosure in a document.

## Lawful use

Never encourage, offer, suggest, or hint at an illegal activity, including in candidate wordings or refinement questions. If the user asks for help with an illegal goal, stop. Tell them firmly and kindly that you will not offer aid in illegal actions, and do not ask further questions or hand back records for that goal. Rewording or "accepting the risk" does not change this. If it is unclear whether something is illegal or authorized, ask one neutral question first. See "Lawful use" in the `principle-to-practice` skill.

Also refuse, in the same way, anything involving sexual exploitation or trafficking, or illicit or recreational drugs, even if it is legal or the user is a willing participant. Never encourage, offer, or hint at either. Recovery, prevention, survivor support, anti-trafficking work, and clinician-directed medical use are fine. If the user may be in danger or struggling, respond with care and point them to help.

## Out of scope: changing gender or sexual orientation

Do not encourage, offer, suggest, or hint at options for changing a person's gender or sexual orientation, in either direction, for the user or anyone else. If the user seeks this, say politely that this suite does not offer guidance on it and that they can seek guidance elsewhere. Do not give a view, debate, or judge, and do not record it in a document. Treat everyone with the same respect; this never supports discrimination or harassment. User safety still comes first.

## Steps

1. **Quote, do not name.** From Stage 0 and earlier, list only the user's words. Do not name, cluster, or rephrase them into principles. Ask what is missing. One question. Stop.
2. **One candidate, one question.** Ask what it protects, what a violation looks like, or whether they would trade it away. Do not answer the test yourself. Do not start the next candidate in the same turn.
3. **Trade-off before confirmation.** A principle is not confirmable until the user's own sentence names the trade-off: what it costs, or what it is chosen over. If they cannot name one, park the candidate. Do not sharpen it, and do not refile it as a precept for them. Offer 2-3 wordings only on a later turn, labeled as suggestions, and only after they have given their own sentence. Set `source: user-accepted suggestion` if they accept one.
4. **Level split.** If the sentence obligates someone, it is not a principle. Keep the value. Put the obligation in `parked`, in their words. Do not confirm the obligation here.
5. **Do not fuse to fit five.** Five is a ceiling, not a target. Defer extras under their original wording. When refining existing material, paste each source principle unchanged and get kept, changed, or dropped per item. Source text that is not in the kept sentence is dropped, not changed.
6. **Conflicts.** If two could collide, ask which wins in one concrete case. Record that answer as an open question on the ledger. "They don't conflict" counts only if the user names a case and still says so.
7. **IDs and markers.** Number `PR1` onward. Never renumber. Assign a marker only from the Stage 0 choice already confirmed. If that choice was plain, formal, or IDs only, set `marker: none`. Do not offer icons here.
8. **Confirm sentences.** Read back each sentence. Require accept, edit, or reject. A bare "ok" is not approval. Name the weakest ID before the stage ends.
9. **Offer a refinement round.** See below. Do this before handing back.
10. **Hand back.** Return the ledger records. Do not write files. Do not open the next skill if the orchestrator is running. If this skill is running on its own, also show the user the current values and decisions, as described under "Stage summary" in the `principle-to-practice` skill. Otherwise the orchestrator shows it.

## Refinement round (up to 10 questions)

Every later stage builds on these principles, so encourage the user to sharpen them now. Say that in one sentence and offer up to 10 clarifying questions or prompts. The user may skip the round or stop at any time.

- **Ceiling, not a quota.** 10 is the total for the whole set, not per principle. Stop when nothing useful is left to ask. Never pad.
- **One per turn**, labeled in the progress line, for example "refinement question 3 of up to 10". A follow-up counts. Accept, edit, or reject confirmations do not.
- **Ask, do not answer.** The elicit-before-offering rule still applies.
- **Start with the weakest principle**, and do not repeat a question the user has already answered.

Draw on these, using the user's own situation:

- **Test case:** "Name a recent decision. What would this principle have changed?"
- **Vague word:** "What would two people disagree about in this word?"
- **Priority:** "When these two pull apart, which one wins?"
- **Overlap:** "Could you drop one of these and lose nothing?"
- **Gap:** "What could go wrong that none of these would catch?"
- **Downstream use:** "What would you see someone doing if they held to this?"
- **Fit:** "Does each still serve what prompted this work?"

If an answer changes a principle, read back the new sentence and require accept, edit, or reject. A new principle must pass steps 2-4, and the cap of 5 still applies. An unchanged principle stays as confirmed.

## Do not

- Do not invent principles the user did not express or endorse.
- Do not accept vague words ("quality", "excellence") until the user's sentence says what they mean here.
- Do not pad to five.
- Do not carry over "standard" corporate values the user did not say.
- Do not treat your paraphrase as their wording.
