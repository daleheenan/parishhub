# ParishHub — Full Implementation Plan

**Project**: ParishHub — ModernGov for Parishes
**Repo**: https://github.com/daleheenan/parishhub
**Railway**: https://railway.com/project/813d6c49-b555-472a-bac3-db727c89279c
**Services**: web (SvelteKit), postgres (PostgreSQL), redis (session cache), cron-worker (background jobs)
**Date**: 19 March 2026

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     Cloudflare CDN                           │
│            (portal caching, SSL, DDoS)                      │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────┼────────────────────────────────────┐
│                   Railway Platform                           │
│                        │                                     │
│  ┌─────────────────────┴────────────────────┐               │
│  │         SvelteKit Application (web)       │               │
│  │                                           │               │
│  │  ┌────────────┐  ┌─────────────────────┐ │               │
│  │  │ Admin App  │  │ Public Portal (SSR) │ │               │
│  │  │ /admin/*   │  │ *.parishhub.co.uk   │ │               │
│  │  │ (SPA,auth) │  │ (SSR, cached)       │ │               │
│  │  └────────────┘  └─────────────────────┘ │               │
│  │                                           │               │
│  │  ┌────────────────────────────────────┐  │               │
│  │  │         API Routes                  │  │               │
│  │  │  /api/councils    /api/meetings     │  │               │
│  │  │  /api/councillors /api/documents    │  │               │
│  │  │  /api/planning    /api/finance      │  │               │
│  │  │  /api/residents   /api/decisions    │  │               │
│  │  │  /api/ai/*        /api/portal/*     │  │               │
│  │  └────────────────────────────────────┘  │               │
│  └─────────────────────┬────────────────────┘               │
│                        │                                     │
│  ┌────────────┐  ┌─────┴────────┐  ┌────────────────────┐  │
│  │   Redis    │  │  PostgreSQL  │  │  Cloudflare R2     │  │
│  │  (sessions │  │  (data)      │  │  (file storage)    │  │
│  │   cache)   │  │              │  │                    │  │
│  └────────────┘  └──────────────┘  └────────────────────┘  │
│                                                              │
│  ┌────────────────────┐                                     │
│  │   Cron Worker      │                                     │
│  │   (planning import,│                                     │
│  │    reminders,      │                                     │
│  │    scheduled tasks)│                                     │
│  └────────────────────┘                                     │
└──────────────────────────────────────────────────────────────┘
         │              │              │
         ▼              ▼              ▼
  ┌────────────┐ ┌────────────┐ ┌────────────┐
  │ OpenRouter │ │   Resend   │ │  Stripe    │
  │ (AI API)   │ │  (email)   │ │ (billing)  │
  └────────────┘ └────────────┘ └────────────┘
```

## Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Frontend + Server | SvelteKit | 2.x |
| Language | TypeScript | 5.x |
| ORM | Drizzle ORM | 0.35+ |
| Database | PostgreSQL | 16 |
| Session Store | Redis | 7 |
| Auth | Lucia Auth | 3.x |
| CSS | Tailwind CSS | 4.x |
| Component Library | Shadcn-svelte | Latest |
| AI | OpenRouter (Claude) | — |
| Email | Resend | — |
| Payments | Stripe | — |
| File Storage | Cloudflare R2 | — |
| PDF Generation | @react-pdf/renderer or pdf-lib | — |
| Testing | Vitest (unit) + Playwright (e2e) | — |
| Hosting | Railway | — |
| CDN | Cloudflare | — |

## Database Schema (Phase 1)

```sql
-- Multi-tenancy: every table has council_id

CREATE TABLE councils (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  type TEXT NOT NULL CHECK (type IN ('parish', 'town', 'community')),
  subdomain TEXT UNIQUE NOT NULL,
  logo_url TEXT,
  banner_url TEXT,
  primary_color TEXT DEFAULT '#1e40af',
  county TEXT,
  district TEXT,
  region TEXT,
  website_url TEXT,
  billing_tier TEXT DEFAULT 'starter',
  stripe_customer_id TEXT,
  stripe_subscription_id TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  name TEXT NOT NULL,
  role TEXT NOT NULL CHECK (role IN ('clerk', 'councillor', 'admin')),
  mfa_enabled BOOLEAN DEFAULT FALSE,
  mfa_secret TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE user_councils (
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  council_id UUID REFERENCES councils(id) ON DELETE CASCADE,
  role TEXT NOT NULL CHECK (role IN ('clerk', 'councillor', 'rfo')),
  PRIMARY KEY (user_id, council_id)
);

CREATE TABLE sessions (
  id TEXT PRIMARY KEY,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  expires_at TIMESTAMPTZ NOT NULL
);

CREATE TABLE committees (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  council_id UUID REFERENCES councils(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  type TEXT DEFAULT 'committee' CHECK (type IN ('full_council', 'committee', 'sub_committee', 'working_group', 'joint')),
  terms_of_reference TEXT,
  contact_officer TEXT,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE committee_members (
  committee_id UUID REFERENCES committees(id) ON DELETE CASCADE,
  councillor_id UUID REFERENCES councillors(id) ON DELETE CASCADE,
  role TEXT DEFAULT 'member' CHECK (role IN ('chair', 'vice_chair', 'member')),
  PRIMARY KEY (committee_id, councillor_id)
);

CREATE TABLE councillors (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  council_id UUID REFERENCES councils(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id),
  name TEXT NOT NULL,
  ward TEXT,
  party TEXT,
  photo_url TEXT,
  bio TEXT,
  email TEXT,
  phone TEXT,
  address TEXT,
  is_active BOOLEAN DEFAULT TRUE,
  term_start DATE,
  term_end DATE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE councillor_interests (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  councillor_id UUID REFERENCES councillors(id) ON DELETE CASCADE,
  interest_type TEXT NOT NULL CHECK (interest_type IN ('employment', 'sponsorship', 'contracts', 'land', 'licences', 'corporate_tenancy', 'securities', 'other')),
  description TEXT NOT NULL,
  registered_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE meetings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  council_id UUID REFERENCES councils(id) ON DELETE CASCADE,
  committee_id UUID REFERENCES committees(id),
  type TEXT NOT NULL CHECK (type IN ('ordinary', 'extraordinary', 'annual', 'annual_parish')),
  title TEXT NOT NULL,
  date TIMESTAMPTZ NOT NULL,
  venue TEXT,
  contact_officer TEXT,
  status TEXT DEFAULT 'draft' CHECK (status IN ('draft', 'published', 'minutes_draft', 'minutes_approved', 'cancelled')),
  agenda_published_at TIMESTAMPTZ,
  minutes_published_at TIMESTAMPTZ,
  minutes_signed_at TIMESTAMPTZ,
  minutes_text TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE meeting_attendance (
  meeting_id UUID REFERENCES meetings(id) ON DELETE CASCADE,
  councillor_id UUID REFERENCES councillors(id) ON DELETE CASCADE,
  status TEXT DEFAULT 'present' CHECK (status IN ('present', 'absent', 'apologies', 'late')),
  PRIMARY KEY (meeting_id, councillor_id)
);

CREATE TABLE agenda_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  meeting_id UUID REFERENCES meetings(id) ON DELETE CASCADE,
  parent_id UUID REFERENCES agenda_items(id),
  title TEXT NOT NULL,
  description TEXT,
  item_number TEXT NOT NULL,
  sort_order INT NOT NULL,
  is_confidential BOOLEAN DEFAULT FALSE,
  resolution_text TEXT,
  vote_for INT DEFAULT 0,
  vote_against INT DEFAULT 0,
  vote_abstain INT DEFAULT 0,
  action_owner TEXT,
  action_due DATE,
  action_completed BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE declarations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  meeting_id UUID REFERENCES meetings(id) ON DELETE CASCADE,
  councillor_id UUID REFERENCES councillors(id) ON DELETE CASCADE,
  agenda_item_id UUID REFERENCES agenda_items(id),
  interest_type TEXT NOT NULL,
  description TEXT NOT NULL,
  action TEXT DEFAULT 'stayed' CHECK (action IN ('stayed', 'left', 'dispensation')),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE decisions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  council_id UUID REFERENCES councils(id) ON DELETE CASCADE,
  meeting_id UUID REFERENCES meetings(id),
  agenda_item_id UUID REFERENCES agenda_items(id),
  reference TEXT,
  title TEXT NOT NULL,
  decision_text TEXT NOT NULL,
  date TIMESTAMPTZ NOT NULL,
  status TEXT DEFAULT 'made' CHECK (status IN ('made', 'in_progress', 'completed', 'superseded')),
  action_owner TEXT,
  action_due DATE,
  action_completed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE documents (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  council_id UUID REFERENCES councils(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  category TEXT NOT NULL,
  file_url TEXT NOT NULL,
  file_name TEXT NOT NULL,
  file_size INT,
  mime_type TEXT,
  version INT DEFAULT 1,
  visibility TEXT DEFAULT 'public' CHECK (visibility IN ('public', 'private', 'councillors_only')),
  uploaded_by UUID REFERENCES users(id),
  agenda_item_id UUID REFERENCES agenda_items(id),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE outside_bodies (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  council_id UUID REFERENCES councils(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  description TEXT,
  category TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE outside_body_appointments (
  outside_body_id UUID REFERENCES outside_bodies(id) ON DELETE CASCADE,
  councillor_id UUID REFERENCES councillors(id) ON DELETE CASCADE,
  role TEXT DEFAULT 'representative',
  appointed_at TIMESTAMPTZ DEFAULT NOW(),
  PRIMARY KEY (outside_body_id, councillor_id)
);

CREATE TABLE residents (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  council_id UUID REFERENCES councils(id) ON DELETE CASCADE,
  email TEXT NOT NULL,
  name TEXT,
  postcode TEXT,
  subscribed_at TIMESTAMPTZ DEFAULT NOW(),
  alert_planning BOOLEAN DEFAULT FALSE,
  alert_meetings BOOLEAN DEFAULT FALSE,
  alert_newsletter BOOLEAN DEFAULT TRUE,
  unsubscribed_at TIMESTAMPTZ
);

CREATE TABLE planning_apps (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  council_id UUID REFERENCES councils(id) ON DELETE CASCADE,
  reference TEXT NOT NULL,
  address TEXT NOT NULL,
  description TEXT,
  applicant TEXT,
  lpa_url TEXT,
  received_at DATE,
  consultation_end DATE,
  status TEXT DEFAULT 'new' CHECK (status IN ('new', 'under_review', 'response_submitted', 'decided', 'withdrawn')),
  council_response TEXT,
  response_date DATE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE transactions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  council_id UUID REFERENCES councils(id) ON DELETE CASCADE,
  date DATE NOT NULL,
  description TEXT NOT NULL,
  category TEXT NOT NULL,
  amount DECIMAL(10,2) NOT NULL,
  type TEXT NOT NULL CHECK (type IN ('income', 'expenditure')),
  supporting_doc_id UUID REFERENCES documents(id),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE news_posts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  council_id UUID REFERENCES councils(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  body TEXT NOT NULL,
  published_at TIMESTAMPTZ,
  author_id UUID REFERENCES users(id),
  is_draft BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE activity_log (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  council_id UUID REFERENCES councils(id) ON DELETE CASCADE,
  type TEXT NOT NULL,
  title TEXT NOT NULL,
  description TEXT,
  entity_type TEXT,
  entity_id UUID,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_meetings_council_date ON meetings(council_id, date DESC);
CREATE INDEX idx_agenda_items_meeting ON agenda_items(meeting_id, sort_order);
CREATE INDEX idx_documents_council ON documents(council_id, category);
CREATE INDEX idx_councillors_council ON councillors(council_id, is_active);
CREATE INDEX idx_decisions_council ON decisions(council_id, date DESC);
CREATE INDEX idx_planning_council ON planning_apps(council_id, consultation_end);
CREATE INDEX idx_transactions_council ON transactions(council_id, date DESC);
CREATE INDEX idx_activity_council ON activity_log(council_id, created_at DESC);
CREATE INDEX idx_residents_council ON residents(council_id);
CREATE INDEX idx_councils_subdomain ON councils(subdomain);
```

---

## Phase 1: Core Platform (Weeks 1-6)

### Week 1: Project Foundation

**Goal**: Scaffolded project with auth, multi-tenancy, and database.

| Task | Details | Test |
|------|---------|------|
| **1.1** Scaffold SvelteKit project | `pnpm create svelte@latest`, TypeScript, Tailwind 4, shadcn-svelte | Build succeeds |
| **1.2** Configure Drizzle ORM | PostgreSQL adapter, schema files, migration setup | `drizzle-kit push` succeeds |
| **1.3** Database schema (Phase 1 tables) | councils, users, sessions, user_councils, councillors, councillor_interests, committees, committee_members | Migration applies cleanly |
| **1.4** Lucia Auth setup | Email/password auth, session management with Redis, MFA prep | Login/logout flow works |
| **1.5** Multi-tenant middleware | SvelteKit hooks: extract subdomain → resolve council_id → inject into locals | Unit test: subdomain routing |
| **1.6** Railway deployment pipeline | Dockerfile, railway.toml, env vars, health check endpoint | Deploy succeeds, `/health` returns 200 |
| **1.7** CI/CD | GitHub Actions: lint, typecheck, test on PR. Auto-deploy main to Railway | PR check passes |

**Tests (Week 1)**:
```
tests/unit/
  middleware/tenant-resolver.test.ts      — subdomain → council_id mapping
  auth/lucia-session.test.ts              — session create/validate/destroy
  db/schema-validation.test.ts            — all tables exist, FK constraints work

tests/integration/
  auth/register-login.test.ts             — full registration + login flow
  tenant/multi-tenant-isolation.test.ts   — council A cannot see council B's data
```

### Week 2: Council Setup & User Management

**Goal**: Clerk can create a council and invite councillors.

| Task | Details | Test |
|------|---------|------|
| **2.1** Council creation wizard | 4-step form: name/type → branding (logo/colours) → subdomain → billing tier selection | E2E: wizard completion |
| **2.2** Councillor invite flow | Email invite → account creation → auto-assign to council with role | Integration: invite + accept |
| **2.3** Role-based access control | Clerk (full admin), Councillor (view + limited edit), RFO (finance) | Unit: permission checks |
| **2.4** Admin dashboard shell | Sidebar nav, council switcher (for multi-council clerks), overview cards | E2E: dashboard renders |
| **2.5** Committee management | Create/edit committees, assign members with roles (chair/vice/member), terms of reference | Integration: CRUD |
| **2.6** User profile management | Password change, MFA setup, email preferences | Integration: profile update |

**Tests (Week 2)**:
```
tests/unit/
  auth/rbac.test.ts                       — role-based permission matrix
  council/subdomain-validation.test.ts    — subdomain rules (lowercase, no special chars)

tests/integration/
  council/create-council.test.ts          — full wizard flow
  council/invite-councillor.test.ts       — invite → accept → role assignment
  council/committee-crud.test.ts          — create/update/delete committees
```

### Week 3: Meeting Management — Agendas

**Goal**: Clerk can create meetings and build agendas.

| Task | Details | Test |
|------|---------|------|
| **3.1** Meeting CRUD | Create meeting: committee, type, date, time, venue, contact officer | Integration: CRUD |
| **3.2** Agenda builder | Drag-and-drop ordered items. Each item: title, description, supporting docs. Nested sub-items | E2E: drag-and-drop reorder |
| **3.3** Agenda templates | Pre-built templates for standard meetings (apologies, declarations, public participation, planning, finance, correspondence) | Integration: apply template |
| **3.4** Document attachment | Upload supporting documents per agenda item (PDF, Word, Excel ≤25MB) | Integration: upload + attach |
| **3.5** 3-clear-day enforcement | Auto-calculate latest publication date. Warning if publishing too late. Lock agenda after publication | Unit: date calculation (excluding posting day + meeting day) |
| **3.6** Agenda PDF export | Generate print-ready PDF: council header, numbered items, supporting doc references. A4 format for noticeboard | Integration: PDF renders correctly |
| **3.7** Meeting calendar views | Month grid, week, agenda/list view. iCal export feed | E2E: calendar navigation |

**Tests (Week 3)**:
```
tests/unit/
  meetings/clear-day-calculator.test.ts   — 3 clear days logic (excl. posting + meeting day)
  meetings/agenda-numbering.test.ts       — auto-numbering with sub-items
  meetings/pdf-generator.test.ts          — PDF output structure

tests/integration/
  meetings/create-meeting.test.ts         — full meeting creation
  meetings/agenda-builder.test.ts         — add/reorder/remove agenda items
  meetings/agenda-publish.test.ts         — publish + lock + 3-day check
  meetings/calendar-views.test.ts         — month/week/list views render

tests/e2e/
  meetings/agenda-dnd.spec.ts             — drag-and-drop reordering in browser
```

### Week 4: Meeting Management — Minutes & Decisions

**Goal**: Clerk can record minutes, track attendance, and log decisions.

| Task | Details | Test |
|------|---------|------|
| **4.1** Attendance tracker | Mark present/absent/apologies per councillor. Quorum check (⅓ or 3, whichever greater) | Unit: quorum calculation |
| **4.2** Minute-taking editor | Rich text per agenda item. Resolution recording with vote counts (for/against/abstain) | E2E: minute editing |
| **4.3** Declaration of interests | Per-meeting: councillor, interest type, description, action (stayed/left/dispensation) | Integration: CRUD |
| **4.4** Decision extraction | Auto-create Decision records from resolutions. Reference numbering (e.g., "2027/001") | Integration: auto-extract |
| **4.5** Action item tracking | Auto-extract from minutes: who, what, by when. Dashboard showing outstanding actions | Integration: action tracking |
| **4.6** Minutes approval workflow | Draft → review → approve (chair signs). Publish to portal on approval | Integration: workflow states |
| **4.7** Minutes PDF export | Print-ready minutes: attendance list, resolutions, vote counts. For chair to sign | Integration: PDF renders |

**Tests (Week 4)**:
```
tests/unit/
  meetings/quorum-check.test.ts           — ⅓ or 3 (whichever greater) for various council sizes
  meetings/decision-reference.test.ts     — reference numbering (year/sequence)
  meetings/action-extraction.test.ts      — parse action items from resolution text

tests/integration/
  meetings/attendance.test.ts             — mark attendance, quorum warnings
  meetings/minutes-editor.test.ts         — edit minutes per agenda item
  meetings/declarations.test.ts           — record declarations at meeting
  meetings/decisions.test.ts              — auto-create decisions from resolutions
  meetings/minutes-approval.test.ts       — draft → approve → publish workflow
```

### Week 5: Document Library & Councillor Directory

**Goal**: Full document management and public councillor profiles.

| Task | Details | Test |
|------|---------|------|
| **5.1** Document library CRUD | Upload, categorise, version, set visibility. Categories: Standing Orders, Financial Regs, Policies, Audit, Minutes, Agendas | Integration: CRUD |
| **5.2** Cloudflare R2 integration | File upload/download via R2 SDK. Signed URLs for private docs | Integration: upload + retrieve |
| **5.3** Transparency checklist | "You're missing X required document" — compare published docs against Transparency Code requirements | Unit: checklist logic |
| **5.4** Councillor directory (admin) | CRUD councillors, manage DPI register, committee memberships, outside body appointments | Integration: CRUD |
| **5.5** Outside Bodies management | Create/edit outside bodies, appoint councillors | Integration: CRUD |
| **5.6** Document search | Full-text search with filters: date range, category, committee | Integration: search queries |

**Tests (Week 5)**:
```
tests/unit/
  documents/transparency-checklist.test.ts — required doc check against Transparency Code
  documents/file-validation.test.ts        — size limits, allowed types

tests/integration/
  documents/upload-download.test.ts        — R2 upload, retrieve, signed URLs
  documents/version-control.test.ts        — upload new version, archive old
  councillors/directory-crud.test.ts       — create/update councillors
  councillors/interests-register.test.ts   — manage DPI register
  councillors/outside-bodies.test.ts       — appointments management
  documents/search.test.ts                 — full-text + filtered search
```

### Week 6: Public Portal & Billing

**Goal**: Branded public-facing portal and Stripe billing.

| Task | Details | Test |
|------|---------|------|
| **6.1** Portal layout | SSR pages: header (logo, council name), nav (Meetings, Councillors, Documents, News, Contact), footer | E2E: portal renders |
| **6.2** Meeting calendar (public) | Month/week/list views showing upcoming + past meetings. Click → agenda/minutes | E2E: calendar navigation |
| **6.3** Councillor directory (public) | Browse by name/ward/party. Profile pages with DPI register (PDF download), voting record, committee memberships, outside bodies | E2E: directory browse |
| **6.4** Find your councillor | Postcode lookup → ward → councillor(s) | Integration: postcode → councillor |
| **6.5** Document library (public) | Browse by category. Transparency page auto-generated | E2E: document browse |
| **6.6** What's New feed | Activity feed: recently published agendas, minutes, documents | Integration: activity logging |
| **6.7** RSS feeds | Per-committee and site-wide RSS for meeting updates | Integration: RSS generation |
| **6.8** Decision register (public) | Searchable decisions with date, committee, status filters | E2E: decision search |
| **6.9** Contact form | Resident → clerk message with GDPR consent checkbox | E2E: form submission |
| **6.10** Newsletter signup | Email collection with double opt-in. GDPR-compliant | Integration: subscribe flow |
| **6.11** Breadcrumb navigation | "Home > Meetings > Finance Committee > 12 March 2027" | Unit: breadcrumb builder |
| **6.12** Stripe billing | Subscription creation, tier management, webhooks (payment success/failure/cancel) | Integration: Stripe webhooks |
| **6.13** WCAG 2.1 AA audit | Skip links, ARIA landmarks, keyboard navigation, colour contrast, screen reader testing | Manual + axe-core automated |
| **6.14** SEO | Meta tags, structured data (LocalBusiness + GovernmentOrganization), sitemap.xml, robots.txt | Lighthouse audit |
| **6.15** VCard download | .vcf file generation for councillor contacts | Unit: VCard format |

**Tests (Week 6)**:
```
tests/unit/
  portal/breadcrumb.test.ts               — path → breadcrumb generation
  portal/rss-feed.test.ts                 — valid RSS XML output
  portal/vcard.test.ts                    — valid .vcf format
  portal/seo-meta.test.ts                 — correct meta tags per page type

tests/integration/
  portal/public-meeting-pages.test.ts     — agenda/minutes render without auth
  portal/public-councillors.test.ts       — directory, profile, interests
  portal/whats-new.test.ts                — activity feed population
  portal/decision-register.test.ts        — search + filter decisions
  portal/contact-form.test.ts             — submission + email delivery
  portal/newsletter-signup.test.ts        — subscribe + double opt-in
  billing/stripe-checkout.test.ts         — subscription creation
  billing/stripe-webhooks.test.ts         — payment events handling

tests/e2e/
  portal/full-portal-navigation.spec.ts   — navigate all public pages
  portal/accessibility.spec.ts            — axe-core WCAG checks
  portal/mobile-responsive.spec.ts        — viewport breakpoints
```

---

## Phase 2: Engagement & Compliance (Weeks 7-12)

### Week 7-8: Planning Application Tracker

| Task | Details | Test |
|------|---------|------|
| **7.1** Planning app CRUD | Manual entry: reference, address, description, applicant, dates | Integration: CRUD |
| **7.2** AI enrichment | Paste URL → AI extracts planning details (reference, address, type) | Integration: AI extraction |
| **7.3** Email forwarding parser | Forwarded LPA notification emails → auto-create planning records | Integration: email parsing |
| **7.4** Consultation deadline tracking | Countdown to 21-day deadline. Red/amber/green status | Unit: deadline calculation |
| **7.5** AI response drafting | Generate draft consultation response based on application type + local policies | Integration: AI drafting |
| **7.6** Council response logging | Record response, date, attach as PDF | Integration: response workflow |
| **7.7** Planning alerts (residents) | Opt-in by postcode. Email when new application in their area | Integration: alert matching |
| **7.8** Portal planning page | Public list of current applications with status, deadlines, council response | E2E: portal page |

### Week 9-10: Financial Transparency & AI Minutes

| Task | Details | Test |
|------|---------|------|
| **9.1** Transaction entry | Income/expenditure log: date, description, category, amount | Integration: CRUD |
| **9.2** Category management | Precept, grants, s137, maintenance, admin, salaries, insurance, etc. | Integration: categories |
| **9.3** Transparency dashboard | Public spending page: charts, category breakdown, payments >£100 | E2E: dashboard renders |
| **9.4** CSV import (Scribe/Rialtas) | Import transactions from accounting software exports | Integration: CSV parsing |
| **9.5** AI minute drafting | Clerk inputs rough notes → AI generates formal minutes structured by agenda item | Integration: AI quality |
| **9.6** AI minute editing | Side-by-side: rough notes + AI draft. Clerk edits and approves | E2E: editing workflow |

### Week 11-12: Communications & Resident Engagement

| Task | Details | Test |
|------|---------|------|
| **11.1** Newsletter composer | WYSIWYG editor → HTML email. Council branding. Send via Resend | Integration: compose + send |
| **11.2** Notice board | Portal page for announcements, road closures, events | Integration: CRUD |
| **11.3** Event listings | Date, time, location, description. Public calendar | Integration: CRUD |
| **11.4** Issue reporting | Resident form: category, location, description. Clerk dashboard | Integration: submit + track |
| **11.5** Issue response management | Clerk responds within platform. Audit trail | Integration: response flow |
| **11.6** Compliance checker | Automated Transparency Code audit: missing docs, overdue publications | Unit: compliance rules |

---

## Phase 3: Intelligence & Scale (Weeks 13-18)

### Week 13-14: AI Clerk Assistant & Multi-Council

| Task | Details |
|------|---------|
| **13.1** Procedural Q&A | RAG over NALC/SLCC guidance: co-option, declarations, standing orders, s137 |
| **13.2** Template correspondence | Generate standard letters: allotment notices, planning responses, contractor instructions |
| **13.3** Agenda suggestions | Based on outstanding actions, upcoming deadlines, recurring items |
| **13.4** Multi-council clerk dashboard | Single login, council switcher, cross-council calendar, shared templates |

### Week 15-16: Association Tier & Benchmarking

| Task | Details |
|------|---------|
| **15.1** Association admin dashboard | Bulk council management, onboarding, co-branded portals |
| **15.2** Bulk council onboarding | CSV import of councils, auto-provision subdomains |
| **15.3** Association-wide reporting | Aggregated stats across member councils |
| **15.4** Benchmarking | Anonymous comparisons: precept levels, meeting frequency, planning response rates |

### Week 17-18: Polish, Beta, Launch

| Task | Details |
|------|---------|
| **17.1** Allotment management | Plot tracking, waiting list, tenant comms, rent reminders |
| **17.2** FOI request log | Track requests, responses, 20-day deadline |
| **17.3** Beta programme | 3-5 town councils, free, in exchange for feedback + case studies |
| **17.4** Performance optimisation | Portal page caching, database query optimisation, Lighthouse > 90 |
| **17.5** Security audit | OWASP top 10 review, dependency audit, CSP headers |
| **17.6** Documentation | Clerk onboarding guide, video tutorials, FAQ |

---

## Test Strategy

### Test Pyramid

```
          ┌─────────┐
          │   E2E   │  ~20 tests (Playwright)
          │ (slow)  │  Full user journeys
         ─┼─────────┼─
         │Integration│  ~80 tests (Vitest + test DB)
         │  (medium) │  API routes, DB queries, services
        ─┼───────────┼─
        │    Unit     │  ~120 tests (Vitest)
        │   (fast)    │  Pure functions, calculations, formatters
        └─────────────┘
```

### Test Configuration

```typescript
// vitest.config.ts
export default defineConfig({
  test: {
    include: ['tests/**/*.test.ts'],
    exclude: ['tests/e2e/**'],
    setupFiles: ['tests/setup.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html'],
      thresholds: { lines: 80, branches: 75, functions: 80 }
    }
  }
});

