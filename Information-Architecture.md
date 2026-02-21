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
`-- dashboard (Authenticated)
    |-- route: /dashboard
    |-- route: /dashboard/profile
    |-- route: /dashboard/activity
    |-- route: /dashboard/intent
    |-- route: /dashboard/notifications
    `-- route: /dashboard/settings
</pre>

Routes must match navigation labels exactly.

---

# Access Boundary Matrix

Surface        | Public | Auth Required | Owner-Scoped | Role-Scoped
---------------|--------|---------------|--------------|-------------
Home           | Yes    | No            | No           | No
Join           | Yes    | Partial       | No           | No
Feed           | No     | Yes           | No           | No
Directory      | No     | Yes           | No           | No
Events         | No     | Yes           | Partial      | No
Chat           | No     | Yes           | Room-Scoped  | Yes
Profile        | Yes    | No            | Yes          | No
Dashboard      | No     | Yes           | Yes          | No
Notifications  | No     | Yes           | Yes          | No

---

# Surface Responsibilities

## Home

Public brand and intent surface.

- Mission
- Value proposition
- Clear Join entry

No authenticated data rendered.

---

## Join

Authentication and onboarding entry.

- OAuth selection
- Profile provisioning
- Partial profile reconciliation
- Deterministic post-auth routing

OAuth entry occurs only at /join.

Join must not render Feed, Directory, Events, Chat, or Dashboard content.

---

## Feed

Content stream surface.

- Posts
- Reactions
- Comments
- Deterministic chronological ordering

Feed is content-first.

Feed must not:

- Render member discovery
- Replace Directory
- Replace Chat
- Replace Events
- Use engagement-weighted ranking

---

## Directory

Member discovery surface.

- Searchable
- Filterable
- Deterministic sorting
- Click-through to /profile/:handle

Default sort must be explicitly defined at the data layer.

No engagement amplification permitted.

---

## Events

Scheduled interaction surface.

- Event listing
- Event detail
- RSVP functionality

Events must not merge into Feed or replace Chat.

---

## Chat

Real-time messaging surface.

- 1:1 messaging (Connections-only)
- Invite-only group chats (max 100 members)
- Chronological ordering only
- Membership-scoped visibility
- Role-based moderation
- No search in MVP
- No public room listing

Chat must:

- Be authenticated-only
- Be room-scoped
- Not be publicly discoverable
- Not use engagement ranking
- Not merge into Feed or Events

---

## Profile

Public identity surface.

- Display name
- Title
- Bio
- Links
- Portfolio
- Connections
- Status

Owner sees edit controls when authenticated.

Profile is identity-first and portfolio-driven.

Profile is not Dashboard.

---

## Dashboard

Private control surface.

Includes:

- Notifications
- Settings
- Intent
- Activity
- Account management

Dashboard is never public.

---

## Notifications

Private activity signals accessed via /dashboard/notifications.

- Reaction received
- Comment received
- Mention
- Event activity
- Chat activity

Notifications must:

- Be deterministic
- Be ordered by created timestamp descending
- Be in-app only
- Not be publicly visible
- Not use engagement ranking
- Not replace Feed

Unread indicators may appear in navigation but do not create a new surface.

---

# Cross-Surface Interaction Rules

- Feed → Profile allowed
- Feed → Chat allowed if connection exists
- Directory → Profile allowed
- Directory → Chat allowed if connection exists
- Events → Chat allowed where contextually relevant
- Notifications → Source surface allowed
- Chat → Profile allowed
- Chat → Feed not allowed

No surface may embed another surface’s primary function.

---

# Data Ownership Model

Public Data:

- Profile identity fields
- Public posts if applicable
- Public event metadata if applicable

Authenticated Data:

- Feed content
- Directory membership visibility
- Events participation

Private Data:

- Dashboard settings
- Notifications
- Chat messages room-scoped

Room-Scoped Data:

- Chat messages
- Room membership list

Owner-Scoped Data:

- Profile editing
- Dashboard configuration

---

# Determinism Policy

WRDLNKDN does not use algorithmic ranking.

All ordering must be:

- Explicitly defined
- Chronological unless otherwise specified
- Deterministic across refresh
- Free from engagement weighting

Applies to:

- Feed
- Directory
- Events
- Chat
- Notifications

---

# URL Behavior Rules

- /join redirects authenticated users appropriately
- /dashboard may redirect to a default dashboard sub-route
- /chat may redirect to the last active room
- /profile/:handle never auto-redirects to Dashboard
- Unauthorized access returns a deterministic 403 state

---

# Error Boundary Philosophy

403: Auth required or access denied
404: Resource not found
Deleted content renders a safe placeholder
Suspended users lose access immediately
Deleted accounts are anonymized but data integrity is preserved
No surface may expose raw database errors

---

# Governance Constraints

1. No surface duplication
2. OAuth entry occurs only at /join
3. Deterministic ordering must be enforced at the data layer
4. Chat is membership-scoped and not publicly discoverable
5. Notifications remain private under Dashboard
6. No engagement amplification permitted
7. No new surface may be introduced without IA update
8. Role-based enforcement must be consistent across all surfaces

---

# Surface-to-Epic Mapping

Home              → EPIC: Home
Join              → EPIC: Join
Feed              → EPIC: Feed
Directory         → EPIC: Directory
Events            → EPIC: Events
Chat              → EPIC: MVP Chat
Profile/Dashboard → EPIC: Home Dashboard
Notifications     → EPIC: Notifications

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