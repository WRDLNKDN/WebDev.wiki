
# Information Architecture

## Purpose

This document defines the Information Architecture (IA) for WRDLNKDN.

It establishes:

- Official surfaces
- Canonical routes
- Public vs authenticated boundaries
- Navigation model
- Active state rules
- Surface responsibilities
- Governance constraints

This is the single source of truth for routing and navigation.

All Epics and work items must align with this document.

No new surface may be implemented without updating this document.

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

No surface may collapse into another.
No surface may duplicate another surface’s responsibility.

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
