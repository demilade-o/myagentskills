---
name: create-brd
description: Draft a Business Requirements Document (BRD) that captures the business problem, objectives, scope, stakeholders, and high-level requirements for an initiative — the upstream "why we should do this and what the business needs" document, before a solution is specified. Use this whenever the user asks for a BRD, a business requirements document, a business case, a scoping or initiation document, or wants to justify/propose an initiative to sponsors, finance, a steering committee, or group/HQ. Use this even when they just say "requirements doc" but are clearly talking about business needs and justification rather than a detailed product/feature spec. If the user instead wants the detailed specification of what to build and how it should behave (user stories, functional requirements, acceptance criteria), use the create-prd skill instead.
---

# Create a Business Requirements Document (BRD)

A BRD explains **why** an initiative should happen and **what the business needs** — the problem, the objectives, the scope, who is affected, and the high-level requirements and success criteria. It is the upstream document used to align stakeholders and justify investment, written **before** committing to a specific solution. Keeping it solution-agnostic is what makes it a BRD rather than a PRD: describe the need, not the build.

The context here is a **telco / mobile network operator (MNO) operating company**. Good BRDs in this setting account for regulatory obligations, alignment with group/HQ strategy and standards, commercial and revenue impact, and dependencies on network, IT, vendors, and interconnect partners. Weave these in where relevant rather than treating them as afterthoughts.

## Step 1 — Gather what you need before drafting

Do not invent business-critical facts. Before writing, check the request for the essential inputs below. If several are missing, ask a short, targeted batch of clarifying questions and wait for answers rather than guessing — a BRD built on invented objectives or scope is worse than no BRD, because people act on it.

Essential inputs to confirm:
- **The business problem or opportunity** — what's wrong or what's the opening, and why now.
- **Objectives and success criteria** — what outcomes define success, ideally measurable (revenue, cost, churn, ARPU, NPS, coverage, compliance).
- **Scope** — what's in, what's explicitly out, and any phasing.
- **Key stakeholders** — sponsor, business owner, affected functions, and whether group/HQ approval is involved.
- **Constraints** — budget envelope, timeline, regulatory requirements, and group standards or policies that apply.

If the user has already supplied enough to draft meaningfully, proceed directly and mark any genuinely unknown items as `[TBD: …]` rather than blocking on perfection. Ask only for what materially changes the document.

## Step 2 — Structure

If the user provides a house template (or one is available in a `references/` file), follow that structure instead. Otherwise use this standard structure:

```markdown
# Business Requirements Document: [Initiative Name]

**Document owner:** [name / role]
**Sponsor:** [name / role]
**Status:** [Draft / In review / Approved]
**Last updated:** [date]

## 1. Executive Summary
One paragraph: the problem, the proposed direction at a high level, and the expected business value. Written so a busy sponsor understands the ask without reading further.

## 2. Business Problem / Opportunity
The current situation, the pain or opportunity, and why it matters now. Quantify where possible.

## 3. Objectives and Success Criteria
The specific business outcomes this initiative must achieve, with measurable targets (e.g., "reduce prepaid churn by X%", "enable compliance with [regulation] by [date]").

## 4. Scope
### In scope
### Out of scope
### Assumptions and dependencies

## 5. Stakeholders
Table of stakeholders: name/role, function, interest, and approval authority. Note any group/HQ sign-off required.

## 6. Business Requirements
High-level requirements stated as business needs, not solutions. Number them (BR-1, BR-2, …) so they can be traced later into a PRD. Each should say what the business needs to be able to do and why — not how a system will deliver it.

## 7. Regulatory, Compliance and Risk Considerations
Applicable regulatory obligations (licensing, data protection, lawful intercept, consumer protection, spectrum), group policy alignment, and the main business risks with rough likelihood/impact.

## 8. Commercial and Financial Impact
Expected revenue, cost, or efficiency impact; high-level cost envelope; and the basis of the business case (even if indicative).

## 9. High-Level Timeline and Milestones
Indicative phases and key dates. Not a detailed project plan.

## 10. Open Questions
Anything still `[TBD]`, with who owns closing it.
```

## Step 3 — Drafting guidance

Write requirements as business needs, in the imperative or "the business needs to…" form, and keep each one testable — a requirement no one can later verify was met is not useful. Prefer plain, decision-ready language over jargon; this document travels to finance and executives, not only technical teams. Where a number matters (a target, a cost, a date) and you don't have it, use an explicit `[TBD: …]` placeholder so it's obviously an open item rather than a silent guess.

Stay solution-neutral. The moment you find yourself specifying screens, APIs, or system behaviour, you've drifted into PRD territory — pull back to the underlying need and note that the solution detail belongs in a PRD.

## Step 4 — Output

Produce the BRD in **Markdown** and **save it into the project's persistent folder**. Projects live under `/workspace/projects/<project-name>/`, which survives across requests. Steps:

1. Determine the project name (ask the user if it isn't clear). Use a kebab-case slug for the folder, for example `prepaid-churn-reduction`.
2. Ensure the folder exists: `/workspace/projects/<project-slug>/` (create it if needed).
3. Save the document there as `project-brd.md` — so the full path is `/workspace/projects/<project-slug>/project-brd.md`.

Before creating a new project folder, list `/workspace/projects/` to check whether the project already exists, and reuse it if so. After saving, tell the user the exact path and give a two-to-three sentence summary of what the document covers and which items are still `[TBD]`.

Because a PRD for the same initiative belongs in the same project folder, this layout lets a later PRD reference this BRD directly.