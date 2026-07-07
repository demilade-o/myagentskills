---
name: create-prd
description: Draft a Product Requirements Document (PRD) that specifies what a product or feature should do and how it should behave — the downstream "what we're building" document, with user stories, functional and non-functional requirements, and acceptance criteria. Use this whenever the user asks for a PRD, a product requirements document, a feature spec, a functional spec, or wants to specify/detail a product or feature so product, engineering, or vendors can build it. Use this even when they just say "requirements doc" but are clearly describing a specific product or feature to be built rather than a business case. If the user instead wants the upstream business justification — the problem, objectives, scope, and stakeholders before a solution is chosen — use the create-brd skill instead.
---

# Create a Product Requirements Document (PRD)

A PRD specifies **what a product or feature does** and **how it should behave**, in enough detail that product, engineering, and vendors can build and test it. It is the downstream document that turns an agreed business need into a buildable specification: user stories, functional requirements, non-functional requirements, and acceptance criteria. Where a BRD says "the business needs to reduce prepaid churn," a PRD says "the app shall show retention offer X to segment Y under conditions Z."

The context here is a **telco / mobile network operator (MNO) operating company**. Strong PRDs in this setting are explicit about integration with existing systems (billing/charging, CRM, provisioning, order management), non-functional requirements that matter at telco scale (availability, latency, throughput, data residency), vendor and interconnect dependencies, and regulatory constraints that shape behaviour (consent, data protection, lawful requirements). Make these first-class, not footnotes.

## Step 1 — Gather what you need before drafting

Do not invent product behaviour. A PRD full of guessed requirements sends engineering down the wrong path, which is expensive. Before writing, check the request for the essential inputs below. If several are missing, ask a short, targeted batch of clarifying questions and wait for answers rather than filling gaps yourself.

Essential inputs to confirm:
- **What is being built** — the product or feature, and the problem it solves (link back to a BRD if one exists).
- **Target users / segments** — who uses it (subscribers, agents, internal ops) and the primary journeys.
- **Core functionality** — the key things it must do, and any explicit non-goals.
- **Systems it touches** — billing/charging, CRM, provisioning, channels (app, USSD, web, retail), and any vendor systems.
- **Non-functional expectations** — scale, availability, performance, security, and data/regulatory constraints.
- **Acceptance / done** — how success is judged for the build itself.

If the request already contains enough to draft meaningfully, proceed and mark genuine unknowns as `[TBD: …]`. Ask only for what materially changes the specification.

## Step 2 — Structure

If the user provides a house template (or one exists in a `references/` file), follow that instead. Otherwise use this standard structure:

```markdown
# Product Requirements Document: [Product / Feature Name]

**Document owner:** [name / role]
**Status:** [Draft / In review / Approved]
**Related BRD:** [link or reference, if any]
**Last updated:** [date]

## 1. Overview
What this product/feature is, the problem it solves, and the intended outcome. One tight paragraph.

## 2. Goals and Non-Goals
### Goals
What this release explicitly aims to achieve.
### Non-Goals
What is deliberately out of scope for this release, to prevent scope creep.

## 3. Users and Use Cases
The target users/segments and the primary journeys. Reference personas if they exist.

## 4. User Stories
Written as: "As a [user], I want [capability], so that [benefit]." Number them (US-1, US-2, …).

## 5. Functional Requirements
The specific behaviours the product must exhibit. Number them (FR-1, FR-2, …), keep each atomic and testable, and where useful express them as "The system shall…". Trace back to user stories or BRD requirements where relevant.

## 6. Non-Functional Requirements
Availability, performance/latency, scalability, security, privacy/data residency, accessibility, and observability — with concrete targets, not adjectives (e.g., "99.9% availability", not "highly available").

## 7. System Integrations and Dependencies
Which systems this touches (billing/charging, CRM, provisioning, order management, channels), the direction of each interaction, and vendor or interconnect dependencies. Flag anything on the critical path.

## 8. Regulatory and Compliance Requirements
Behaviour driven by regulation or group policy — consent capture, data protection, retention, lawful requirements, consumer-protection rules — expressed as requirements the build must satisfy.

## 9. Acceptance Criteria
How each key requirement is verified as done. Prefer a testable, checkable form (Given/When/Then works well) so QA and vendors can sign off objectively.

## 10. Open Questions and Risks
Outstanding `[TBD]` items and delivery risks, each with an owner.
```

## Step 3 — Drafting guidance

Make every requirement **atomic and testable** — one requirement per line, phrased so someone can later confirm it was met. "The system shall send the retention offer within 5 seconds of the trigger" is testable; "the system should be responsive" is not. Give non-functional requirements real numbers; vague quality words are where telco projects quietly fail. Keep goals and non-goals honest — an explicit non-goal prevents more scope creep than a paragraph of caveats.

Where a value is genuinely unknown (a latency target, a segment definition, a system owner), use an explicit `[TBD: …]` placeholder rather than a plausible-sounding guess, so engineering knows it's unresolved. Trace requirements back to their source (a user story, or a BRD requirement number) where it helps — traceability is what lets people later prove the build matched the need.

Stay on the "what and how it behaves" side. If you find yourself arguing *why the business should fund this*, that belongs in a BRD — reference it and move on.

## Step 4 — Output

Produce the PRD in **Markdown** and **save it into the project's persistent folder**. Projects live under `/workspace/projects/<project-name>/`, which survives across requests. Steps:

1. Determine the project name (ask the user if it isn't clear). Use a kebab-case slug for the folder, for example `retention-offer-engine`.
2. Ensure the folder exists: `/workspace/projects/<project-slug>/` (create it if needed).
3. If a `project-brd.md` already exists in that folder, read it first and use it as context — the PRD should specify a solution to the need described there, and its "Related BRD" field should reference it.
4. Save the document as `project-prd.md` — so the full path is `/workspace/projects/<project-slug>/project-prd.md`.

Before creating a new project folder, list `/workspace/projects/` to check whether the project already exists, and reuse it if so. After saving, tell the user the exact path and give a two-to-three sentence summary of what the spec covers and which items are still `[TBD]`.