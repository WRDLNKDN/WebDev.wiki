# Access and Visibility Model

This page defines how access, visibility, and authority are structured across
WRDLNKDN systems and platforms.

Its purpose is to clarify:
- What is public vs restricted
- Who can see or modify what
- Which systems are sources of truth
- How access is granted and revoked

This page describes **structure and intent**, not procedural steps.

---

## Guiding Principles

WRDLNKDN follows these access principles:

- Default to transparency where safe and appropriate
- Separate visibility from authority
- Limit write access to protect integrity
- Maintain clear sources of truth
- Avoid duplicating records across systems

Not everyone needs access to everything.

---

## Public vs Restricted Overview

| Area | Visibility | Write Access | Notes |
|----|----|----|----|
| Website (wrdlnkdn.com) | Public | Restricted | Public-facing information only |
| GitHub repositories | Public | Restricted | Primary system of record |
| GitHub wikis | Public | Restricted | Context, governance, documentation |
| Legal and Agreements wiki | Public | Restricted | Authoritative legal notices |
| Google Drive | Restricted | Restricted | Working files and records |
| Discord | Restricted | Restricted | Coordination and discussion |

---

## GitHub (Primary System of Record)

GitHub is the authoritative system for:
- Source code
- Issues and planning
- Governance documentation
- Approved assets
- Public-facing documentation

### Visibility
- Repositories and wikis are public by default
- Issues and discussions are publicly visible unless otherwise noted

### Write Access
- Limited to approved contributors
- Governed by repository permissions
- Pull requests are required for changes to protected branches

---

## GitHub Projects

GitHub Projects are used for planning and workflow visibility.

### Visibility
- Publicly visible to support transparency

### Write Access
- Limited to contributors with project permissions
- Status changes may be automated via workflows

---

## Legal, Policies, and Agreements

All legal notices, agreements, and policies live in a **separate repository and
wiki**.

### Visibility
- Publicly accessible
- No authentication required

### Write Access
- Restricted to project operator
- Changes are intentional and versioned

Canonical entry point:  
https://github.com/WRDLNKDN/Agreements/wiki/Legal

---

## Google Drive (Working Materials)

Google Drive is used for:
- Draft assets
- Working documents
- Committee materials
- Receipts and records
- Signed agreements

### Visibility
- Restricted by invitation
- Not publicly indexed

### Write Access
- Granted based on role and need
- Temporary access may be used for specific tasks

Google Drive is **not** a publishing surface.

---

## Discord (Coordination)

Discord is used for:
- Discussion
- Questions
- Informal coordination

### Visibility
- Invite-only
- Content is not considered authoritative

### Write Access
- Governed by Discord roles
- Moderation applied as needed

Discord is **not** a system of record.

---

## Website (wrdlnkdn.com)

The website serves as the public-facing entry point.

### Visibility
- Fully public

### Write Access
- Restricted to authorized maintainers
- Content reflects approved and published material only

The website links to authoritative sources but does not replace them.

---

## Access Requests and Changes

Access is granted intentionally and may be:
- Role-based
- Time-limited
- Revoked when no longer required

Requests for access should be made through established project channels.

---

## What This Page Is Not

This page does not:
- Grant access
- Describe onboarding steps
- Override repository permissions
- Replace contributor agreements
- Document enforcement procedures

Those topics are defined elsewhere and linked from Resources.

---

## Why This Page Exists

This model exists to:
- Reduce confusion
- Prevent accidental exposure
- Protect project integrity
- Set clear expectations
- Scale participation safely

As WRDLNKDN evolves, this model may be updated to reflect new systems or needs.
