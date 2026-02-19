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

```text
/
├── home (Public)
│   └── route: /
│
├── join (Public)
│   └── route: /join
│
├── feed (Authenticated)
│   └── route: /feed
│
├── directory (Authenticated)
│   └── route: /directory
│
├── events (Authenticated)
│   ├── route: /events
│   └── route: /events/:id
│
├── chat (Authenticated)
│   ├── route: /chat
│   └── route: /chat/:roomId
│
├── profile (Public)
│   └── route: /profile/:handle
│
└── dashboard (Authenticated)
    ├── route: /dashboard
    ├── /dashboard/profile
    ├── /dashboard/activity
    ├── /dashboard/intent
    ├── /dashboard/notifications
    └── /dashboard/settings
