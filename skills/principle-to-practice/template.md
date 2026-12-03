# Output template for principle-to-practice

Fill this in from confirmed ledger sentences only. Adapt headings, markers, and prose tone to the scheme agreed in Stage 0. Keep the IDs, parent citations, and legend.

Do not copy this file's fence, comments, or examples into the output. If a slot has no confirmed line, write `not stated` or omit it. Leave status, version, owner, approver, classification, and dates blank until the user states them. Never copy `draft`, `0.1`, or `internal` from the examples below.

- **Personal mode:** omit the front matter governance fields and the "Review notice" unless the user asks for them.
- **Organizational mode:** include them. Leave any field the user has not provided as `TBD (owner to confirm)`. Never invent owners, approvers, versions, or dates.

````markdown
---
title: {Title}
status: {draft | proposed | approved}   # organizational mode
version: {e.g. 0.1}                     # organizational mode
owner: {person or role}                 # organizational mode
approver: {person or role}              # organizational mode
effective: {date or TBD}                # organizational mode
review-by: {date or cadence, or TBD}    # organizational mode
classification: {public | internal | confidential}   # organizational mode
---

# {Title}

> {One-sentence purpose, in the user's words.}

**Audience:** {who this applies to}  
**Context:** {2-4 sentences on why this exists}  
**Last updated:** {date}

> **Review notice (organizational mode):** This document was drafted through a facilitated interview. It is not legal, HR, or compliance advice and makes no claim of regulatory compliance. Have the appropriate legal, HR, privacy, and compliance owners review it before adoption.

## How to read this document

| Marker | Meaning |
|---|---|
| {marker} PR1 | Principle: {short name} |
| {marker} PR2 | Principle: {short name} |
| PC# | Precept, with the principle it embodies |
| PT# | Pattern, with its precepts and principles |
| PO# | Policy, with the patterns, precepts, and principles it serves |
| PX# | Practice, with the policies it teaches |

Text IDs are authoritative; markers are visual aids only.

## Hierarchy at a glance

{Optional: a Mermaid flowchart or indented list showing PR → PC → PO → PX, with PT checking PR/PC.}

## Principles

### {marker} PR1: {Name}
{Statement in the user's words. Why it matters. What it is not, if the user raised that.}  
**Who may adjust it:** {role, if recorded}

## Precepts

### {marker} PC1: {Name}
**Embodies:** {marker} PR1  
{Statement. How it applies, and in which situations.}

## Patterns

### {marker} PT1: {Name}
**Evidence of:** PC1, PC2 · {marker} PR1, {marker} PR2  
**Looks like:** {observable indicator when it is working}  
**Warning sign:** {what its absence or violation looks like, and the threshold the user chose}  
**Used as:** {indicator only | reviewed periodically by {role}}

## Policies

### {marker} PO1: {Name}
**Produces:** PT1, PT2  
**Follows:** PC1 · {marker} PR1  
**Applies to:** {who}  
**Directive:** {confirmed directive sentence, with the user's own modal verb, or not stated}  
**Enforcement / how noticed:** {as discussed, or "none stated"}  
**Exceptions:** {who may grant them and how they are recorded, or "none"}

## Practices

### PX1: {Name} ({kata | exercise | drill})
**Teaches:** PO1, PO2 · {marker} PR1  
**Who / format:** {alone, pair, group; facilitator}  
**Duration / frequency:** {as agreed}  
**How to run it:** {numbered steps}  
**What good looks like:** {success criteria, ideally tied to a pattern}

## Traceability matrix

| Principle | Precepts | Patterns | Policies | Practices |
|---|---|---|---|---|
| {marker} PR1 | PC1, PC2 | PT1, PT3 | PO1 | PX1 |

## Existing material (only if refining)

| Item | Disposition | Note |
|---|---|---|
| {prior item} | kept / changed / dropped | {why} |

## Decisions and open questions

- {Trade-offs discussed, what was chosen and why}
- {Unresolved disagreements, with an owner if known}
- {Policies left untaught or patterns left to emerge, by user choice}

## Change log (organizational mode)

| Version | Date | Change | By |
|---|---|---|---|
| {0.1} | {date} | Initial draft | {name or role} |
````
