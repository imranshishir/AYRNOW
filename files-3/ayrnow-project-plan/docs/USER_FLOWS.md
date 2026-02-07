# 🔄 AYRNOW — User Flows

> **Step-by-step flows for every major scenario**

---

## 1. Landlord Onboarding

| Step | Actor | Action |
|------|-------|--------|
| 1 | Landlord | Visits ayrnow.com or downloads mobile app |
| 2 | Landlord | Taps "Sign Up," enters name, email, password |
| 3 | System | Creates Supabase auth account, sends verification email |
| 4 | Landlord | Clicks verification link in email |
| 5 | System | Redirects to role selection. Landlord selects "Landlord" |
| 6 | System | Creates profile record with landlord role |
| 7 | Landlord | Completes profile: phone number, avatar |
| 8 | System | Redirects to empty dashboard with "Add Your First Property" prompt |
| 9 | Landlord | Adds first property: name, address, type, settings |
| 10 | Landlord | Adds units to property with rent amounts |
| 11 | System | Dashboard shows property with units. Landlord is fully onboarded. |

---

## 2. Tenant Invite & Onboarding

| Step | Actor | Action |
|------|-------|--------|
| 1 | Landlord | Opens property, selects a vacant unit, taps "Invite Tenant" |
| 2 | Landlord | Enters tenant email, monthly rent, lease start/end dates |
| 3 | System | Generates secure invite token, stores in invites table |
| 4 | Resend | Sends branded email to tenant with invite link |
| 5 | Tenant | Clicks link, lands on signup page with pre-filled unit info |
| 6 | Tenant | Creates account (name, email, password) |
| 7 | System | Creates profile, links to unit, creates lease record |
| 8 | Tenant | Reviews lease details and e-signs |
| 9 | Tenant | Uploads required documents (ID, proof of income) |
| 10 | System | Dashboard shows rent amount, due date, payment button. Complete. |

---

## 3. Rent Payment

| Step | Actor | Action |
|------|-------|--------|
| 1 | Tenant | Opens app, sees "Rent Due: $1,850" card on dashboard |
| 2 | Tenant | Taps "Pay Now" |
| 3 | App | Calls Supabase Edge Function to create Stripe Payment Intent |
| 4 | Edge Function | Creates Payment Intent with amount + metadata (tenant, lease, rent entry) |
| 5 | Stripe | Returns client secret to app |
| 6 | App | Opens Stripe Checkout with pre-filled amount |
| 7 | Tenant | Enters card details (or uses saved payment method) |
| 8 | Stripe | Processes payment, returns success/failure |
| 9 | Stripe | Fires webhook: `payment_intent.succeeded` |
| 10 | Edge Function | Creates immutable ledger entry, updates rent_entry status to "paid" |
| 11 | System | Sends push notification to landlord: "Rent received from Unit 3B" |
| 12 | System | Sends email receipt to tenant with payment details |
| 13 | Tenant | Sees success confirmation. Payment appears in history. |

---

## 4. SOS Emergency

| Step | Actor | Action |
|------|-------|--------|
| 1 | Tenant | Presses large red SOS button on dashboard |
| 2 | App | Shows emergency type selector: Fire, Break-in, Medical, Flood, Gas Leak, Other |
| 3 | Tenant | Selects type, optionally adds description and photo |
| 4 | App | Captures GPS coordinates via device location services |
| 5 | App | Creates SOS alert record in database with all details |
| 6 | Supabase | Real-time WebSocket broadcasts alert to landlord and security guard |
| 7 | Twilio | Sends SMS to landlord and guard: "EMERGENCY at Unit 3B — Break-in" |
| 8 | Guard | Receives push + SMS, opens alert, taps "Acknowledge" |
| 9 | System | Updates tenant screen: "Help is on the way — Security responded" |
| 10 | Guard | Navigates to location using GPS, resolves situation |
| 11 | Guard | Marks alert as resolved with notes and photos in the app |
| 12 | System | Tenant sees "Alert Resolved." Full incident log saved. |

---

## 5. Maintenance Request

