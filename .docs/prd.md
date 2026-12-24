# MeetOps — Product Requirements Document (PRD)

> **Last updated:** 2026-12-23
> **Status:** Reflects the current implementation in this repository (verified against source code, Supabase migrations, edge functions, and `memory.md`).
> **Related documents:** `memory.md` (change history), `README.md` (setup), `NEO_BRUTALIST_DESIGN_SYSTEM.md` (design language), `TRANSLATION_*.md` / `.docs/*_text_translation.md` (localization).

---

## 1. Application Overview

### 1.1 Application Name
**MeetOps**

### 1.2 Application Description
MeetOps is a SaaS platform for managing shared organizational resources — meeting rooms, equipment, studios, and operational assets — through a centralized, conflict-aware booking system. It provides:

- Role-based access control (User, Manager, Admin)
- Single-day and multi-day booking flows with real-time conflict detection
- Approval / rejection / cancellation workflows with full audit trail (`reviewed_by`, `reviewed_at`)
- A live shared calendar with real-time updates
- Role-scoped notifications for every booking lifecycle event
- AI assistance (booking assistant chat, meeting agenda generation, conflict explanations with alternative room suggestions, admin utilization insights)
- PDF export of booking history
- Full localization in 10 languages, including right-to-left (RTL) Arabic

### 1.3 Tech Stack & Architecture

| Layer | Technology |
|---|---|
| Frontend | React 18 + TypeScript, Vite (rolldown-vite), React Router v7 (`BrowserRouter`) |
| Styling / UI | Tailwind CSS + shadcn/ui (Radix primitives), Neo-brutalist design system, `sonner` toasts, `lucide-react` icons |
| Calendar | `react-big-calendar` + `date-fns` localized localizers |
| PDF | `jspdf` + `jspdf-autotable` (client-side generation) |
| Backend | Supabase: Auth, PostgreSQL with Row-Level Security (RLS), Realtime (`postgres_changes`), Edge Functions |
| AI | Supabase Edge Functions calling Gemini models (`gemini-2.5-flash` / fallback models) |
| Hosting | Vercel static SPA with SPA rewrite fallback (`vercel.json`) |

**Repository layout (key folders):**

```
src/
├── pages/          # Route-level pages (Landing, auth, Dashboard, Bookings, Calendar, Resources, Users, Profile)
├── components/
│   ├── ai/         # ChatWidget, AdminInsights
│   ├── layouts/    # AppLayout, AppHeader, AppSidebar
│   ├── language/   # LanguageIndicator, LanguageSelector
│   ├── common/     # RouteGuard, LogoutConfirmDialog, PageMeta, IntersectObserver
│   └── ui/         # shadcn/ui component library
├── contexts/       # AuthContext, LanguageContext
├── i18n/           # 10 language dictionaries + translation engine
├── lib/            # booking-utils, pdf-export, languages, translation helpers
├── hooks/          # useAppTranslation, useTranslation, useMobile, etc.
├── db/             # Supabase client
└── types/          # Domain types (User, Resource, Booking, Notification)
supabase/
├── migrations/     # 00001 … 00011 (schema, RLS, helpers, triggers)
└── functions/      # chat-assistant, create-multi-day-booking, generate-agenda,
                    # generate-conflict-explanation, generate-admin-insights,
                    # update-booking-statuses, translate-text
```

### 1.4 Design Language
- **Neo-brutalist** visual style: thick black borders (`border-2`/`border-3`), hard offset shadows, bold uppercase headings with yellow primary accents, high-contrast status colors.
- All pages are responsive: desktop persistent sidebar (`lg` and up), mobile header with drawer/sheet navigation.
- UI feedback is delivered via `sonner` toasts plus persistent inline validation messages where required (login username format, registration terms acceptance).

---

## 2. Users and Use Scenarios

### 2.1 Target Users
- Startups and small teams sharing rooms/equipment
- Educational institutions
- Agencies and studios
- Operations administrators managing shared office assets

### 2.2 User Roles

| Role | Capabilities |
|---|---|
| **User** (default for new sign-ups) | Browse resources, create bookings (single/multi-day), view own bookings on Dashboard/Bookings, view shared Calendar, cancel own pending/approved bookings, use AI chat assistant, generate agendas, manage language preference, receive notifications |
| **Manager** | Everything a User can do, plus view all bookings (scoped in UI and via RLS helper), approve/reject pending bookings, cancel bookings, duplicate/diagnose conflicts using the AI conflict explanation, receive notifications for booking activity |
| **Admin** | Everything a Manager can do, plus full profile visibility, role management (Users page), resource management (Resources page), Admin AI Insights panel on Dashboard, delete resources (guarded), full booking visibility and actions |

> **Note on data visibility (as implemented):** RLS migration `00005` allows all authenticated users to `SELECT` all bookings (needed for conflict detection and the shared calendar). The UI scopes the Bookings page and Dashboard statistics by role (Users see their own bookings; Managers/Admins see all). Profile visibility is narrowly scoped (see §7 Security).

### 2.3 Core Use Scenarios
- Prevent double-booking of a shared room across overlapping time slots.
- Request a room for one day or a multi-day range with daily time slots.
- Managers/Admins review pending requests (approve or reject, with optional reason) and track who approved what.
- Staff see the organization's bookings at a glance on a live, color-coded calendar.
- Admins manage the resource inventory and user roles.
- Admins get AI-generated weekly utilization insights.
- Users quickly get booking help or meeting agendas from the built-in AI assistant.
- Users export a filtered booking history to PDF.
- International teams use the app in their own language, including RTL Arabic.

---

## 3. Page Structure and Routes

### 3.1 Route Map

