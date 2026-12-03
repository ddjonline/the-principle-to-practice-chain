---
title: Engineering Quality Culture for Java Spring Boot Microservices
status: draft
version: 0.1
owner: Development Manager
approver: Director of Engineering
effective: TBD
review-by: 90 days after first production release
classification: internal
---

# Engineering Quality Culture for Java Spring Boot Microservices

> Build a small team that ships reliable microservices because quality is how we work, not a phase at the end.

> **Dry run:** produced by the `principle-to-practice` skills in *organizational* mode from the simulated conversation in [organizational-spring-boot-quality-culture-conversation.md](organizational-spring-boot-quality-culture-conversation.md). Specifics were chosen by the persona; anything not stated is left TBD.

**Audience:** the four engineers on the new microservices team, and anyone who depends on their services (including the mobile team)  
**Context:** A new team will build and run Java Spring Boot microservices from scratch, with a first production release about four months out. There are no inherited habits, so this is the cheapest moment to set expectations. A previous team suffered inconsistent standards and reliance on a few "hero" engineers.  
**Last updated:** 2026-12-03

> **Review notice:** This document was drafted through a facilitated interview. It is not legal, HR, or compliance advice and makes no claim of regulatory compliance. Have the appropriate legal, HR, privacy, and compliance owners review it before adoption.

## How to read this document

| Marker | Meaning |
|---|---|
| 🟦 PR1 | Principle: Quality is built in, not inspected in |
| 🟩 PR2 | Principle: Own what you ship |
| 🟧 PR3 | Principle: Consistent over clever |
| PC# | Precept, with the principle it embodies |
| PT# | Pattern, with its precepts and principles |
| PO# | Policy, with the patterns, precepts, and principles it serves |
| PX# | Practice, with the policies it teaches |

Text IDs are authoritative; markers are visual aids only.

## Hierarchy at a glance

```mermaid
flowchart TD
    PR["Principles (3)"] --> PC["Precepts (6)"] --> PO["Policies (5)"] --> PX["Practices (3)"]
    PT["Patterns (6)"] -. checks .-> PR
    PT -. checks .-> PC
    PO -. produces .-> PT
```

## Principles

### 🟦 PR1: Quality is built in, not inspected in
Quality is everyone's job on every change. We prevent defects through review, tests, and a releasable main branch, and we get feedback fast. We don't rely on a testing phase or a single gatekeeper.  
**Who may adjust it:** Development Manager.

### 🟩 PR2: Own what you ship
The team that builds a service runs it, knows its health, and answers for it. Nothing reaches production that its owners couldn't diagnose.  
**Who may adjust it:** Development Manager.

### 🟧 PR3: Consistent over clever
A standard stack and shared conventions make the team faster and let anyone work in any service. We choose the well-understood option unless there is a reason, and we write the reason down.  
*Not:* a ban on experimentation. Experiments go through a decision record.  
When ownership and consistency collide, consistency wins on shared standards; owners decide inside their own service.  
**Who may adjust it:** Development Manager.

## Precepts

### 🟦 PC1: Every change gets a second pair of eyes
**Embodies:** 🟦 PR1  
Review shares context and catches what the author can't see. It is not policing. Everyone's work is reviewed, including the lead's.

### 🟦 PC2: Tests ship with the change
**Embodies:** 🟦 PR1  
New or changed behavior comes with tests in the same change: many fast unit tests, fewer integration tests against real dependencies, and contract tests where services meet.

### 🟦 PC3: Main is always releasable
**Embodies:** 🟦 PR1  
A broken main takes priority over other work until it is fixed or reverted.

### 🟩 PC4: Observable before production
**Embodies:** 🟩 PR2  
A service goes live with the means to see its health, behavior, and failures, and with an owner who can be reached.

### 🟩🟦 PC5: Services talk through explicit, versioned contracts
**Embodies:** 🟩 PR2 · 🟦 PR1  
Consumers depend on published contracts, not on a service's internals. Contract changes are deliberate, versioned, and tested.

### 🟧 PC6: Use the standard stack, record the exceptions
**Embodies:** 🟧 PR3  
Every service starts from the team's template and conventions. Deviating is allowed with a short written reason.

