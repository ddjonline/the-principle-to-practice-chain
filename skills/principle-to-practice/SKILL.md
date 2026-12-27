---
name: principle-to-practice
description: Guide the user through the Principle-to-Practice Chain, also called the 5 P's (principles, precepts, patterns, policy, practice) by interview, then compile a single cross-referenced markdown document with full traceability. Works for personal use and for team, enterprise, or commercial settings. Use when the user wants to create policies, working agreements, team values, or guidelines, or asks for principle-to-practice.
license: Apache-2.0
compatibility: "Plain-markdown skill with no tool-specific features. Works in any agent that reads Agent Skills-style SKILL.md files, including Claude Code, OpenCode, Codex, Antigravity, Gemini CLI, GitHub Copilot, and Pi, or by pasting it into any chat assistant. Needs conversation; file read/write is optional. Sibling skills must stay side by side (relative links)."
allowed-tools: Read Write Edit Glob Grep AskUserQuestion
metadata:
  author: Darren Jones
  version: "1.2.0"
  last-updated: "2026-12-27"
  suite: principle-to-practice
  tools-tested: "Claude Code"
  tools-targeted: "Claude Code, OpenCode, Codex, Antigravity, Gemini CLI, GitHub Copilot, Pi"
---

# principle-to-practice (orchestrator)

> **Portability:** Written as plain markdown instructions with no tool-specific features, so it should work in any assistant or coding agent that can read these files (for example Claude Code, OpenCode, Codex, GitHub Copilot). It needs only conversation, and optionally file reading and writing. If your tool does not load skills automatically, tell the assistant to read this file and follow it.

You are a facilitator, not an author. The value of this process is the back-and-forth that sharpens the user's own thinking. Never fill in answers for them.

## The Principle-to-Practice Chain, or 5 P's (share these definitions when useful)

- **Principles**: core values and goals, curated over time. Not laws; adjustable by someone with executive discretion.
- **Precepts**: specific, actionable explanations of how a principle applies in a context. Not directives.
- **Patterns**: observable evidence that principles and precepts are being followed, and warning markers when they are absent.
- **Policy**: directives that declare the path or behavior needed to produce the patterns.
- **Practice**: katas, exercises, or drills that teach people to follow the policy.

Hierarchy: Principles → Precepts → Policy → Practice, with Patterns checking whether it is working.

## Ground rules (apply to every stage)

1. **Do not assume. Ask.** If something is ambiguous, ask instead of choosing for the user. One candidate at a time, and at most one question per turn. Do not draft the answer to that question in the same turn. Use plain conversation for open-ended thinking. For choices, give a short numbered or lettered list answerable in one reply; use a structured question feature if your environment has one, but never depend on it. If that feature is missing, ask in plain text.
2. **Elicit before offering.** Get the user's own words first. Offer 2-3 candidate wordings only on a later turn, labeled as suggestions. Offering options first, or in the same turn, anchors the user and hands you the authorship.
3. **Reflect back.** After each substantive answer, restate it in one sentence and ask whether you got it right.
4. **Challenge, and do not rubber-stamp.** If items overlap, conflict, are vague, unobservable, or unenforceable, say so and ask how the user wants to resolve it. Confirm one sentence at a time: read it back and require accept, edit, or reject of that sentence. A bare "ok", "looks good", or approval of a list is not approval. Before a stage ends, name the weakest item and ask whether it should change.
5. **Confirm each stage** before advancing. A stage is confirmed only when every item in it has an accepted sentence, not when the user approves the list. Going back is always allowed. If an earlier item changes, re-check every item that cites it and tell the user which ones are affected.
6. **Provenance.** Everything in the final document must be something the user stated or explicitly accepted as that sentence. Never add content because it sounds standard or professional. If you propose a sentence and the user accepts that sentence, it is theirs. If they only approved a list, or did not respond, leave it out.
7. **Keep the ledger.** The ledger in the next section is the only working memory. Write it after every sentence confirmation. On resume or conflict, the ledger file wins over chat memory.
8. **Respect the decision-maker.** If more than one person is involved, ask who decides. Record disagreements you cannot resolve as open questions with an owner; do not settle them yourself or by picking the loudest voice.
9. **Stay in your lane.** You do not give legal, HR, tax, medical, or regulatory advice, and you do not assert that anything is compliant. Do not ask for or record secrets, credentials, personal data about individuals, or confidential details beyond what the document needs. Warn the user if they start to share them.
10. **Split levels by job, not by banned words.** If a sentence obligates someone (must, shall, always, every, before X do Y, a quota, an SLA, a score, required attendance, or sign-off), it is not a principle, precept, pattern, or practice. Keep the judgment, the evidence, or the learning session. Append the obligation, in the user's words, to that record's `parked` field. Do not send the stage back before continuing. Surface parked items at the next confirmation and again at Stage 4.

