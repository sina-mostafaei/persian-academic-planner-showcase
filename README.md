<div align="center">

# Persian Academic & Learning Planner

**A Persian-first, RTL-native academic planning PWA for programs, courses, timetables, assessments, deadlines, and reminders.**

</div>

> **Product showcase repository.** This repository presents the product using approved screenshots and high-level documentation only. The application source code is proprietary and maintained in a private repository. No application source code, database files, environment files, or internal documentation are published here.

## Project Introduction

**Persian Academic & Learning Planner** is a multi-user, multi-device **Progressive Web Application (PWA)** designed for Persian-speaking students and learners who manage one or more educational programs. It brings educational programs, semesters, courses, weekly class schedules, quizzes, final exams, project deadlines, personal Student ID, collaborative **چالش ها (Challenges)** with progress checkpoints, and optional background reminders into a single Persian interface.

The entire user experience is built for Persian with full **right-to-left (RTL)** layout support. Dates are displayed in the **Jalali calendar**, academic weeks run **Saturday through Friday**, and each semester maintains its own independent week parity.

The product is proprietary software. This repository is intended for product presentation, evaluation, and collaboration inquiries. It is not a source-code distribution.

## Problem Statement

Learners often manage multiple academic or training programs at the same time — for example, a university semester alongside a language course or an online programming course. General-purpose calendars and task managers are not built around the specific needs of Persian academic planning:

- Dates need to be presented in the **Jalali calendar**, not only the Gregorian calendar.
- Academic weeks follow a **Saturday–Friday** cycle.
- Overlapping semesters may follow different **odd/even week parities**, so the same class schedule can apply differently in each program.
- Classes, quizzes, final exams, and project deadlines need to be visible together across daily, weekly, and monthly views.
- Reminders need to work in the background on supported devices, even when the application tab is not open.
- Persian-speaking users need a complete Persian RTL interface with Persian numerals and appropriate typography.

Persian Academic & Learning Planner addresses these needs in one cohesive, mobile-friendly application.

## Product Overview

The planner combines a Persian RTL interface, a Jalali calendar engine, independent semester week parity, course-level scheduling and assessment tracking, and optional Web Push reminders.

Core characteristics:

- **Multi-user and multi-device:** each user has an independent account and sees only their own data; the same account can be used on multiple devices.
- **No email or phone required:** accounts use a username and password only.
- **Persian by default:** RTL layout, Persian labels and validation messages, Persian numerals, and the Vazirmatn typeface.
- **Jalali-first scheduling:** all user-facing dates use the Jalali calendar, while storage and comparisons respect the configured timezone (`Asia/Tehran` by default).
- **Semester-aware schedules:** every program/semester has its own week parity, so overlapping terms can follow different weekly patterns.
- **Installable PWA experience:** Web App Manifest, Service Worker, and offline fallback page (installation and offline features require HTTPS or localhost in supported browsers).
- **Terms-first course navigation:** each term opens its own scoped course view with a return link to the terms list, while Courses is no longer a separate primary navigation tab.
- **Unified Calendar section:** one Calendar primary tab hosts the weekly and monthly Jalali calendar views (plus the existing daily view) selectable from the in-page view switcher.
- **Collaborative challenges (چالش ها):** users can create public or private challenges, join open challenges, define progress checkpoints, track individual and participant progress, search by private challenge ID, copy a challenge's private ID, and export challenge progress as CSV. The results section heading follows the displayed result — «چالش های عمومی» for the public listing, invalid searches, and cleared searches, and «چالش های خصوصی» only when an exact private-ID search displays a private challenge.
- **Persistent Student ID:** every account receives a unique read-only Student ID that can be viewed and copied from Settings.
- **Responsive Bento Grid interface:** a 12-column layout for desktop, tablet, and mobile down to 320px viewports, with light, dark, and system themes.

## Navigation and User Flow

The primary navigation contains five destinations: Dashboard, Educational Programs (Terms), Calendar, Challenges (چالش ها), and Settings.

