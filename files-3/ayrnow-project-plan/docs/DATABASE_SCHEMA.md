# 🗄️ AYRNOW — Database Schema

> **PostgreSQL via Supabase | 24+ Tables | Row-Level Security on all tables**

---

## Table Overview

| Category | Tables | Count |
|----------|--------|-------|
| Core | profiles, properties, units, leases, rent_entries, ledger_entries, invites | 7 |
| Contractor | contractor_profiles, work_orders, work_order_bids, contractor_ratings | 4 |
| Communication | community_posts, community_comments, community_events, event_rsvps, building_alerts, alert_updates | 6 |
| Notifications | notifications, notification_preferences | 2 |
| Emergency | sos_alerts | 1 |
| Documents | documents | 1 |
| **Total** | | **21+** |

---

## Core Tables

### profiles
> Extends Supabase auth.users. Created on signup.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK, references auth.users | User ID (matches Supabase auth) |
| role | user_role (enum) | NOT NULL | landlord, tenant, property_manager, contractor, security_guard |
| full_name | text | NOT NULL | Display name |
| email | text | UNIQUE, NOT NULL | Email address |
| phone | text | | Phone number |
| avatar_url | text | | Profile photo URL |
| rating | decimal(3,2) | DEFAULT 0 | Average rating (for contractors) |
| created_at | timestamptz | DEFAULT now() | Account creation |
| updated_at | timestamptz | DEFAULT now() | Last update |

### properties
> Top-level organizational unit. Owned by a landlord.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK, DEFAULT gen_random_uuid() | |
| landlord_id | uuid | FK → profiles.id, NOT NULL | Owner |
| type | property_type (enum) | NOT NULL | single_family, apartment, mall, land, mixed_use |
| name | text | NOT NULL | Property name |
| address | text | NOT NULL | Full address |
| city | text | | City |
| state | text | | State |
| zip | text | | ZIP code |
| latitude | decimal | | GPS latitude |
| longitude | decimal | | GPS longitude |
| description | text | | Property description |
| year_built | integer | | Year built |
| total_units | integer | DEFAULT 1 | Number of units |
| settings | jsonb | DEFAULT '{}' | rent_cycle, late_fee_pct, grace_period_days |
| cover_image_url | text | | Cover photo |
| is_archived | boolean | DEFAULT false | Archived (not deleted) |
| created_at | timestamptz | DEFAULT now() | |
| updated_at | timestamptz | DEFAULT now() | |

### units
> Individual rentable spaces within a property.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| property_id | uuid | FK → properties.id, NOT NULL | Parent property |
| unit_number | text | NOT NULL | e.g., "3B", "101" |
| bedrooms | integer | DEFAULT 0 | |
| bathrooms | decimal(3,1) | DEFAULT 1 | |
| sqft | integer | | Square footage |
| base_rent | decimal(10,2) | NOT NULL | Monthly rent amount |
| status | unit_status (enum) | DEFAULT 'vacant' | vacant, occupied, maintenance, reserved |
| description | text | | Unit notes |
| created_at | timestamptz | DEFAULT now() | |
| updated_at | timestamptz | DEFAULT now() | |

### leases
> Links a tenant to a unit with financial terms.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| unit_id | uuid | FK → units.id, NOT NULL | |
| tenant_id | uuid | FK → profiles.id, NOT NULL | |
| start_date | date | NOT NULL | Lease start |
| end_date | date | NOT NULL | Lease end |
| monthly_rent | decimal(10,2) | NOT NULL | Agreed rent amount |
| security_deposit | decimal(10,2) | DEFAULT 0 | |
| is_active | boolean | DEFAULT true | Current active lease |
| signed_at | timestamptz | | When tenant signed |
| document_url | text | | Signed lease PDF |
| created_at | timestamptz | DEFAULT now() | |
| updated_at | timestamptz | DEFAULT now() | |

### rent_entries
> Monthly rent tracking. Auto-generated from active leases.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| lease_id | uuid | FK → leases.id, NOT NULL | |
| amount_due | decimal(10,2) | NOT NULL | Rent amount for this period |
| amount_paid | decimal(10,2) | DEFAULT 0 | Total paid so far |
| late_fee | decimal(10,2) | DEFAULT 0 | Late fee applied |
| due_date | date | NOT NULL | Payment due date |
| paid_date | date | | When full payment received |
| status | rent_status (enum) | DEFAULT 'pending' | pending, paid, partial, overdue, manual |
| stripe_payment_id | text | | Stripe Payment Intent ID |
| created_at | timestamptz | DEFAULT now() | |
| updated_at | timestamptz | DEFAULT now() | |

