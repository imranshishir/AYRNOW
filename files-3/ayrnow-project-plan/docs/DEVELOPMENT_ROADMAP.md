# 🗺️ AYRNOW — Development Roadmap

> **3-Phase Build Plan with Epics, Tasks, and Acceptance Criteria**

---

## Overview

| Phase | Duration | Goal | Priority |
|-------|----------|------|----------|
| **Phase 1 — MVP** | Weeks 1–2 | Landlords collect rent, tenants pay | 🔴 Critical |
| **Phase 2 — Engagement** | Weeks 3–4 | Sticky features (maintenance, SOS, docs) | 🟡 High |
| **Phase 3 — Competitive Moat** | Month 2+ | AI, contractors, mobile, security | 🟢 Medium |

---

## Phase 1 — MVP Launch (Weeks 1–2)

> **Goal:** A working app where landlords can invite tenants and tenants can pay rent online.

---

### Epic 1.1: Project Setup & Infrastructure

**Duration:** Day 1 (4 hours)

| # | Task | Priority | Est. Hours |
|---|------|----------|-----------|
| 1.1.1 | Initialize Next.js 15 project with TypeScript, Tailwind CSS, shadcn/ui | 🔴 Critical | 1h |
| 1.1.2 | Configure Supabase client library and environment variables | 🔴 Critical | 1h |
| 1.1.3 | Set up project folder structure (app router, components, lib, types) | 🔴 Critical | 0.5h |
| 1.1.4 | Configure Vercel deployment from GitHub (auto-deploy on push) | 🟡 High | 0.5h |
| 1.1.5 | Install core dependencies: react-hook-form, zod, @stripe/stripe-js, recharts, lucide-react | 🔴 Critical | 0.5h |
| 1.1.6 | Create shared layout with navigation shell (sidebar + header) | 🟡 High | 1h |

**Acceptance Criteria:**
- [ ] `npm run dev` starts without errors
- [ ] App deploys to Vercel on git push
- [ ] Supabase connection verified (can read from database)
- [ ] Tailwind and shadcn/ui components render correctly
- [ ] Folder structure follows Next.js 15 App Router conventions

---

### Epic 1.2: Authentication System

**Duration:** Day 1–2 (8 hours)

| # | Task | Priority | Est. Hours |
|---|------|----------|-----------|
| 1.2.1 | Build Sign Up page (name, email, password, confirm password) | 🔴 Critical | 2h |
| 1.2.2 | Build Login page (email, password) | 🔴 Critical | 1.5h |
| 1.2.3 | Implement Supabase Auth signup with email verification | 🔴 Critical | 1h |
| 1.2.4 | Implement Supabase Auth login with session management | 🔴 Critical | 1h |
| 1.2.5 | Build Role Selection screen (landlord, tenant, contractor, guard) | 🔴 Critical | 1h |
| 1.2.6 | Create profile record in `profiles` table after signup | 🔴 Critical | 0.5h |
| 1.2.7 | Build Password Reset flow (request + reset page) | 🟡 High | 1h |
| 1.2.8 | Implement protected routes middleware (redirect if not authenticated) | 🔴 Critical | 1h |
| 1.2.9 | Implement role-based routing (landlord → dashboard, tenant → tenant dashboard) | 🔴 Critical | 0.5h |
| 1.2.10 | Build Email Verification prompt screen with resend option | 🟡 High | 0.5h |

**Acceptance Criteria:**
- [ ] Users can sign up with email/password
- [ ] Email verification sent and verified
- [ ] Users can log in and are routed by role
- [ ] Password reset sends email and works end-to-end
- [ ] Unauthenticated users redirected to login
- [ ] Profile record created in database on signup

---

### Epic 1.3: Property Management

**Duration:** Day 3 (5 hours)

| # | Task | Priority | Est. Hours |
|---|------|----------|-----------|
| 1.3.1 | Build Landlord Dashboard with summary cards (total properties, units, revenue, open tickets) | 🔴 Critical | 2h |
| 1.3.2 | Build "Add Property" form (name, type, address, settings) | 🔴 Critical | 2h |
| 1.3.3 | Build Properties List page with search and filter | 🔴 Critical | 1.5h |
| 1.3.4 | Build Property Detail page (units list, occupancy, quick actions) | 🔴 Critical | 2h |
| 1.3.5 | Build Edit Property page | 🟡 High | 1h |
| 1.3.6 | Implement Supabase CRUD operations for properties table | 🔴 Critical | 1h |
| 1.3.7 | Add form validation with Zod schemas | 🟡 High | 0.5h |

