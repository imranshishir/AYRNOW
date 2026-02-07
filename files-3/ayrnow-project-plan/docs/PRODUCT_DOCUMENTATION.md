# 📄 AYRNOW — Complete Product Documentation

> **Version:** 1.0 | **Last Updated:** February 7, 2026 | **Status:** Ready for Development

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Product Overview](#2-product-overview)
3. [User Roles & Permissions](#3-user-roles--permissions)
4. [Complete Feature Breakdown (16 Features)](#4-complete-feature-breakdown)
5. [Business Rules](#5-business-rules)

---

## 1. Executive Summary

### Problem Statement

Small landlords currently juggle 4–7 separate tools to manage their properties: spreadsheets for tracking rent, Venmo or Zelle for collecting payments, phone calls for maintenance, paper leases, and no system for emergencies. This fragmentation leads to missed payments, delayed repairs, legal exposure from poor record-keeping, and tenant dissatisfaction.

### Solution

AYRNow replaces the entire toolchain with one platform. Every dollar is tracked in an immutable accounting ledger. Tenants pay rent with one tap. Maintenance requests flow directly to vetted contractors. Emergency alerts reach landlords and security guards in seconds. And an AI assistant handles routine questions, generates leases, and provides financial insights — saving landlords hours every week.

### Competitive Differentiators

| # | Differentiator | Details |
|---|---------------|---------|
| 1 | **AI-First Platform** | No competitor offers integrated AI chat, lease generator, rent reminders, and financial insights |
| 2 | **Emergency SOS System** | One-tap alerts with GPS, real-time notification, SMS escalation via Twilio |
| 3 | **Immutable Accounting Ledger** | Every transaction permanently recorded. Cannot delete, only adjust. Tax-ready, ACID-compliant |
| 4 | **All-in-One Platform** | Property management + rent collection + contractor coordination + community + documents |

---

## 2. Product Overview

### 2.1 Target Users

| Segment | Profile | Primary Need |
|---------|---------|-------------|
| Small Landlords | Own 1–10 units, self-manage | Collect rent, track finances, handle maintenance |
| Medium Landlords | Own 10–50 units, may have PM | Automation, reporting, contractor management |
| Tenants | Renters in managed properties | Easy rent payment, maintenance requests, safety |
| Contractors | Independent plumbers, electricians, handymen | Find jobs, get paid, build reputation |
| Security Guards | On-site or contracted security personnel | Manage access, respond to emergencies |

### 2.2 Platform Support

| Platform | Technology | Primary Users |
|----------|-----------|--------------|
| Web Application | Next.js 15, React 19, TypeScript, Tailwind CSS | Landlords, Property Managers |
| iOS Application | Expo (React Native), TypeScript | Tenants, Contractors, Guards |
| Android Application | Expo (React Native), TypeScript | Tenants, Contractors, Guards |

### 2.3 Brand Identity

- **App Name:** AYRNow
- **Tagline:** "Pay rent. Get paid."
- **Primary Blue:** #2563EB
- **Primary Green:** #10B981
- **Dark Navy:** #111827
- **Typography:** Inter (modern sans-serif)
- **Tone:** Friendly but professional, reassuring (trust + reliability)

---

## 3. User Roles & Permissions

### 3.1 Landlord (System Owner)

**Capabilities:**
- Create, edit, and archive properties and units
- Invite tenants via email with secure token links
- Collect rent online via Stripe integration
- Approve and manage work orders
- Assign contractors to jobs or open jobs for bidding
- View complete accounting ledger and financial reports
- Generate P&L, Rent Roll, and Occupancy reports
- Upload and manage documents (leases, invoices, receipts)
- Use AI assistant for lease generation, financial insights, smart rent reminders
- Enable AutoPilot mode (AI handles 80% of routine operations)
- Manage community feed, events board, and building alerts
- Receive SOS emergency alerts from tenants

**Restrictions:**
- Cannot act as tenant, contractor, or security guard simultaneously

### 3.2 Tenant (Financial Participant)

**Capabilities:**
- Pay rent online via Stripe (credit card, debit card, bank transfer)
- View payment history and download receipts
- Enable AutoPay for automatic rent payments
- Create and track maintenance/work order requests
- Trigger SOS emergency alerts with GPS location and photos
- View lease details and e-sign lease agreements
- Upload documents (proof of income, ID, etc.)
- Participate in property community feed and events
- View building-wide alerts and announcements
- Chat with AI assistant for property-related questions

**Restrictions:**
- Can only view own unit, lease, and payment data
- Cannot access other tenants' information
- Cannot modify property or unit settings

### 3.3 Property Manager

**Capabilities:**
- Manage properties and units (with landlord permission)
- Approve work orders and coordinate maintenance
- View financial reports and rent status
- Communicate with tenants
- Assign contractors to jobs
- Create building alerts and community events

**Restrictions:**
- Cannot delete landlord data or properties
- Cannot modify billing or payment settings
- Access scoped to assigned properties only

### 3.4 Contractor (First-Class Role)

**Capabilities:**
- Create professional profile with certifications, service categories, hourly rates
- Browse available jobs in service area
- Submit bids on open work orders
- Accept direct job assignments
- Upload completion photos and mark jobs as finished
- Submit invoices for completed work
- Receive payment via Stripe Connect
- Build reputation through ratings and reviews

**Restrictions:**
- Cannot access property financial data
- Can only view work orders they are invited to or have bid on
- Cannot modify property or tenant information

### 3.5 Security Guard

**Capabilities:**
- Receive and respond to SOS emergency alerts in real-time
- Approve or deny visitor entry requests
- View approved visitor list with time windows
- Create incident reports with photos and details
- Manage delivery and package access
- Log all entry/exit events

**Restrictions:**
- Cannot access financial data, rent information, or lease details
- Cannot modify property settings
- Access limited to assigned properties

### 3.6 Permissions Matrix

| Feature | Landlord | Tenant | Manager | Contractor | Guard |
|---------|----------|--------|---------|------------|-------|
| Manage Properties | Full | None | Delegated | None | None |
| Manage Units | Full | None | Delegated | None | None |
| Invite Tenants | ✅ | ❌ | ✅ | ❌ | ❌ |
| Pay Rent | ❌ | ✅ | ❌ | ❌ | ❌ |
| View Rent Board | Full | Own Only | Full | ❌ | ❌ |
| Create Work Orders | ✅ | ✅ | ✅ | ❌ | ❌ |
| Approve Work Orders | ✅ | ❌ | ✅ | ❌ | ❌ |
| Bid on Jobs | ❌ | ❌ | ❌ | ✅ | ❌ |
| Submit Invoices | ❌ | ❌ | ❌ | ✅ | ❌ |
| Trigger SOS | ✅ | ✅ | ✅ | ❌ | ❌ |
| Respond to SOS | ✅ | ❌ | ✅ | ❌ | ✅ |
| Approve Visitors | ❌ | ❌ | ❌ | ❌ | ✅ |
| View Reports | Full | ❌ | Full | ❌ | ❌ |
| AI Assistant | Full | Limited | Full | ❌ | ❌ |
| Community Feed | Full | Post/Comment | Full | ❌ | ❌ |
| Events Board | Full | RSVP/Post | Full | ❌ | ❌ |
| Building Alerts | Create | View | Create | ❌ | View |
| Document Upload | Full | Own Docs | Full | Invoices | Reports |

---

## 4. Complete Feature Breakdown

### 4.1 Authentication & Onboarding

Secure user authentication powered by Supabase Auth.

- Email/password signup with email verification
- Magic link (passwordless) login option
- Role selection during onboarding (landlord, tenant, contractor, security guard)
- Password reset via email
- Session management with JWT tokens
- Protected routes based on authentication state and user role
- Profile creation with name, phone, avatar upload
- Tenant-specific onboarding via invite token flow

### 4.2 Property Management

Landlords create and manage their property portfolio.

- Add properties with type selection: single-family, apartment, mall, land, mixed-use
- Property details: name, address (with autocomplete), description, year built, total units
- Property settings: rent cycle (monthly, bi-weekly), late fee percentage, grace period days
- Property photos and cover image
- Property dashboard with occupancy rate, revenue summary, active maintenance count
- Edit and archive properties (not delete — preserves financial history)

### 4.3 Unit Management

Individual rentable spaces within a property.

- Add units: unit number, bedrooms, bathrooms, square footage
- Set base rent amount per unit
- Unit status tracking: vacant, occupied, maintenance, reserved
- Occupancy history and timeline
- Unit-level financial summary
- Bulk unit creation for apartment buildings

### 4.4 Tenant Invite & Onboarding

Landlords invite tenants via email with a secure flow.

- Landlord enters tenant email, unit assignment, lease terms
- System generates secure invite token, sends email via Resend
- Tenant clicks link, creates account, completes profile
- Lease auto-created with terms from invite
- E-signature flow for lease acceptance
- Move-in checklist and document upload (ID, proof of income)

### 4.5 Rent Collection (Stripe Integration)

**The core financial feature.**

- Monthly rent entries auto-generated from active leases
- Rent status tracking: pending, paid, partial, overdue, manual
- "Pay Now" button launches Stripe Checkout (hosted payment page)
- Support for credit card, debit card, and ACH bank transfer
- AutoPay toggle: automatic payment on due date
- Automatic late fee calculation after grace period
- Payment confirmation with receipt generation
- Landlord real-time notification when payment received
- Stripe webhook handler updates rent status and creates ledger entry
- Payment history with search, filter, and export

### 4.6 SOS Emergency System

**Life-safety feature — critical differentiator.**

- Prominent red SOS button on tenant dashboard (always visible)
- Emergency type selector: fire, break-in, medical, flood, gas leak, other
- Automatic GPS location capture
- Optional photo/video upload
- Free-text description field
- Real-time WebSocket push to landlord and security guard
- SMS escalation via Twilio
- Acknowledgment flow: guard taps "On my way"
- Tenant sees real-time status: Alert sent → Help on the way → Resolved
- Full incident log with timestamps and resolution notes

### 4.7 Work Order / Maintenance System

Full lifecycle from request to resolution.

- Tenant creates work order: title, description, category, priority, photos
- Categories: plumbing, electrical, HVAC, appliance, structural, pest, other
- Priority levels: low, medium, high, emergency
- Photo attachments (up to 5 images)
- Status lifecycle: Open → Approved → Assigned → In Progress → Completed → Closed
- Landlord approval with option to reject (with reason)
- Assignment: pick a contractor or open for bidding
- Contractor progress updates with notes and photos
- Completion upload: before/after photos
- Automatic ledger entry for maintenance expense

### 4.8 Contractor Platform

Full marketplace for contractors.

- Contractor profile: business name, certifications, insurance, categories, hourly rate, service area
- Verification fields for license and insurance
- Jobs feed: browse available work orders, sorted by distance
- Bidding system: submit bid with price, timeline, approach
- Direct assignment by landlord without bidding
- Job acceptance flow
- Progress tracking with updates and photos
- Invoice submission: itemized with labor, materials, total
- Payment via Stripe Connect (direct deposit)
- Rating system: quality, timeliness, communication (5 stars each)
- Contractor dashboard: active jobs, earnings, rating average

### 4.9 Document Management

Centralized document storage via Supabase Storage.

- Upload: leases, invoices, receipts, inspection reports, tenant IDs
- Supported formats: PDF, JPG, PNG, DOCX (max 50MB)
- Automatic categorization by type and linked entity
- In-app PDF and image viewer
- Download button for any document
- Search and filter by type, date, property/unit
- Version history for updated documents

### 4.10 Immutable Accounting Ledger

**Financial backbone of AYRNow.**

- Automatic ledger entry for: rent payments, late fees, contractor payments, adjustments
- Entry types: rent_payment, expense, contractor_payment, adjustment, refund
- Fields: amount, type, description, property, unit, timestamp, created_by, stripe_payment_id
- Adjustment entries reference the original entry
- Running balance per property
- Ledger view with search, date filter, type filter, export
- ACID-compliant database transactions

> ⚠️ **CRITICAL RULE:** Ledger entries are NEVER deleted. To correct an error, create an adjustment entry referencing the original. This preserves a complete audit trail for legal and tax compliance.

### 4.11 AI Features (Competitive Advantage)

All powered by OpenAI GPT-4 via Supabase Edge Functions.

**AI Chat Assistant**
- 24/7 conversational assistant for tenants, landlords, and managers
- Context-aware: knows user role, property, unit, rent status, lease details
- Handles common questions automatically
- Conversation history maintained, streaming responses

**AI Lease Generator**
- Template selection based on property type and state
- Auto-fills tenant name, unit, rent amount, dates from database
- State-specific legal clauses
- Generates professional PDF
- Landlord reviews before sending

**AI Rent Reminders**
- Smart, personalized messages based on payment history
- Optimal send-time calculation
- Escalating urgency for subsequent reminders
- Sent via push notification and email

**AI Financial Insights**
- Monthly analysis of income, expenses, trends
- Recommendations: raise rent, reduce vacancy, cut expenses
- Anomaly detection: unusual payment patterns, maintenance spikes
- Natural language summaries

### 4.12 Community Feed

Property-scoped social feed.

- Property-level feed: only visible to that property's tenants and landlord
- Post types: announcement (landlord-only), general discussion, event, poll
- Image attachments on posts
- Comments and replies
- Landlord moderation tools: pin, delete, mute
- Push notifications for new announcements

### 4.13 Community Events Board

Dedicated events tab for every building, mall, or multi-unit property.

- Dedicated "Events" tab (separate from general feed)
- Event types: birthday, holiday gathering, community meeting, BBQ, welcome party, farewell, cultural event, custom
- Event creation by landlord, manager, or tenants (with moderation)
- Event details: title, date/time, location, description, RSVP option
- RSVP tracking: confirm, decline, maybe
- Event photo gallery: upload photos after the event
- Recurring events: weekly game nights, monthly meetings, annual parties
- Birthday auto-reminders: opt-in to share birthday with community
- Event calendar view: month-by-month
- Push notification for new events
- Event history: archive with photos and attendance

**Use Cases:**
- **Apartment Buildings:** Birthday celebrations, holiday parties, tenant welcome events
- **Malls:** Seasonal promotions, store openings, community drives
- **Mixed-Use Properties:** Networking events, tenant mixers, building socials

### 4.14 Building-Wide Alerts & Announcements

Urgent property-level notifications system, separate from community feed.

- Dedicated "Alerts" tab within each property
- Alert categories: water outage, electricity outage, gas issue, elevator maintenance, fire alarm test, security update, parking notice, pest control, building inspection, general announcement
- Severity levels: Critical (red banner), Important (orange), Informational (blue)
- Critical alerts display as banner at top of every screen until dismissed
- Estimated resolution time
- Real-time status updates from landlord
- Auto-notification: push + email for Critical alerts
- Affected units selector: target specific units or all
- Alert history with resolution timestamps
- Scheduled alerts for planned maintenance
- Resolution confirmation notifies all tenants

### 4.15 Notifications System

Multi-channel notification system.

**Channels:**
- **Push:** Via Expo Push Notifications — all in-app events
- **Email:** Via Resend — receipts, invites, weekly summaries
- **SMS:** Via Twilio — SOS emergencies and critical alerts only

**Notification Events:**

| Event | Push | Email | SMS |
|-------|------|-------|-----|
| Rent due reminder | ✅ | ✅ | ❌ |
| Payment received | ✅ | ✅ | ❌ |
| Payment overdue | ✅ | ✅ | ❌ |
| SOS alert triggered | ✅ | ✅ | ✅ |
| Work order created | ✅ | ❌ | ❌ |
| Work order status change | ✅ | ✅ | ❌ |
| Contractor bid received | ✅ | ✅ | ❌ |
| New community post | ✅ | ❌ | ❌ |
| New community event | ✅ | ❌ | ❌ |
| Building alert (Critical) | ✅ | ✅ | ✅ |
| Building alert (Important) | ✅ | ✅ | ❌ |
| Building alert resolved | ✅ | ❌ | ❌ |
| Lease expiring soon | ✅ | ✅ | ❌ |
| Tenant invite | ❌ | ✅ | ❌ |

**Preferences:** Users customize per channel. Emergency SMS cannot be disabled.

### 4.16 Reports & Analytics

Comprehensive financial and operational reporting.

**Reports:**
- **Profit & Loss:** Income vs. expenses by property, date range, net profit
- **Rent Roll:** All units with rent amount, tenant, status, collection rate
- **Occupancy Report:** Vacancy rate by property, trends, average days vacant
- **Expense Summary:** Categorized expenses, trends over time
- **Contractor Spend:** Per contractor, per property, per category

**Export:** CSV and PDF with date range selection

**Charts:** Line (income/expense trends), Bar (occupancy), Pie (expense categories), Summary cards with month-over-month change (via Recharts)

---

## 5. Business Rules

### Financial Rules
1. Ledger entries are **immutable** — never delete, only adjust
2. All adjustments must reference the original entry
3. Late fees calculated automatically after grace period expires
4. All payment processing is ACID-compliant
5. Stripe handles all PCI compliance for card data

### Data Access Rules
1. Row-Level Security (RLS) on every table
2. Users can only access data for their own properties/units
3. Tenants see only their own lease, payments, and unit
4. Contractors see only work orders they bid on or are assigned to
5. Security guards see only their assigned properties

### SOS Rules
1. SOS alerts cannot be disabled by tenants
2. SMS escalation happens automatically (cannot opt out)
3. All SOS events are logged permanently
4. Resolution requires notes from the responder
