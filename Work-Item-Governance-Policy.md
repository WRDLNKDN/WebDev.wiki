# Work Item Governance Policy

## Purpose

GitHub supports three native issue types:

- Feature
- Bug
- Task

WRDLNKDN uses additional internal concepts such as Epics, NFRs, UXUE, IA, Spikes, Refactor, Infrastructure, Documentation, and QA.

This document defines how internal concepts map to GitHub’s native issue types and how work is governed across repositories.

This policy ensures:

- Consistent classification
- Clear title prefix usage
- Clean filtering and reporting
- Scalable backlog structure
- Contributor onboarding clarity

This policy applies to all contributors.

---

# Core Classification Principle

Classify work based on the nature of the change.

Ask:

1. Does this change what the system does?
2. Does this change how users navigate or understand the system?
3. Does this improve system quality or structure?
4. Or is something broken?

Use the mapping table below to determine the correct GitHub type and required title prefix.

---

# Canonical Mapping Table

| Internal Concept | What It Represents | GitHub Type | Required Title Prefix | Example |
|------------------|-------------------|-------------|----------------------|---------|
| Functional Feature | New or changed system behavior | Feature | FEAT: | FEAT: Create Guild Directory Filter Panel |
| UXUE | User experience or interaction improvement | Feature | UXUE: | UXUE: Rename Edit Signal to Edit Profile |
| IA | Structural navigation or route changes | Feature | IA: | IA: Add Directory as Canonical Surface |
| Bug | Behavior does not match intended design | Bug | BUG: | BUG: Profile Save Fails on Mobile |
| NFR | System quality attribute improvement | Task | NFR: | NFR: Enforce 6MB Attachment Limit |
| Epic | Container for related work | Task | EPIC: | EPIC: MVP Chat |
| Spike | Time-boxed research or investigation | Task | SPIKE: | SPIKE: Evaluate Supabase RLS Strategy |
| Refactor | Internal cleanup without behavior change | Task | REFACTOR: | REFACTOR: Normalize Avatar Service Layer |
| Infrastructure | Deployment, CI/CD, hosting, environments | Task | INFRA: | INFRA: Configure Vercel Production Environment |
| Documentation | Governance, wiki, contributor docs | Task | DOCS: | DOCS: Update Legal Footer Links |
| QA | Structured test validation work | Task | QA: | QA: Join Flow Baseline |

---

# Type Definitions

## Feature

Use Feature when work delivers new or modified system behavior OR changes how users navigate or experience the system.

Includes:

- New user capabilities
- Business logic changes
- API additions
- UX improvements
- Copy changes affecting interaction
- Information Architecture updates
- Route changes
- Navigation changes

If a user can do something new, differently, or more clearly because of this issue, it is a Feature.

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
- Redirect loops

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
- QA validation work

---

# Internal Concept Rules

## Epic

Epics are containers for related issues.

GitHub does not have a native Epic type.

Mapping:
- Type: Task
- Title Prefix: EPIC:

Rules:
- Epics must link to all child issues.
- Epics do not contain implementation details.
- Epics are not sized.
- Epics remain open until all child issues are complete.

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

UXUE issues improve user interaction, clarity, and consistency.

Mapping:
- Type: Feature
- Title Prefix: UXUE:

UXUE changes user experience and is therefore classified as Feature.

---

## IA (Information Architecture)

IA issues define or modify:

- Canonical routes
- Surface naming
- Navigation structure
- Public vs authenticated boundaries
- Mental model clarity

Mapping:
- Type: Feature
- Title Prefix: IA:

If navigation structure or route architecture changes, it is IA.

Canonical IA definitions live in the separate "Canonical Information Architecture" document.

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

## QA

QA issues define structured validation of implemented behavior.

Mapping:
- Type: Task
- Title Prefix: QA:

QA issues do not introduce functionality.  
They verify correctness against specification.

---

# Decision Guide

If the work:

Adds new capability → Feature  
Changes navigation or routes → Feature with IA prefix  
Improves user interaction → Feature with UXUE prefix  
Improves system quality → Task with NFR prefix  
Fixes broken behavior → Bug  
Groups related work → Task with EPIC prefix  
Investigates feasibility → Task with SPIKE prefix  
Improves internal code only → Task with REFACTOR prefix  
Updates hosting or deployment → Task with INFRA prefix  
Updates governance or wiki → Task with DOCS prefix  
Validates behavior → Task with QA prefix  

---

# Story Point Sizing Model

Effort estimation follows a modified Fibonacci scale.

1 point = 2 hours of focused engineering time.

Sizes:

XS = 1 point = 2 hours  
S  = 3 points = 6 hours  
M  = 8 points = 16 hours  
L  = 21 points = 42 hours  
XL = 32 points = 64 hours  

Rules:

- If work exceeds 32 points, it must be broken down.
- Epics are not sized.
- Spikes are sized but must remain time-boxed.
- Size reflects engineering effort and system impact, not urgency.
- Epics must not carry story points used for velocity tracking.
- Only implementable work items are sized.

Full sizing definitions live in the separate "Story Point Sizing Model" document.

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
   - IA
   - SPIKE
   - REFACTOR
   - INFRA
   - DOCS
   - QA

3. Do not invent new GitHub types.

4. Do not duplicate prefix meaning inside the Type field.

5. If classification is unclear:
   - Default to Feature for behavior
   - Default to Task for quality or structure
   - Default to Bug for defects

---

# Related Governance Documents

- Canonical Information Architecture
- Story Point Sizing Model

Operational clarity is part of platform integrity.