| Route | Page | Access |
|---|---|---|
| `/` | Landing Page | Public |
| `/login` | Login Page | Public |
| `/register` | Register Page | Public |
| `/reset-password` | Reset Password Page | Public |
| `/dashboard` | Dashboard | Authenticated |
| `/bookings` | Bookings List | Authenticated |
| `/bookings/new` | New Booking (3-step wizard) | Authenticated |
| `/bookings/:id` | Booking Detail | Authenticated |
| `/calendar` | Calendar | Authenticated |
| `/resources` | Resource Management | Authenticated — Admin only (page shows permission message for non-admins; hidden from nav) |
| `/users` | User Management | Authenticated — Admin only (page shows permission message for non-admins; hidden from nav) |
| `/profile` | Profile | Authenticated |
| `*` (unknown) | Redirect to `/` | Public/fallback |

**Route protection:** `RouteGuard` checks the Supabase session (`AuthContext`). While auth is initializing, a loading spinner is shown. Unauthenticated users navigating to a protected route are redirected to `/login` with the intended route preserved in `location.state.from`; after successful login they return to that route.

### 3.2 Global Application Shell (`AppLayout`)
Used by all authenticated pages:
- **Desktop sidebar** (`AppSidebar`, `hidden lg:block`, sticky to viewport, independent internal scrolling):
  - Logo + "MEETOPS"
  - Role-filtered navigation: Dashboard, Bookings, Calendar (all roles); Resources, Users (Admin only)
  - Active-link highlighting
- **Header** (`AppHeader`):
  - Logo (mobile)
  - Mobile navigation drawer (Sheet)
  - Language indicator (`LanguageIndicator`) for quick language switching
  - Notification bell with unread-count badge and notification popover (§4.11)
  - User name + role label and Logout button
  - Logout confirmation dialog (`LogoutConfirmDialog`) → signs out via Supabase → redirect to `/login`
- **Floating AI Chat Assistant** (`ChatWidget`, bottom-right, available on every authenticated page)
- Main content area with responsive padding

---

## 4. Functional Specification by Page

### 4.1 Landing Page (`/`)

**Public marketing page** (`public: true`, hidden from app navigation).

- **Fixed navbar** with scroll effect (background/shadow after scrolling):
  - MeetOps logo + brand name
  - If logged in: displays user name + **"Go to Dashboard"** button
  - If logged out: **Login** and **Get Started** buttons
  - Mobile hamburger menu (expand/collapse)
- **Hero section** with primary headline, value proposition, and calls-to-action (Get Started / Login or Dashboard depending on auth state).
- **Features section** (`#features`) with six feature cards:
  1. Instant Room Booking
  2. Conflict Detection
  3. Approval Workflows
  4. Role-Based Access
  5. Live Calendar View
  6. Instant Notifications
- **Footer** with brand/links.
- Fully translated across all supported languages; responsive on mobile/tablet/desktop.

### 4.2 Authentication Pages

#### 4.2.1 Register Page (`/register`)
- **Fields:** Full Name (required), Username (required), Password (required), Confirm Password (required), Terms acceptance checkbox.
- **Validation (all errors shown via toast; terms error also shown inline under the checkbox):**
  - Username format: only letters, digits, underscores (`^[a-zA-Z0-9_]+$`)
  - Password minimum 8 characters
  - Password must contain at least one letter and one number
  - Passwords must match
  - Terms must be accepted (persistent inline `<p role="alert">` + toast)
  - Required-field checks for name/username/password
- **Identity model:** the app authenticates with **username**; internally mapped to the email `<username>@miaoda.com` (Supabase Auth). Duplicate usernames therefore fail at sign-up with a backend error.
- New accounts automatically receive a `profiles` row (trigger migration `00008`) with default role **user** and default language `en`.
- On success → redirect to `/dashboard`.
- Link to Login Page.

#### 4.2.2 Login Page (`/login`)
- **Fields:** Username, Password.
- **Behaviour:**
  - Empty fields → toast error
  - Invalid username format (`^[a-zA-Z0-9_]+$`) → **persistent inline error** under the username field (`role="alert"`) + toast; cleared when the user edits the field
  - Failed authentication (wrong credentials) → inline error under the username field with the failure detail + toast
- Link to Register Page and Password Reset Page.
- On success → redirect to the originally requested protected route (`state.from`) or `/dashboard`.
- Session persists across refreshes via Supabase session.

#### 4.2.3 Reset Password Page (`/reset-password`)
- **Field:** Username (validated against `^[a-zA-Z0-9_]+$`).
- Sends a Supabase Auth password reset email to `<username>@miaoda.com` with redirect to `/login`.
- Success state shows "Check your email for the reset link" confirmation; failure shows the backend error via toast.
- Link back to Login Page.

### 4.3 Dashboard Page (`/dashboard`)

- **Greeting:** page title + welcome message with the user's name.
- **Statistics cards** (counts computed from bookings visible to the role):
  - Total Bookings
  - Pending Bookings
  - Approved Bookings
  - Rejected Bookings
  - Scope: **User** → own bookings only; **Manager / Admin** → all bookings.
- **Upcoming Bookings panel:**
  - Shows the next **5 approved** bookings with `start_time` in the future, sorted ascending.
  - Each entry is a clickable **Link** to `/bookings/:id` (opens Booking Detail), displaying resource name, date/time, status badge.
  - Empty state: "No upcoming bookings".
- **Quick Actions panel:**
  - **New Booking** → `/bookings/new` (all roles)
  - **View All Bookings** → `/bookings` (all roles)
  - **Manage Resources** → `/resources` (**Admin only**, hidden for other roles)
- **AI Admin Insights panel** (`AdminInsights` — **Admin only**):
  - Button to generate insights; client gathers last-7-days booking stats (total bookings, pending approvals, bookings per room, most/least booked room, busiest day, active resources) and invokes the `generate-admin-insights` edge function.
  - Displays a 3–4 sentence plain-language summary of patterns, rooms needing attention, and one actionable recommendation.
  - Loading and error states with retry.

