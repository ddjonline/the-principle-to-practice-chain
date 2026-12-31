# principle-to-practice

principle-to-practice is a framework and a set of AI skills for turning values into everyday behavior. The framework, called the Principle-to-Practice Chain (or the 5 P's for short), has five layers: principles, precepts, patterns, policy, and practice. Each layer explains or tests the one above it, so every rule can be traced back to a value and every value can be checked against evidence. The skills run a guided interview that helps you define each layer in your own words, rather than writing it for you. They then compile everything into one cross-referenced markdown document, with every item citing the items it comes from. The same process works for a personal set of habits and for a team or commercial policy. A separate reviewer skill then pressure-tests the finished document and helps you fix, discuss, or accept what it finds. The skills are plain markdown, so they are not tied to one AI tool. See [Principle-to-Practice Skills](#principle-to-practice-skills) for installation and usage, the [demo](demo/) folder for worked examples,, [THE_PRINCIPLE_TO_PRACTICE_CHAIN.md](THE_PRINCIPLE_TO_PRACTICE_CHAIN.md) for an in-depth explanation, and the [book](book/The-Principle-to-Practice-Chain.pdf) (PDF) for the full treatment.

## The Principle-to-Practice Chain (the 5 P's)

The chain has five layers, each named with a P:

- principles
- precepts
- patterns
- policy
- practice

### Overview

The Principle-to-Practice Chain, or the 5 P's, is a framework for turning values into everyday behavior. Principles state what we value, and precepts explain how those principles apply in specific contexts. Policy sets the directives that put precepts into effect, and practice teaches people how to follow policy. Patterns are the observable evidence that the other four are working, and their absence is a signal to investigate.

In short: **Principles → Precepts → Policy → Practice**, with **Patterns** checking whether the result is working.

```mermaid
flowchart TD
    P1["<b>Principles</b><br/>What we value<br/><i>broadest, least changeable</i>"]
    P2["<b>Precepts</b><br/>How principles apply in context"]
    P3["<b>Policy</b><br/>What must be done"]
    P4["<b>Practice</b><br/>How people learn to follow policy<br/><i>most concrete, most changeable</i>"]
    PT["<b>Patterns</b><br/>Observable evidence that<br/>principles and precepts hold"]

    P1 --> P2 --> P3 --> P4
    PT -. checks .-> P1
    PT -. checks .-> P2
```

### Principles

Principles are the core, fundamental values and guides that serve as goals to obtain and curate over time. They are the highest-level commitments in this framework, and every other layer traces back to them. A principle is not a law: laws should never be deviated from, while principles are stringent goals that someone with executive discretion may adjust.

### Precepts

Precepts are specific, actionable explanations of how a principle applies in a particular context. They turn a principle into guidance that can be checked against a decision, though interpreting them still takes judgment. A precept is not a directive: it describes how to pursue a principle, while policy states what must be done.

### Patterns

Patterns are observable evidence that principles and precepts are being followed. They also work as warning markers, since a significant absence of an expected pattern may mean a principle or precept is being violated. A pattern is not a goal in itself; it is an indicator of whether the goal is being met.

### Policy

Policy is a statement or directive that declares the path to follow or the behavior to be obeyed. Its purpose is to produce the patterns that follow the precepts and principles. A policy is not a principle: it is more concrete and more changeable than the values behind it.

### Practice

Practices are katas and activities that teach the pragmatic means of adhering to policy. They are repeatable exercises for building skill, so people can practice before they need to apply a policy under pressure. A practice is not a policy: it does not mandate outcomes, but shows people how to reach them.

## Principle-to-Practice Skills

### Overview

The skills in [skills/](skills/) guide a person through the Principle-to-Practice Chain by conversation and produce a single markdown document. The assistant acts as a facilitator: it asks a few questions at a time, restates your answers, and offers wording only as options after hearing your own. Nothing goes into the document unless you stated or accepted it. Each question opens with a short progress line (the stage you are in, the item, and roughly how many questions are left in the stage and overall), and each stage ends with a summary of the values and decisions so far.

| Skill | Role |
|---|---|
| [principle-to-practice](skills/principle-to-practice/SKILL.md) | Root skill. Sets up mode and context, runs the five stages, checks coverage, and compiles the document. |
| [principle-to-practice-principles](skills/principle-to-practice-principles/SKILL.md) | Stage 1. Curates up to 5 principles. Fewer is fine. Offers up to 10 questions to sharpen them. |
| [principle-to-practice-precepts](skills/principle-to-practice-precepts/SKILL.md) | Stage 2. Writes precepts, each tied to a principle. |
| [principle-to-practice-patterns](skills/principle-to-practice-patterns/SKILL.md) | Stage 3. Defines patterns, each tied to precepts and principles. |
| [principle-to-practice-policy](skills/principle-to-practice-policy/SKILL.md) | Stage 4. Writes policies only for patterns the user wants a directive for. The default is none. |
| [principle-to-practice-practice](skills/principle-to-practice-practice/SKILL.md) | Stage 5. Designs up to 3 katas, exercises, or drills, after each policy is marked teach, habitual, or deferred. |
| [principle-to-practice-reviewer](skills/principle-to-practice-reviewer/SKILL.md) | Optional. Reviews a finished document and works through the top issues with you. |

Two modes are chosen at the start:

- **Personal / lightweight:** short stages, no governance fields. Suited to an individual or a household.
- **Organizational / commercial:** adds owner, approver, version, classification, a change log, and a review notice. Anything you haven't provided stays `TBD`.

The result is a markdown file in which every precept names the principle it embodies, and every pattern, policy, and practice names the items it serves. Markers (colored squares, themed icons, or none) and IDs (`PR`, `PC`, `PT`, `PO`, `PX`) show the links at a glance, and a traceability matrix summarizes them. The skills give no legal, HR, or compliance advice, and the organizational template says so.

### Install

The skills are plain markdown, and the seven folders under [skills/](skills/) must stay side by side. The stage skills and the reviewer link to each other by relative path.

**Claude Code.** Copy or link the folders into a skills directory:

```bash
# For one project
mkdir -p .claude/skills && ln -s "$PWD"/skills/* .claude/skills/

# For all projects
mkdir -p ~/.claude/skills && ln -s "$PWD"/skills/* ~/.claude/skills/
```

Restart the session so the skills load.

**Claude in the browser (claude.ai).** This repository is also a plugin marketplace, so you can [add it from GitHub](https://support.claude.com/en/articles/13837440-use-plugins-in-claude). I haven't tested this in the browser. Team and Enterprise organizations may restrict which marketplaces you can add.

1. Go to [claude.ai/customize](https://claude.ai/customize) and open the **Plugins** tab.
2. Select **Add**, **Add marketplace**, then **Add from a repository**.
3. Enter `ddjonline/the-principle-to-practice-chain`. If the repository is private, connect GitHub and give the Claude GitHub App access to it.
4. Find **principle-to-practice** (under **Discover**) and select **Add**.
5. Start a new chat and say: "Use the principle-to-practice skill."

**Other tools (OpenCode, Codex, Copilot, and similar).** Copy or link the folders to wherever your tool reads skills or custom instructions from. Check your tool's documentation for the location, since it differs between tools and changes over time. I haven't tested these tools.

**ChatGPT.** I haven't tested the skills in ChatGPT, and OpenAI's menus and plan limits change, so check [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) if these steps don't match what you see. Pick the option that fits your plan.

*Option A: install as ChatGPT skills.* OpenAI lists Skills for eligible Business, Enterprise, Healthcare, and Edu workspaces, and a workspace admin may need to enable uploading.

1. From the root of this repository, zip each skill folder:

   ```bash
   out="$HOME/p2p-chatgpt" && mkdir -p "$out"
   (cd skills && for s in */; do zip -r "$out/${s%/}.zip" "${s%/}"; done)
   ```

2. In ChatGPT, select **Plugins** in the sidebar and open the **Skills** tab.
3. Select **Add**, then **Upload from your computer**, and choose one zip file. Repeat until all seven are installed. If a skill is marked **Needs Review** or **Blocked**, it isn't ready to use.
4. Start a new chat and say: "Use the principle-to-practice skill."

*Option B: import from GitHub (workspace admins).* ChatGPT can [import a plugin from a GitHub repository](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github), and this repository includes a Claude-style marketplace manifest, [.claude-plugin/marketplace.json](.claude-plugin/marketplace.json), which is one of the supported layouts. I haven't tested this import, and OpenAI's guide doesn't say whether the skills in this kind of plugin will load.

1. In the ChatGPT admin console, choose your workspace, then select **Plugins**, **Add**, **Import marketplace**.
2. In **Source**, enter this repository's URL. Leave **Path** blank, and leave **Branch, tag, or commit** blank to follow the default branch.
3. Authorize GitHub, then check **Import results** for errors.
4. Set the plugin's installation policy, start a new chat, and say: "Use the principle-to-practice skill."

*Option C: attach the skills to a single chat.* Use this if you don't have Skills.

1. From the root of this repository, combine the skills and the template into one file:

   ```bash
   out="$HOME/p2p-chatgpt" && mkdir -p "$out"
   for f in skills/*/SKILL.md skills/principle-to-practice/template.md; do
     printf '\n\n===== FILE: %s =====\n\n' "$f"
     cat "$f"
   done > "$out/principle-to-practice-all.md"
   ```

2. Attach `principle-to-practice-all.md` to a new chat. To reuse it across chats, add it to a ChatGPT Project's files instead.
3. Send: "Read the attached file. Follow the section for skills/principle-to-practice/SKILL.md. When it refers to another skill or to template.md, use the matching section of the same file."

ChatGPT may not be able to save or keep files between turns or chats. Ask it to show the ledger after each stage, and save that text and the final document yourself. To resume later, attach the saved ledger.

**No install.** Open a conversation in any assistant that can read your files and say: "Read skills/principle-to-practice/SKILL.md and follow it." The assistant reads the sibling skills by relative path as it goes. If it can't read files, paste the skill text into the conversation.

### Use

1. **Start the root skill.** In Claude Code type `/principle-to-practice`, or ask any assistant to run the principle-to-practice skill. Describe what you want in a sentence or two.
2. **Answer the setup questions.** The facilitator asks whether this is personal or organizational, whether you're starting fresh or refining existing material, which stages you want, what prompted this, who decides, where to save the file, and what tone and markers you prefer.
3. **Work through the five stages.** For each stage, the facilitator drafts with you, tests the items, and asks you to confirm before moving on. You can go back to an earlier stage at any time.
4. **Review the coverage report.** Before writing, it checks the stages you chose, reports omissions instead of filling them, and runs a skeptical self-review. It shows you any problems instead of silently fixing them. A ledger file beside the document is the working memory; the compiled file does not replace it.
5. **Get the document.** It writes the markdown file to the path you chose.
6. **Optional review.** Run `principle-to-practice-reviewer` and point it at the file. It shows every high-severity issue, then up to 3 others, and lets you fix, discuss, or ignore each. It lists the rest afterward. If it finds several results files, it asks which one to review.

### Examples

The [demo](demo/) folder has three simulated runs. In each, I played the facilitator and the persona, so they show the format and flow, not real user feedback. Each has a conversation log and the document that came from it. The engineering-student run also has a ledger file, matching the current skill.

| Run | Persona | Conversation | Result |
|---|---|---|---|
| Personal | A freelance developer who wants secure Java coding practices for a side gig, with about 5 hours a week | [conversation](demo/personal-secure-java-freelancer-conversation.md) | [document](demo/personal-secure-java-freelancer.md) |
| Organizational | A development manager setting a quality culture for a new four-person Spring Boot microservices team | [conversation](demo/organizational-spring-boot-quality-culture-conversation.md) | [document](demo/organizational-spring-boot-quality-culture.md) |
| Personal | An engineering student who wants to graduate in the top third without adding hours or faking the rank | [conversation](demo/personal-engineering-top-third-conversation.md) | [document](demo/personal-engineering-top-third.md) |

**What the conversation looks like.** From the personal run, the facilitator turns a loose complaint into a principle by asking about the cost and the opposite:

> **User:** Keys never leak. Treat anything coming in as hostile. And stop assuming it's fine. Check.
>
> **Facilitator:** I heard three: no leaks, hostile input, check don't assume. "No leaks" sounds narrower than a value. Is the underlying value that safe is the default state?

**What the output looks like.** The personal document traces one principle all the way down, with icons that show the links:

```markdown
### 🔒 PC1: Keep the defaults on, loosen only on purpose
**Embodies:** 🔒 PR1

### 🔒 PT4: Weakened defaults are visible
**Evidence of:** PC1 · 🔒 PR1

### 🔒 PO3: Security decisions log
**Produces:** PT4 · **Follows:** PC1 · 🔒 PR1
```

**What shapes the result.** The two runs differ because the user's context differs:

- **Personal run:** first-person tone, themed icons (🔒🛡️✅), no governance. The persona dropped a release checklist ("CI is my checklist"), and the document records that choice.
- **Organizational run:** formal tone, neutral squares (🟦🟩🟧), and front matter with owner, approver, and classification. The manager refused per-person review statistics, so patterns are measured at team level and flagged for legal/HR/privacy review.

## License

Copyright 2026 Darren Jones. Licensed under the [Apache License, Version 2.0](LICENSE). You may use, modify, and redistribute the skills and documents, including commercially, as long as you:

- keep the copyright notice, the [LICENSE](LICENSE), and the [NOTICE](NOTICE) file with any copy or derivative,
- mark files you have changed, and
- do not use the author's name or the "principle-to-practice" name to imply endorsement.

The work is provided "as is", without warranty, and the author is not liable for how it is used. The skills do not give legal, HR, or compliance advice, and documents they produce should be reviewed by the right owners before adoption. The documents you create with the skills are yours.
