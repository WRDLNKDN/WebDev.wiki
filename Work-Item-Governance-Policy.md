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

---

# Canonical Mapping Table

| Internal Concept | What It Represents | GitHub Type | Required Title Prefix | Example |
|------------------|-------------------|-------------|----------------------|---------|
| Bug | Behavior does not match intended design | Bug | BUG: | BUG: Profile Save Fails on Mobile |
| Documentation | Governance, wiki, contributor docs | Task | DOCS: | DOCS: Update Legal Footer Links |
| Epic | Container for related work | Task | EPIC: | EPIC: MVP Chat |
| Functional Feature | New or changed system behavior | Feature | FEAT: | FEAT: Create Guild Directory Filter Panel |
| IA | Structural navigation or route changes | Feature | IA: | IA: Add Directory as Canonical Surface |
| Infrastructure | Deployment, CI/CD, hosting, environments | Task | INFRA: | INFRA: Configure Vercel Production Environment |
| NFR | System quality attribute improvement | Task | NFR: | NFR: Enforce 6MB Attachment Limit |
| QA | Structured test validation work | Task | QA: | QA: Join Flow Baseline |
| Refactor | Internal cleanup without behavior change | Task | REFACTOR: | REFACTOR: Normalize Avatar Service Layer |
| Security | Work requiring security review, hardening, or risk mitigation | Task | SECURITY: | SECURITY: FEAT: Add Auth Rate Limiting |
| Spike | Time-boxed research or investigation | Task | SPIKE: | SPIKE: Evaluate Supabase RLS Strategy |
| UXUE | User experience or interaction improvement | Feature | UXUE: | UXUE: Rename Edit Signal to Edit Profile |
---

# Type Definitions

## Feature

Use Feature when work delivers new or modified system behavior OR changes how users navigate or experience the system.

---

## Bug

Use Bug when behavior does not match intended design or specification.

---

## Task

Use Task for work that does not directly introduce new user-facing functionality.

---

# Sizing Model

Sizing is predefined and should be selected, not estimated.

- XS = 1 point (1 hour)  
- S = 2 points (2 hours)  
- M = 3 points (3 hours)  
- L = 5 points (5 hours)  
- XL = 8 points (8 hours)  

---

# Work Item Configuration Rules

## Parent

- Always assign a Parent (Epic)  
- Determine Parent by:
  - Identifying the surface name (e.g., Profile, Chat, Feed, Directory)  
  - Searching GitHub for that surface  
  - Selecting the Epic that matches that surface  

---

## Assignee

- Set Assignee if known  
- If unknown, leave unassigned  

---

## Status

Status must follow these definitions:

- Backlog = not ready for development  
- Ready = ready to be picked up by the respective team  
- In Progress = actively being worked by the respective team  
- In Review = ready for review and assigned back to the opener  
- Done = completed and will automatically be Closed once review is finalized  

### Review Flow Behavior

Once an item is set to **In Review** and reassigned:

- The reviewing team member may:
  - Move the item directly to **Done** (skipping additional review states), OR  
  - Move the item back to **Ready** and reassign it to the original team for rework  

- The reviewer may move the item through any valid status transitions as needed, except re-entering Review  

---

## Title Prefix Rules

- Prefixes are mandatory  
- Multiple prefixes are allowed and stackable  

Examples:  
- SPIKE: FEATURE: Evaluate Repost Strategy  
- UXUE: BUG: Fix Comment Overflow  

### Security Prefix

- SECURITY: is a prefix (not a label)  
- Must be used for any work item requiring special security review  
- Can be combined with other prefixes  

Examples:  
- SECURITY: FEAT: Add Auth Rate Limiting  
- SECURITY: BUG: Fix Token Exposure  

---

# Phase, Milestone, Label, and Priority Model

## Phases

- Phase 1 = Beta  
- Phase 2 = MVP  
- Phase Future = any work beyond MVP  

---

## Labels (Strict Enforcement)

The following are the ONLY allowed labels:

- Demo  
- Pri:Must  
- Pri:Should  
- Pri:Could  

No additional labels should be created or used.

---

## Demo Labeling

- Any work required for an upcoming demo must be labeled: Demo  

---

## Priority Interpretation

Priority must always be interpreted within context:

Order of interpretation:

1. Milestone (Phase)
2. Demo label
3. Priority label
4. Priority number

Priority does not stand alone.

Examples:

- Phase 1 + Demo + Pri:Must + Priority 0  
  = first work to do for the Beta demo within that milestone context

- Phase 1 + Demo + Pri:Should + Priority 0  
  = should-have Beta demo work, sequenced after Demo Must items

- Phase 1 + Demo + Pri:Could + Priority 0  
  = could-have Beta demo work, sequenced after Demo Must and Demo Should items

- Phase 2 + Pri:Must + Priority 0  
  = first must-have MVP work within that milestone context

- Phase Future + Pri:Could + Priority 0  
  = highest-priority could item within Future, but still lower than active milestone work

Interpretation rule:

- Milestone sets the planning bucket
- Demo label indicates upcoming demo relevance
- Priority label sets importance within that bucket:
  - Pri:Must
  - Pri:Should
  - Pri:Could
- Priority number orders items within the same milestone + demo/label grouping

This means Priority 0 is not globally highest or lowest on its own. It is read only within its milestone and label context.

---

# Governance Rules

1. GitHub Type must contain only one native type:
   - Feature  
   - Bug  
   - Task  

2. Title prefixes must follow the canonical mapping  

3. Multiple prefixes may be used when appropriate  

4. Do not invent new GitHub types  

5. Do not use labels outside the approved set  

6. Parent must always be assigned using the surface → Epic mapping approach  

7. Set Assignee if known  

8. Set Status according to defined lifecycle rules  

9. Epics are not sized; all implementable work must use the standard size field  

10. Priority must be interpreted within milestone and label context  

---

# Related Governance Documents

- Canonical Information Architecture  
  https://github.com/WRDLNKDN/WebDev/wiki/Information-Architecture  

Operational clarity is part of platform integrity.