## Patterns

### 🟦 PT1: Reviews are timely and real
**Evidence of:** PC1 · 🟦 PR1  
**Looks like:** Every merged change has an approving review from someone other than the author, and the first review typically arrives within one working day. Sampled reviews in retrospectives show real engagement.  
**Warning sign:** Changes merged without review, first review regularly slower than one working day, or reviews that approve within minutes with no comments.  
**Used as:** Indicator, at **team level only**, reviewed in retrospectives. Not used to measure or rank individuals.

### 🟦 PT2: Main stays releasable
**Evidence of:** PC3 · 🟦 PR1  
**Looks like:** CI on main passes. A break is fixed or reverted within four working hours.  
**Warning sign:** Main red longer than four working hours, or builds retried until they pass.  
**Used as:** Indicator, visible on the team dashboard.

### 🟦 PT3: Changes carry tests and few defects escape
**Evidence of:** PC2 · 🟦 PR1  
**Looks like:** Behavior-changing changes include tests, and the team reviews escaped defects monthly. There is no coverage target.  
**Warning sign:** Repeated production defects in untested code.  
**Used as:** Indicator, qualitative, reviewed monthly by the team.

### 🟩 PT4: Every production service can be seen and reached
**Evidence of:** PC4 · 🟩 PR2  
**Looks like:** Each production service has a dashboard, alerts, a runbook, and a named owner, and a newcomer can find all four.  
**Warning sign:** An incident where nobody knows who owns the service, or where the first diagnostic step is "add logging and redeploy".  
**Used as:** Indicator, reviewed after each incident.

### 🟩🟦 PT5: Contract breaks are caught before release
**Evidence of:** PC5 · 🟩 PR2, 🟦 PR1  
**Looks like:** APIs consumed outside the owning team have contract tests, and a breaking change fails CI.  
**Warning sign:** A consumer breaks after a provider change that CI passed.  
**Used as:** Indicator, reviewed after each cross-service incident.

### 🟧 PT6: Services look alike, and exceptions are explained
**Evidence of:** PC6 · 🟧 PR3  
**Looks like:** New services start from the template, and each deviation has a short ADR.  
**Warning sign:** A service nobody else can build or run locally, or a library choice with no recorded reason.  
**Used as:** Indicator, reviewed quarterly.

## Policies

### 🟦 PO1: Pull request policy
**Produces:** PT1, PT2 · **Follows:** PC1, PC3 · 🟦 PR1  
**Applies to:** all engineers, all repositories  
**Directive:** Changes to main **must** go through a pull request with at least one approval from someone other than the author and a passing CI build. Direct pushes to main **must not** be possible. Reviewers **should** respond within one working day.  
**Enforcement / how noticed:** Branch protection on every repository. PT1 and PT2 are reviewed in team retrospectives.  
**Exceptions:** The Development Manager may approve an emergency exception, recorded in the pull request afterward.

### 🟦 PO2: Definition of done
**Produces:** PT3 · **Follows:** PC2 · 🟦 PR1  
**Applies to:** all engineers, all changes  
**Directive:** A change is done only when it includes tests for new or changed behavior and CI is green.  
**Enforcement / how noticed:** Reviewers check against this list. Escaped defects are reviewed monthly.  
**Exceptions:** Throwaway spikes, labeled as such and never merged to main.

### 🟩 PO3: Production readiness
**Produces:** PT4 · **Follows:** PC4 · 🟩 PR2  
**Applies to:** every service before its first production release and after major changes  
**Directive:** A service **must not** go to production until it has health endpoints (Spring Boot Actuator), metrics, structured logs with a correlation ID, a dashboard, alerts, a runbook, and a named owning team.  
**Enforcement / how noticed:** The tech lead signs off using a checklist in the repository.  
**Exceptions:** The Development Manager may grant a time-boxed exception with a recorded date to close each gap.

### 🟩🟦 PO4: Service contracts
**Produces:** PT5 · **Follows:** PC5 · 🟩 PR2, 🟦 PR1  
**Applies to:** every API consumed by anyone, in or outside the team  
**Directive:** APIs **must** be described with OpenAPI and versioned. APIs consumed outside the owning team (including by the mobile team) **must** also have consumer-driven contract tests in CI. Breaking changes **must** use a new version and notify consumers.  
**Enforcement / how noticed:** CI fails on contract breaks.  
**Exceptions:** APIs consumed only inside the team need OpenAPI only.