// playwright.config.ts
export default defineConfig({
  testDir: 'tests/e2e',
  use: {
    baseURL: 'http://localhost:5173',
    trace: 'on-first-retry'
  },
  webServer: {
    command: 'pnpm dev',
    port: 5173,
    reuseExistingServer: true
  }
});
```

### CI/CD Pipeline (GitHub Actions)

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: parishhub_test
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports: ['5432:5432']
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
      - run: pnpm typecheck
      - run: pnpm test:unit
      - run: pnpm test:integration
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/parishhub_test
      - run: pnpm build
```

### Key Test Scenarios

| Category | Scenario | Type |
|----------|----------|------|
| **Multi-tenancy** | Council A's data is invisible to Council B | Integration |
| **3-clear-day rule** | Thursday publication for Monday meeting is valid; Friday is too late | Unit |
| **Quorum** | 9-member council needs 3; 15-member needs 5 | Unit |
| **Decision references** | First decision of 2027 = "2027/001", cross-year reset | Unit |
| **Portal access** | Public pages render without auth; admin pages redirect to login | E2E |
| **PDF export** | Agenda PDF contains council header, numbered items, correct date | Integration |
| **WCAG** | All portal pages pass axe-core automated checks | E2E |
| **Stripe webhooks** | Subscription created → council activated; payment failed → grace period | Integration |
| **Subdomain routing** | `examplepc.parishhub.co.uk` → correct council portal | Unit |
| **AI minutes** | Rough notes → structured minutes with resolutions | Integration |