### 4.4 Bookings List Page (`/bookings`)

- On mount, invokes the **`update-booking-statuses`** edge function to mark approved bookings whose end time has passed as `completed`.
- **Role scoping:**
  - **User:** own bookings only.
  - **Manager / Admin:** all bookings.
- **Layout:** two sections — **Active Bookings** (`pending`, `approved`, `rejected`) and **Past Bookings** (`cancelled`, `completed`, and past entries):
  - Columns: Resource, User (hidden for regular Users), Purpose, Date, Start Time, End Time, Type (single-day or "Multi-day" badge), Status, Actions (View → opens `/bookings/:id`).
  - Multi-day bookings are shown with their date range / multi-day badge.
  - **Past Bookings are paginated** (Previous / "Page X of Y" / Next).
- **Filters:**
  - Status dropdown: All / Pending / Approved / Rejected / Cancelled / Completed
  - User dropdown: All Users + individual users (**Admin/Manager only**)
  - Search input (by purpose/resource/user, case-insensitive)
- **Export to PDF** (dialog):
  - **Start Date** and **End Date** (both required; validation toast if missing)
  - Optional **Status** filter and **User** filter (Admin/Manager)
  - Export filters only the bookings the current role is allowed to see
  - Exports via `exportBookingsToPDF` (`jspdf` + `jspdf-autotable`, **client-side**): styled PDF with export date/time, applied filters summary, user name, and a booking table
  - Empty result → toast "No bookings found for selected filters"
  - Success → toast with exported count
- **New Booking** button → `/bookings/new`.

### 4.5 Calendar Page (`/calendar`)

- **Shared live calendar** using `react-big-calendar` with **Month / Week / Day / Agenda** views and standard navigation (today, back, next).
- **Data shown:** all bookings with status `pending`, `approved`, or `rejected` (cancelled/completed excluded), joined with resource name and booker name.
- **Event title:** `<Resource Name> - <Booker Name>`; event start/end from booking `start_time`/`end_time`.
- **Event colors (by status):**

| Status | Background | Border |
|---|---|---|
| Approved | `#3b82f6` | `#2563eb` |
| Pending | `#eab308` | `#ca8a04` |
| Rejected | `#6b7280` | `#4b5563` |
| Cancelled | `#9ca3af` | `#6b7280` |

- **Legend card** below the calendar displaying the same color swatches for Approved / Pending / Rejected / Cancelled.
- **Real-time updates:** subscribes to Supabase `postgres_changes` on `public.bookings` (all events) and refetches the calendar.
- **Event click** opens a detail dialog with resource name/location/capacity, booker name, date/time, purpose, status badge, and a link/action to view the booking.
- **Localization:** calendar toolbar labels, messages, and date-fns locales follow the currently selected language (all 10 languages supported).

### 4.6 New Booking Page (`/bookings/new`)

A **3-step wizard** with a visible step indicator (1 → 2 → 3).

#### Step 1 — Select Resource
- Lists all resources (name, location, capacity).
- Select one resource to continue.
- **Next** → Step 2 (validates a resource is selected).

#### Step 2 — Select Date and Time
- **Booking type selector (radio):** Single Day (default) / Multi-Day.
- **Single Day:** date picker, start time selector, end time selector.
- **Multi-Day:** start date picker, end date picker, daily start time selector, daily end time selector, plus display of **total number of days** selected (inclusive).
- **Real-time conflict checking** runs automatically whenever resource/type/dates/times change:
  - Conflicts are checked against bookings with status **`pending` or `approved`** for the same resource.
  - Overlap rule: `start1 < end2 AND start2 < end1`; adjacent boundary slots (e.g. 10–11 and 11–12) do **not** conflict.
  - For multi-day, each day in the range is checked independently.
  - While checking, the **Next** button is disabled; validation awaits a fresh conflict check before allowing Step 2 → Step 3 (prevents advancing on stale results).
- **Conflict warning panel** (when a conflict exists):
  - Lists unavailable dates/slots.
  - Calls the **`generate-conflict-explanation`** edge function to show a plain-language explanation of who holds the conflicting booking, and suggests **alternative rooms** with sufficient capacity that are free for the requested time.
- **Validation rules:**
  - End time must be after start time (same day handling for single-day).
  - For multi-day, end date must be on or after start date.
  - Blocking conflict prevents advancing.

#### Step 3 — Enter Details
- **Purpose / title** (required).
- **Attendees** (optional, comma-separated).
- **AI "Generate Agenda"** button:
  - Calls the **`generate-agenda`** edge function with the entered purpose.
  - Displays the generated agenda (objectives, discussion points, timeboxed items, action items) in a results panel.
  - If the backend fails, returns empty, or returns an off-topic refusal, the client substitutes a deterministic **local fallback agenda** based on the purpose so the wizard always produces usable output.
- **Summary** of the chosen resource, type, date(s), and time slot.
- **Submit:**
  - Re-validates required fields (purpose) and **re-runs the conflict check** right before insertion (defense-in-depth against a slot becoming booked while the user was on Step 3); on conflict, shows toast and returns the user to Step 2.
  - **Single-day:** inserts a `bookings` row directly (`status: 'pending'`, `booking_type: 'single'`).
  - **Multi-day:** invokes the **`create-multi-day-booking`** edge function, which:
    - Validates the date range and daily times
    - Checks conflicts on all dates against `pending`/`approved` bookings
    - Creates one booking record per day, all sharing a single `booking_group_id` (UUID), `booking_type: 'multi_day'`, `status: 'pending'`
    - Returns a structured error (e.g., "Resource unavailable on <date>") which the client surfaces to the user
  - Inserts **notifications** for the booking lifecycle (booking created confirmation for the user; action-required notifications for approvers where applicable).
  - On success → navigates to `/bookings`.