**Acceptance Criteria:**
- [ ] Landlord can add a property with all fields
- [ ] Landlord can view all their properties
- [ ] Landlord can edit property details
- [ ] Property types selectable: single-family, apartment, mall, land, mixed-use
- [ ] Form validation prevents invalid submissions
- [ ] Properties scoped to logged-in landlord (RLS)

---

### Epic 1.4: Unit Management

**Duration:** Day 3–4 (4 hours)

| # | Task | Priority | Est. Hours |
|---|------|----------|-----------|
| 1.4.1 | Build "Add Unit" form (unit number, bedrooms, bathrooms, sqft, base rent) | 🔴 Critical | 1.5h |
| 1.4.2 | Build Unit List within Property Detail page | 🔴 Critical | 1h |
| 1.4.3 | Build Unit Detail page (tenant info, rent history, status) | 🔴 Critical | 1.5h |
| 1.4.4 | Build Edit Unit page | 🟡 High | 1h |
| 1.4.5 | Implement unit status management (vacant, occupied, maintenance, reserved) | 🟡 High | 0.5h |
| 1.4.6 | Implement Supabase CRUD for units table | 🔴 Critical | 0.5h |

**Acceptance Criteria:**
- [ ] Can add units to a property
- [ ] Can edit unit details and rent amount
- [ ] Unit status displays correctly
- [ ] Units appear in property detail view
- [ ] Occupancy count updates on dashboard

---

### Epic 1.5: Tenant Invite System

**Duration:** Day 4–5 (6 hours)

| # | Task | Priority | Est. Hours |
|---|------|----------|-----------|
| 1.5.1 | Build "Invite Tenant" form (email, unit, rent amount, lease start/end) | 🔴 Critical | 1.5h |
| 1.5.2 | Create invite token generation and storage in `invites` table | 🔴 Critical | 1h |
| 1.5.3 | Create API route to send invite email via Resend | 🔴 Critical | 1.5h |
| 1.5.4 | Build Tenant Signup page (from invite link) with pre-filled unit info | 🔴 Critical | 1.5h |
| 1.5.5 | Auto-create lease record upon tenant acceptance | 🔴 Critical | 1h |
| 1.5.6 | Build Tenants List page for landlord | 🟡 High | 1h |
| 1.5.7 | Build Tenant Detail page (contact, payment history, lease) | 🟡 High | 1h |
| 1.5.8 | Update unit status to "occupied" when tenant accepts | 🔴 Critical | 0.5h |

**Acceptance Criteria:**
- [ ] Landlord can invite tenant by email
- [ ] Tenant receives branded invite email
- [ ] Tenant can click link, sign up, and see their unit
- [ ] Lease auto-created with correct terms
- [ ] Unit status updates to "occupied"
- [ ] Landlord sees tenant in their tenants list

---

### Epic 1.6: Rent Tracking & Collection

**Duration:** Day 5–7 (12 hours)

| # | Task | Priority | Est. Hours |
|---|------|----------|-----------|
| 1.6.1 | Build auto-generation of monthly rent entries from active leases | 🔴 Critical | 2h |
| 1.6.2 | Build Rent Board page (all units with rent status: paid, pending, overdue) | 🔴 Critical | 2h |
| 1.6.3 | Build Tenant Dashboard with "Rent Due" card and amount | 🔴 Critical | 1.5h |
| 1.6.4 | Build "Pay Now" flow — create Stripe Checkout session via API route | 🔴 Critical | 2h |
| 1.6.5 | Implement Stripe webhook handler (payment_intent.succeeded) | 🔴 Critical | 2h |
| 1.6.6 | Auto-update rent_entry status and create ledger entry on payment success | 🔴 Critical | 1.5h |
| 1.6.7 | Build Payment History page for tenant | 🟡 High | 1h |
| 1.6.8 | Build Payment Confirmation / Receipt page | 🟡 High | 1h |
| 1.6.9 | Send email receipt to tenant via Resend on successful payment | 🟡 High | 1h |
| 1.6.10 | Send push notification to landlord on payment received | 🟡 High | 0.5h |
| 1.6.11 | Build Manual Payment recording (cash/check) for landlord | 🟢 Medium | 1h |
| 1.6.12 | Implement late fee calculation logic | 🟡 High | 1h |

**Acceptance Criteria:**
- [ ] Rent entries auto-generated monthly
- [ ] Landlord sees who paid and who didn't
- [ ] Tenant can pay with Stripe (card works end-to-end)
- [ ] Webhook updates database automatically
- [ ] Ledger entry created for every payment
- [ ] Tenant sees payment history and receipt
- [ ] Late fees calculated after grace period