| Step | Actor | Action |
|------|-------|--------|
| 1 | Tenant | Opens "Maintenance" tab, taps "New Request" |
| 2 | Tenant | Fills form: title, description, category, priority, attaches photos |
| 3 | System | Creates work order record, notifies landlord |
| 4 | Landlord | Reviews request in Maintenance Inbox, sees priority and photos |
| 5 | Landlord | Approves request, chooses "Open for Bidding" or "Assign Contractor" |
| 6 | System | If bidding: notifies contractors. If assigned: notifies specific contractor. |
| 7 | Contractor | Receives notification, reviews details, accepts the job |
| 8 | Contractor | Arrives at property, marks job as "In Progress" |
| 9 | Contractor | Completes repair, uploads before/after photos, marks "Complete" |
| 10 | Landlord | Reviews completion, approves work, closes work order |
| 11 | System | Contractor submits invoice. Landlord approves. Payment via Stripe Connect. |
| 12 | System | Ledger entry created for expense. Contractor receives rating. |

---

## 6. Contractor Job Bidding

| Step | Actor | Action |
|------|-------|--------|
| 1 | Contractor | Opens Jobs Feed, sees available work orders in service area |
| 2 | Contractor | Taps a job to view details: property, issue, photos, priority |
| 3 | Contractor | Taps "Submit Bid" — enters price, timeline, approach |
| 4 | System | Stores bid, notifies landlord |
| 5 | Landlord | Reviews bids (may receive multiple), compares price, rating, timeline |
| 6 | Landlord | Accepts one bid, system notifies winning contractor |
| 7 | System | Rejects other bids, notifies losing contractors |
| 8 | Contractor | Accepted contractor proceeds with the job |

---

## 7. Security Guard — Visitor Approval

| Step | Actor | Action |
|------|-------|--------|
| 1 | Landlord/Tenant | Schedules a visitor entry: name, date/time window, reason |
| 2 | System | Creates approval record, appears in guard's queue |
| 3 | Visitor | Arrives at property gate/entrance |
| 4 | Guard | Opens Approvals Queue, finds visitor by name |
| 5 | Guard | Verifies ID matches approval, confirms time window is active |
| 6 | Guard | Taps "Approve Entry" — system logs entry with timestamp |
| 7 | System | Sends notification to tenant: "Your visitor has arrived" |
| 8 | Guard | Logs exit when visitor leaves |

---

## 8. AI Chat

| Step | Actor | Action |
|------|-------|--------|
| 1 | User | Opens AI Chat and types: "When is my rent due?" |
| 2 | App | Sends message to Supabase Edge Function: ai-chat |
| 3 | Edge Function | Gathers context: user role, property, unit, rent status, lease dates |
| 4 | Edge Function | Constructs prompt with context and sends to OpenAI GPT-4 |
| 5 | OpenAI | Returns response: "Your rent of $1,850 is due on February 5th..." |
| 6 | App | Streams response to user in chat bubble. History maintained. |

---

## 9. Building Alert (New)

| Step | Actor | Action |
|------|-------|--------|
| 1 | Landlord | Creates alert: selects category (water outage), severity (critical), affected units |
| 2 | Landlord | Adds description: "Water main break. Plumber called." and estimated resolution time |
| 3 | System | Creates building_alert record in database |
| 4 | System | Pushes notification to all affected tenants (push + email for critical) |
| 5 | Tenant | Sees red banner on dashboard: "⚠️ Water Outage — Expected fix by 4 PM" |
| 6 | Tenant | Taps banner to see full alert detail and updates |
| 7 | Landlord | Posts update: "Plumber on-site, working on the issue" |
| 8 | System | Tenants receive update notification, see progress in alert detail |
| 9 | Landlord | Marks alert as resolved |
| 10 | System | Notifies all tenants: "Water Outage Resolved." Banner removed. |

---

## 10. Community Event (New)

| Step | Actor | Action |
|------|-------|--------|
| 1 | Landlord/Tenant | Opens Events tab, taps "Create Event" |
| 2 | Creator | Fills form: type (birthday), title, date/time, location, description |
| 3 | Creator | Enables RSVP tracking |
| 4 | System | Creates event (tenant events require landlord moderation approval) |
| 5 | System | Notifies all property tenants about the new event |
| 6 | Tenants | View event details, tap RSVP: Yes / No / Maybe |
| 7 | System | RSVP counts visible to all attendees |
| 8 | Event Day | Attendees attend the event |
| 9 | Attendees | Upload photos to the event photo gallery |
| 10 | System | Event moves to history with photos and attendance record |
