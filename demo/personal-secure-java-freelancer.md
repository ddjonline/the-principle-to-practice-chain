# Secure Java, My Side Gig 🔒

> Ship client Java work I'd be comfortable having a stranger audit.

> **Dry run:** produced by the `principle-to-practice` skills in *personal / lightweight* mode from the simulated conversation in [personal-secure-java-freelancer-conversation.md](personal-secure-java-freelancer-conversation.md). Tool names and thresholds stated there are the persona's choices.

**Audience:** me, the sole developer on every client project  
**Context:** I build Spring Boot services for small clients on evenings and weekends, about 5 hours a week. A client asked whether my work was secure and I couldn't honestly answer, and I found an old API key in a past repo. I want a short set of habits that lets me answer that question without eating my time.  
**Last updated:** 2026-12-03

## How to read this

| Marker | Meaning |
|---|---|
| 🔒 PR1 | Principle: Secure by default |
| 🛡️ PR2 | Principle: Distrust the outside |
| ✅ PR3 | Principle: Verify, don't assume |
| PC# | Precept, with the principle it embodies |
| PT# | Pattern, with its precepts and principles |
| PO# | Policy, with the patterns and precepts it serves |
| PX# | Practice, with the policies it teaches |

Text IDs are authoritative; icons are visual aids only.

## Hierarchy at a glance

```mermaid
flowchart TD
    PR["Principles (3)"] --> PC["Precepts (5)"] --> PO["Policies (4)"] --> PX["Practices (2)"]
    PT["Patterns (4)"] -. checks .-> PR
    PT -. checks .-> PC
    PO -. produces .-> PT
```

## Principles

### 🔒 PR1: Secure by default
Safe is the starting state. Weakening a protection is a deliberate, written choice, never a shortcut. Security beats speed on anything client-facing; for internal tools I decide case by case.  
**Who may adjust it:** me.

### 🛡️ PR2: Distrust the outside
Every request, file, and header is hostile until checked at the boundary.

### ✅ PR3: Verify, don't assume
If a security property matters, a tool or test proves it. Trusting the framework to be fine is the habit I'm replacing.

## Precepts

### 🔒 PC1: Keep the defaults on, loosen only on purpose
**Embodies:** 🔒 PR1  
Spring Security's defaults stay on. Turning one off is allowed with a good reason, such as CSRF on a stateless token API, and the reason is written down.

### 🔒 PC2: Secrets never touch the repo
**Embodies:** 🔒 PR1  
No keys or passwords in source, committed config, test fixtures, or logs.

### 🛡️ PC3: Validate at the boundary, parameterize at the sink
**Embodies:** 🛡️ PR2  
Bean Validation on request DTOs. Bound parameters for every query. No binding requests directly to entities. No native Java deserialization of untrusted data.

### 🔒✅ PC4: Few dependencies, current and known
**Embodies:** ✅ PR3 · 🔒 PR1  
Add a library only when it earns its place, and know what's in the build.

### ✅ PC5: Automate the checks
**Embodies:** ✅ PR3  
Anything I have to remember to run will get skipped. It goes in the build.

## Patterns

### 🔒 PT1: Repos are free of secrets
**Evidence of:** PC2 · 🔒 PR1  
**Looks like:** A secret scan of the working tree and history finds nothing.  
**Warning sign:** Any hit. One real key is an incident.  
**Used as:** Indicator, on every CI run.

### 🔒✅ PT2: No known high or critical dependency findings at release
**Evidence of:** PC4, PC5 · 🔒 PR1, ✅ PR3  
**Looks like:** The dependency scan reports no unresolved high or critical findings. "Known" means whatever the scanner's database reports.  
**Warning sign:** A release with an unresolved high/critical finding, or suppressions without a reason and revisit date.  
**Used as:** Indicator, at each release.

### 🛡️✅ PT3: Injection findings stay at zero
**Evidence of:** PC3, PC5 · 🛡️ PR2, ✅ PR3  
**Looks like:** Static analysis with security rules reports no injection findings. Request DTO validation is spot-checked in the monthly kata.  
**Warning sign:** A suppression with no comment, a controller taking a raw entity or `Map`, or a string-built query.  
**Used as:** Indicator, on every build.