### 🟧 PO5: Standard stack and decision records
**Produces:** PT6 · **Follows:** PC6 · 🟧 PR3  
**Applies to:** all new services and changes to shared standards  
**Directive:** New services **must** start from the team's service template. Departures, including experiments intended for production, **must** be recorded in a short ADR reviewed by the team. The Java release, Spring Boot release, and tooling are chosen by the tech lead in the first ADR.  
**Enforcement / how noticed:** Review of new services. PT6 is reviewed quarterly.  
**Exceptions:** Short-lived experiments outside the template, clearly marked and kept out of production.

## Practices

### 🟦 PX1: Review calibration (exercise)
**Teaches:** PO1, PO2 · 🟦 PR1  
**Who / format:** Whole team in pairs, 45 minutes, every two weeks for the first three months.  
**How to run it:**
1. Prepare a pull request with seeded flaws (a missing test, an N+1 query, a swallowed exception, personal data in a log line).
2. Pairs review it separately and write comments.
3. Compare findings and agree what a good review comment looks like.

**What good looks like:** Most seeded issues are found and comments are specific and kind. Supports PT1 and PT3.

### 🟩🟦 PX2: Game day (drill)
**Teaches:** PO3, PO4 · 🟩 PR2, 🟦 PR1  
**Who / format:** Whole team, 60 minutes, quarterly, in a non-production environment. The facilitator rotates.  
**How to run it:**
1. Inject a failure, such as a slow downstream service or a breaking contract change.
2. The on-call engineer diagnoses using only the dashboard, logs, and runbook.
3. Afterward, fix whatever slowed diagnosis.

**What good looks like:** Diagnosis in under 15 minutes without asking the author, then the runbook is updated. Supports PT4 and PT5.

### 🟦🟩🟧 PX3: Spin up a compliant service (kata)
**Teaches:** PO2, PO3, PO5 · 🟦 PR1, 🟩 PR2, 🟧 PR3  
**Who / format:** Each engineer, 60 minutes, at onboarding and whenever the template changes. A buddy is available.  
**How to run it:**
1. Generate a service from the template.
2. Add an endpoint with a unit test and an integration test.
3. Get CI green.
4. Add a dashboard panel and a runbook entry.

**What good looks like:** A new engineer finishes unaided in an hour with no tribal knowledge. Supports PT3, PT4, and PT6.

## Traceability matrix

| Principle | Precepts | Patterns | Policies | Practices |
|---|---|---|---|---|
| 🟦 PR1 | PC1, PC2, PC3, PC5 | PT1, PT2, PT3, PT5 | PO1, PO2, PO4 | PX1, PX2, PX3 |
| 🟩 PR2 | PC4, PC5 | PT4, PT5 | PO3, PO4 | PX2, PX3 |
| 🟧 PR3 | PC6 | PT6 | PO5 | PX3 |

## Decisions and open questions

- **Review-time measurement (PT1):** Team level only, because the manager does not want it used against individuals. Needs legal/HR/privacy review before adoption if the data comes from developer tooling. *Owner: Development Manager.*
- **Company security review:** The company reviews services before production. How this document relates to it is not interpreted here. *Owner: security review owners to confirm.*
- **Versions and tools:** Java release, Spring Boot release, contract testing tool (for example Spring Cloud Contract or Pact), and observability stack are left for the first ADR. *Owner: tech lead.*
- **Consistency versus ownership:** Consistency wins on shared standards; owners decide inside their own service.
- **Experimentation:** Allowed through ADRs and outside production.
- **Contract rigor:** Internal-only APIs need OpenAPI only; revisit if internal APIs gain consumers outside the team.
- **PO4 is taught only through PX2.** Accepted by the owner.
- **Coverage:** No coverage target, to avoid gaming.

## Change log

| Version | Date | Change | By |
|---|---|---|---|
| 0.1 | 2026-12-03 | Initial draft (dry run) | Development Manager (simulated) |
