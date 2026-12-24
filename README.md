# MeetOps — AI-Powered Meeting Room & Resource Management

**Smarter Meetings. Intelligent Booking.**

MeetOps is an AI-powered meeting room booking and resource management SaaS platform designed to simplify workplace scheduling through natural-language AI interaction, real-time availability tracking, intelligent conflict detection, and automated booking workflows.

Instead of manually navigating calendars and booking forms, users can describe their meeting requirements in natural language. The integrated AI assistant understands their requests, retrieves live resource information, identifies suitable rooms, and executes booking operations after user confirmation.

**Live Demo:** https://meeetops.vercel.app

**GitHub Repository:** https://github.com/Debjitds/Meet-Ops

**Hackathon:** SLAY HACKS 2026

---

## 1. The Problem

Organizations frequently struggle with managing shared meeting rooms and resources.

Traditional booking processes often involve manual coordination, spreadsheets, scattered calendars, and approval workflows. These approaches can lead to:

- Double bookings and scheduling conflicts.
- Time-consuming room searches.
- Poor visibility into resource availability.
- Inefficient resource utilization.
- Delays in booking approvals.
- Difficulty managing multiple rooms and organizational resources.

MeetOps addresses these problems by bringing resource management, intelligent scheduling, and AI-powered booking assistance into one centralized platform.

## 2. Key Features

### AI-Powered Booking Assistant

MeetOps integrates Google Gemini models through Supabase Edge Functions to provide a conversational booking experience.

Users can describe their requirements naturally, for example:

> Find a meeting room for 6 people tomorrow between 2 PM and 3 PM.

The AI assistant can:

- Understand natural-language booking requests.
- Retrieve live room and booking information.
- Check room availability.
- Identify suitable resources based on capacity and availability.
- Propose booking details and request user confirmation.
- Create confirmed bookings directly through the backend.
- Retrieve information about the user's bookings.
- Cancel the user's own bookings.
- Generate meeting agendas through conversational interaction.

### Intelligent Booking Management

- Single-day and multi-day booking support.
- Real-time availability and conflict checking.
- Detection of overlapping booking requests.
- Alternative room suggestions when conflicts occur.
- Booking status and lifecycle tracking.
- Approval, rejection, and cancellation workflows.
- Booking history and PDF export.

### Role-Based Access Control

MeetOps supports three user roles:

| Role | Responsibilities |
|---|---|
| User | Browse resources, create bookings, manage personal bookings. |
| Manager | Review booking requests and approve, reject, or manage bookings. |
| Admin | Manage resources, users, roles, and organizational booking operations. |

### AI-Powered Operational Intelligence

Additional AI functionality includes:

- **Meeting Agenda Generation:** Generate structured meeting agendas containing objectives, discussion points, time-boxed items, and action items.
- **Conflict Explanations:** Understand why a booking request conflicts with existing bookings.
- **Alternative Room Suggestions:** Discover other suitable rooms when the requested resource is unavailable.
- **Admin Insights:** Generate AI-powered summaries of booking activity and resource utilization.

### Real-Time Calendar & Notifications

- Shared organizational booking calendar.
- Month, week, day, and agenda views.
- Live updates using Supabase Realtime.
- Booking lifecycle notifications.
- Notification read/unread tracking.

### Multilingual Experience

MeetOps supports 10 languages:

- English
- Bengali
- Hindi
- Tamil
- Spanish
- French
- Arabic
- Chinese
- Japanese
- German

Arabic also includes right-to-left (RTL) interface support.

## 3. Technology Stack

### Frontend
- React 18
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui
- Radix UI
- React Router

### Backend & Database
- Supabase
- PostgreSQL
- Supabase Authentication
- Supabase Row-Level Security (RLS)
- Supabase Edge Functions
- Supabase Realtime

### Artificial Intelligence
- Google Gemini API
- Gemini 2.5 Flash
- AI-powered natural-language interaction
- AI-assisted booking and operational insights

### Additional Libraries
- react-big-calendar
- date-fns
- jsPDF
- jsPDF AutoTable
- Lucide React
- Sonner

### Deployment
- Vercel

## 4. System Architecture

MeetOps uses a frontend-backend architecture with Supabase providing authentication, database operations, real-time functionality, and server-side AI integrations.

```text
                    MeetOps
                       |
             React + TypeScript
                       |
          ---------------------------
          |            |            |
       Dashboard    Booking       Calendar
          |         Interface        |
          |            |             |
          ------ Supabase -----------
                       |
          ---------------------------
          |            |            |
        Auth       PostgreSQL    Realtime
                       |
                Supabase Edge
                  Functions
                       |
                Google Gemini
                       |
             AI-Assisted Operations
```

The AI assistant communicates with backend Edge Functions, which retrieve relevant live application data and execute supported booking operations.

## 5. Installation & Local Development

### Prerequisites

Make sure you have installed:

