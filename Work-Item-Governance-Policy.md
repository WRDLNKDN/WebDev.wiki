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

Mapping:  
- Type: Task  
- Title Prefix: EPIC:  

Rules:  
- Epics must link to all child issues  
- Epics do not contain implementation details  
- Epics are not sized  
- Epics remain open until all child issues are complete  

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

---

## UXUE (User Experience / User Engineering)

UXUE issues improve user interaction, clarity, and consistency.

Mapping:  
- Type: Feature  
- Title Prefix: UXUE:  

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

---

## Spike

Spikes are time-boxed research or evaluation efforts.

Mapping:  
- Type: Task  
- Title Prefix: SPIKE:  

Rules:  
- Must define question, expected outcome, and time boundary  

---

## Refactor

Refactors improve internal structure without changing behavior.

Mapping:  
- Type: Task  
- Title Prefix: REFACTOR:  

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

---

# Decision Guide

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

# Sizing Model

Sizing is predefined and should be selected, not estimated.

Mapping:

- XS = 1 point (1 hour)  
- S = 2 points (2 hours)  
- M = 3 points (3 hours)  
- L = 5 points (5 hours)  
- XL = 8 points (8 hours)  

Rules:

- Select the closest size based on effort  
- Epics are not sized  
- Spikes must remain time-boxed  
- Only implementable work is sized  

---

# Work Item Configuration Rules

## Parent

- Always assign a Parent (Epic)  
- Determine Parent by:
  - Identifying the surface name  
  - Searching GitHub for that surface  
  - Selecting the Epic that matches that surface  

---

## Assignee

- Set Assignee if known  
- If unknown, leave unassigned  

---

## Status

- Set Status = Ready when the issue is fully defined and ready for development  

---

## Title Prefix Rules

- Prefixes are mandatory  
- Multiple prefixes are allowed when appropriate  

Examples:  
- SPIKE: FEATURE: Evaluate Repost Strategy  
- UXUE: BUG: Fix Comment Overflow  

---

# Phase, Milestone, Label, and Priority Model

## Phases

- Phase 1 = Beta  
- Phase 2 = MVP  
- Phase Future = any work beyond MVP  

Phases are transient planning constructs and may shift as priorities evolve.

---

## Demo Labeling

- Any work needed for an upcoming demo should be labeled:  
  **demo**

This label is transient and should be used to reflect near-term presentation or demo needs.

---

## Priority Interpretation

Priority must be read **within the context of Milestones first, then Labels, and Priority last**.

Priority does not stand alone and should not be interpreted globally without its milestone and label context.

Order of interpretation:

1. Milestone  
2. Labels  
3. Priority  

Examples:

- **Phase 1 + label demo + Priority 0**  
  means Beta work that is demo-related, but should be completed **after the immediate demo musts**

- **Phase 2 + no demo label + Priority 0**  
  means MVP work with lower sequencing priority within that milestone/label context

- **Phase Future + Priority 0**  
  does not outrank Phase 1 or Phase 2 work simply because it has a 0 priority

Priority is relative within the planning bucket it belongs to.

---

# Governance Rules

1. The GitHub Type field must contain only:  
   - Feature  
   - Bug  
   - Task  

2. Title prefixes are required and must follow canonical definitions  

3. Multiple prefixes may be used when needed  

4. Do not invent new GitHub types  

5. Do not duplicate prefix meaning inside the Type field  

6. If classification is unclear:  
   - Default to Feature for behavior  
   - Default to Task for quality or structure  
   - Default to Bug for defects  

---

# Related Governance Documents

- Canonical Information Architecture  
- Story Point Sizing Model  

Operational clarity is part of platform integrity.