### ledger_entries
> **IMMUTABLE.** Financial backbone. Never deleted, only adjusted.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| property_id | uuid | FK → properties.id, NOT NULL | |
| unit_id | uuid | FK → units.id | Optional unit reference |
| type | ledger_entry_type (enum) | NOT NULL | rent_payment, expense, contractor_payment, adjustment, refund, late_fee |
| amount | decimal(10,2) | NOT NULL | Positive = income, negative = expense |
| description | text | NOT NULL | Human-readable description |
| reference_id | uuid | | Links to original entry (for adjustments) |
| stripe_payment_id | text | | Stripe reference |
| created_by | uuid | FK → profiles.id | Who created this entry |
| created_at | timestamptz | DEFAULT now() | Immutable timestamp |

> ⚠️ **No `updated_at` column intentionally.** Ledger entries cannot be modified.

### invites
> Tenant invite tokens.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| email | text | NOT NULL | Tenant email |
| unit_id | uuid | FK → units.id, NOT NULL | Assigned unit |
| invited_by | uuid | FK → profiles.id, NOT NULL | Landlord who sent invite |
| token | text | UNIQUE, NOT NULL | Secure random token |
| lease_terms | jsonb | NOT NULL | monthly_rent, start_date, end_date |
| status | invite_status (enum) | DEFAULT 'pending' | pending, accepted, expired, cancelled |
| expires_at | timestamptz | NOT NULL | Token expiration |
| created_at | timestamptz | DEFAULT now() | |

---

## Contractor Tables

### contractor_profiles
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| user_id | uuid | FK → profiles.id, UNIQUE, NOT NULL | |
| business_name | text | | Business name |
| categories | text[] | NOT NULL | plumbing, electrical, hvac, etc. |
| hourly_rate | decimal(10,2) | | |
| service_area | text[] | | ZIP codes |
| certifications | text[] | | License numbers |
| insurance_info | text | | Insurance details |
| license_doc_url | text | | Uploaded license document |
| insurance_doc_url | text | | Uploaded insurance document |
| is_verified | boolean | DEFAULT false | Admin verified |
| bio | text | | About text |
| created_at | timestamptz | DEFAULT now() | |
| updated_at | timestamptz | DEFAULT now() | |

### work_orders
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| property_id | uuid | FK → properties.id, NOT NULL | |
| unit_id | uuid | FK → units.id | |
| created_by | uuid | FK → profiles.id, NOT NULL | Tenant or landlord |
| assigned_to | uuid | FK → profiles.id | Assigned contractor |
| title | text | NOT NULL | Short description |
| description | text | | Full description |
| category | work_order_category (enum) | NOT NULL | plumbing, electrical, hvac, appliance, structural, pest, other |
| priority | priority_level (enum) | DEFAULT 'medium' | low, medium, high, emergency |
| status | work_order_status (enum) | DEFAULT 'open' | open, approved, assigned, in_progress, completed, closed, rejected |
| photos | text[] | | Array of photo URLs |
| completion_photos | text[] | | Before/after photos |
| rejection_reason | text | | If rejected by landlord |
| created_at | timestamptz | DEFAULT now() | |
| updated_at | timestamptz | DEFAULT now() | |

### work_order_bids
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| work_order_id | uuid | FK → work_orders.id, NOT NULL | |
| contractor_id | uuid | FK → profiles.id, NOT NULL | |
| amount | decimal(10,2) | NOT NULL | Bid price |
| timeline | text | NOT NULL | Estimated completion |
| description | text | | Approach description |
| status | bid_status (enum) | DEFAULT 'pending' | pending, accepted, rejected |
| created_at | timestamptz | DEFAULT now() | |

### contractor_ratings
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| work_order_id | uuid | FK → work_orders.id, NOT NULL | |
| contractor_id | uuid | FK → profiles.id, NOT NULL | |
| rated_by | uuid | FK → profiles.id, NOT NULL | Landlord who rated |
| quality | integer | CHECK 1-5 | Quality of work |
| timeliness | integer | CHECK 1-5 | On-time completion |
| communication | integer | CHECK 1-5 | Responsiveness |
| review_text | text | | Written review |
| created_at | timestamptz | DEFAULT now() | |

