# 🏗️ AYRNOW — Technical Architecture

---

## Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Web Frontend | Next.js 15 + React 19 + TypeScript | Server-side rendered web application |
| Web Styling | Tailwind CSS + shadcn/ui | Utility CSS + pre-built components |
| Web Forms | React Hook Form + Zod | Form handling with schema validation |
| Web Charts | Recharts | Financial charts and graphs |
| Mobile Frontend | Expo (React Native) + TypeScript | Cross-platform iOS and Android |
| Mobile Styling | NativeWind (Tailwind for RN) | Consistent design with web |
| Mobile Navigation | React Navigation (Stack + Tabs) | Native navigation patterns |
| Database | PostgreSQL 15+ via Supabase | Primary data store with RLS |
| Authentication | Supabase Auth (JWT) | Email/password, magic link, social |
| File Storage | Supabase Storage (S3-compatible) | Documents, photos, avatars |
| Real-time | Supabase WebSockets | Live notifications, SOS alerts |
| Edge Functions | Supabase Edge Functions (Deno) | Server-side business logic |
| Payments | Stripe Checkout + Connect | Rent payments + contractor payouts |
| AI | OpenAI GPT-4 | Chat, lease generation, insights |
| Email | Resend | Invites, receipts, notifications |
| SMS | Twilio | SOS emergency alerts |
| Error Monitoring | Sentry | Error tracking and alerting |
| Analytics | PostHog | Privacy-friendly user analytics |
| Web Hosting | Vercel | Auto-deploy from GitHub |
| Mobile Builds | Expo EAS | Cloud builds for iOS + Android |

---

## Architecture Diagram (Text)

```
┌───────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                               │
│                                                                    │
│  ┌──────────────────┐          ┌──────────────────────────┐       │
│  │   Next.js Web    │          │    Expo Mobile App       │       │
│  │   (Vercel)       │          │    (iOS + Android)       │       │
│  │                  │          │                          │       │
│  │  React 19        │          │  React Native            │       │
│  │  Tailwind CSS    │          │  NativeWind              │       │
│  │  shadcn/ui       │          │  React Navigation        │       │
│  └────────┬─────────┘          └────────────┬─────────────┘       │
│           │                                  │                     │
└───────────┼──────────────────────────────────┼─────────────────────┘
            │           HTTPS / WSS            │
            ▼                                  ▼
┌───────────────────────────────────────────────────────────────────┐
│                       SUPABASE LAYER                               │
│                                                                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐  │
│  │   Auth   │  │ Database │  │ Storage  │  │  Edge Functions  │  │
│  │  (JWT)   │  │ (PgSQL)  │  │  (S3)    │  │    (Deno)        │  │
│  │          │  │          │  │          │  │                  │  │
│  │ Signup   │  │ 24+ Tbls │  │ Docs     │  │ stripe-webhook   │  │
│  │ Login    │  │ RLS      │  │ Photos   │  │ ai-chat          │  │
│  │ JWT      │  │ Indexes  │  │ Avatars  │  │ generate-lease   │  │
│  │ MagicLink│  │ Triggers │  │          │  │ send-sos-alert   │  │
│  └──────────┘  │ Realtime │  └──────────┘  │ late-fees        │  │
│                │ (WSS)    │                │ notifications    │  │
│                └──────────┘                └──────────────────┘  │
└───────────────────────────────────────────────────────────────────┘
            │           │           │           │
            ▼           ▼           ▼           ▼
┌───────────────────────────────────────────────────────────────────┐
│                    EXTERNAL SERVICES                               │
│                                                                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐  │
│  │  Stripe  │  │  OpenAI  │  │  Resend  │  │     Twilio       │  │
│  │          │  │          │  │          │  │                  │  │
│  │ Checkout │  │ GPT-4    │  │ Email    │  │ SMS              │  │
│  │ Connect  │  │ Chat     │  │ Invites  │  │ SOS Alerts       │  │
│  │ Webhooks │  │ Leases   │  │ Receipts │  │ Critical Alerts  │  │
│  └──────────┘  └──────────┘  └──────────┘  └──────────────────┘  │
└───────────────────────────────────────────────────────────────────┘
```

---

## Next.js API Routes