- **Terms and Courses:** The Educational Programs section displays the existing terms list. Each term includes an option to view its courses, opening a term-scoped course list that shows only courses belonging to that term. A back control returns to the terms list, and creating a new course from the scoped view targets the selected term. The existing Courses interface is reused without visual changes.
- **Calendar:** A single Calendar (**تقویم**) tab opens the existing weekly calendar. Within the Calendar section, an in-page view switcher lets users choose between Weekly (**تقویم هفتگی**) and Monthly (**تقویم ماهانه**) views (along with the existing Daily view) without leaving the section, while preserving the selected term filter and date context.
- **Challenges (چالش ها):** A dedicated Challenges destination provides public challenge discovery, exact private challenge ID search, copyable private IDs, a separate **چالش های من (My Challenges)** list, challenge creation/editing with explicit **عمومی/خصوصی** visibility, challenge details, membership actions, progress checkpoints, participant progress, and creator CSV export.

## Features

### Accounts and Security

- Username/password registration with automatic sign-in.
- Per-device sessions with rotating refresh tokens and a logout option for the current device or all devices.
- Strict per-user data isolation enforced on the server for every resource.
- Argon2 password hashing.
- JWT access/refresh tokens stored in HttpOnly cookies; CSRF double-submit protection on state-changing requests.
- Login/registration rate limiting.
- Unique read-only **Student ID** assigned to each account, displayed in Settings with a copy action.
- Persian validation and error messages.

### Educational Programs and Semesters

- Create multiple educational programs (for example university, school, language institute, online course, or other).
- Optional institution name, start/end Jalali dates, and first-week parity (odd/even).
- Active, upcoming, and finished status derived from dates.
- Overlapping semesters are allowed.
- Program detail view with courses, term progress, and course management actions.
- Terms list includes per-term course viewing: opening a term's courses displays only that term's courses with a back link to the Terms list.
- Edit and delete programs with confirmation and safe cascading cleanup.

### Courses and Assessments

- Courses belong to a semester and are accessed through their term in the Terms section; creating a course from a term-scoped view assigns it to that term.
- Courses support an optional instructor, location, and online learning URL.
- Weekly class sessions with day of week (Saturday–Friday), start/end time, week parity (odd/even/every week), and optional classroom.
- Multiple quizzes per course with Jalali date, optional time, and notes.
- One final exam per course with Jalali date and optional time.
- Multiple projects per course with deadline date/time and optional description.
- Course detail workspace to manage sessions, quizzes, final exam, and projects.

### Jalali Calendars and Dashboard

- A single **Calendar** primary navigation section with **weekly and monthly** Jalali views (plus the existing daily view) selected from the in-page view switcher; switching views preserves the selected term filter and date context.
- Saturday–Friday weekly board with time-slot cards, programme/event colour tones, and previous/next/current-week navigation.
- Monthly grid with event indicators, a selected-day detail panel, and previous/next/current-month navigation.
- Parity-aware class occurrence rendering across overlapping semesters.
- Combined calendar events for classes, quizzes, final exams, and project deadlines, with semester filtering.
- Dashboard with current Jalali date, greeting, today's classes, weekly date strip, quick actions, active programs, upcoming deadlines, 30-day event lookahead, and term progress.
- Filter events by programme/semester.

### Challenges (چالش ها)

- **«چالش های عمومی»** includes upcoming public challenges while registration is open, even before anyone joins. **«چالش های من» (My Challenges)** lists challenges you created or joined and stays unchanged during searches.
- Explicit visibility choice during creation/editing: **عمومی (Public)** challenges appear in the public listing, while **خصوصی (Private)** challenges are excluded from public listing and general discovery and are discoverable only by their exact private challenge ID.
- Search by private challenge ID (for example `TRMNT…`) to find a specific challenge; invalid or unknown IDs show the empty state without unrelated results. When an exact private-ID search displays a private challenge, the results section heading switches to «چالش های خصوصی»; clearing the search or showing public/invalid results restores «چالش های عمومی».
- Private challenge details display the private ID with an accessible copy button and success/error feedback; non-members who find a private challenge by ID see only its safe summary and must join to unlock checkpoints and participant progress.
- Create, edit, and delete challenges with title, description, Jalali registration deadline, start/end dates, capacity, visibility, and lifecycle state.
- Creators automatically join their own challenge and occupy one participant slot.
- Join open challenges when capacity is available, leave a challenge, review participants, and let creators remove participants.
- Creator-defined progress checkpoints; active participants can mark checkpoints complete, edit notes, and view their own progress percentage.
- Participant progress overview for active members and creator-only CSV export with a Persian filename.
- Validation and Persian RTL interfaces for challenge listing, search, detail, membership, progress, and form pages.

