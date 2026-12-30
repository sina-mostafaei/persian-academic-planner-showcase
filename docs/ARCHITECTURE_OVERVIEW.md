# Architecture Overview (Public)

This document is a high-level, non-confidential overview of how Persian Academic & Learning Planner is structured. Implementation details, internal algorithms, private API specifications, and source code are intentionally not included.

## System Context

Persian Academic & Learning Planner is a multi-user Progressive Web Application (PWA) for Persian-speaking learners. Users access it through a modern browser or an installed PWA on desktop and mobile devices. All user-facing dates are presented in the Jalali calendar, and the interface is right-to-left (RTL) in Persian.

The application is deployed as a set of cooperating services:

| Component | Responsibility |
|---|---|
| **Web application / PWA** | Persian RTL user interface, Jalali calendar views, forms, client-side routing, server-state caching, service worker, offline fallback page, and push-subscription management. Includes Settings (with read-only Student ID display/copy) and Challenges (**چالش ها**) pages for listing, visibility-aware search, private ID copy, membership, checkpoints, progress, and CSV export. |
| **Application API** | Authentication, CSRF protection, authorization, validation, and business logic for programs, courses, class sessions, quizzes, final exams, projects, calendars, settings, notifications, Student ID, and Challenges. Enforces per-user data isolation and challenge creator/participant permissions on every request. |
| **Relational database** | PostgreSQL as the single source of truth for user accounts, Student IDs, educational data, challenges, challenge participants/checkpoints/progress, notification schedules, and logs. |
| **Queue / cache** | Redis used by the background job system and for authentication rate limiting. |
| **Background worker** | Celery worker that dispatches due notifications and performs periodic notification-related maintenance tasks. |
| **Scheduler** | Celery Beat that triggers recurring background jobs on a fixed schedule. |
| **Reverse proxy / TLS** | Terminates HTTPS in production and exposes the frontend and API under the same origin so authentication cookies remain host-only. |

## Logical Architecture

```mermaid
flowchart TB
    subgraph Client["Client device"]
        Browser["Browser / Installed PWA"]
        SW["Service Worker & push subscription"]
        Browser --- SW
    end

    subgraph Server["Application deployment"]
        Proxy["HTTPS reverse proxy"]
        Web["Frontend static build<br/>(Nginx)"]
        API["Application API<br/>(FastAPI)"]
        DB[("PostgreSQL")]
        Redis[("Redis")]
        Worker["Celery worker"]
        Beat["Celery Beat scheduler"]
    end

    Push["Browser push service"]

    Browser -->|HTTPS| Proxy
    Proxy --> Web
    Proxy -->|REST/JSON| API
    API --> DB
    API --> Redis
    Redis --> Worker
    Beat --> Worker
    Worker --> DB
    Worker -->|VAPID Web Push| Push
    Push --> SW
```

## Key Design Characteristics

### Persian-first, RTL-native UI

- The entire interface is presented in Persian with `dir="rtl"`.
- Persian typography uses the Vazirmatn variable font, bundled with the frontend.
- Persian numerals are used in user-facing content.
- Light, Dark, and System appearance modes are supported; signed-in preferences are stored with the user's settings.

### Jalali academic calendar

- All user-facing dates use the Jalali calendar.
- Weeks run from Saturday to Friday.
- Daily, weekly, and monthly views display classes, quizzes, final exams, and project deadlines.
- Each semester computes its own independent week parity (odd, even, or every week), allowing overlapping semesters to follow different schedules.

### Accounts and data ownership

- Accounts use a username and password only; no email address or phone number is required.
- Sessions use short-lived JWT access tokens and rotating refresh tokens delivered as HttpOnly cookies, with CSRF protection on state-changing requests.
- Refresh tokens are stored hashed on the server and can be revoked per device or across all devices.
- Data ownership is enforced server-side from the authenticated session; client-supplied user identifiers are never trusted to determine ownership.
- Each account has a unique, permanent, read-only Student ID assigned automatically. It is displayable and copyable in Settings and is treated as an identifier rather than an authentication secret.

### Challenges (چالش ها)

- Challenges are collaborative goals with a title, description, Jalali registration deadline, start/end dates, capacity, visibility (public or private), and lifecycle/registration status.
- The public list includes upcoming and ongoing public challenges with open registration. The separate My Challenges list includes the signed-in user’s own and joined challenges, including private ones, and remains independent of search.
- The create/edit form lets the creator explicitly choose public (**عمومی**) or private (**خصوصی**) visibility. Private challenges are discoverable only by an exact private challenge ID search; public challenge IDs remain normally searchable.
- The results section heading reflects the displayed results: it shows «چالش های عمومی» for the public listing, invalid searches, cleared searches, and loading/error states, and switches to «چالش های خصوصی» only while an exact private-ID search displays a private challenge.
- Detail pages display the private challenge ID with an accessible copy action and success/error feedback. For private challenges, the ID, checkpoints, and progress are available only to the creator and active participants; non-members who find a challenge by ID see only the safe summary needed to join.
- Creators automatically participate in their own challenge and occupy one capacity slot. Other users can join open challenges while capacity remains, leave, and view participants and progress once they are active members.
- Creators define progress checkpoints and can manage participants, edit the challenge, delete it, and export participant progress as CSV. Active participants can update only their own checkpoint completion state and notes.
- Visibility, membership capacity, ownership, restricted-content privacy, and progress permissions are enforced server-side; the frontend presents Persian RTL pages and validation messages for all challenge states.

### Notifications

- Background reminders use the Web Push standard with VAPID keys and Service Workers.
- Notification schedules and delivery-attempt logs are persisted in PostgreSQL.
- Reminder timing is 20 minutes before a class and 24 hours before a quiz, final exam, or project deadline.
- Push subscriptions are managed per device and can be enabled, disabled, or removed by the user.

### PWA and offline behavior

- The application ships a Web App Manifest, maskable icons, and a Service Worker.
- Static assets and an offline fallback page are cached; private API responses and user data are not cached.
- Service Worker registration, PWA installation, and Web Push require a secure context (HTTPS or `localhost`).

### Deployment shape

- Docker Compose describes six services: PostgreSQL, Redis, the FastAPI backend, a Celery worker, Celery Beat, and the Nginx-served frontend.
- Database migrations run during backend startup in the containerized setup.
- The frontend calls the API from the same origin in production; the browser-facing API origin and the server's allowed CORS origins must be configured consistently for the deployment domain.

## Out of Scope for This Document

This overview does not describe internal business logic, private API contracts, database schema details, notification scheduling algorithms, CSV implementation details, or deployment credentials. Those details belong to the private source repository.
