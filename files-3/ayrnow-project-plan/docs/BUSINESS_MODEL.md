# 💰 AYRNOW — Business Model

---

## Pricing Tiers

| Plan | Price | Units | Features |
|------|-------|-------|----------|
| **Free** | $0/month | Up to 3 units | Basic property management, rent tracking, payment collection |
| **Pro** | $49/month | Unlimited | All features, AI assistant, reports, SOS, contractor platform, priority support |

---

## Revenue Model

- Monthly SaaS subscription from landlords ($49/month Pro plan)
- Stripe transaction fees passed through to tenant (2.9% + $0.30 per payment)
- No additional platform fee on payments at launch
- Future: potential premium AI features, contractor marketplace fees

---

## Cost Structure

| Service | Monthly Cost | Notes |
|---------|-------------|-------|
| Supabase | $25 | Pro plan: 8GB database, 100GB storage, 100K auth users |
| Vercel | $20 | Pro plan: unlimited deploys, analytics |
| Expo EAS | $29 | Priority builds for iOS and Android |
| OpenAI | ~$8/landlord | GPT-4 usage for AI features |
| Resend | $0 | Free tier: 3,000 emails/month |
| Twilio | ~$5 | SMS at $0.0075/message (SOS only) |
| Sentry | $0 | Free tier: 5K errors/month |
| PostHog | $0 | Free tier: 1M events/month |
| **Total Fixed** | **~$80/month** | Before AI variable costs |

---

## Revenue Projections

| Milestone | Landlords | Monthly Revenue | AI Costs | Monthly Profit |
|-----------|-----------|----------------|----------|---------------|
| Break-even | 3–4 | $150–$200 | ~$30 | ~$40–$90 |
| Early Growth | 25 | $1,225 | ~$200 | ~$945 |
| Growth | 50 | $2,450 | ~$400 | ~$1,970 |
| Traction | 100 | $4,900 | ~$800 | ~$4,020 |
| Scale | 250 | $12,250 | ~$2,000 | ~$10,170 |
| Target | 500 | $24,500 | ~$4,000 | ~$20,420 |

---

## Free Tier Economics

| Resource | Free Tier Limit | Notes |
|----------|-----------------|-------|
| Supabase (if using free) | 500MB DB, 1GB storage, 50K auth | Good for development and early beta |
| Vercel (if using free) | 100GB bandwidth | Sufficient for early users |
| Resend | 3,000 emails/month | ~100 active tenants |
| Stripe | No monthly fee | Only per-transaction fees |
| **Total to launch** | **$0/month** | Scale up when needed |

---

## Key Metrics to Track

| Metric | Target (Month 1) | Target (Month 6) |
|--------|------------------|-------------------|
| Landlord signups | 10 | 100 |
| Active tenants | 30 | 500 |
| Monthly rent processed | $50K | $500K |
| Stripe revenue | $150 | $1,500 |
| Subscription revenue | $200 | $3,000 |
| Churn rate | <10% | <5% |
| NPS score | 40+ | 60+ |

---

## Competitive Landscape

| Competitor | Price | AI | SOS | Ledger | Contractors |
|-----------|-------|-----|-----|--------|-------------|
| **AYRNow** | $49/mo | ✅ | ✅ | ✅ Immutable | ✅ Full marketplace |
| Buildium | $55/mo+ | ❌ | ❌ | Basic | ❌ |
| AppFolio | $1.40/unit | ❌ | ❌ | Basic | ❌ |
| Cozy/Apartments.com | Free | ❌ | ❌ | ❌ | ❌ |
| TenantCloud | $15/mo+ | ❌ | ❌ | Basic | ❌ |
| RentRedi | $20/mo | ❌ | ❌ | Basic | ❌ |
