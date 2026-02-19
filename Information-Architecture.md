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

---

# Core Surfaces

WRDLNKDN consists of the following first-class surfaces:

- Home (Public)
- Join (Public → Authenticated flow)
- Feed (Authenticated)
- Directory (Authenticated)
- Events (Authenticated)
- Profile (Public identity surface)
- Dashboard (Private control surface)

Notifications exist within Dashboard as a private control surface component.

No surface may collapse into another.

---

# Canonical Route Tree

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

---

# Public vs Authenticated Rules

Home  
Public brand and intent surface. Accessible to all.

Join  
Public entry surface for authentication and onboarding.  
Handles OAuth selection and onboarding resolution.

Feed  
Authenticated only. Content and activity stream.

Directory  
Authenticated only. Searchable and filterable member discovery.

Events  
Authenticated only. Scheduled community interactions.

Profile  
Public identity surface at `/profile/:handle`.  
Owner sees edit controls when viewing their own profile.

Dashboard  
Private control surface.  
Never public.  
Used for settings, notifications, private controls.

Notifications  
Private, in-app activity signals.  
Accessible only via `/dashboard/notifications`.  
Not a standalone primary surface.

---

# Surface Responsibilities

## Home

- Brand
- Mission
- Clear call to Join
- No authenticated content

## Join

- OAuth selection
- Onboarding wizard
- Profile provisioning
- Partial profile reconciliation
- Deterministic routing after authentication

Join is not:
- Feed
- Dashboard
- Profile
- Directory

## Feed

- Post rendering
- Reactions
- Comments
- Activity stream
- Deterministic ordering

Feed is content-first.

Feed must not:
- Render people list
- Replace Directory
- Include algorithmic ranking
- Surface private notification logic

## Directory

- Searchable member list
- Filter by profile attributes
- Deterministic sorting
- Click-through to Profile

Directory is people-first.

Directory must not:
- Render posts
- Collapse into Feed
- Use engagement ranking

## Events

- Event listing
- Event creation
- RSVP
- Event detail pages

Events are time-based interactions.

Events must not:
- Be merged into Feed
- Use engagement ranking
- Replace Chat

## Profile

Public identity surface.

- Display name
- Title
- Bio
- Links
- Portfolio
- Connections
- Status

Owner sees editable controls.

Profile is expressive and portfolio-first.

## Dashboard

Private control surface.

Includes:

- Notifications
- Settings
- Intent
- Activity
- Account management

Dashboard is not public identity.

## Notifications

Private, contextual activity signals for the authenticated member.

- Reaction received
- Comment received
- Mention
- Event-related activity
- Chat-related activity (if applicable)

Notifications must:

- Be deterministic
- Be ordered by created timestamp
- Not use engagement ranking
- Not be exposed publicly
- Not replace Feed

Unread indicators may appear in navigation, but do not create a new primary surface.

---

# Navigation Model

## Logged-Out Navigation

- Home
- Join

## Logged-In Primary Navigation

- Feed
- Directory
- Events
- Dashboard

Notifications are accessed through Dashboard.

Profile is accessed via:
- Avatar click
- `/profile/:handle`
- Directory
- Feed author links

---

# Active State Rules

- `/feed` → Feed highlighted
- `/directory` → Directory highlighted
- `/events` → Events highlighted
- `/dashboard/*` → Dashboard highlighted
- `/profile/:handle` → No primary nav highlight
- `/join` → Join highlighted (logged-out only)

Notifications follow Dashboard active state.

---

# Governance Constraints

1. No surface may duplicate another surface’s responsibility.
2. No algorithmic engagement ranking is permitted.
3. Sorting must be deterministic.
4. OAuth entry occurs only at `/join`.
5. Route names must match UI labels.
6. Legacy terms must not appear:
   - "Signup" replaced with "Join"
   - "Directory" must not be renamed to "Feed"
7. Notifications remain a private Dashboard surface.
8. All new surfaces require IA update before implementation.

---

# Surface-to-Epic Mapping

Home → EPIC: Home (Pre-Signin Public Surface)  
Join → EPIC: Join (Authentication & Onboarding Surface)  
Feed → EPIC: Feed (Content & Activity Surface)  
Directory → EPIC: Directory (Member Discovery Surface)  
Events → EPIC: Events (Community Gathering Surface)  
Profile/Dashboard → EPIC: Home Dashboard (Profile-Centric Landing Experience)  
Notifications → EPIC: Notifications (In-App Activity Signals)  
Chat → EPIC: MVP Chat  

---

# Architectural Integrity Principle

WRDLNKDN is intentionally:

- Lightweight
- Deterministic
- Human-centered
- Non-algorithmic
- Signal-driven

Information Architecture must preserve clarity over complexity.

If a proposal introduces ambiguity between surfaces, it must be resolved at the IA layer before implementation.
