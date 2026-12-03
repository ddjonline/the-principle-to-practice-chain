# Conversation log: organizational run (development manager)

> **Dry run, simulated.** The facilitator follows the `principle-to-practice` skills. The user is a persona: a development manager starting a new four-person Java Spring Boot team. Measured, collaborative, wary of metrics being used against people. Output: [organizational-spring-boot-quality-culture.md](organizational-spring-boot-quality-culture.md)

**User:** /principle-to-practice. I'm starting a new team of four engineers to build Spring Boot microservices in Java. I want a quality culture from day one.

## Stage 0: Setup

**Facilitator:** Who will follow this, and is it only for you or an organization? Is there existing material to start from? Do you want all five stages?

**User:** The team follows it, my director approves it. The company handbook is generic with nothing Java-specific, so no need to import it. All five stages.

**Facilitator:** Organizational mode, new document. What prompted this, who decides, and are there laws, contracts, standards, or other policies it has to fit with?

**User:** Greenfield team, first production release in about four months. My last team had inconsistent standards and a couple of hero engineers everyone depended on. I decide. The Director of Engineering approves. The company runs a security review before production releases, and the mobile team will consume our APIs.

**Facilitator:** I'll record the security review as something to fit with, not interpret. Output path, tone, and markers? Markers: A) IDs only, B) colored squares, C) themed icons. Governance fields: owner, approver, effective date, review date, classification.

**User:** `demo/organizational-spring-boot-quality-culture.md`. Professional and plain. B. Owner is me, as Development Manager. Approver is the Director of Engineering. Classification internal. Effective date TBD. Review 90 days after first production release.

## Stage 1: Principles

**Facilitator:** What do you want to be true of this team?

**User:** Quality is everybody's job. You build it, you run it. Boring technology. And fast feedback.

**Facilitator:** That's four, and you wanted at most three. Which can merge?

**User:** Fast feedback folds into quality.

**Facilitator:** Could a reasonable person choose the opposite of "boring technology"?

**User:** Yes, best tool per service. That's exactly what happened on my last team.

**Facilitator:** What does choosing boring cost you?

**User:** Slower adoption of new things, and a junior might be disappointed. So write down that this doesn't ban experimentation. Experiments go through a decision record.

**Facilitator:** If ownership and consistency collide, which wins?

**User:** Consistency wins on shared standards. Owners decide inside their own service.

**Facilitator:** Three: PR1 Quality is built in, not inspected in. PR2 Own what you ship. PR3 Consistent over clever. Weakest is PR3, since "consistent" can sound like "rigid". The experimentation note addresses that. Who may adjust them?

**User:** Me, as Development Manager. Approved.

## Stage 2: Precepts

**Facilitator:** Where do these get tested in practice?

**User:** Rubber-stamp reviews. Main broken for days. No tests. Finding out about outages from users. Services nobody understands.

**Facilitator:** Draft: PC1 every change gets a second pair of eyes. PC2 tests ship with the change. PC3 main is always releasable. PC4 observable before production. PC5 services talk through explicit, versioned contracts. PC6 use the standard stack, record the exceptions. Which principle does each serve?

**User:** PC1 to PC3 serve PR1. PC4 serves PR2. PC5 serves PR2 and PR1. PC6 serves PR3. Looks good.

**Facilitator:** Before I take that as approval, the weakest item is PC5. Contracts and versioning may be heavy for four people. Right-sized?

**User:** Good question. The mobile team consumes our APIs, so contracts matter there. Inside our own team it can be lighter. Keep PC5, and I'll handle the nuance in policy.

**Facilitator:** Confirmed.

## Stage 3: Patterns

**Facilitator:** If reviews are working, what do you see?

**User:** First review within a working day, from someone other than the author. But I do not want this tracked per person. My last company used review stats against people.

**Facilitator:** Then it's measured at team level only. I'll record that as needing legal, HR, and privacy review. How could someone satisfy it without honoring the precept?

**User:** Rubber-stamp in two minutes. I'll sample reviews in retros for substance rather than enforce anything.

**Facilitator:** And main staying releasable?

**User:** Fixed or reverted within four working hours. One hour is silly for four people.

**Facilitator:** Tests?

**User:** No coverage target. I'll look at escaped defects monthly, qualitatively.

**Facilitator:** Remaining: PT4 production services have a dashboard, alerts, runbook, and owner. PT5 contract breaks are caught before release. PT6 services start from the template and deviations have ADRs. All indicators, not targets?

**User:** Yes.

## Stage 4: Policy

**Facilitator:** What would reliably produce those?

**User:** Pull request rules with branch protection. A definition of done. A production readiness checklist. Contracts. A service template.

**Facilitator:** Specifics, starting with enforcement and exceptions.

**User:** PRs need one approval from someone else and green CI, no direct pushes. Emergency exceptions by me, recorded in the PR afterward. Production readiness: health endpoints, metrics, structured logs with a correlation ID, dashboard, alerts, runbook, named owner. Tech lead signs off. I can grant a time-boxed exception. Contracts: OpenAPI and contract tests are mandatory for anything the mobile team or another team consumes. Inside our team, OpenAPI only.

**Facilitator:** Tools like Spring Cloud Contract or Pact, and which Java release?

**User:** Those are examples. The tech lead decides in the first ADR.

**Facilitator:** The company security review is recorded as an open item for the security owners to confirm, with no claim that this satisfies it. Five policies approved?

**User:** Approved.

## Stage 5: Practice

**Facilitator:** Which policies are hardest to follow in the moment, and what's your time budget?

**User:** Reviews and incident diagnosis. People are stretched, so one hour on a Friday at most.

**Facilitator:** Proposal: PX1 review calibration, exercise, 45 minutes biweekly for the first three months. PX2 game day, drill, 60 minutes quarterly. PX3 spin up a compliant service, kata, 60 minutes at onboarding. Cover every policy?

**User:** Yes. PO4 gets taught only in the game day, and that's fine.

**Facilitator:** Recorded.

## Stage 6: Review and compile

**Facilitator:** Coverage checks pass. Self-review found: "promptly" and "substantive" are vague, PT3 can't show a trend with a few defects, and I put Spring Cloud Contract and Pact in the draft though you called them examples.

**User:** Define promptly as one working day. For substantive, the retro sampling is enough. PT3 stays qualitative, and the tool names stay as examples.

**Facilitator:** Compiling with your governance fields. Anything not provided stays TBD.