- Node.js 20 or later.
- npm 10 or later.
- Git.
- A Supabase project.
- A Google Gemini API key.

### Step 1: Clone the repository

```bash
git clone https://github.com/Debjitds/Meet-Ops.git
```

### Step 2: Navigate into the project

```bash
cd Meet-Ops
```

### Step 3: Install dependencies

```bash
npm install
```

### Step 4: Configure environment variables

Create a `.env` file in the project root.

Configure the Supabase project URL and public anonymous key using the exact environment variable names expected by:

```text
src/db/supabase.ts
```

Example values:

```env
YOUR_SUPABASE_URL_VARIABLE=your_supabase_project_url
YOUR_SUPABASE_ANON_KEY_VARIABLE=your_supabase_anon_key
```

Replace the example variable names with those actually used by the application.

**Security note:** Never expose your Supabase service-role key or Gemini API key in frontend environment variables or commit secrets to GitHub.

### Step 5: Configure Supabase

Apply the database migrations located in:

```text
supabase/migrations/
```

Apply migrations `00001` through `00011` in their intended order.

Configure the Gemini API key as a secure Supabase Edge Function secret, using the secret name expected by the function code.

### Step 6: Deploy the Edge Functions

The following Edge Functions are required for the corresponding application features:

```text
chat-assistant
create-multi-day-booking
generate-agenda
generate-conflict-explanation
generate-admin-insights
update-booking-statuses
```

Deploy them to your Supabase project using the Supabase CLI.

Example:

```bash
supabase functions deploy chat-assistant
```

Repeat for the other required functions.

The `translate-text` function is an optional, on-demand translation utility.

### Step 7: Start the development server

```bash
npm run dev
```

Open the local URL displayed in your terminal.

### Step 8: Build for production

```bash
npm run build
```

Check `package.json` for the available scripts and use the configured commands if they differ.

## 6. Booking Workflow

MeetOps supports both traditional booking and AI-assisted booking.

### Traditional Booking

```text
Select Resource
       |
Select Date & Time
       |
Enter Meeting Details
       |
Check Availability
       |
Submit Booking
       |
Pending Approval
       |
Manager/Admin Review
       |
Approved / Rejected
```

### AI-Assisted Booking

```text
Natural Language Request
          |
    Gemini AI Assistant
          |
  Retrieve Live Room Data
          |
   Check Availability
          |
    Propose Booking
          |
 User Confirmation (Yes)
          |
   Execute Booking
          |
   Approved Booking
```

**Note:** Bookings created through the traditional booking form start as pending. AI-assisted bookings are automatically approved after the user confirms the proposed booking. These are separate workflows in the current implementation.

## 7. Project Structure

```text
Meet-Ops/
|
├── public/
|   └── images/
|
├── src/
|   ├── components/
|   |   ├── ai/
|   |   ├── layouts/
|   |   ├── language/
|   |   └── ui/
|   |
|   ├── contexts/
|   ├── i18n/
|   ├── hooks/
|   ├── lib/
|   ├── db/
|   ├── pages/
|   └── types/
|
├── supabase/
|   ├── migrations/
|   └── functions/
|
├── package.json
├── vite.config.ts
├── vercel.json
└── README.md
```

## 8. Security & Reliability

MeetOps uses Supabase to provide authentication, PostgreSQL data management, and Row-Level Security.

Important security considerations include:

- Role-aware application access.
- Protected application routes.
- Supabase Row-Level Security policies.
- Server-side validation through Edge Functions.
- Booking ownership checks for cancellation operations.
- Validation of booking conflicts before submission.
- Protection of API credentials through secure backend configuration.

## 9. Current Limitations

The current release focuses on core meeting-room and resource-booking operations.

The following capabilities are not implemented in this release:

- Google Calendar and Outlook integration.
- Recurring bookings.
- Email and push notifications.
- Payment and billing functionality.
- Native mobile applications.
- Advanced predictive resource analytics.
- Booking modification/rescheduling of existing bookings.
- Persistent AI chat history across sessions.
- Resource availability-hours enforcement through the booking flow.

These areas can be considered for future development.

## 10. Future Improvements

Potential future enhancements include:

- Google Calendar and Microsoft Outlook integration.
- Recurring meeting scheduling.
- Advanced resource utilization analytics.
- More sophisticated AI scheduling recommendations.
- Persistent conversational booking history.
- Automated reminders and external notifications.
- Advanced organizational scheduling policies.

## 11. Hackathon Submission

**SLAY HACKS 2026**

MeetOps is submitted as an AI-focused software project demonstrating how natural-language AI interaction can improve everyday organizational resource management.

The project combines real-time application data, intelligent scheduling, and AI-assisted booking execution to make workplace meeting coordination more efficient.

---

**MeetOps — Smarter Meetings. Intelligent Booking.**

Built with React, TypeScript, Supabase, PostgreSQL, and Google Gemini.