### 4.7 Booking Detail Page (`/bookings/:id`)

- **Displays:**
  - Resource name, location, capacity
  - **Booked by** — requester name and email
  - Purpose
  - Attendees (as entered/stored)
  - Booking type / date and time (date range for multi-day groups)
  - Status badge (Pending / Approved / Rejected / Cancelled / Completed)
  - Created timestamp
  - **Reviewed by** (reviewer name) and **Reviewed at** (timestamp) — shown when `reviewed_by` / `reviewed_at` are present (e.g., Manager/Admin approvals)
  - Rejection reason is provided in the reject dialog and communicated via notification
- **Actions (role & status dependent):**

| Action | Who | When | Effect |
|---|---|---|---|
| **Approve** | Manager / Admin | Booking status `pending` | Sets `status='approved'`, `reviewed_by`, `reviewed_at`; if `booking_group_id` present, updates **all** bookings in the group; inserts approval notification for the booking owner |
| **Reject** | Manager / Admin | Booking status `pending` | Opens dialog with a **rejection reason** textarea; sets `status='rejected'`, `reviewed_by`, `reviewed_at` for the booking (or all group members); inserts rejection notification with the reason for the owner |
| **Cancel** | Owner (User) for own booking; Manager / Admin for any booking | Owner: `pending` or `approved`; Managers/Admins: any status except already cancelled | Opens confirmation dialog; sets `status='cancelled'` (all group members for multi-day); inserts cancellation notifications |

- On a missing/invalid booking ID → toast "not found" and redirect to `/bookings`.
- All transitions persist immediately to Supabase and refetch the booking.

### 4.8 Resource Management Page (`/resources`) — Admin Only

- Non-admin users see: "You do not have permission to access this page."
- **Resource list** (table/cards): name, description, location, capacity; **Edit** and **Delete** buttons per resource; **Add Resource** button.
- **Create / Edit Resource dialog:**
  - **Name** (required)
  - **Description** (optional)
  - **Location** (required)
  - **Capacity** (required, integer ≥ 1)
  - Save / Cancel buttons
  - *(The `resources` table also stores `availability_hours` and `booking_rules` JSON columns, but the current UI does not expose editors for them — they are reserved for future use.)*
- **Delete Resource:**
  - Confirmation dialog (`AlertDialog`) before deletion.
  - **Deletion is blocked** if the resource has active bookings (`pending` or `approved`); an error toast explains why.

### 4.9 User Management Page (`/users`) — Admin Only

- Non-admin users see a "You do not have permission to access this page." message.
- **Search input** filtering users by name or email.
- **Users table:** name, email/username, role badge, created date, action to change role.
- **Change Role dialog:** select role (`user` / `manager` / `admin`) → updates `profiles.role`; success/error toast; refreshes list.
- Role changes take effect based on the updated profile row (route-level visibility, nav filtering, and RLS helper functions).

### 4.10 Profile Page (`/profile`)

- **Account Information card:** Name, Email, Role badge, Member Since (formatted in current language/locale).
- **Language Preference card:** `LanguageSelector` to choose the interface language. Selection is persisted to `profiles.language_preference` in Supabase and applied immediately across the app (including document direction for RTL).

### 4.11 Notification Panel (Header)

- **Bell icon** in the header with an **unread-count badge**.
- Clicking the bell opens a **Popover** notification panel:
  - Header with "Notifications" title and **Mark all as read** button (visible when unread > 0)
  - Scrollable list of notifications; each entry shows the **message** and a localized timestamp
  - **Unread** entries are visually highlighted; clicking an entry marks it as **read** (persisted to Supabase)
  - Empty state: "No notifications"
- **Real-time:** subscribes to `postgres_changes` on `public.notifications` to refresh the list/unread count live.
- **Triggers:** notifications are inserted when a booking is created / approved / rejected / cancelled (see §5.7). Multi-day group actions generate notifications per affected booking/owner.

### 4.12 AI Chat Assistant (`ChatWidget`)

A floating chat widget available on all authenticated pages (rendered by `AppLayout`).

- **UI:** launcher button, expandable chat panel, scrollable message history (user/assistant bubbles with timestamps), text input + send button, loading indicator.
- **Backend:** invokes the **`chat-assistant`** edge function with the message, conversation history, and `userId`.
- **Capabilities (server-side persona with live data injection):**
  - Answers questions about room availability using **freshly fetched live data** (resources with location/capacity/hours, and current bookings).
  - Recognizes time expressions in user requests and checks availability for the requested slot.
  - Proposes a booking with details and asks for confirmation ("Reply Yes to confirm or No to cancel").
  - On confirmation, **creates the booking**, which is **automatically approved** (`status='approved'`, `reviewed_by = null`) — a deliberate product behavior of the AI assistant.
  - Answers "my bookings"-type queries using the user's own active/upcoming bookings.
  - **Cancels** the user's own booking on request (e.g., "EXECUTE_CANCEL:<booking_id>").
  - **Generates a meeting agenda** (objectives, discussion points, timeboxed items, action items/owners) directly in chat — explicitly instructed never to refuse.
- **Client handling:** shows success/error toast for action results (`actionResult`), displays errors inline with parsed backend detail, and falls back gracefully when the function is unavailable.
- Chat history is kept in component state for the session (not persisted to the database).

### 4.13 Language & Localization

