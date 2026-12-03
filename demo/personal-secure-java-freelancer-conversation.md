# Conversation log: personal run (freelance Java developer)

> **Dry run, simulated.** The facilitator follows the `principle-to-practice` skills. The user is a persona: a freelance developer doing Spring Boot work for small clients on evenings and weekends, about 5 hours a week, practical and impatient with ceremony. Output: [personal-secure-java-freelancer.md](personal-secure-java-freelancer.md)

**User:** /principle-to-practice. I do Java side work for small clients on nights and weekends. I want to stop being sloppy about security.

## Stage 0: Setup

**Facilitator:** Three quick setup questions. Is this just for you or will others follow it? Is it new or are you refining something you already have? Do you want all five stages or a shorter run?

**User:** Just me. Nothing written down. All of it, but keep it short. I've got maybe 5 hours a week total for side work.

**Facilitator:** Personal mode, new, all stages, brevity matters. What prompted this, and are there contracts or standards you have to fit?

**User:** A client asked "is this secure?" and I couldn't really answer. Then I found an old API key sitting in a repo from a past project. No contract requirements yet.

**Facilitator:** So the goal is something you can honestly answer that client question with. Right?

**User:** Yes.

**Facilitator:** Where should the file go, and what tone and markers? Markers: A) IDs only, B) colored squares, C) themed icons like 🔒🛡️✅.

**User:** `demo/personal-secure-java-freelancer.md`. Plain, direct, first person. C is fine.

## Stage 1: Principles

**Facilitator:** In your own words, what do you want to be true of your work that you can't claim yet?

**User:** Keys never leak. Treat anything coming in as hostile. And stop assuming it's fine. Check.

**Facilitator:** I heard three: no leaks, hostile input, check don't assume. "No leaks" sounds narrower than a value. Is the underlying value that safe is the default state?

**User:** Yeah, safe by default. Leaks are one example.

**Facilitator:** What would you give up to honor that?

**User:** Speed on small jobs. Fine for client-facing auth and data. Less so for internal scripts.

**Facilitator:** Could a reasonable person choose the opposite of "check, don't assume"?

**User:** Sure, trust the framework. That's what I do now. That's the problem.

**Facilitator:** Draft: PR1 Secure by default, PR2 Distrust the outside, PR3 Verify, don't assume. If two collide, which wins? Also, PR3 reads more like a method than a value. Keep it?

**User:** Security beats speed on anything client-facing. Internal tools I decide case by case. Keep PR3. It's the one I actually skip.

**Facilitator:** Confirmed: three principles, and you are the one who may adjust them.

## Stage 2: Precepts

**Facilitator:** Where do these get tested day to day?

**User:** Spring Security config. I turn stuff off when it gets annoying, mostly CSRF. And queries when I'm rushing.

**Facilitator:** Do you ever have a good reason to disable CSRF?

**User:** For stateless token APIs, yes. That's legit.

**Facilitator:** Then the precept isn't "never disable", it's "disable on purpose, with a reason". How would you know you'd followed it?

**User:** There's a note saying why.

**Facilitator:** Other situations?

**User:** Keys in config files. Libraries. I add stuff and forget. And I never remember to run the scanners.

**Facilitator:** Draft: PC1 Keep defaults on, loosen only on purpose. PC2 Secrets never in repos. PC3 Validate at the boundary, parameterize at the sink. PC4 Few dependencies, current and known. PC5 Automate the checks. Which principle does each serve? Does PC4 also serve PR1?

**User:** PC1 and PC2 to PR1. PC3 to PR2. PC4 to PR3, and yes PR1 too. PC5 to PR3.

**Facilitator:** Weakest item: PC3 packs four things into one. Split it?

**User:** No. One precept, I'll list the pieces.

**Facilitator:** Confirmed.

## Stage 3: Patterns

**Facilitator:** If PC2 is working, what do you see?

**User:** A scanner finds nothing, including history. Any hit is an incident.

**Facilitator:** For dependencies, how could you satisfy the scanner without honoring the precept?

**User:** Suppress everything. So suppressions need a reason and a revisit date.

**Facilitator:** And injection and validation?

**User:** SpotBugs with the security plugin. I can't scan for validation annotations, I'll spot check those.

**Facilitator:** Draft: PT1 no secrets, PT2 no known high/critical dependency findings, PT3 injection findings at zero, PT4 weakened defaults are logged. Anything missing, like a pre-release checklist? These patterns observe code and builds, not people, so there's no monitoring concern.

**User:** I won't keep a checklist up. CI is my checklist. Leave it out. Indicators only, not targets.

**Facilitator:** Recorded as your choice.

## Stage 4: Policy

**Facilitator:** What would reliably produce those patterns?

**User:** Scanner hook and CI that fails the build. A decisions file. And a patch cadence.

**Facilitator:** Specifics on cadence, enforcement, and exceptions?

**User:** Critical in a week, everything else monthly. CI fails the build. Suppressions need a comment and date. A client freeze can delay patching, noted in the repo. Nobody else enforces.

**Facilitator:** Wording: must or should for the cadence?

**User:** "Should" for critical, since client freezes happen. Everything else is "must".

**Facilitator:** Four policies: PO1 secret scanning, PO2 CI security gates, PO3 decisions log, PO4 patch cadence. Approved?

**User:** Yes.

## Stage 5: Practice

**Facilitator:** Which policies are hardest to follow in the moment?

**User:** The decisions log, and I don't know what a leak response looks like.

**Facilitator:** Options: kata (same routine), exercise (scenario), drill (short timed). Your time budget?

**User:** Break-your-own-endpoint monthly, and 30 minutes is too much, so 20. A leaked-key drill, 15 minutes, quarterly. That's it.

**Facilitator:** PO4 patch cadence isn't taught by either. Intentional?

**User:** A calendar reminder is enough.

**Facilitator:** Recorded.

## Stage 6: Review and compile

**Facilitator:** Coverage checks pass. Self-review found two issues. PT3 would say every request DTO has validation, but no tool checks that. PT2 uses "known" without defining it.

**User:** PT3: static analysis for injection, and I spot-check validation during the monthly kata. "Known" means whatever the scanner's database reports.

**Facilitator:** Compiling to the confirmed path.