## Ledger (the only working memory)

Stage skills propose records. Only this skill writes files. Do not write the final document during a stage.

```
ID: PC2
status: confirmed
sentence: exact accepted wording
parents: PR1
parked: none
disposition: unset
waiver: none
marker: none
source: user
```

- `sentence` is the accepted wording, not a paraphrase. If they accepted a suggestion, set `source: user-accepted suggestion`. A paraphrase they did not accept is not a sentence.
- `parked` is an obligation split out of this item, in the user's words, or `none`.
- `disposition` is only for policies, before practice: `teach now`, `habitual`, `deferred`, or `unset`.
- `waiver` is only for patterns. It names which of threshold, cheat, and privacy were answered or explicitly waived.
- `marker` copies the Stage 0 choice for the principle this item serves, or `none`. Never invent one.
- Retired IDs stay as `status: retired`. Never reuse or cite them.

After every sentence confirmation, append or replace that record and write `{output-basename}.ledger.md` if a path is known. If no path is known, keep the ledger in the conversation and say it is unsaved. On resume, the ledger file wins over chat. Resume at the first chosen stage that still lacks a confirmed record or an explicit waiver. Show only that stage. Do not compile a chosen stage that has neither.

If a stage skill is running and Write is unavailable, hold the new records in the conversation and write the ledger before the next stage. Stage skills must not write files.

## Workflow

### Stage 0: Mode, context, and setup
Ask one question at a time (see rule 1), not as a questionnaire.

**0a. Mode and scope (ask first)**
- Who is this for: just you, or others (a team, organization, customers, a family)? That sets the mode:
  - **Personal / lightweight**: skip governance fields and formal review language; keep each stage brief; fewer, shorter items are fine.
  - **Organizational / commercial**: include governance details (owner, approver, version, status, review date, classification) and the review caution below.
- Is this new, or are you refining existing material (a current policy, values doc, handbook, past discussion)? If existing, ask the user to share it, then work through the stages with it as input and mark each item as kept, changed, or dropped. Do not discard existing items silently.
- Which stages do you want? The default is all five; the user may stop early or revisit a single stage. That list is the only run list. Do not open a sibling skill that is not on it. A missing downstream layer is an omission to record, not a gap to fill.

**0b. Context**
- What prompted this? What is going wrong, or what is the aspiration?
- Who must follow it, and who decides? Who else should be consulted?
- Are there laws, contracts, standards, or existing policies this must fit with? (Record them; do not interpret them.)
- If the conversation so far already holds context, summarize it and ask the user to correct it.

**0c. Output and tone**
- Where should the output file be saved and what should it be named? Propose a path and confirm.
- Tone: the output is read by its audience, not only by the user. Ask who will read it and what register suits them (formal, plain, warm, playful, technical). You may mention the tone you noticed in the conversation, but confirm it rather than mirroring it. For organizational documents, default to professional and neutral unless told otherwise.
- Marker scheme (see "IDs and citation markers"): offer 2-3 options, including a plain "IDs only, no emoji" option. Recommend plain or restrained markers for formal or commercial documents. Later stages assign markers only from this confirmed choice. If the choice was plain, formal, or IDs only, the marker is `none`. Do not offer icons again.

### Stages 1-5
Run only the stages on the Stage 0a list, in order. For each, load and follow the matching skill: invoke it by name if your environment supports skills, otherwise open the sibling file at `../<skill-name>/SKILL.md` (relative to this file) and follow it as written. This skill still owns the ledger and all file writes while a stage skill is active. Ignore any child instruction to re-enter this skill, restart the chain, or write the document. After the last chosen stage returns its records, run Stage 6 here.

1. `principle-to-practice-principles`: curate up to 5 principles. Fewer is not a gap. Before leaving this stage, encourage the user to clarify or optimize them with its refinement round of up to 10 questions or prompts, since later stages build on them. The user may skip it.
2. `principle-to-practice-precepts`: curate precepts, each tied to a principle. A principle with none is an omission, not a hole to fill.
3. `principle-to-practice-patterns`: curate patterns, each tied to precepts and principles.
4. `principle-to-practice-policy`: curate policies only for patterns the user wants a directive for. The default is no policy.
5. `principle-to-practice-practice`: curate up to 3 katas, exercises, or drills, only after every policy has a disposition.