- **Supported languages (10):** English (`en`), Hindi (`hi`), Bengali (`bn`), Tamil (`ta`), Spanish (`es`), French (`fr`), Arabic (`ar` — **RTL**), Chinese (`zh`), Japanese (`ja`), German (`de`).
- **Storage:** `profiles.language_preference` (DB `CHECK` constraint restricts to the 10 codes above); default `en`.
- **Runtime:** `LanguageContext` loads the user's preference on login, provides `t()` via `useAppTranslation`, applies `document.dir = 'rtl'` for Arabic, and re-renders instantly on change. Translation dictionaries live in `src/i18n/`; the language selector in the header (`LanguageIndicator`) and on the Profile page (`LanguageSelector`) both persist changes to the DB before showing the success toast (toast message rendered in the **newly selected** language).
- **Coverage:** Landing, auth pages, navigation, Dashboard, Bookings, Calendar (toolbar + date-fns locale), New Booking wizard, Booking Detail, Resources, Users, Profile, notifications, toasts, and validation messages.
- `translate-text` edge function exists for text translation (Gemini-backed), available as a utility for dynamic content translation.

---

## 5. Business Rules and Logic

### 5.1 Booking Status Lifecycle
```
User submits booking ───────────────▶ pending
Manager/Admin approves ─────────────▶ approved
Manager/Admin rejects ──────────────▶ rejected
User (owner) or Manager/Admin cancels ▶ cancelled
Approved booking's end time passes ─▶ completed  (via update-booking-statuses)
AI Chat Assistant confirm ──────────▶ approved   (auto-approved, no human reviewer)
```

- New user-initiated bookings always start as `pending`.
- `reviewed_by` and `reviewed_at` are recorded on approve/reject. Cancellations by owner leave `reviewed_by` null.

### 5.2 Multi-Day Booking Rules
- A multi-day booking creates **one booking record per day**, all sharing a common `booking_group_id` UUID with `booking_type = 'multi_day'`.
- All daily records share the same purpose, attendees, and daily start/end time.
- Each daily booking is created with `status = 'pending'`.
- Conflict checking is performed for **every day** in the range before creation; if any day conflicts, the entire multi-day booking is rejected with a message naming the conflicting date.
- **Group actions:**
  - Approving any member of the group approves **all** records in the group.
  - Rejecting any member of the group rejects **all** records in the group.
  - Cancelling any member of the group cancels **all** records in the group.
- Multi-day creation is handled server-side by the `create-multi-day-booking` edge function (atomic validation + insert).

### 5.3 Conflict Detection Rules
- Two bookings for the same resource conflict when `start1 < end2 AND start2 < end1`.
- **Adjacent boundaries do not conflict** (e.g., 10:00–11:00 and 11:00–12:00 are allowed).
- **Blocking statuses:** `pending` and `approved` bookings block new requests.
- **Non-blocking statuses:** `rejected`, `cancelled`, `completed` do not block.
- Conflict checks occur:
  1. Automatically in the background while configuring dates/times in the wizard
  2. Awaited synchronously before Step 2 → Step 3 navigation
  3. Re-run immediately before single-day submission
  4. Server-side inside `create-multi-day-booking` for multi-day submissions
- **Conflict explanation:** when a conflict is found, the client calls `generate-conflict-explanation` to describe the conflicting booking (owner, time) and suggest alternative rooms with equal or greater capacity that are available for the requested slot.

### 5.4 Approval Authority
- **Managers and Admins** can approve or reject `pending` bookings.
- **Users** cannot approve or reject any booking.
- Approval/rejection on a multi-day group applies to all daily records in one action.
- Admins have full visibility over bookings and profiles; all actions are enforced by a combination of UI gating and Supabase RLS policies.

### 5.5 Cancellation Rules
- Users can cancel **their own** bookings when status is `pending` or `approved`.
- Users cannot cancel `rejected`, `completed`, or already-`cancelled` bookings.
- Managers and Admins can cancel any booking that is not already cancelled.
- Cancelling a multi-day group cancels all associated daily records.

### 5.6 Role-Based Access & Data Scope
| Area | User | Manager | Admin |
|---|---|---|---|
| Dashboard stats & upcoming | Own bookings | All bookings | All bookings |
| Bookings list | Own bookings | All bookings | All bookings |
| Booking filters (user filter) | — | ✓ | ✓ |
| Booking Detail approve/reject | — | ✓ | ✓ |
| Booking Detail cancel | Own pending/approved | Any non-cancelled | Any non-cancelled |
| Calendar | Shared (all pending/approved/rejected) | Same | Same |
| Resources page | No access | No access | Full CRUD |
| Users page | No access | No access | View all, change roles |
| Admin AI Insights | — | — | ✓ |
| AI Chat Assistant | ✓ | ✓ | ✓ |
| PDF Export | Own bookable set | All visible | All visible |

### 5.7 Notification Triggers
Notifications are written to `public.notifications` (fields: `user_id`, `booking_id`, `type`, `message`, `read`, `created_at`):

| Event | Recipient(s) | Type |
|---|---|---|
| Booking created | Booking owner (confirmation); relevant approvers (action required) | `booking_created` |
| Booking approved | Booking owner | `booking_approved` |
| Booking rejected | Booking owner (message includes rejection reason) | `booking_rejected` |
| Booking cancelled | Booking owner and/or approvers | `booking_cancelled` |

- Multi-day actions operate on the group and create notifications accordingly.
- The header notification panel reflects these records in real time; clicking marks read; "Mark all as read" clears the unread badge.

### 5.8 AI Rules
- **Chat Assistant** operates with live data fetched on every request.
  - Bookings created through chat are **auto-approved** and have `reviewed_by = null`.
  - Chat can only cancel the requesting user's own booking.
  - The assistant supports agenda generation directly in chat.
- **Agenda generation (`generate-agenda`):** uses a firm system persona to always produce an agenda and never refuse; returns a deterministic fallback agenda on LLM error/refusal. The client independently detects refusal/empty output and substitutes a local fallback agenda.
- **Conflict explanation (`generate-conflict-explanation`):** combines actual conflicting booking data with room alternatives.
- **Admin insights (`generate-admin-insights`):** receives aggregated 7-day stats and returns a 3–4 sentence summary; model fallback across Gemini versions.