---

## Railway Configuration

### railway.toml (web service)

```toml
[build]
builder = "DOCKERFILE"
dockerfilePath = "Dockerfile"

[deploy]
healthcheckPath = "/health"
healthcheckTimeout = 300
startCommand = "node build"
restartPolicyType = "ON_FAILURE"
restartPolicyMaxRetries = 3

[service]
internalPort = 3000
```

### Environment Variables

| Variable | Service | Description |
|----------|---------|-------------|
| `DATABASE_URL` | web, cron-worker | PostgreSQL connection (auto from Railway) |
| `REDIS_URL` | web | Redis connection (auto from Railway) |
| `OPENROUTER_API_KEY` | web, cron-worker | AI API access |
| `RESEND_API_KEY` | web, cron-worker | Email sending |
| `STRIPE_SECRET_KEY` | web | Stripe billing |
| `STRIPE_WEBHOOK_SECRET` | web | Stripe webhook verification |
| `R2_ACCESS_KEY_ID` | web | Cloudflare R2 file storage |
| `R2_SECRET_ACCESS_KEY` | web | Cloudflare R2 file storage |
| `R2_BUCKET` | web | Cloudflare R2 bucket name |
| `R2_ENDPOINT` | web | Cloudflare R2 endpoint URL |
| `SESSION_SECRET` | web | Session encryption key |
| `PUBLIC_BASE_URL` | web | `https://parishhub.co.uk` |
| `PUBLIC_PORTAL_DOMAIN` | web | `parishhub.co.uk` (for subdomain routing) |