| Method | Route | Purpose |
|--------|-------|---------|
| POST | `/api/stripe/checkout` | Create Stripe Checkout session for rent payment |
| POST | `/api/stripe/webhook` | Handle Stripe payment events |
| POST | `/api/stripe/connect` | Create Stripe Connect account for contractor |
| POST | `/api/ai/chat` | AI chat assistant endpoint |
| POST | `/api/ai/generate-lease` | AI lease document generation |
| POST | `/api/invite/send` | Send tenant invite email via Resend |
| POST | `/api/invite/accept` | Accept invite and create lease |
| GET | `/api/reports/profit-loss` | P&L report data |
| GET | `/api/reports/rent-roll` | Rent Roll report data |
| GET | `/api/reports/occupancy` | Occupancy report data |
| GET | `/api/reports/expenses` | Expense summary data |
| POST | `/api/notifications/push` | Send push notification via Expo |

---

## Supabase Edge Functions

| Function | Trigger | Purpose |
|----------|---------|---------|
| `stripe-webhook` | Stripe webhook POST | Process payments, update ledger and rent status |
| `calculate-late-fees` | Daily cron job | Calculate and apply late fees after grace period |
| `send-notifications` | Database trigger | Send push/email/SMS based on events |
| `ai-chat` | API call | Context-aware AI chat responses via GPT-4 |
| `generate-lease` | API call | Generate lease PDF with AI |
| `process-contractor-payment` | Invoice approved | Transfer payment via Stripe Connect |
| `send-sos-alert` | SOS record created | Send SMS to landlord + guard via Twilio |
| `generate-rent-entries` | Monthly cron job | Auto-generate rent entries for active leases |

---

## Security Architecture

| Layer | Implementation |
|-------|---------------|
| **Transport** | All traffic encrypted via HTTPS/TLS |
| **Authentication** | JWT tokens via Supabase Auth, stored in secure device storage |
| **Authorization** | Row-Level Security (RLS) on every table — users only access own data |
| **Input Validation** | Client-side (Zod schema) AND server-side validation on all inputs |
| **API Security** | Service role key server-side only; anon key client-side with RLS |
| **Financial** | ACID-compliant database transactions for all payment operations |
| **Secrets** | All API keys in environment variables, never in source code |
| **Card Data** | Stripe handles PCI compliance — card numbers never touch our servers |
| **File Security** | Supabase Storage with authenticated URLs (signed URLs for private docs) |

---

## Environment Variables

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://ksaacpkpwjyrdibfbupo.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-key

# Stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=your-pk-key
STRIPE_SECRET_KEY=your-sk-key
STRIPE_WEBHOOK_SECRET=your-webhook-secret

# OpenAI
OPENAI_API_KEY=your-openai-key

# Resend
RESEND_API_KEY=your-resend-key

# Twilio
TWILIO_ACCOUNT_SID=your-sid
TWILIO_AUTH_TOKEN=your-token
TWILIO_PHONE_NUMBER=your-number

# App
NEXT_PUBLIC_APP_URL=https://ayrnow.com
```

---

## Folder Structure (Web App)

```
web/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── (auth)/             # Auth routes (no layout)
│   │   │   ├── login/page.tsx
│   │   │   ├── signup/page.tsx
│   │   │   ├── forgot-password/page.tsx
│   │   │   └── verify/page.tsx
│   │   ├── (dashboard)/        # Protected routes (with layout)
│   │   │   ├── layout.tsx      # Sidebar + header shell
│   │   │   ├── page.tsx        # Dashboard (role-routed)
│   │   │   ├── properties/
│   │   │   ├── units/
│   │   │   ├── tenants/
│   │   │   ├── rent/
│   │   │   ├── maintenance/
│   │   │   ├── contractors/
│   │   │   ├── ledger/
│   │   │   ├── reports/
│   │   │   ├── documents/
│   │   │   ├── community/
│   │   │   ├── events/
│   │   │   ├── alerts/
│   │   │   ├── notifications/
│   │   │   ├── sos/
│   │   │   ├── ai/
│   │   │   └── settings/
│   │   └── api/                # API routes
│   │       ├── stripe/
│   │       ├── ai/
│   │       ├── invite/
│   │       ├── reports/
│   │       └── notifications/
│   ├── components/
│   │   ├── ui/                 # shadcn/ui components
│   │   ├── forms/              # Form components
│   │   ├── layout/             # Shell, sidebar, header
│   │   └── shared/             # Reusable components
│   ├── lib/
│   │   ├── supabase.ts         # Supabase client
│   │   ├── stripe.ts           # Stripe helpers
│   │   ├── utils.ts            # Utility functions
│   │   └── validations/        # Zod schemas
│   ├── hooks/                  # Custom React hooks
│   └── types/                  # TypeScript types
├── public/                     # Static assets
├── tailwind.config.ts
├── next.config.ts
├── package.json
└── .env.local
```
