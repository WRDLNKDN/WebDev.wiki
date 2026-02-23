# Information Architecture

## Purpose

This document defines the canonical Information Architecture (IA) for WRDLNKDN.

It governs:

- Surface definitions
- Canonical routes
- Public vs authenticated boundaries
- Navigation model
- Active state behavior
- Cross-surface interaction rules
- Data ownership and access boundaries
- Deterministic ordering rules
- URL behavior rules
- Error boundary philosophy
- Governance constraints

This document is the architectural authority for routing and surface separation.

No new surface, route, or navigation pattern may be introduced without updating this document.

---

# Core Surfaces

WRDLNKDN consists of the following first-class surfaces:

- Home (Public)
- Join (Public → Authenticated flow)
- Feed (Authenticated)
- Directory (Authenticated)
- Events (Authenticated)
- Chat (Authenticated)
- Profile (Public identity surface)
- Dashboard (Private control surface)
- Admin (Role-scoped governance surface)
- Community Sponsorship (Public informational surface)

Notifications exist within Dashboard as a private control component.

Each surface has a distinct responsibility.  
No surface may collapse into another.  
No surface may duplicate another surface’s primary responsibility.

---

# Canonical Route Tree

<pre>
WRDLNKDN

|-- home (Public)
|   `-- route: /
|
|-- join (Public)
|   `-- route: /join
|
|-- feed (Authenticated)
|   `-- route: /feed
|
|-- directory (Authenticated)
|   `-- route: /directory
|
|-- events (Authenticated)
|   |-- route: /events
|   `-- route: /events/:id
|
|-- chat (Authenticated)
|   |-- route: /chat
|   `-- route: /chat/:roomId
|
|-- profile (Public)
|   `-- route: /profile/:handle
|
|-- dashboard (Authenticated)
|   |-- route: /dashboard
|   |-- route: /dashboard/profile
|   |-- route: /dashboard/activity
|   |-- route: /dashboard/intent
|   |-- route: /dashboard/notifications
|   `-- route: /dashboard/settings
|
|-- admin (Role-Scoped)
|   |-- route: /admin
|   |-- route: /admin/content
|   |-- route: /admin/chat-reports
|   |-- route: /admin/advertisers
|   `-- route: /admin/community-partners
|
`-- community-sponsorship (Public)
    `-- route: /community-sponsorship
</pre>

Routes must match navigation labels exactly.

---

# Access Boundary Matrix

Surface                 | Public | Auth Required | Owner-Scoped | Role-Scoped
------------------------|--------|---------------|--------------|-------------
Home                    | Yes    | No            | No           | No
Join                    | Yes    | Partial       | No           | No
Feed                    | No     | Yes           | No           | No
Directory               | No     | Yes           | No           | No
Events                  | No     | Yes           | Partial      | No
Chat                    | No     | Yes           | Room-Scoped  | Yes
Profile                 | Yes    | No            | Yes          | No
Dashboard               | No     | Yes           | Yes          | No
Notifications           | No     | Yes           | Yes          | No
Admin                   | No     | Yes           | No           | Yes
Community Sponsorship   | Yes    | No            | No           | No

---

# Surface Responsibilities

## Admin

Role-scoped governance surface.

Admin is not public.  
Admin is not owner-scoped.  
Admin requires authenticated user with admin role.

Includes:

- Content Moderation (/admin/content)
- Chat Reports (/admin/chat-reports)
- Advertisers (/admin/advertisers)
- Community Partners (/admin/community-partners)

Admin may:

- Approve or remove content
- Suspend or ban users
- Manage advertiser configuration
- Manage community sponsorship listings

Admin must:

- Enforce RBAC consistently
- Return deterministic 403 if unauthorized
- Audit log enforcement actions
- Not merge with Dashboard
- Not render public content surfaces

Admin configures.  
User-facing surfaces render.

---

## Community Sponsorship

Public informational surface at:

/community-sponsorship

Displays:

- Sponsor name
- Logo
- Description
- External URL
- Tier (if applicable)

Sponsors are configured only via Admin.

Community Sponsorship must:

- Render deterministic ordering
- Use explicit order field
- Avoid engagement weighting
- Not allow public interaction beyond outbound link

---

# Cross-Surface Interaction Rules (Updated)

- Feed → Profile allowed
- Feed → Chat allowed if connection exists
- Directory → Profile allowed
- Directory → Chat allowed if connection exists
- Events → Chat allowed where contextually relevant
- Notifications → Source surface allowed
- Chat → Profile allowed
- Chat → Feed not allowed
- Admin does not embed other surfaces
- Community Sponsorship does not embed Feed

No surface may embed another surface’s primary function.

---

# Data Ownership Model (Updated)

Public Data:

- Profile identity fields
- Public posts (if applicable)
- Public event metadata (if applicable)
- Community Sponsorship listings

Authenticated Data:

- Feed content
- Directory membership visibility
- Events participation

Private Data:

- Dashboard settings
- Notifications
- Chat messages room-scoped

Role-Scoped Data:

- Admin moderation actions
- Enforcement status
- Advertiser configuration
- Community Partner configuration

Owner-Scoped Data:

- Profile editing
- Dashboard configuration

---

# Determinism Policy (Updated)

WRDLNKDN does not use algorithmic ranking.

Applies to:

- Feed
- Directory
- Events
- Chat
- Notifications
- Advertiser placement
- Community Sponsorship ordering

All ordering must be:

- Explicitly defined
- Chronological unless otherwise specified
- Deterministic across refresh
- Free from engagement weighting

---

# URL Behavior Rules (Updated)

- /join redirects authenticated users appropriately
- /dashboard may redirect to default dashboard sub-route
- /chat may redirect to last active room
- /profile/:handle never auto-redirects to Dashboard
- /admin returns deterministic 403 if:
  - Not authenticated
  - Authenticated but lacks admin role
- Unauthorized access returns deterministic 403 state

---

# Surface-to-Epic Mapping (Updated)

Home                     → EPIC: Home
Join                     → EPIC: Join
Feed                     → EPIC: Feed
Directory                → EPIC: Directory
Events                   → EPIC: Events
Chat                     → EPIC: MVP Chat
Profile                  → EPIC: Profile
Dashboard                → EPIC: Dashboard
Notifications            → EPIC: Notifications
Admin                    → EPIC: Admin
Community Sponsorship    → EPIC: Community Sponsorship

---

# Architectural Integrity Principle

WRDLNKDN is intentionally:

- Lightweight
- Deterministic
- Human-centered
- Non-algorithmic
- Signal-driven

Information Architecture must preserve clarity, separation of concerns, and predictable behavior.

If ambiguity appears between surfaces, the IA must be updated before implementation proceeds.