### Dockerfile

```dockerfile
FROM node:20-alpine AS builder
RUN corepack enable && corepack prepare pnpm@latest --activate
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile
COPY . .
RUN pnpm build
RUN pnpm prune --prod

FROM node:20-alpine AS runner
WORKDIR /app
COPY --from=builder /app/build ./build
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./
EXPOSE 3000
ENV NODE_ENV=production
ENV PORT=3000
CMD ["node", "build"]
```

---

## Project Structure

```
parishhub/
├── .github/
│   └── workflows/
│       └── ci.yml
├── src/
│   ├── lib/
│   │   ├── server/
│   │   │   ├── db/
│   │   │   │   ├── schema/           # Drizzle schema files
│   │   │   │   │   ├── councils.ts
│   │   │   │   │   ├── users.ts
│   │   │   │   │   ├── meetings.ts
│   │   │   │   │   ├── councillors.ts
│   │   │   │   │   ├── documents.ts
│   │   │   │   │   ├── planning.ts
│   │   │   │   │   ├── finance.ts
│   │   │   │   │   └── index.ts
│   │   │   │   ├── migrations/
│   │   │   │   └── client.ts          # Drizzle client
│   │   │   ├── auth/
│   │   │   │   ├── lucia.ts           # Lucia config
│   │   │   │   └── rbac.ts           # Permission checks
│   │   │   ├── services/
│   │   │   │   ├── meeting.service.ts
│   │   │   │   ├── council.service.ts
│   │   │   │   ├── councillor.service.ts
│   │   │   │   ├── document.service.ts
│   │   │   │   ├── planning.service.ts
│   │   │   │   ├── finance.service.ts
│   │   │   │   ├── decision.service.ts
│   │   │   │   ├── ai.service.ts
│   │   │   │   ├── email.service.ts
│   │   │   │   ├── pdf.service.ts
│   │   │   │   ├── r2.service.ts
│   │   │   │   └── stripe.service.ts
│   │   │   └── utils/
│   │   │       ├── clear-days.ts      # 3-clear-day calculator
│   │   │       ├── quorum.ts          # Quorum calculation
│   │   │       ├── decision-ref.ts    # Decision reference numbering
│   │   │       ├── vcard.ts           # VCard generation
│   │   │       └── rss.ts            # RSS feed generation
│   │   ├── components/
│   │   │   ├── ui/                    # shadcn-svelte components
│   │   │   ├── admin/
│   │   │   │   ├── AgendaBuilder.svelte
│   │   │   │   ├── MinuteEditor.svelte
│   │   │   │   ├── AttendanceTracker.svelte
│   │   │   │   ├── DeclarationForm.svelte
│   │   │   │   ├── DocumentUpload.svelte
│   │   │   │   ├── MeetingCalendar.svelte
│   │   │   │   └── CouncilSwitcher.svelte
│   │   │   └── portal/
│   │   │       ├── MeetingCalendar.svelte
│   │   │       ├── CouncillorCard.svelte
│   │   │       ├── DecisionList.svelte
│   │   │       ├── ActivityFeed.svelte
│   │   │       ├── Breadcrumbs.svelte
│   │   │       └── ContactForm.svelte
│   │   └── stores/
│   │       ├── council.ts
│   │       └── user.ts
│   ├── routes/
│   │   ├── (admin)/                   # Authenticated admin routes
│   │   │   ├── +layout.svelte
│   │   │   ├── +layout.server.ts      # Auth guard
│   │   │   ├── dashboard/
│   │   │   ├── meetings/
│   │   │   │   ├── +page.svelte       # Meeting list
│   │   │   │   ├── new/               # Create meeting
│   │   │   │   └── [id]/
│   │   │   │       ├── +page.svelte   # Meeting detail
│   │   │   │       ├── agenda/        # Agenda builder
│   │   │   │       ├── minutes/       # Minute editor
│   │   │   │       └── attendance/    # Attendance tracker
│   │   │   ├── councillors/
│   │   │   ├── documents/
│   │   │   ├── planning/
│   │   │   ├── finance/
│   │   │   ├── committees/
│   │   │   ├── outside-bodies/
│   │   │   ├── residents/
│   │   │   ├── news/
│   │   │   └── settings/
│   │   ├── (portal)/                  # Public portal routes (SSR)
│   │   │   ├── +layout.svelte
│   │   │   ├── +layout.server.ts      # Resolve council from subdomain
│   │   │   ├── +page.svelte           # Portal homepage
│   │   │   ├── meetings/
│   │   │   │   ├── +page.svelte       # Calendar view
│   │   │   │   └── [id]/+page.svelte  # Meeting agenda/minutes
│   │   │   ├── councillors/
│   │   │   │   ├── +page.svelte       # Directory (alpha/ward/party)
│   │   │   │   ├── [id]/+page.svelte  # Profile + interests + votes
│   │   │   │   └── find/+page.svelte  # Find by postcode
│   │   │   ├── documents/
│   │   │   ├── decisions/
│   │   │   ├── planning/
│   │   │   ├── finance/
│   │   │   ├── news/
│   │   │   ├── whats-new/
│   │   │   ├── outside-bodies/
│   │   │   ├── contact/
│   │   │   └── subscribe/
│   │   ├── (auth)/
│   │   │   ├── login/
│   │   │   ├── register/
│   │   │   └── forgot-password/
│   │   ├── api/
│   │   │   ├── meetings/
│   │   │   ├── councillors/
│   │   │   ├── documents/
│   │   │   ├── planning/
│   │   │   ├── finance/
│   │   │   ├── decisions/
│   │   │   ├── ai/
│   │   │   ├── stripe/webhooks/
│   │   │   ├── rss/
│   │   │   └── health/
│   │   └── +hooks.server.ts           # Tenant resolution, auth, error handling
│   └── app.html
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── e2e/
│   └── setup.ts
├── drizzle/
│   └── migrations/
├── static/
├── Dockerfile
├── railway.toml
├── svelte.config.js
├── tailwind.config.ts
├── tsconfig.json
├── vitest.config.ts
├── playwright.config.ts
├── package.json
└── CLAUDE.md
```

---

## Definition of Done (Phase 1)

- [ ] Clerk can register, create council, invite councillors
- [ ] Clerk can create meetings with full agendas (drag-and-drop)
- [ ] 3-clear-day rule enforced with warnings
- [ ] Clerk can record attendance, minutes, votes, declarations
- [ ] Decisions auto-extracted with reference numbering
- [ ] Action items tracked with due dates
- [ ] PDF export of agendas and minutes (print-ready)
- [ ] Document library with version control and R2 storage
- [ ] Councillor directory with DPI register, committee memberships, outside bodies
- [ ] Public portal: meetings, councillors (with postcode lookup), documents, decisions, What's New, RSS
- [ ] WCAG 2.1 AA compliant portal
- [ ] Stripe billing (3 tiers + association)
- [ ] Multi-tenant: council data fully isolated
- [ ] Deployed on Railway with health checks
- [ ] CI/CD on GitHub Actions
- [ ] ~220 tests passing (120 unit + 80 integration + 20 e2e)
- [ ] Lighthouse score > 90 on portal pages
