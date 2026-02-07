# ✅ AYRNOW — GitHub Issues Task List

> **97 tasks organized by epic. Create these as GitHub Issues with the provided labels.**
>
> **How to use:** Create each task as a GitHub Issue. Use the labels and milestone columns for organization. You can bulk-create these using the [GitHub CLI](https://cli.github.com/) or create them manually.

---

## Labels to Create First

| Label | Color | Description |
|-------|-------|-------------|
| `phase-1` | `#d73a4a` | Phase 1 — MVP (Weeks 1–2) |
| `phase-2` | `#f9d0c4` | Phase 2 — Engagement (Weeks 3–4) |
| `phase-3` | `#0e8a16` | Phase 3 — Competitive Moat (Month 2+) |
| `epic:setup` | `#1d76db` | Project Setup & Infrastructure |
| `epic:auth` | `#1d76db` | Authentication System |
| `epic:property` | `#1d76db` | Property Management |
| `epic:unit` | `#1d76db` | Unit Management |
| `epic:tenant` | `#1d76db` | Tenant Invite System |
| `epic:rent` | `#1d76db` | Rent Collection |
| `epic:ledger` | `#1d76db` | Accounting Ledger & Reports |
| `epic:workorder` | `#1d76db` | Work Order System |
| `epic:sos` | `#1d76db` | SOS Emergency System |
| `epic:document` | `#1d76db` | Document Management |
| `epic:community` | `#1d76db` | Community, Events & Alerts |
| `epic:notification` | `#1d76db` | Notifications |
| `epic:contractor` | `#1d76db` | Contractor Platform |
| `epic:ai` | `#1d76db` | AI Features |
| `epic:mobile` | `#1d76db` | Mobile Apps |
| `epic:security` | `#1d76db` | Security Guard Module |
| `epic:launch` | `#1d76db` | Polish & Launch |
| `priority:critical` | `#b60205` | Must have for launch |
| `priority:high` | `#d93f0b` | Important but not blocking |
| `priority:medium` | `#fbca04` | Nice to have |
| `frontend` | `#bfd4f2` | Frontend task |
| `backend` | `#c5def5` | Backend task |
| `design` | `#d4c5f9` | Design task |

---

## Milestones to Create

| Milestone | Due Date | Description |
|-----------|----------|-------------|
| Phase 1 — MVP | Week 2 | Landlords collect rent, tenants pay |
| Phase 2 — Engagement | Week 4 | Maintenance, SOS, documents, community |
| Phase 3 — Competitive Moat | Month 2+ | AI, contractors, mobile, security |

---

## Phase 1 Tasks (43 tasks)

### Epic: Project Setup & Infrastructure

- [ ] **[1.1.1]** Initialize Next.js 15 project with TypeScript, Tailwind CSS, shadcn/ui `phase-1` `epic:setup` `priority:critical`
- [ ] **[1.1.2]** Configure Supabase client library and environment variables `phase-1` `epic:setup` `priority:critical`
- [ ] **[1.1.3]** Set up project folder structure (app router, components, lib, types) `phase-1` `epic:setup` `priority:critical`
- [ ] **[1.1.4]** Configure Vercel deployment from GitHub `phase-1` `epic:setup` `priority:high`
- [ ] **[1.1.5]** Install core dependencies (react-hook-form, zod, stripe, recharts, lucide-react) `phase-1` `epic:setup` `priority:critical`
- [ ] **[1.1.6]** Create shared layout with navigation shell (sidebar + header) `phase-1` `epic:setup` `priority:high`

### Epic: Authentication System

- [ ] **[1.2.1]** Build Sign Up page (name, email, password, confirm) `phase-1` `epic:auth` `priority:critical` `frontend`
- [ ] **[1.2.2]** Build Login page (email, password) `phase-1` `epic:auth` `priority:critical` `frontend`
- [ ] **[1.2.3]** Implement Supabase Auth signup with email verification `phase-1` `epic:auth` `priority:critical` `backend`
- [ ] **[1.2.4]** Implement Supabase Auth login with session management `phase-1` `epic:auth` `priority:critical` `backend`
- [ ] **[1.2.5]** Build Role Selection screen `phase-1` `epic:auth` `priority:critical` `frontend`
- [ ] **[1.2.6]** Create profile record in profiles table after signup `phase-1` `epic:auth` `priority:critical` `backend`
- [ ] **[1.2.7]** Build Password Reset flow (request + reset page) `phase-1` `epic:auth` `priority:high` `frontend`
- [ ] **[1.2.8]** Implement protected routes middleware `phase-1` `epic:auth` `priority:critical` `backend`
- [ ] **[1.2.9]** Implement role-based routing `phase-1` `epic:auth` `priority:critical` `backend`
- [ ] **[1.2.10]** Build Email Verification prompt screen `phase-1` `epic:auth` `priority:high` `frontend`

### Epic: Property Management

- [ ] **[1.3.1]** Build Landlord Dashboard with summary cards `phase-1` `epic:property` `priority:critical` `frontend`
- [ ] **[1.3.2]** Build "Add Property" form `phase-1` `epic:property` `priority:critical` `frontend`
- [ ] **[1.3.3]** Build Properties List page with search and filter `phase-1` `epic:property` `priority:critical` `frontend`
- [ ] **[1.3.4]** Build Property Detail page `phase-1` `epic:property` `priority:critical` `frontend`
- [ ] **[1.3.5]** Build Edit Property page `phase-1` `epic:property` `priority:high` `frontend`
- [ ] **[1.3.6]** Implement Supabase CRUD for properties table `phase-1` `epic:property` `priority:critical` `backend`
- [ ] **[1.3.7]** Add form validation with Zod schemas `phase-1` `epic:property` `priority:high` `backend`

### Epic: Unit Management

- [ ] **[1.4.1]** Build "Add Unit" form `phase-1` `epic:unit` `priority:critical` `frontend`
- [ ] **[1.4.2]** Build Unit List within Property Detail `phase-1` `epic:unit` `priority:critical` `frontend`
- [ ] **[1.4.3]** Build Unit Detail page `phase-1` `epic:unit` `priority:critical` `frontend`
- [ ] **[1.4.4]** Build Edit Unit page `phase-1` `epic:unit` `priority:high` `frontend`
- [ ] **[1.4.5]** Implement unit status management `phase-1` `epic:unit` `priority:high` `backend`
- [ ] **[1.4.6]** Implement Supabase CRUD for units table `phase-1` `epic:unit` `priority:critical` `backend`

### Epic: Tenant Invite System

- [ ] **[1.5.1]** Build "Invite Tenant" form `phase-1` `epic:tenant` `priority:critical` `frontend`
- [ ] **[1.5.2]** Create invite token generation and storage `phase-1` `epic:tenant` `priority:critical` `backend`
- [ ] **[1.5.3]** Create API route to send invite email via Resend `phase-1` `epic:tenant` `priority:critical` `backend`
- [ ] **[1.5.4]** Build Tenant Signup page (from invite link) `phase-1` `epic:tenant` `priority:critical` `frontend`
- [ ] **[1.5.5]** Auto-create lease record upon tenant acceptance `phase-1` `epic:tenant` `priority:critical` `backend`
- [ ] **[1.5.6]** Build Tenants List page `phase-1` `epic:tenant` `priority:high` `frontend`
- [ ] **[1.5.7]** Build Tenant Detail page `phase-1` `epic:tenant` `priority:high` `frontend`
- [ ] **[1.5.8]** Update unit status to "occupied" on acceptance `phase-1` `epic:tenant` `priority:critical` `backend`

### Epic: Rent Collection

- [ ] **[1.6.1]** Build auto-generation of monthly rent entries `phase-1` `epic:rent` `priority:critical` `backend`
- [ ] **[1.6.2]** Build Rent Board page `phase-1` `epic:rent` `priority:critical` `frontend`
- [ ] **[1.6.3]** Build Tenant Dashboard with "Rent Due" card `phase-1` `epic:rent` `priority:critical` `frontend`
- [ ] **[1.6.4]** Build "Pay Now" flow — Stripe Checkout session `phase-1` `epic:rent` `priority:critical` `backend`
- [ ] **[1.6.5]** Implement Stripe webhook handler `phase-1` `epic:rent` `priority:critical` `backend`
- [ ] **[1.6.6]** Auto-update rent status and create ledger entry on payment `phase-1` `epic:rent` `priority:critical` `backend`
- [ ] **[1.6.7]** Build Payment History page `phase-1` `epic:rent` `priority:high` `frontend`
- [ ] **[1.6.8]** Build Payment Confirmation / Receipt page `phase-1` `epic:rent` `priority:high` `frontend`
- [ ] **[1.6.9]** Send email receipt via Resend `phase-1` `epic:rent` `priority:high` `backend`
- [ ] **[1.6.10]** Send push notification to landlord on payment `phase-1` `epic:rent` `priority:high` `backend`
- [ ] **[1.6.11]** Build Manual Payment recording `phase-1` `epic:rent` `priority:medium` `frontend`
- [ ] **[1.6.12]** Implement late fee calculation logic `phase-1` `epic:rent` `priority:high` `backend`

### Epic: Accounting Ledger & Reports

- [ ] **[1.7.1]** Build Ledger View page with filters `phase-1` `epic:ledger` `priority:critical` `frontend`
- [ ] **[1.7.2]** Build Transaction Detail page `phase-1` `epic:ledger` `priority:high` `frontend`
- [ ] **[1.7.3]** Build Create Adjustment form `phase-1` `epic:ledger` `priority:high` `frontend`
- [ ] **[1.7.4]** Build P&L Report page `phase-1` `epic:ledger` `priority:high` `frontend`
- [ ] **[1.7.5]** Build Rent Roll Report page `phase-1` `epic:ledger` `priority:high` `frontend`
- [ ] **[1.7.6]** Add CSV export for reports `phase-1` `epic:ledger` `priority:medium` `backend`

---

## Phase 2 Tasks (29 tasks)

### Epic: Work Order System

- [ ] **[2.1.1]** Build "Create Work Order" form for tenant `phase-2` `epic:workorder` `priority:critical` `frontend`
- [ ] **[2.1.2]** Build Maintenance Inbox for landlord `phase-2` `epic:workorder` `priority:critical` `frontend`
- [ ] **[2.1.3]** Build Work Order Detail page `phase-2` `epic:workorder` `priority:critical` `frontend`
- [ ] **[2.1.4]** Implement status lifecycle `phase-2` `epic:workorder` `priority:critical` `backend`
- [ ] **[2.1.5]** Build landlord approval flow `phase-2` `epic:workorder` `priority:high` `frontend`
- [ ] **[2.1.6]** Build "Assign Contractor" interface `phase-2` `epic:workorder` `priority:high` `frontend`
- [ ] **[2.1.7]** Photo upload to Supabase Storage `phase-2` `epic:workorder` `priority:high` `backend`
- [ ] **[2.1.8]** Build "My Requests" view for tenant `phase-2` `epic:workorder` `priority:high` `frontend`
- [ ] **[2.1.9]** Notification on work order status change `phase-2` `epic:workorder` `priority:medium` `backend`

### Epic: SOS Emergency System

- [ ] **[2.2.1]** Build SOS button on tenant dashboard `phase-2` `epic:sos` `priority:critical` `frontend`
- [ ] **[2.2.2]** Build emergency type selector and form `phase-2` `epic:sos` `priority:critical` `frontend`
- [ ] **[2.2.3]** Implement GPS location capture `phase-2` `epic:sos` `priority:critical` `backend`
- [ ] **[2.2.4]** Create SOS alert record in database `phase-2` `epic:sos` `priority:critical` `backend`
- [ ] **[2.2.5]** Implement real-time WebSocket notification `phase-2` `epic:sos` `priority:critical` `backend`
- [ ] **[2.2.6]** Implement SMS escalation via Twilio `phase-2` `epic:sos` `priority:critical` `backend`
- [ ] **[2.2.7]** Build SOS Alerts page for landlord `phase-2` `epic:sos` `priority:high` `frontend`
- [ ] **[2.2.8]** Build SOS Active page for tenant `phase-2` `epic:sos` `priority:high` `frontend`
- [ ] **[2.2.9]** Build acknowledgment and resolution flow `phase-2` `epic:sos` `priority:high` `frontend`

### Epic: Document Management

- [ ] **[2.3.1]** Build Document Upload page `phase-2` `epic:document` `priority:high` `frontend`
- [ ] **[2.3.2]** Build Documents List page `phase-2` `epic:document` `priority:high` `frontend`
- [ ] **[2.3.3]** Build in-app Document Viewer `phase-2` `epic:document` `priority:high` `frontend`
- [ ] **[2.3.4]** Implement Supabase Storage upload/download `phase-2` `epic:document` `priority:high` `backend`
- [ ] **[2.3.5]** Build tenant document upload `phase-2` `epic:document` `priority:medium` `frontend`

### Epic: Community, Events & Alerts

- [ ] **[2.4.1]** Build Community Feed page `phase-2` `epic:community` `priority:high` `frontend`
- [ ] **[2.4.2]** Build Create Post form `phase-2` `epic:community` `priority:high` `frontend`
- [ ] **[2.4.3]** Build Post Detail with comments `phase-2` `epic:community` `priority:high` `frontend`
- [ ] **[2.4.4]** Build Events Board tab `phase-2` `epic:community` `priority:high` `frontend`
- [ ] **[2.4.5]** Build Create Event form with RSVP `phase-2` `epic:community` `priority:high` `frontend`
- [ ] **[2.4.6]** Build Event Detail with RSVP tracking `phase-2` `epic:community` `priority:high` `frontend`
- [ ] **[2.4.7]** Landlord moderation tools `phase-2` `epic:community` `priority:medium` `frontend`

### Epic: Building Alerts & Notifications

- [ ] **[2.5.1]** Build Building Alerts tab `phase-2` `epic:notification` `priority:critical` `frontend`
- [ ] **[2.5.2]** Build Create Alert form `phase-2` `epic:notification` `priority:critical` `frontend`
- [ ] **[2.5.3]** Implement critical alert banner `phase-2` `epic:notification` `priority:critical` `frontend`
- [ ] **[2.5.4]** Build alert updates and resolution flow `phase-2` `epic:notification` `priority:high` `frontend`
- [ ] **[2.5.5]** Implement push notification system `phase-2` `epic:notification` `priority:high` `backend`
- [ ] **[2.5.6]** Implement email notifications via Resend `phase-2` `epic:notification` `priority:high` `backend`
- [ ] **[2.5.7]** Build Notification Preferences page `phase-2` `epic:notification` `priority:medium` `frontend`
- [ ] **[2.5.8]** Build Notifications List page `phase-2` `epic:notification` `priority:high` `frontend`

---

## Phase 3 Tasks (25 tasks)

### Epic: Contractor Platform
- [ ] **[3.1.1]** Build Contractor Profile Setup `phase-3` `epic:contractor` `priority:high` `frontend`
- [ ] **[3.1.2]** Build Jobs Feed `phase-3` `epic:contractor` `priority:high` `frontend`
- [ ] **[3.1.3]** Build Job Detail page `phase-3` `epic:contractor` `priority:high` `frontend`
- [ ] **[3.1.4]** Build Submit Bid form `phase-3` `epic:contractor` `priority:high` `frontend`
- [ ] **[3.1.5]** Build bid review interface for landlord `phase-3` `epic:contractor` `priority:high` `frontend`
- [ ] **[3.1.6]** Build active job progress tracking `phase-3` `epic:contractor` `priority:high` `frontend`
- [ ] **[3.1.7]** Build completion upload `phase-3` `epic:contractor` `priority:high` `frontend`
- [ ] **[3.1.8]** Build Invoice Submission form `phase-3` `epic:contractor` `priority:high` `frontend`
- [ ] **[3.1.9]** Build invoice approval for landlord `phase-3` `epic:contractor` `priority:high` `frontend`
- [ ] **[3.1.10]** Implement Stripe Connect payouts `phase-3` `epic:contractor` `priority:high` `backend`
- [ ] **[3.1.11]** Build Rating/Review system `phase-3` `epic:contractor` `priority:high` `frontend`
- [ ] **[3.1.12]** Build Contractor Dashboard `phase-3` `epic:contractor` `priority:high` `frontend`

### Epic: AI Features
- [ ] **[3.2.1]** Build AI Chat interface `phase-3` `epic:ai` `priority:high` `frontend`
- [ ] **[3.2.2]** Create ai-chat Edge Function `phase-3` `epic:ai` `priority:high` `backend`
- [ ] **[3.2.3]** Build AI Lease Generator interface `phase-3` `epic:ai` `priority:high` `frontend`
- [ ] **[3.2.4]** Create generate-lease Edge Function `phase-3` `epic:ai` `priority:high` `backend`
- [ ] **[3.2.5]** Implement AI Rent Reminders `phase-3` `epic:ai` `priority:medium` `backend`
- [ ] **[3.2.6]** Build AI Financial Insights dashboard `phase-3` `epic:ai` `priority:medium` `frontend`

### Epic: Mobile Apps
- [ ] **[3.3.1]** Initialize Expo project `phase-3` `epic:mobile` `priority:high`
- [ ] **[3.3.2]** Configure Supabase client for React Native `phase-3` `epic:mobile` `priority:high` `backend`
- [ ] **[3.3.3]** Build Auth screens (mobile) `phase-3` `epic:mobile` `priority:high` `frontend`
- [ ] **[3.3.4]** Build Tenant Dashboard + SOS (mobile) `phase-3` `epic:mobile` `priority:critical` `frontend`
- [ ] **[3.3.5]** Build Pay Rent screen (mobile) `phase-3` `epic:mobile` `priority:critical` `frontend`
- [ ] **[3.3.6]** Build Maintenance screens (mobile) `phase-3` `epic:mobile` `priority:high` `frontend`
- [ ] **[3.3.7]** Build Community/Events/Alerts (mobile) `phase-3` `epic:mobile` `priority:high` `frontend`
- [ ] **[3.3.8]** Implement native push notifications `phase-3` `epic:mobile` `priority:critical` `backend`
- [ ] **[3.3.9]** Implement GPS for SOS `phase-3` `epic:mobile` `priority:critical` `backend`
- [ ] **[3.3.10]** Build Contractor screens (mobile) `phase-3` `epic:mobile` `priority:high` `frontend`
- [ ] **[3.3.11]** Configure Expo EAS builds `phase-3` `epic:mobile` `priority:high`

### Epic: Security Guard Module
- [ ] **[3.4.1]** Build Guard Dashboard `phase-3` `epic:security` `priority:medium` `frontend`
- [ ] **[3.4.2]** Build SOS Alert Queue `phase-3` `epic:security` `priority:medium` `frontend`
- [ ] **[3.4.3]** Build SOS response flow `phase-3` `epic:security` `priority:medium` `frontend`
- [ ] **[3.4.4]** Build Visitor Approvals Queue `phase-3` `epic:security` `priority:medium` `frontend`
- [ ] **[3.4.5]** Build Approval Detail `phase-3` `epic:security` `priority:medium` `frontend`
- [ ] **[3.4.6]** Build Access Log `phase-3` `epic:security` `priority:medium` `frontend`
- [ ] **[3.4.7]** Build Incident Report creation `phase-3` `epic:security` `priority:medium` `frontend`

### Epic: Polish & Launch
- [ ] **[3.5.1]** End-to-end testing of all flows `phase-3` `epic:launch` `priority:critical`
- [ ] **[3.5.2]** Performance optimization `phase-3` `epic:launch` `priority:high`
- [ ] **[3.5.3]** Sentry error monitoring integration `phase-3` `epic:launch` `priority:high` `backend`
- [ ] **[3.5.4]** Responsive design review `phase-3` `epic:launch` `priority:high` `frontend`
- [ ] **[3.5.5]** App Store submission prep `phase-3` `epic:launch` `priority:high`
- [ ] **[3.5.6]** Marketing landing page `phase-3` `epic:launch` `priority:high` `frontend`
- [ ] **[3.5.7]** Final production deploy `phase-3` `epic:launch` `priority:critical`

---

## Quick Stats

| | Count |
|---|---|
| **Total Tasks** | 97 |
| **Phase 1 (Critical)** | 43 |
| **Phase 2 (High)** | 29 |
| **Phase 3 (Medium)** | 25 |
| **Frontend Tasks** | ~60 |
| **Backend Tasks** | ~30 |
| **Mixed/Infra Tasks** | ~7 |
