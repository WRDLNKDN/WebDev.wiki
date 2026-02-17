# Work Item Type Mapping Policy

## Purpose

GitHub supports three native issue types:

- Feature
- Bug
- Task

WRDLNKDN uses additional internal concepts such as Epics, NFRs, UXUE, Spikes, and Infrastructure work.

This document defines how those internal concepts map into GitHub’s available types to ensure consistency, clarity, scalability, and clean reporting across all repositories.

This policy applies to all contributors.

---

# Core Classification Principle

Classify work based on the nature of the change.

Ask:

1. Does this change what the system does?
2. Or does this change how well the system does it?
3. Or is something broken?

Use the mapping table below to determine the correct GitHub type and title prefix.

---

# Canonical Mapping Table

| Internal Concept | What It Represents | GitHub Type | Required Title Prefix | Example |
|------------------|-------------------|-------------|----------------------|---------|
| Functional Feature | New or changed system behavior | Feature | None (optional FEAT:) | Create Guild Directory Filter Panel |
| UXUE | User experience or interaction improvement | Feature | UXUE: | UXUE: Rename Edit Signal to Edit Profile |
| Bug | Behavior does not match intended design | Bug | BUG: | BUG: Profile Save Fails on Mobile |
| NFR | System quality attribute improvement | Task | NFR: | NFR: Enforce 6MB Attachment Limit |
| Epic | Container for related work | Task | EPIC: | EPIC: MVP Chat |
| Spike | Time-boxed research or investigation | Task | SPIKE: | SPIKE: Evaluate Supabase RLS Strategy |
| Refactor | Internal cleanup without behavior change | Task | REFACTOR: | REFACTOR: Normalize Avatar Service Layer |
| Infrastructure | Deployment, CI/CD, hosting, environments | Task | INFRA: | INFRA: Configure Vercel Production Environment |
| Documentation | Governance, wiki, contributor docs | Task | DOCS: | DOCS: Update Legal Footer Links |

---

# Type Definitions

## Feature

Use Feature when the work delivers new or modified system behavior.

Includes:

- New user capabilities
- Business logic changes
- API additions
- UX improvements
- Copy changes that affect user interaction
- Information architecture updates

If a user can do something new or differently because of this issue, it is a Feature.

---

## Bug

Use Bug when behavior does not match intended design or specification.

Includes:

- Runtime errors
- Broken flows
- Incorrect logic
- Rendering defects
- Authentication failures
- Data corruption

A Bug restores intended behavior. It does not introduce new behavior.

---

## Task

Use Task for work that does not directly introduce new user-facing functionality.

This includes:

- Non-Functional Requirements
- Epics
- Spikes
- Refactors
- Infrastructure work
- Governance updates
- Documentation updates

---

# Internal Concept Rules

## Epic

Epics are containers for related issues.

GitHub does not have a native Epic type.

Mapping:
- Type: Task
- Title Prefix: EPIC:

Epics must link to all child issues.

Epics do not contain implementation details. Those belong in child issues.

---

## NFR (Non-Functional Requirement)

NFRs define system quality attributes such as:

- Performance
- Security
- Accessibility
- Scalability
- Observability
- Logging
- Compliance
- Rate limiting
- Data retention

Mapping:
- Type: Task
- Title Prefix: NFR:

NFRs improve how well the system operates.

---

## UXUE (User Experience / User Engineering)

UXUE issues improve user experience without introducing new core business functionality.

Examples:

- Wording changes
- Layout refinements
- Modal renaming
- Flow simplification
- UI consistency updates

Mapping:
- Type: Feature
- Title Prefix: UXUE:

UXUE changes user interaction, so it is classified as Feature.

---

## Spike

Spikes are time-boxed research or evaluation efforts.

Mapping:
- Type: Task
- Title Prefix: SPIKE:

A Spike must define:

- The question being investigated
- The expected outcome
- The time boundary

Spikes do not deliver production behavior.

---

## Refactor

Refactors improve internal structure without changing behavior.

Mapping:
- Type: Task
- Title Prefix: REFACTOR:

If behavior changes, it is not a refactor.

---

## Infrastructure

Infrastructure issues relate to hosting, CI/CD, deployment, environment configuration, or operational setup.

Mapping:
- Type: Task
- Title Prefix: INFRA:

---

## Documentation

Documentation issues update governance, policies, wiki content, or contributor instructions.

Mapping:
- Type: Task
- Title Prefix: DOCS:

---

# Decision Guide

If the work:

Adds new capability → Feature

Improves system quality → Task with NFR prefix

Fixes broken behavior → Bug

Groups related work → Task with EPIC prefix

Investigates feasibility → Task with SPIKE prefix

Improves layout or wording → Feature with UXUE prefix

Cleans up internal code only → Task with REFACTOR prefix

---

# Governance Rules

1. The GitHub Type field must contain only:
   - Feature
   - Bug
   - Task

2. Title prefixes are mandatory for:
   - EPIC
   - NFR
   - UXUE
   - SPIKE
   - REFACTOR
   - INFRA
   - DOCS

3. Do not invent new GitHub types.

4. Do not duplicate prefix meaning inside the Type field.

5. If classification is unclear, default to:
   - Feature for behavior
   - Task for quality or structure
   - Bug for defects

---

# Why This Matters

Consistent classification:

- Enables clean filtering and reporting
- Prevents taxonomy sprawl
- Improves contributor onboarding
- Supports long-term architectural governance
- Keeps WRDLNKDN scalable

Operational clarity is part of platform integrity.