### Notifications and Reminders

- Background Web Push architecture using VAPID and Service Workers.
- Reminder timing:
  - Classes: **20 minutes before** class start.
  - Quizzes, final exams, and project deadlines: **24 hours before**.
- Persistent notification schedules and delivery-attempt logs.
- Per-device push subscriptions with enable/disable/remove controls and a global notifications toggle.
- Duplicate-delivery prevention and expired-subscription cleanup.
- Notification schedules are rescheduled or cancelled when events are edited or deleted.
- Permission is requested only after an explicit user action; after denial, the application does not repeatedly prompt.

### PWA and User Experience

- Web App Manifest (`lang=fa`, `dir=rtl`, standalone display) with 192px, 512px, maskable icons, and shortcuts.
- Service Worker caching limited to same-origin static assets; private API/auth data is not cached.
- Offline fallback page; cache purge on logout.
- Light, Dark, and System themes; preferences persist via user settings when signed in.
- Bento Grid design system with shared tokens for surfaces, typography, controls, cards, badges, modals, skeletons, and empty/error states.
- Responsive desktop sidebar rail and mobile bottom navigation dock with Dashboard, Educational Programs (Terms), Calendar, Challenges (چالش ها), and Settings as the primary destinations.
- Persian numerals and Jalali date input components.
- On-screen empty states, loading skeletons, error banners, and destructive-action confirmations.

## Screenshots

All screenshots below were captured from the running application using synthetic demo data. No real user data, credentials, or private URLs are shown.

### Dashboard — Light and Dark Themes

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/dashboard-light.png" alt="Dashboard in light theme" width="100%" /></td>
    <td width="50%"><img src="assets/screenshots/dashboard-dark.png" alt="Dashboard in dark theme" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Dashboard — light theme</sub></td>
    <td align="center"><sub>Dashboard — dark theme</sub></td>
  </tr>
</table>

### Weekly and Monthly Jalali Calendars

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/weekly-calendar.png" alt="Weekly Jalali calendar view" width="100%" /></td>
    <td width="50%"><img src="assets/screenshots/monthly-calendar.png" alt="Monthly Jalali calendar view" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Weekly calendar — Saturday to Friday, parity-aware classes</sub></td>
    <td align="center"><sub>Monthly calendar — Jalali month grid with day detail panel</sub></td>
  </tr>
</table>

### Programs and Courses

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/programs.png" alt="Educational programs list" width="100%" /></td>
    <td width="50%"><img src="assets/screenshots/program-detail.png" alt="Program detail page with courses" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Educational programs — active and upcoming terms</sub></td>
    <td align="center"><sub>Program detail — courses and term progress</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="assets/screenshots/course-detail.png" alt="Course detail page with sessions, final exam, quizzes, and projects" width="100%" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Course workspace — weekly sessions, final exam, quizzes, and projects</sub></td>
  </tr>
</table>

### Challenges (چالش ها)

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/challenges.png" alt="Challenges page with public listing and My Challenges section" width="100%" /></td>
    <td width="50%"><img src="assets/screenshots/challenges-search.png" alt="Exact ID search showing one private challenge under «چالش های خصوصی» with a purple visibility badge" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Challenges — public listing («چالش های عمومی») and independent My Challenges section</sub></td>
    <td align="center"><sub>Private challenge ID search — exact match shows «چالش های خصوصی» and the private result</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshots/challenge-detail.png" alt="Private challenge detail page with visibility badge, copyable private ID, membership status, progress summary, and checkpoints" width="100%" /></td>
    <td width="50%"><img src="assets/screenshots/challenge-form.png" alt="Edit challenge form with the visibility selector set to private, Jalali dates, capacity, and guidance" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Private challenge detail — visibility badge, copyable ID, membership, capacity, progress and checkpoints</sub></td>
    <td align="center"><sub>Challenge form — details, explicit public/private visibility, Jalali date range and capacity</sub></td>
  </tr>