### 5.9 PDF Export Rules
- Generated **client-side** with `jsPDF` + `jspdf-autotable` (no server round-trip).
- Export respects the current user's role-based booking visibility.
- Date range (start + end) is **required**; status and user filters are optional.
- PDF includes: export date/time, applied filter summary, exporter name, booking table, total count.
- Empty result → toast message "No bookings found for selected filters".
- Filename format follows the `BookingHistory_YYYYMMDD_HHMMSS.pdf` convention implemented in `src/lib/pdf-export.ts`.

### 5.10 Automatic Status Completion
- `update-booking-statuses` edge function updates stale `approved` bookings whose `end_time` is in the past to `completed`.
- Invoked automatically when the Bookings page loads (and can be scheduled via cron if configured in Supabase).

---

## 6. Data Model (Supabase)

### 6.1 Tables

**`profiles`** (extends `auth.users`)
| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | References `auth.users` |
| `username` / `name` / `email` | text | Display identity (email is the derived `<username>@miaoda.com`) |
| `role` | `user_role` enum (`user`, `manager`, `admin`) | Default `user`; only admins can change (RLS) |
| `language_preference` | text | Default `en`; CHECK among 10 language codes |
| `created_at` | timestamptz | |

**`resources`**
| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `name` | text | Required |
| `description` | text | Optional |
| `location` | text | Required |
| `capacity` | int | `CHECK (capacity > 0)` |
| `availability_hours` | jsonb | Per-day start/end (schema reserved; not edited in current UI) |
| `booking_rules` | jsonb | Reserved; not edited in current UI |
| `created_by` | uuid | |
| `created_at` | timestamptz | |

**`bookings`**
| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `resource_id` | uuid FK → `resources` | |
| `user_id` | uuid FK → `profiles` | Requester |
| `start_time`, `end_time` | timestamptz | `CHECK (end_time > start_time)` |
| `purpose` | text | Required |
| `attendees` | text[] | Optional |
| `status` | `booking_status` enum (`pending`, `approved`, `rejected`, `cancelled`, `completed`) | Default `pending` |
| `booking_type` | `booking_type` enum (`single`, `multi_day`) | Default `single` |
| `booking_group_id` | uuid (nullable) | Shared across all days of a multi-day booking |
| `reviewed_by` | uuid FK → `profiles` (nullable) | Approver/rejecter |
| `reviewed_at` | timestamptz (nullable) | |
| `created_at`, `updated_at` | timestamptz | |

Indexes: `(resource_id, start_time, end_time)`, `(user_id)`, `(status)`, and partial index on `booking_group_id` where not null.

**`notifications`**
| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | |
| `user_id` | uuid FK → `profiles` | Recipient |
| `booking_id` | uuid FK → `bookings` (nullable) | |
| `type` | `notification_type` enum (`booking_created`, `booking_approved`, `booking_rejected`, `booking_cancelled`) | |
| `message` | text | |
| `read` | boolean | Default false |
| `created_at` | timestamptz | |

Index: `(user_id, read, created_at DESC)`.

### 6.2 Security (RLS) Summary
- **Profiles:**
  - Admins: full access.
  - Users: view/update own row; role change prevented by `WITH CHECK`.
  - Managers & Admins: can view all profiles (migration `00009`).
  - Users can view profiles of reviewers of their own bookings; authenticated users can view profiles of users who have bookings (calendar booker names) — via `SECURITY DEFINER` helper functions (`profile_is_booker`, `profile_reviewed_my_booking`) introduced in migration `00011` to break a policy recursion cycle that previously broke language updates.
- **Resources:** anyone can view; only admins can insert/update/delete.
- **Bookings:**
  - Users can create own bookings only with `status='pending'`.
  - Users can view own bookings; migration `00005` grants **all authenticated users `SELECT` on all bookings** (supports conflict checks + shared calendar).
  - Managers/Admins can view all and update (approve/reject/cancel) via role helpers.
  - Users can cancel their own bookings (status → `cancelled`; DB trigger/constraint guards).
- **Notifications:** users can view and update their own; system/any role can insert.

### 6.3 Edge Functions (Supabase, Deno runtime)

| Function | Purpose | Deploy requirement |
|---|---|---|
| `chat-assistant` | AI booking assistant with live data; creates auto-approved bookings, cancels own bookings, generates agendas | Must be deployed |
| `create-multi-day-booking` | Validates and atomically creates multi-day booking groups with per-day conflict checks | Must be deployed |
| `generate-agenda` | Generates a meeting agenda from purpose, with refusal detection + fallback | Must be deployed |
| `generate-conflict-explanation` | Explains an existing conflict and suggests alternative rooms | Must be deployed |
| `generate-admin-insights` | Produces 7-day admin utilization summary from aggregated stats | Must be deployed |
| `update-booking-statuses` | Marks expired approved bookings as `completed` | Must be deployed |
| `translate-text` | Gemini-backed text translation utility | Optional / on-demand |

> **Operational note (from `memory.md`):** several features failed in testing purely due to **deployment drift** — functions present in `supabase/functions/` but not deployed to the live Supabase project. All `verify_jwt: true` functions must be deployed (and redeployed after changes) for the corresponding features to work.

---

## 7. Exception and Boundary Cases