### 🔒 PT4: Weakened defaults are visible
**Evidence of:** PC1 · 🔒 PR1  
**Looks like:** Every loosened protection has an entry in `docs/security-decisions.md`.  
**Warning sign:** A `.disable()` or permit-all rule in security config with no matching entry.  
**Used as:** Indicator, at each release.

## Policies

### 🔒 PO1: Secret scanning on every repo
**Produces:** PT1 · **Follows:** PC2 · 🔒 PR1  
**Applies to:** every project  
**Directive:** Every repo **must** run a secret scanner as a pre-commit hook and in CI. Secrets **must not** be committed.  
**Enforcement:** CI fails on any finding.  
**Exceptions:** None. A leaked secret is rotated immediately.

### 🔒🛡️✅ PO2: CI security gates
**Produces:** PT2, PT3 · **Follows:** PC3, PC4, PC5 · 🔒 PR1, 🛡️ PR2, ✅ PR3  
**Applies to:** every project  
**Directive:** CI **must** run static analysis with security rules and a dependency vulnerability scan, and the build **must** fail on injection findings and high/critical dependency findings.  
**Enforcement:** The build itself.  
**Exceptions:** A suppression **must** carry a comment with the reason and a revisit date.

### 🔒 PO3: Security decisions log
**Produces:** PT4 · **Follows:** PC1 · 🔒 PR1  
**Applies to:** every project  
**Directive:** When I disable or loosen a security default, I **must** add a line to `docs/security-decisions.md` saying what, where, and why.  
**Exceptions:** None.

### 🔒✅ PO4: Patch cadence
**Produces:** PT2 · **Follows:** PC4 · 🔒 PR1, ✅ PR3  
**Applies to:** every project with dependencies  
**Directive:** Critical dependency fixes **should** go out within 7 days. Other updates **must** be reviewed monthly.  
**Exceptions:** A client freeze may delay patching; the delay is noted in the repo.

## Practices

### 🔒🛡️✅ PX1: Break your own endpoint (kata)
**Teaches:** PO2, PO3 · 🔒 PR1, 🛡️ PR2, ✅ PR3  
**Who / format:** Solo, 20 minutes, monthly.  
**How to run it:**
1. Pick one endpoint from a live project.
2. Attack it: injection payloads, oversized body, extra JSON fields, another user's ID.
3. Spot-check that its request DTO is validated.
4. Fix what gives way, add a regression test, and log any weakened default.

**What good looks like:** Nothing gives way, or what does is fixed with a test. PT3 stays at zero.

### 🔒 PX2: The leaked-key fire drill (drill)
**Teaches:** PO1 · 🔒 PR1  
**Who / format:** Solo, 15 minutes, quarterly.  
**How to run it:**
1. Commit a fake key on a throwaway branch.
2. Confirm the pre-commit hook and CI both catch it.
3. Walk through rotating a real key and purging it from history.

**What good looks like:** Both guards fire, and the rotation steps fit on one page I can follow cold. PT1 holds.

## Traceability matrix

| Principle | Precepts | Patterns | Policies | Practices |
|---|---|---|---|---|
| 🔒 PR1 | PC1, PC2, PC4 | PT1, PT2, PT4 | PO1, PO2, PO3, PO4 | PX1, PX2 |
| 🛡️ PR2 | PC3 | PT3 | PO2 | PX1 |
| ✅ PR3 | PC4, PC5 | PT2, PT3 | PO2, PO4 | PX1 |

## Decisions and open questions

- **No release checklist, by choice.** I won't keep one up; CI is the checklist. Revisit if a release ever slips through a gap CI doesn't cover.
- **PO4 has no practice.** A calendar reminder is enough.
- **Client contracts may add their own security terms.** If one conflicts with this document, the contract wins and I note the difference in that project's decisions log.
- **Tooling is mine to swap.** The scanner, static analyzer, and dependency scanner are choices, not requirements.
- **Speed versus security:** Security wins on anything client-facing. Internal tools are decided case by case.