---

## Communication Tables

### community_posts
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| property_id | uuid | FK → properties.id, NOT NULL | Scoped to property |
| author_id | uuid | FK → profiles.id, NOT NULL | |
| type | post_type (enum) | DEFAULT 'discussion' | announcement, discussion, event, poll |
| content | text | NOT NULL | Post body |
| image_url | text | | Attached image |
| is_pinned | boolean | DEFAULT false | Pinned by landlord |
| created_at | timestamptz | DEFAULT now() | |
| updated_at | timestamptz | DEFAULT now() | |

### community_comments
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| post_id | uuid | FK → community_posts.id, NOT NULL | |
| author_id | uuid | FK → profiles.id, NOT NULL | |
| content | text | NOT NULL | Comment text |
| parent_id | uuid | FK → community_comments.id | For nested replies |
| created_at | timestamptz | DEFAULT now() | |

### community_events
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| property_id | uuid | FK → properties.id, NOT NULL | |
| created_by | uuid | FK → profiles.id, NOT NULL | |
| type | event_type (enum) | NOT NULL | birthday, holiday, meeting, bbq, welcome, farewell, cultural, custom |
| title | text | NOT NULL | Event name |
| description | text | | Event details |
| event_date | timestamptz | NOT NULL | Date and time |
| location | text | | Common area, rooftop, etc. |
| is_recurring | boolean | DEFAULT false | |
| recurrence_rule | text | | weekly, monthly, yearly |
| rsvp_enabled | boolean | DEFAULT true | |
| photos | text[] | | Event photo gallery |
| is_approved | boolean | DEFAULT true | Moderation flag |
| created_at | timestamptz | DEFAULT now() | |
| updated_at | timestamptz | DEFAULT now() | |

### event_rsvps
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| event_id | uuid | FK → community_events.id, NOT NULL | |
| user_id | uuid | FK → profiles.id, NOT NULL | |
| status | rsvp_status (enum) | NOT NULL | yes, no, maybe |
| created_at | timestamptz | DEFAULT now() | |
| | | UNIQUE(event_id, user_id) | One RSVP per user per event |

### building_alerts
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| property_id | uuid | FK → properties.id, NOT NULL | |
| created_by | uuid | FK → profiles.id, NOT NULL | Landlord/manager |
| category | alert_category (enum) | NOT NULL | water_outage, electricity_outage, gas_issue, elevator, fire_alarm_test, security, parking, pest_control, inspection, general |
| severity | alert_severity (enum) | NOT NULL | critical, important, informational |
| title | text | NOT NULL | Alert headline |
| description | text | | Full description |
| affected_units | uuid[] | | Specific units, or null for all |
| estimated_resolution | timestamptz | | Expected fix time |
| scheduled_start | timestamptz | | For planned maintenance |
| scheduled_end | timestamptz | | For planned maintenance |
| status | alert_status (enum) | DEFAULT 'active' | active, resolved, scheduled |
| resolved_at | timestamptz | | When resolved |
| created_at | timestamptz | DEFAULT now() | |
| updated_at | timestamptz | DEFAULT now() | |

### alert_updates
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| alert_id | uuid | FK → building_alerts.id, NOT NULL | |
| author_id | uuid | FK → profiles.id, NOT NULL | |
| message | text | NOT NULL | Progress update |
| created_at | timestamptz | DEFAULT now() | |

---

## Notification Tables

### notifications
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| user_id | uuid | FK → profiles.id, NOT NULL | |
| type | notification_type (enum) | NOT NULL | rent_due, payment_received, sos_alert, work_order, etc. |
| title | text | NOT NULL | Notification title |
| body | text | NOT NULL | Notification body |
| is_read | boolean | DEFAULT false | |
| data | jsonb | DEFAULT '{}' | Extra data (links, IDs) |
| created_at | timestamptz | DEFAULT now() | |

### notification_preferences
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| user_id | uuid | FK → profiles.id, UNIQUE, NOT NULL | |
| push_enabled | boolean | DEFAULT true | |
| email_enabled | boolean | DEFAULT true | |
| sms_enabled | boolean | DEFAULT true | |
| events | jsonb | DEFAULT '{}' | Per-event overrides |
| created_at | timestamptz | DEFAULT now() | |
| updated_at | timestamptz | DEFAULT now() | |

---

## Emergency Table