---

### Epic 1.7: Accounting Ledger & Basic Reports

**Duration:** Day 7 (4 hours)

| # | Task | Priority | Est. Hours |
|---|------|----------|-----------|
| 1.7.1 | Build Ledger View page with search, date filter, type filter | 🔴 Critical | 2h |
| 1.7.2 | Build Transaction Detail page | 🟡 High | 0.5h |
| 1.7.3 | Build Create Adjustment form (references original entry) | 🟡 High | 1h |
| 1.7.4 | Build basic P&L Report page with date range selector | 🟡 High | 2h |
| 1.7.5 | Build Rent Roll Report page | 🟡 High | 1h |
| 1.7.6 | Add CSV export for reports | 🟢 Medium | 1h |

**Acceptance Criteria:**
- [ ] All financial transactions visible in ledger
- [ ] Can filter by date, type, and property
- [ ] Can create adjustments (not delete entries)
- [ ] P&L shows income vs expenses
- [ ] Rent Roll shows all units with status
- [ ] CSV export works

---

## Phase 2 — Engagement Features (Weeks 3–4)

> **Goal:** Make the platform sticky with maintenance, emergency, and communication features.

---

### Epic 2.1: Work Order System

**Duration:** Day 8–9 (10 hours)

| # | Task | Priority | Est. Hours |
|---|------|----------|-----------|
| 2.1.1 | Build "Create Work Order" form for tenant (title, category, priority, photos) | 🔴 Critical | 2h |
| 2.1.2 | Build Maintenance Inbox for landlord (all work orders with filters) | 🔴 Critical | 2h |
| 2.1.3 | Build Work Order Detail page (full info, photos, status history) | 🔴 Critical | 2h |
| 2.1.4 | Implement status lifecycle: Open → Approved → Assigned → In Progress → Completed → Closed | 🔴 Critical | 1.5h |
| 2.1.5 | Build landlord approval flow (approve/reject with reason) | 🟡 High | 1h |
| 2.1.6 | Build "Assign Contractor" interface | 🟡 High | 1h |
| 2.1.7 | Photo upload to Supabase Storage | 🟡 High | 1h |
| 2.1.8 | Build "My Requests" view for tenant | 🟡 High | 1h |
| 2.1.9 | Notification on work order status change | 🟢 Medium | 0.5h |

**Acceptance Criteria:**
- [ ] Tenant can create work order with photos
- [ ] Landlord sees all work orders with priority
- [ ] Status flows through complete lifecycle
- [ ] Photos upload and display correctly
- [ ] Notifications sent on status changes

---

### Epic 2.2: SOS Emergency System

**Duration:** Day 10 (6 hours)

| # | Task | Priority | Est. Hours |
|---|------|----------|-----------|
| 2.2.1 | Build SOS button (prominent red) on tenant dashboard | 🔴 Critical | 0.5h |
| 2.2.2 | Build emergency type selector and description form | 🔴 Critical | 1h |
| 2.2.3 | Implement GPS location capture | 🔴 Critical | 1h |
| 2.2.4 | Create SOS alert record in database | 🔴 Critical | 0.5h |
| 2.2.5 | Implement real-time WebSocket notification to landlord | 🔴 Critical | 1h |
| 2.2.6 | Implement SMS escalation via Twilio | 🔴 Critical | 1h |
| 2.2.7 | Build SOS Alerts page for landlord (active and past) | 🟡 High | 1h |
| 2.2.8 | Build SOS Active page for tenant (real-time status) | 🟡 High | 1h |
| 2.2.9 | Build acknowledgment and resolution flow | 🟡 High | 1h |

**Acceptance Criteria:**
- [ ] Tenant can trigger SOS with one tap
- [ ] GPS coordinates captured automatically
- [ ] Landlord receives real-time push notification
- [ ] SMS sent to landlord via Twilio
- [ ] Tenant sees live status updates
- [ ] Alert can be acknowledged and resolved

---

### Epic 2.3: Document Management

**Duration:** Day 11 (4 hours)

| # | Task | Priority | Est. Hours |
|---|------|----------|-----------|
| 2.3.1 | Build Document Upload page with type and entity selection | 🟡 High | 1.5h |
| 2.3.2 | Build Documents List page with filters | 🟡 High | 1h |
| 2.3.3 | Build in-app Document Viewer (PDF/image) | 🟡 High | 1.5h |
| 2.3.4 | Implement Supabase Storage upload/download | 🟡 High | 1h |
| 2.3.5 | Build tenant document upload (own docs) | 🟢 Medium | 0.5h |

