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
- Multiple prefixes are allowed  

Examples:  
- SPIKE: FEATURE: Evaluate Repost Strategy  
- UXUE: BUG: Fix Comment Overflow  

### Security Prefix

- Use prefix: **SECURITY:** for any work item requiring special security review  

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

The following are the **ONLY allowed labels**:

- Demo  
- Pri:Must  
- Pri:Should  
- Pri:Could  

No additional labels should be created or used.

---

## Demo Labeling

- Any work needed for an upcoming demo should be labeled: **Demo**  
- This label is transient  

---

## Priority Interpretation

Priority must be read **within the context of Milestones first, then Labels, and Priority last**.

Order of interpretation:

1. Milestone  
2. Labels  
3. Priority  

Examples:

- Phase 1 + Demo + Priority 0  
  = Beta demo-related work, completed after demo musts  

- Phase 2 + Pri:Must  
  = MVP must-have work  

- Phase Future + Pri:Could  
  = Future optional work  

Priority is always relative to its milestone and label context.

---

# Governance Rules

1. GitHub Type must be:
   - Feature  
   - Bug  
   - Task  

2. Title prefixes are required  

3. Multiple prefixes allowed  

4. Do not invent new GitHub types  

5. Do not use labels outside the approved set  

6. If classification is unclear:  
   - Feature = behavior  
   - Task = structure/quality  
   - Bug = defect  

---

# Related Governance Documents

- Canonical Information Architecture  https://github.com/WRDLNKDN/WebDev/wiki/Information-Architecture

Operational clarity is part of platform integrity.