### sos_alerts
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| tenant_id | uuid | FK → profiles.id, NOT NULL | Who triggered |
| property_id | uuid | FK → properties.id, NOT NULL | |
| unit_id | uuid | FK → units.id | |
| type | sos_type (enum) | NOT NULL | fire, break_in, medical, flood, gas_leak, other |
| description | text | | Details |
| latitude | decimal(10,7) | | GPS lat |
| longitude | decimal(10,7) | | GPS lng |
| photo_url | text | | Evidence photo |
| status | sos_status (enum) | DEFAULT 'active' | active, acknowledged, resolved |
| acknowledged_by | uuid | FK → profiles.id | Guard/landlord |
| acknowledged_at | timestamptz | | |
| resolved_by | uuid | FK → profiles.id | |
| resolved_at | timestamptz | | |
| resolution_notes | text | | |
| created_at | timestamptz | DEFAULT now() | |

---

## Document Table

### documents
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | |
| uploaded_by | uuid | FK → profiles.id, NOT NULL | |
| entity_type | text | NOT NULL | property, unit, lease, work_order, tenant |
| entity_id | uuid | NOT NULL | ID of linked entity |
| file_name | text | NOT NULL | Original file name |
| file_url | text | NOT NULL | Supabase Storage URL |
| file_type | text | NOT NULL | PDF, JPG, PNG, DOCX |
| file_size | integer | | Bytes |
| category | doc_category (enum) | | lease, invoice, receipt, id, inspection, other |
| created_at | timestamptz | DEFAULT now() | |

---

## Entity Relationships

```
profiles (1) ──→ (many) properties        Landlord owns properties
properties (1) ──→ (many) units            Property contains units
units (1) ──→ (many) leases               Unit has sequential leases
leases (1) ──→ (many) rent_entries         Lease generates monthly rent
rent_entries (1) ──→ (many) ledger_entries  Payments create ledger records
properties (1) ──→ (many) work_orders      Maintenance tied to property
work_orders (1) ──→ (many) work_order_bids Multiple contractors can bid
profiles (1) ──→ (many) sos_alerts         Tenants trigger alerts
properties (1) ──→ (many) community_posts  Community scoped per property
properties (1) ──→ (many) community_events Events scoped per property
properties (1) ──→ (many) building_alerts  Alerts scoped per property
building_alerts (1) ──→ (many) alert_updates Updates on alerts
```

---

## Enums

```sql
CREATE TYPE user_role AS ENUM ('landlord', 'tenant', 'property_manager', 'contractor', 'security_guard');
CREATE TYPE property_type AS ENUM ('single_family', 'apartment', 'mall', 'land', 'mixed_use');
CREATE TYPE unit_status AS ENUM ('vacant', 'occupied', 'maintenance', 'reserved');
CREATE TYPE rent_status AS ENUM ('pending', 'paid', 'partial', 'overdue', 'manual');
CREATE TYPE ledger_entry_type AS ENUM ('rent_payment', 'expense', 'contractor_payment', 'adjustment', 'refund', 'late_fee');
CREATE TYPE invite_status AS ENUM ('pending', 'accepted', 'expired', 'cancelled');
CREATE TYPE work_order_category AS ENUM ('plumbing', 'electrical', 'hvac', 'appliance', 'structural', 'pest', 'other');
CREATE TYPE priority_level AS ENUM ('low', 'medium', 'high', 'emergency');
CREATE TYPE work_order_status AS ENUM ('open', 'approved', 'assigned', 'in_progress', 'completed', 'closed', 'rejected');
CREATE TYPE bid_status AS ENUM ('pending', 'accepted', 'rejected');
CREATE TYPE sos_type AS ENUM ('fire', 'break_in', 'medical', 'flood', 'gas_leak', 'other');
CREATE TYPE sos_status AS ENUM ('active', 'acknowledged', 'resolved');
CREATE TYPE event_type AS ENUM ('birthday', 'holiday', 'meeting', 'bbq', 'welcome', 'farewell', 'cultural', 'custom');
CREATE TYPE rsvp_status AS ENUM ('yes', 'no', 'maybe');
CREATE TYPE alert_category AS ENUM ('water_outage', 'electricity_outage', 'gas_issue', 'elevator', 'fire_alarm_test', 'security', 'parking', 'pest_control', 'inspection', 'general');
CREATE TYPE alert_severity AS ENUM ('critical', 'important', 'informational');
CREATE TYPE alert_status AS ENUM ('active', 'resolved', 'scheduled');
```