</table>

### Login, Settings, and Mobile Layout

<table>
  <tr>
    <td width="33%"><img src="assets/screenshots/login.png" alt="Persian RTL login page" width="100%" /></td>
    <td width="33%"><img src="assets/screenshots/settings.png" alt="Settings page with account details, Student ID, theme, notifications, and sessions" width="100%" /></td>
    <td width="33%"><img src="assets/screenshots/dashboard-mobile.png" alt="Mobile dashboard layout" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Login — Persian RTL split layout</sub></td>
    <td align="center"><sub>Settings — account, Student ID, theme, notifications, sessions</sub></td>
    <td align="center"><sub>Mobile dashboard — bottom navigation dock</sub></td>
  </tr>
</table>

## Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, TypeScript, Vite 5, Tailwind CSS 3.4 with a custom Bento CSS-token design system, React Router, TanStack Query, Axios, Lucide icons, Vazirmatn variable font, `jalaali-js` |
| **Backend** | Python 3.13, FastAPI, Pydantic v2, SQLAlchemy 2.x (async), Alembic, Argon2 (`argon2-cffi`), PyJWT, PyWebPush, `jdatetime` |
| **Background jobs** | Celery 5.4 (worker + Beat), Redis 7 as broker/result backend and rate-limit store |
| **Database** | PostgreSQL 15 |
| **PWA** | Web App Manifest, Service Worker, Web Push (VAPID), offline fallback page |
| **Serving / deployment** | Nginx serving the production frontend build, Docker Compose stack for six services, reverse proxy with TLS expected in production |
| **Testing** | Pytest (backend, SQLite test database), Vitest + React Testing Library (frontend), Playwright with system Chrome (E2E) |

## Architecture Overview

```mermaid
flowchart LR
    User["User on desktop or mobile"] -->|HTTPS| Proxy["Reverse proxy / TLS"]
    Proxy --> Web["Web app & installable PWA<br/>(React + TypeScript)"]
    Proxy -->|REST/JSON| API["Application API<br/>(FastAPI)"]
    API --> DB[("PostgreSQL")]
    API --> Redis[("Redis")]
    Redis --> Worker["Background worker<br/>(Celery)"]
    Beat["Scheduler<br/>(Celery Beat)"] --> Worker
    Worker --> DB
    Worker -->|Web Push| Push["Browser push service"]
    Push --> User
```

At a high level:

- The **web application** is a Persian RTL React PWA served as static assets. It communicates with the backend through a REST/JSON API.
- In production, the **frontend and API are exposed from the same origin** behind a TLS-terminating reverse proxy so authentication cookies remain first-party.
- The **FastAPI backend** enforces authentication, CSRF protection, per-user data isolation, validation, and all business rules.
- **PostgreSQL** is the single source of truth for users, programs, courses, events, sessions, challenges and progress, notification schedules, and logs.
- **Redis and Celery** handle persistent background scheduling and delivery of due notifications.
- The **Service Worker** caches only static assets and an offline fallback page. Private application data is not cached for offline use.

See [`docs/ARCHITECTURE_OVERVIEW.md`](docs/ARCHITECTURE_OVERVIEW.md) for a non-confidential overview of the architecture.

## Current Development Status

The core product has completed its planned implementation phases — authentication and accounts, educational domain and Jalali calendar engine, calendars/dashboard/notifications, frontend/PWA/hardening/testing, a frontend-only Bento Grid redesign, persistent Student ID, and collaborative Challenges (**چالش ها**).

**Verified checks at the time of this publication:**

| Check | Status |
|---|---|
| Backend automated tests | **108 passed, 12 skipped** on 2026-12-30 (SQLite test profile; PostgreSQL-only tests run separately) |
| PostgreSQL integration tests | **12 passed** on 2026-12-30 against a temporary PostgreSQL 15 database using real migrations |
| Frontend unit tests | **72 passed** in 8 files on 2026-12-30 |
| Frontend TypeScript type-check | Clean |
| Frontend production build | Succeeds |
| Playwright end-to-end tests | **7 passed** on 2026-12-30 against an isolated local backend/preview stack with temporary synthetic data |
| Docker Compose stack | Six services verified healthy on 2026-12-30 (PostgreSQL, Redis, backend, Celery worker, Celery Beat, frontend) |