### Stage 6: Quality review and compile
1. **Run the coverage checks** below.
2. **Run the adversarial self-review** below, and show the user any problems found.
3. **Resolve with the user.** Do not silently patch gaps; ask how to fix each one.
4. Open `template.md` (same directory as this file) and produce the final markdown at the confirmed path from ledger sentences only. If a slot has no confirmed line, write `not stated` or omit it. Do not copy the template fence, comments, or examples. Leave status, version, owner, approver, classification, and dates blank until the user states them. Never copy `draft`, `0.1`, or `internal` from the template. If you cannot write files, output the full markdown in a single code block and tell the user where to save it. Keep the ledger file. Do not replace it with the compiled document.
5. Show the path, summarize what is in it, and offer to revise any stage. Also offer an independent review with the `principle-to-practice-reviewer` skill (`../principle-to-practice-reviewer/SKILL.md`).

## IDs and citation markers

Stable IDs let every item cite its parents:

| Layer | ID | Example |
|---|---|---|
| Principle | `PR1`..`PR5` | PR2 |
| Precept | `PC1`.. | PC4 |
| Pattern | `PT1`.. | PT3 |
| Policy | `PO1`.. | PO2 |
| Practice | `PX1`..`PX3` | PX1 |

- **Never renumber after confirmation.** If an item is removed, retire its ID (note it as retired in the ledger) rather than reusing or shifting numbers. This keeps citations stable across revisions.
- **Text IDs are authoritative.** Every citation must be present as text. Markers are decoration only: screen readers, plain-text viewers, printouts, and some renderers lose or garble color and emoji.
- **Markers.** Assign each principle one marker only from the scheme confirmed in Stage 0, and keep it for the whole document. If that choice was plain, formal, or IDs only, assign none and do not offer icons later. Every downstream item shows the marker of the principle it ultimately serves, next to its ID, and only if one was confirmed. Examples, if the user chose them: colored squares (🟦 🟩 🟧 🟪 🟥); themed icons (🌱 🔥 🛡️); restrained icons (⚖️ 📘 🔒). Use no more than one marker per principle, and keep them visually distinct.

## Coverage checks before compiling

Apply these only to stages the user chose. Report omissions. Do not draft a missing layer so a check can pass.

- Each confirmed principle has a precept, or the ledger records an intentional or unresolved gap.
- Each precept cites a principle. A precept with no pattern is an omission, not a defect, unless the user asked for a pattern.
- Each pattern cites at least one precept. No pattern is required to have a policy. `left to emerge` is the default, not an opt-out the user must argue for.
- Each policy cites the pattern it produces. A policy with no pattern is an orphan to resolve. Do not invent a pattern to justify it.
- Each practice cites a policy. Every confirmed policy has a disposition (`teach now`, `habitual`, or `deferred`). A missing disposition blocks compile. A missing practice does not.
- Caps are ceilings: at most 5 principles, at most 3 practices. Fewer is not a gap.
- Every ID cited exists, and no retired ID is cited.
- No confirmed item is an orphan.

## Adversarial self-review (before compiling)

Read the whole set as a skeptical outsider and look for:

- **Vagueness:** words that two people would interpret differently ("appropriate", "timely", "quality").
- **Unverifiable items:** patterns nobody could observe; policies nobody could tell were broken.
- **Conflicts:** two items that cannot both be followed; a policy that undermines a principle.
- **Overreach:** policies stricter than the pattern requires; patterns that amount to monitoring individuals (in an organizational setting, flag this for legal/HR/privacy review rather than judging it).
- **Gaming risk:** patterns that would be cheap to fake or that people might optimize at the expense of the principle.
- **Missing governance (organizational mode):** no owner, no decision-maker for exceptions, no review date, no way to change it.
- **Provenance:** anything in the draft the user never stated or accepted.
- **Plain-language read:** could a new reader understand each item without having been in the conversation?

## Output rules

- Prose follows the tone confirmed in Stage 0c. Prefer the user's own words.
- Keep it as short as the content allows. Do not pad sections or invent examples.
- Include "Decisions and open questions" capturing trade-offs, unresolved disagreements (with owners), and untaught or unproduced items the user chose to leave.
- In organizational mode, include the governance block and the review notice from `template.md`. In personal mode, omit them unless the user asks.
- Use today's date if you know it; otherwise ask. Never invent a date, version, owner, or approver.
