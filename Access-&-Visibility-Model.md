This page explains how visibility, permissions, and paid seats work in the WRDLNKDN GitHub organization.  
These rules are intentional. They balance openness, contributor enablement, security, cost control, and governance as the project scales.

**Important context:**  
The **WebDev repository is public and currently hosts the main wiki content and the primary project backlog**.  
As a result, **anyone on the internet can view the backlog and wiki content**, even without a GitHub account.

This page is the **source of truth** for questions like:
- “Why can I see the backlog but not add items?”
- “Why can I read the wiki but not edit it?”
- “Why am I an outside collaborator?”
- “Why do some people need paid seats?”

---

## TL;DR

- The **WebDev repo is public**, so the wiki and backlog are publicly visible.
- Public visibility does **not** grant edit or write access.
- **Outside collaborators** can add backlog items with the right repo permissions.
- **Paid seats (org members)** are for governance, planning, and cross-repo context.
- Visibility and permission are intentionally separate.
- Promotion to a seat happens when someone needs **decision-making context**, not just tasks.

---

## Public Repository Visibility (WebDev)

Because the **WebDev repository is public**, anyone can see:

- Repository code
- The **WebDev repo wiki** (which currently hosts the main project wiki content)
- The **repository-level Project board** (the backlog)
- Issues and pull requests

This includes:
- Anonymous visitors
- Logged-in GitHub users
- Outside collaborators
- Org members

Public means **readable**, not editable.

---

## Who Can ADD Backlog Items?

Backlog items are issues or Project board entries in the WebDev repository.

### 1. Anyone on the internet
- ✅ Can **view** the backlog
- ❌ Cannot create issues
- ❌ Cannot add or move backlog items

### 2. Logged-in GitHub users (no repo access)
- Same as anonymous users
- View-only access

### 3. Outside Collaborators (repo-scoped access)
Outside collaborators are granted access **to the WebDev repository only**.

Depending on permission level:
- **Read**: view only
- **Triage**:
  - Create issues
  - Add labels
  - Add and move Project items
- **Write or higher**:
  - Full execution access

Outside collaborators:
- Do **not** consume paid seats
- Cannot see:
  - Org wiki
  - Org-level Projects
  - Other repositories
  - Teams or org governance

This is the **minimum role required** to add backlog items.

---

## Paid Seats (Org Members)

Org members consume paid seats and are added intentionally.

They can:
- See the **org wiki**
- See **org-level Projects** (if used)
- Belong to teams
- Work across multiple repositories
- Participate in planning, prioritization, and governance

Seats are for **decision-making and continuity**, not basic contribution.

---

## Repo-Level vs Org-Level Projects

### Repo-Level Projects (current)
- Live in the WebDev repository
- Public because the repo is public
- Anyone can **see** the backlog
- Only collaborators with permissions can **modify** it

### Org-Level Projects (future option)
- Live at the organization level
- Private by default
- Visible only to org members
- Used for internal planning and governance

---

## Purpose of Outside Collaborators

Outside collaborators exist to:
- Allow real contribution without org-wide visibility
- Limit governance and security blast radius
- Control costs
- Support open-source and community participation

They are ideal for scoped execution work.

They are **not** junior org members.

---

## Promotion to a Paid Seat

Promotion from outside collaborator to org member happens when someone needs:
- Governance or roadmap context
- Cross-repo visibility
- Planning or prioritization authority
- Ongoing ownership responsibilities

This is a governance decision, not a reward.

---

## Summary

- The WebDev wiki and backlog are **publicly visible**
- Anyone can **see** the backlog
- Only collaborators can **change** it
- Outside collaborators = scoped execution
- Paid seats = governance and continuity

This model keeps WRDLNKDN open, intentional, and scalable.