| Scenario | System Behavior |
|---|---|
| User submits booking with start time ≥ end time | Validation error; must set end time after start time |
| User submits multi-day booking with end date before start date | Validation error; end date must be on/after start date |
| Booking overlaps a pending or approved booking | Wizard blocks Next / shows conflict warning with AI explanation and alternative rooms; Next disabled while checking |
| Multi-day booking conflicts on any day | `create-multi-day-booking` returns "Resource unavailable on <date>"; entire booking is not created |
| User clicks Next before background conflict check finishes | Next is disabled while `checkingConflict`; `validateStep2` awaits a fresh check before advancing |
| Slot becomes conflicted while user is on Step 3 | Submit re-runs conflict check; toast shown and user sent back to Step 2 (no insert) |
| Two users request the same slot (both pending) | Both may be created as pending; conflict detection happens at request/approve time — the later request cannot be submitted once an approved/pending record exists |
| User tries to cancel completed/rejected booking | Cancel action is not offered (owner can only cancel pending/approved) |
| Admin tries to delete a resource with active (pending/approved) bookings | Deletion blocked with error toast |
| Duplicate username registration | Supabase sign-up error surfaced via toast |
| Invalid username format (login/register/reset) | Persistent inline error / toast "Username can only contain letters, numbers, and underscores" |
| Password < 8 chars or missing letter/number | Registration blocked with specific toast |
| Passwords do not match | Registration blocked with specific toast |
| Terms checkbox unchecked | Persistent inline error under the checkbox + toast |
| Non-admin opens `/resources` or `/users` | Permission message shown; nav items hidden |
| Manager tries to reject without a reason | Reject dialog requires a reason before confirming |
| Notification / booking not found | Toast "not found" + redirect to `/bookings` |
| AI agenda model refuses or errors | Client detects refusal/empty output and substitutes deterministic local agenda |
| Chat assistant error / edge function unreachable | Inline assistant error message; parsed backend detail shown when available |
| Export with no matching bookings | Toast "No bookings found for selected filters" |
| Export with missing date range | Toast requiring start and end dates |
| Language change fails to persist | Error toast shown; previous language remains (no false success) |
| Refresh/direct load of deep link on Vercel | SPA rewrite serves `index.html`; React Router resolves the route (requires `vercel.json` in deployment) |
| Logout triggered | Confirmation dialog before signing out; redirects to `/login` |

---

## 8. Acceptance Criteria

### Authentication & Access
1. Users can register with full name, username, password, confirm password, and terms acceptance; validation errors are specific and visible.
2. Usernames accept only `[a-zA-Z0-9_]`; passwords require ≥8 chars with letter and number; passwords must match.
3. New users default to the `user` role with language `en`.
4. Users can log in with username + password; invalid username format shows a persistent inline error; failed auth shows a clear error.
5. Users can request a password reset using their username and see a confirmation state.
6. Protected routes redirect unauthenticated users to `/login`, preserve the intended route, and return there after login.
7. Logout requires confirmation and clears the session.
8. Role-based navigation hides Resources and Users from non-admins.

### Dashboard
9. Dashboard displays Total / Pending / Approved / Rejected counts accurately scoped to the user's role.
10. Upcoming Bookings shows up to 5 future approved bookings in ascending order; each is clickable and opens the Booking Detail page.
11. Quick Actions show New Booking and View All Bookings for all roles, and Manage Resources for admins only.
12. Admins can generate AI Admin Insights on demand with loading/error handling.

### Bookings
13. Users can complete the 3-step wizard to create a single-day booking; it is saved as `pending`.
14. Users can select Multi-Day, choose a date range and daily time slot, see total days, and create one record per day sharing a `booking_group_id`.
15. Conflict detection blocks overlap with pending/approved bookings, allows adjacent boundaries, and checks each day of multi-day ranges.
16. Conflict warnings include an AI explanation and alternative room suggestions.
17. Users can generate a meeting agenda from the purpose, with a local fallback on failure/refusal.
18. Multi-day creation failures surface meaningful backend messages (not a generic error).
19. Booking submissions create notifications for the relevant recipients.
20. The Bookings list shows active and past sections, role-appropriate columns, multi-day indicators, and correct filtering (status, user, search).
21. Past bookings are paginated with Previous/Next controls.
22. Expired approved bookings are automatically marked `completed` when the bookings list loads.
23. PDF export requires a date range, applies optional status/user filters, respects role visibility, and outputs a formatted PDF with filter summary and table.
24. Empty exports show an informative message.

### Booking Detail & Workflows
25. Booking Detail shows resource, booker, purpose, attendees, date/time (or range), status, created timestamp, and reviewer name/timestamp when available.
26. Managers/Admins can approve or reject pending bookings; rejection captures a reason.
27. Approving/rejecting/cancelling a multi-day booking applies to every record in the group.
28. Owners can cancel their own pending/approved bookings; Managers/Admins can cancel any non-cancelled booking.
29. Approvals/rejections record `reviewed_by` and `reviewed_at` and are displayed to the booking owner.

### Calendar
30. Calendar renders pending/approved/rejected bookings in Month/Week/Day/Agenda views with correct resource + booker labels.
31. Events are color-coded by status consistently with the legend card, and update in real time when bookings change.
32. Clicking an event opens a localized detail dialog.
33. Calendar dates/toolbar follow the selected language, including RTL for Arabic.

### Resources, Users, Profile
34. Admins can create, edit, and delete resources (name, description, location, capacity), with deletion blocked when active bookings exist.
35. Admins can search users and change roles; changes persist and affect access/nav.
36. Profile shows account info and lets the user change their language preference with immediate effect.

### Notifications
37. Header bell shows unread count; popover lists notifications with read/unread styling and timestamps.
38. Users can mark a single notification as read (by clicking) or mark all as read; changes persist.
39. Notification list updates in real time.

### AI
40. Floating chat assistant is available on all authenticated pages, maintains conversation context, and supports: availability queries with live data, booking creation (auto-approved on confirmation), cancelling own bookings, listing own bookings, and agenda generation.
41. AI action outcomes are reported via toast and in-chat messages.
42. AI edge functions degrade gracefully (agenda fallback; client-side error display).

