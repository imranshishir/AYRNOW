<p align="center">
  <h1 align="center">🏠 AYRNOW</h1>
  <p align="center"><strong>AI-Powered Property Management Platform</strong></p>
  <p align="center"><em>"Pay rent. Get paid."</em></p>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Ready%20to%20Build-brightgreen" />
  <img src="https://img.shields.io/badge/Version-1.0-blue" />
  <img src="https://img.shields.io/badge/Database-Deployed-success" />
  <img src="https://img.shields.io/badge/License-Proprietary-red" />
</p>

---

## 🎯 What is AYRNow?

AYRNow is a mobile-first, accounting-centric platform for small-to-medium landlords (1–50 units). It combines **property management, rent collection, emergency alerts, contractor coordination, and AI assistance** in one seamless experience.

### What Makes AYRNow Different

| Differentiator | Description |
|---|---|
| 🤖 **AI-First Platform** | 24/7 chat assistant, AI lease generator, smart rent reminders, financial insights |
| 🆘 **Emergency SOS System** | One-tap alerts with GPS, real-time notifications, SMS escalation |
| 📒 **Immutable Accounting Ledger** | Every transaction permanently recorded, tax-ready, ACID-compliant |
| 🏢 **All-in-One** | No switching between apps for rent, maintenance, documents, community |

---

## 📋 Project Documentation

| Document | Description |
|----------|-------------|
| 📄 [Product Documentation](docs/PRODUCT_DOCUMENTATION.md) | Complete product spec — features, user roles, permissions |
| 🗺️ [Development Roadmap](docs/DEVELOPMENT_ROADMAP.md) | 3-phase build plan with epics, tasks, and acceptance criteria |
| 🏗️ [Technical Architecture](docs/TECHNICAL_ARCHITECTURE.md) | Tech stack, API routes, edge functions, security |
| 🗄️ [Database Schema](docs/DATABASE_SCHEMA.md) | All 24+ tables with fields, relationships, and RLS policies |
| 📱 [Screen Inventory](docs/SCREEN_INVENTORY.md) | 112 screens across 5 user roles with unique IDs |
| 🔄 [User Flows](docs/USER_FLOWS.md) | Step-by-step flows for every major scenario |
| 💰 [Business Model](docs/BUSINESS_MODEL.md) | Pricing, costs, revenue projections |
| ✅ [GitHub Issues Task List](docs/GITHUB_ISSUES.md) | Ready-to-create GitHub Issues for every task |

---

## 👥 User Roles

| Role | Primary Function | Platform |
|------|-----------------|----------|
| 🏢 **Landlord** | Manage properties, collect rent, oversee everything | Web + Mobile |
| 🏠 **Tenant** | Pay rent, request maintenance, SOS alerts | Mobile (primary) |
| 👔 **Property Manager** | Delegated management on behalf of landlord | Web + Mobile |
| 🔧 **Contractor** | Find jobs, bid, complete work, get paid | Mobile |
| 🛡️ **Security Guard** | Visitor approvals, SOS response, incident reports | Mobile |

---

## 🔧 Tech Stack

| Layer | Technology |
|-------|-----------|
| **Web Frontend** | Next.js 15 + React 19 + TypeScript + Tailwind CSS + shadcn/ui |
| **Mobile** | Expo (React Native) + TypeScript + NativeWind |
| **Database** | PostgreSQL via Supabase (RLS, indexes, triggers) |
| **Auth** | Supabase Auth (JWT, email/password, magic link) |
| **Storage** | Supabase Storage (S3-compatible) |
| **Real-time** | Supabase WebSockets |
| **Edge Functions** | Supabase Edge Functions (Deno/TypeScript) |
| **Payments** | Stripe Checkout + Stripe Connect |
| **AI** | OpenAI GPT-4 |
| **Email** | Resend |
| **SMS** | Twilio |
| **Web Hosting** | Vercel |
| **Mobile Builds** | Expo EAS |
| **Error Monitoring** | Sentry |
| **Analytics** | PostHog |

---

## 📅 Development Timeline

| Phase | Duration | Goal | Features |
|-------|----------|------|----------|
| **Phase 1 — MVP** | Weeks 1–2 | Landlords collect rent, tenants pay | Auth, Properties, Units, Tenants, Rent, Stripe, Ledger |
| **Phase 2 — Engagement** | Weeks 3–4 | Sticky features | Work Orders, SOS, Documents, Community, Notifications |
| **Phase 3 — Competitive Moat** | Month 2+ | Full platform | AI, Contractors, Mobile Apps, Security, Events, Alerts |

---

## 📊 Business Model

| Plan | Price | Units | Features |
|------|-------|-------|----------|
| **Free** | $0/month | Up to 3 | Basic property management, rent tracking |
| **Pro** | $49/month | Unlimited | All features, AI, reports, SOS, contractors |

**Break-even:** 3–4 customers → **Target:** 500 landlords = $24,500/month

---

## 🚀 Current Status

- ✅ **Database:** 24+ tables deployed in Supabase with RLS, indexes, triggers
- ✅ **Credentials:** Supabase, Stripe, OpenAI, Twilio, Resend configured
- ✅ **Domain:** ayrnow.com purchased and ready
- ✅ **Documentation:** Complete product specification
- ⬜ **Web App:** Not started (Next.js 15)
- ⬜ **Mobile App:** Not started (Expo React Native)
- ⬜ **Edge Functions:** Not started
- ⬜ **Feature Implementation:** Not started

---

## 📁 Repository Structure

```
ayrnow/
├── README.md                          ← You are here
├── docs/
│   ├── PRODUCT_DOCUMENTATION.md       ← Full product spec
│   ├── DEVELOPMENT_ROADMAP.md         ← Phased build plan
│   ├── TECHNICAL_ARCHITECTURE.md      ← Tech stack & APIs
│   ├── DATABASE_SCHEMA.md             ← All tables & relationships
│   ├── SCREEN_INVENTORY.md            ← 112 screens by role
│   ├── USER_FLOWS.md                  ← Step-by-step user flows
│   ├── BUSINESS_MODEL.md              ← Pricing & projections
│   └── GITHUB_ISSUES.md              ← Ready-to-create tasks
├── .github/
│   └── ISSUE_TEMPLATE/
│       ├── feature.md                 ← Feature request template
│       ├── bug.md                     ← Bug report template
│       └── task.md                    ← Development task template
├── web/                               ← Next.js web app (to be created)
├── mobile/                            ← Expo mobile app (to be created)
└── supabase/                          ← Edge functions (to be created)
```

---

## 📞 Key Resources

| Resource | URL |
|----------|-----|
| Supabase Dashboard | https://ksaacpkpwjyrdibfbupo.supabase.co |
| GitHub Repository | https://github.com/imranshishir/AYRNOW |
| Domain | https://ayrnow.com |
| Stripe Dashboard | https://dashboard.stripe.com |

---

<p align="center"><em>Built with ❤️ for landlords who deserve better tools.</em></p>