The E2E suite covers registration/login, program and course management, assessment/session/project CRUD, term-scoped course viewing and return to Terms, the single Calendar tab with weekly/monthly view switching, dashboard, theme persistence, logout guard, cross-user isolation, Student ID display/exact copy/responsive behavior, Challenges create/creator participation/checkpoints/progress/CSV export/edit/join/responsive flow, private visibility creation, private ID copy, exact private ID search and restricted-content protection before joining, public challenge discoverability, PWA manifest/Service Worker/offline fallback, mobile logout cache clearing, system-theme persistence, and responsive RTL layouts at 320/768/1366px with no horizontal overflow.

**Known limitations / items not yet verified:**

- **Real-device Web Push delivery** to live push services (for example FCM or Apple push services) has not been verified end-to-end. VAPID key handling, subscription flows, schedule generation, Celery dispatch, `pywebpush` attempts, and failure logging were verified using a synthetic subscription.
- **Student ID and challenge IDs are identifiers, not authentication secrets.** Student ID is read-only and is not yet used for authentication or ownership; private challenge IDs are exact-match discovery codes, private challenge identifiers and restricted content are hidden from non-members, and challenge visibility, ownership, capacity, and progress permissions are enforced server-side.
- **Challenge features cover the web app and API**; background reminders for challenge deadlines are not part of the current challenge implementation.
- **Default backend automated tests use SQLite**; PostgreSQL behavior is covered by a separate integration suite against temporary PostgreSQL with real migrations. Production deployment and production backup/retention behavior remain separate from local verification.
- **Failed push attempts are logged but not retried automatically.**
- **Offline editing is not supported** in v1; the offline capability is limited to a fallback page and static assets.
- **Automated password recovery is not implemented.** Accounts use username and password only, and there is no email/phone reset flow or self-service recovery.
- **PWA installation, Service Workers, and Web Push require HTTPS** outside `localhost`. On iOS/iPadOS, Web Push requires the PWA to be added to the Home Screen.
- **Containers currently run as root** inside Docker; hardening to a non-root runtime user is pending.
- **Web Push is platform- and browser-dependent**; notification delivery timing and background behavior depend on the device and browser.
- **Student ID, Challenges, and related database migrations have been verified locally but are not yet deployed to production infrastructure.**

## Roadmap and Future Plans

The following candidate next steps are derived from the documented limitations of the current implementation. They are not commitments and have no associated release dates.

- **Validate Web Push on physical devices** across iOS/iPadOS and Android browsers, including installed PWA behavior, notification permissions, and provider responses.
- **Complete HTTPS production deployment** with a real domain and certificate so Secure cookies, PWA installation, and Web Push can be used outside localhost.
- **Add an account recovery workflow** for username/password accounts (not currently implemented).
- **Expand PostgreSQL-backed integration coverage** for migrations, constraints, and concurrency while keeping the fast SQLite suite for local development.
- **Prepare and validate production rollout** for the locally verified Student ID and Challenges migrations and features.
- **Production runtime hardening**, including running containers as non-root users.
- **Explore optional offline editing** for a future version (explicitly out of scope for v1).

## Contact / Collaboration

**Product owner & maintainer:** Sina Mostafaei

- GitHub: [@sina-mostafaei](https://github.com/sina-mostafaei)
- For collaboration, licensing, or product inquiries, please reach out via GitHub.

This repository is a showcase only. The application source code is proprietary and is not available in this repository. Please do not request or redistribute source code that is not published here.

## Copyright and Usage

Copyright © 2026 Sina Mostafaei. All rights reserved.

This repository contains product presentation materials only. It does **not** include the application's source code, and **no open-source license is granted** for the application or its source code. The product name, screenshots, and written materials in this repository are provided for informational purposes and may not be reused or redistributed without permission.