**Acceptance Criteria:**
- [ ] Can upload PDF, JPG, PNG, DOCX (max 50MB)
- [ ] Documents categorized by type and entity
- [ ] Can view documents in-app
- [ ] Can download any document

---

### Epic 2.4: Community Feed & Events

**Duration:** Day 11–12 (6 hours)

| # | Task | Priority | Est. Hours |
|---|------|----------|-----------|
| 2.4.1 | Build Community Feed page (property-scoped) | 🟡 High | 1.5h |
| 2.4.2 | Build Create Post form (text + image) | 🟡 High | 1h |
| 2.4.3 | Build Post Detail with comments | 🟡 High | 1h |
| 2.4.4 | Build Events Board tab | 🟡 High | 1.5h |
| 2.4.5 | Build Create Event form (type, date, location, RSVP) | 🟡 High | 1h |
| 2.4.6 | Build Event Detail with RSVP tracking | 🟡 High | 1h |
| 2.4.7 | Landlord moderation tools (pin, delete) | 🟢 Medium | 0.5h |

**Acceptance Criteria:**
- [ ] Feed scoped to property (only that property's users see posts)
- [ ] Can create posts with images
- [ ] Comments work
- [ ] Events display with RSVP
- [ ] Landlord can moderate

---

### Epic 2.5: Building Alerts & Notifications

**Duration:** Day 12 (6 hours)

| # | Task | Priority | Est. Hours |
|---|------|----------|-----------|
| 2.5.1 | Build Building Alerts tab (create, view, history) | 🔴 Critical | 1.5h |
| 2.5.2 | Build Create Alert form (category, severity, affected units, description) | 🔴 Critical | 1.5h |
| 2.5.3 | Implement critical alert banner on all screens | 🔴 Critical | 1h |
| 2.5.4 | Build alert status updates and resolution flow | 🟡 High | 1h |
| 2.5.5 | Implement push notification system (Expo Push) | 🟡 High | 1.5h |
| 2.5.6 | Implement email notifications via Resend | 🟡 High | 1h |
| 2.5.7 | Build Notification Preferences page | 🟢 Medium | 0.5h |
| 2.5.8 | Build Notifications List page (read/unread) | 🟡 High | 1h |

**Acceptance Criteria:**
- [ ] Landlord can create building alerts with severity
- [ ] Critical alerts show red banner on all screens
- [ ] Tenants receive push + email for critical alerts
- [ ] Alerts can be updated and resolved
- [ ] Users can set notification preferences

---

## Phase 3 — Competitive Moat (Month 2+)

> **Goal:** Differentiate with AI, contractor marketplace, mobile apps, and security guard module.

---

### Epic 3.1: Contractor Platform

**Duration:** Weeks 5–6 (20 hours)

| # | Task | Priority | Est. Hours |
|---|------|----------|-----------|
| 3.1.1 | Build Contractor Profile Setup page | 🟡 High | 2h |
| 3.1.2 | Build Jobs Feed (available work orders in area) | 🟡 High | 2h |
| 3.1.3 | Build Job Detail page | 🟡 High | 1.5h |
| 3.1.4 | Build Submit Bid form | 🟡 High | 1.5h |
| 3.1.5 | Build bid review interface for landlord | 🟡 High | 2h |
| 3.1.6 | Build active job progress tracking | 🟡 High | 1.5h |
| 3.1.7 | Build completion upload (before/after photos) | 🟡 High | 1h |
| 3.1.8 | Build Invoice Submission form | 🟡 High | 1.5h |
| 3.1.9 | Build invoice review and approval for landlord | 🟡 High | 1h |
| 3.1.10 | Implement Stripe Connect for contractor payouts | 🟡 High | 3h |
| 3.1.11 | Build Rating/Review system | 🟡 High | 1.5h |
| 3.1.12 | Build Contractor Dashboard (jobs, earnings, rating) | 🟡 High | 2h |

**Acceptance Criteria:**
- [ ] Contractor can create profile and browse jobs
- [ ] Bidding system works end-to-end
- [ ] Landlord can compare and accept bids
- [ ] Invoice submission and approval works
- [ ] Stripe Connect pays contractors
- [ ] Rating system functional

---

### Epic 3.2: AI Features

**Duration:** Weeks 7–8 (16 hours)

| # | Task | Priority | Est. Hours |
|---|------|----------|-----------|
| 3.2.1 | Build AI Chat interface (chat bubbles, input, streaming) | 🟡 High | 3h |
| 3.2.2 | Create ai-chat Edge Function (context gathering + OpenAI call) | 🟡 High | 3h |
| 3.2.3 | Build AI Lease Generator interface | 🟡 High | 2h |
| 3.2.4 | Create generate-lease Edge Function (template + GPT-4 + PDF output) | 🟡 High | 3h |
| 3.2.5 | Implement AI Rent Reminders (smart, personalized) | 🟢 Medium | 2h |
| 3.2.6 | Build AI Financial Insights dashboard | 🟢 Medium | 3h |

**Acceptance Criteria:**
- [ ] Chat assistant responds with context-aware answers
- [ ] Streaming responses for natural feel
- [ ] Lease generator produces PDF document
- [ ] Rent reminders send at optimal times
- [ ] Financial insights provide actionable recommendations

---

### Epic 3.3: Native Mobile Apps (Expo)

**Duration:** Weeks 9–10 (20 hours)

| # | Task | Priority | Est. Hours |
|---|------|----------|-----------|
| 3.3.1 | Initialize Expo project with TypeScript and NativeWind | 🟡 High | 2h |
| 3.3.2 | Configure Supabase client for React Native | 🟡 High | 1h |
| 3.3.3 | Build Auth screens (signup, login, role selection) | 🟡 High | 3h |
| 3.3.4 | Build Tenant Dashboard with SOS button | 🔴 Critical | 2h |
| 3.3.5 | Build Pay Rent screen with Stripe | 🔴 Critical | 2h |
| 3.3.6 | Build Maintenance Request screens | 🟡 High | 2h |
| 3.3.7 | Build Community/Events/Alerts screens | 🟡 High | 2h |
| 3.3.8 | Implement native push notifications (Expo Push) | 🔴 Critical | 2h |
| 3.3.9 | Implement GPS location for SOS | 🔴 Critical | 1h |
| 3.3.10 | Build Contractor job screens | 🟡 High | 2h |
| 3.3.11 | Configure Expo EAS builds for iOS + Android | 🟡 High | 2h |

**Acceptance Criteria:**
- [ ] App runs on iOS and Android
- [ ] All core tenant features work natively
- [ ] Push notifications delivered
- [ ] GPS works for SOS
- [ ] Stripe payment works in-app

---

### Epic 3.4: Security Guard Module

**Duration:** Weeks 11–12 (10 hours)

| # | Task | Priority | Est. Hours |
|---|------|----------|-----------|
| 3.4.1 | Build Guard Dashboard (active alerts, pending approvals) | 🟢 Medium | 2h |
| 3.4.2 | Build SOS Alert Queue with real-time updates | 🟢 Medium | 2h |
| 3.4.3 | Build SOS response flow (acknowledge, navigate, resolve) | 🟢 Medium | 1.5h |
| 3.4.4 | Build Visitor Approvals Queue | 🟢 Medium | 1.5h |
| 3.4.5 | Build Approval Detail (verify, approve/deny) | 🟢 Medium | 1h |
| 3.4.6 | Build Access Log (entry/exit events) | 🟢 Medium | 1h |
| 3.4.7 | Build Incident Report creation | 🟢 Medium | 1h |

**Acceptance Criteria:**
- [ ] Guard sees SOS alerts in real-time
- [ ] Can acknowledge and resolve SOS
- [ ] Visitor approval flow works
- [ ] Access log tracks all events
- [ ] Incident reports with photos

---

### Epic 3.5: Polish, Testing & Launch

**Duration:** Weeks 13–14 (10 hours)

| # | Task | Priority | Est. Hours |
|---|------|----------|-----------|
| 3.5.1 | End-to-end testing of all user flows | 🔴 Critical | 3h |
| 3.5.2 | Performance optimization (lazy loading, caching) | 🟡 High | 2h |
| 3.5.3 | Error handling and Sentry integration | 🟡 High | 1.5h |
| 3.5.4 | Responsive design review (mobile web) | 🟡 High | 1h |
| 3.5.5 | App Store submission preparation (screenshots, descriptions) | 🟡 High | 1.5h |
| 3.5.6 | Marketing landing page for ayrnow.com | 🟡 High | 2h |
| 3.5.7 | Final deploy to production | 🔴 Critical | 0.5h |

---

## Summary Statistics

| Metric | Count |
|--------|-------|
| **Total Epics** | 14 |
| **Total Tasks** | 97 |
| **Phase 1 Tasks** | 43 (Critical) |
| **Phase 2 Tasks** | 29 (High) |
| **Phase 3 Tasks** | 25 (Medium) |
| **Estimated Total Hours** | ~170 hours |