### Localization, Design & Non-Functional
43. All 10 languages (en, hi, bn, ta, es, fr, ar, zh, ja, de) are selectable and persist to the profile; UI re-renders immediately; Arabic sets RTL direction.
44. Success toasts after language change appear in the newly selected language.
45. Landing page is public, responsive, translated, and auth-aware (Login/Get Started vs. Go to Dashboard).
46. UI follows the neo-brutalist design system consistently across pages.
47. All pages are responsive and usable on mobile, tablet, and desktop; sidebar is sticky with independent scrolling.
48. Deep links and refreshes on Vercel resolve through the SPA rewrite to `index.html`.
49. All Supabase edge functions required by enabled features are deployed and active in the target project.

---

## 9. Out of Scope for This Release / Known Limitations

- **Email / push notifications** — only in-app (header popover) notifications are implemented.
- **Calendar integrations** (Google Calendar, Outlook, .ics) — not implemented.
- **Recurring bookings** (e.g., weekly repeats) — only single-day and contiguous multi-day ranges.
- **Resource categories/tags** — not modeled.
- **Editing resource availability hours or booking rules in the UI** — columns exist in schema, but the form only edits name, description, location, capacity.
- **Availability-hours enforcement in booking flow** — `availability_hours` is stored but not enforced by current UI/edge functions.
- **Admin "Modify booking"** — reschedule/edit of an existing booking is not implemented; users cancel and rebook instead.
- **Notification click-through to the related booking** — clicking currently only marks as read.
- **Database-level exclusion constraint for simultaneous approvals** — conflicts are checked at request/submit time; a DB constraint preventing two pending bookings from both being approved does not exist.
- **Profile self-editing beyond language** (name/password change in-app) — only language preference is editable; password reset is via email link.
- **Admin user creation/deletion** — Users page only manages roles; accounts are created via self-registration.
- **AI chat history persistence** — kept in-memory per session.
- **Advanced analytics dashboard** — beyond Admin Insights and Dashboard counters.
- **Bulk booking operations / waitlists.**
- **CSV/Excel export** — PDF only.
- **Custom booking forms per resource.**
- **Third-party integrations** and **automated booking reminders.**
- **Native mobile applications.**
- **Payments / billing.**
- **Equipment checkout tracking.**

---

## 10. Deployment & Operations Checklist

- **Build:** `npm run build` (`tsc && vite build`). `npm run lint` runs `tsgo -p tsconfig.check.json`, Biome, `.rules/check.sh`, Tailwind syntax check, and `.rules/testBuild.sh`.
- **Environment:** Node ≥ 20, npm ≥ 10; `.env` supplies Supabase URL and anon key (`src/db/supabase.ts`).
- **Database:** migrations `00001`–`00011` must be applied to the Supabase project (the live project already has them per `memory.md`); all fixes are idempotent SQL migrations.
- **Edge functions:** deploy all functions required by the enabled features (see §6.3) with JWT verification enabled; redeploy after changing their source. Missing deployment causes features such as multi-day creation and agenda generation to fail even when the frontend is correct.
- **Hosting:** Vercel SPA with `vercel.json` rewrite `/(.*) → /index.html`.
- **Testing:** TestSprite suite in `testsprite_tests/` covers 30 end-to-end scenarios (last recorded status in `memory.md`: 30/30 passing after fixes to edge-function deployment and UI).

---

## 11. Change Log of This PRD Revision

- **2026-12-23:** Major update aligned with the implemented application:
  - Replaced email-based auth description with the actual **username-based** auth model and inline validation behaviors.
  - Added Landing Page, Calendar Page, Users Management, Profile Page, AI Chat Assistant, Admin Insights, Notifications Panel (header popover), localization (10 languages, RTL), and automatic status completion.
  - Updated conflict rules to reflect that **pending and approved** bookings both block new requests and that conflict checks are re-run synchronously before advancing and before submitting.
  - Added actual data model, RLS summary (including migrations `00005`, `00009`–`00011`), and edge-function inventory.
  - Updated exception table, acceptance criteria, and out-of-scope/known-limitations list to match implementation.
  - Removed previously listed items that are now implemented (e.g., multi-language support, in-app notification panel, calendar page) and items not present in the current UI (e.g., resource availability/booking-rules editors, Admin "Modify" action, server-side PDF generation).

---

## 12. References

- `memory.md` — chronological record of fixes, root causes, and verification notes
- `AUTHENTICATION_FLOW_SPECIFICATION.md`, `LOGOUT_FLOW_DOCUMENTATION.md` — auth and logout flows
- `NEO_BRUTALIST_DESIGN_SYSTEM.md`, `NEO_BRUTALIST_IMPLEMENTATION_STATUS.md` — design system
- `LANDING_PAGE_IMPLEMENTATION.md`, `LANDING_PAGE_PERSONALIZATION.md` — landing page details
- `MULTI_DAY_AND_PDF_FEATURES.md`, `BOOKING_PAGES_TRANSLATION_GUIDE.md` — multi-day bookings and PDF export
- `TRANSLATION_*.md`, `LANGUAGE_IMPLEMENTATION_SUMMARY.md`, `.docs/*_text_translation.md` — localization implementation
- `LLM_INTEGRATION_DOCUMENTATION.md`, `LLM_CHAT_ASSISTANT_BUG_FIX.md`, `LLM_CHATBOT_ERROR_FIX.md`, `LLM_BOOKING_CREATION_BUG_FIX.md` — AI assistant behavior
- `TIMEZONE_HANDLING.md`, `DATE_BUG_FIX.md`, `DATEFNS_LOCALE_INTEGRATION_COMPLETE.md` — date/time handling
- `CALENDAR_LAYOUT_FIX.md`, `CALENDARPAGE_TRANSLATION_COMPLETE.md` — calendar page
- `testsprite_tests/` — end-to-end acceptance test suite (30 scenarios)
