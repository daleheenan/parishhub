# ParishHub — Business Requirements Document

**Version**: 1.2
**Date**: 19 March 2026
**Author**: Dale + Claude
**Status**: Draft

**Changes in v1.2**: Live ModernGov portal review — added 12 missing features (find-councillor-by-postcode, calendar views, What's New feed, RSS, Outside Bodies, VCard, voting records, per-meeting declarations, PDF export, committee terms of reference, advanced document search, decision register, breadcrumb navigation). Added Committee, OutsideBody, Declaration, and Decision entities to data model. Updated meeting management with 4 new requirements (MM-15 to MM-18). Updated councillor directory with 6 new requirements (CD-05 to CD-12). Updated public portal with 4 new requirements (PP-14 to PP-17).

**Changes in v1.1**: Added ModernGov positioning ("ModernGov for parishes"), new competitors (CMISLite, GovMeetings, DigiClerk), detailed meeting legal requirements, PlanX planning data strategy, ModernGov feature mapping appendix, accurate NALC/CALC details (36 CALCs, 90% membership)

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Market Analysis](#3-market-analysis)
4. [User Personas](#4-user-personas)
5. [Product Vision & Scope](#5-product-vision--scope)
6. [Functional Requirements](#6-functional-requirements)
7. [Non-Functional Requirements](#7-non-functional-requirements)
8. [Data Model](#8-data-model)
9. [Technical Architecture](#9-technical-architecture)
10. [Integration Requirements](#10-integration-requirements)
11. [Pricing & Business Model](#11-pricing--business-model)
12. [Go-to-Market Strategy](#12-go-to-market-strategy)
13. [Phased Delivery Plan](#13-phased-delivery-plan)
14. [Risk Register](#14-risk-register)
15. [Success Metrics](#15-success-metrics)
16. [Appendices](#16-appendices)

---

## 1. Executive Summary

**ParishHub** is a modern, purpose-built digital platform for England's ~10,000 parish and town councils — essentially **"ModernGov for parishes."**

Civica's ModernGov dominates governance and meeting management for principal authorities (~195 of 317 councils in England, ~£15-25K/year). But its enterprise pricing, complexity, and architecture make it completely unsuitable for parish councils. ParishHub delivers the core ModernGov value proposition — structured meeting lifecycle, public transparency portal, councillor management, decision tracking — at a price and complexity level designed for a part-time clerk managing a 12-member council on 15 hours a week.

It replaces the current patchwork of Facebook groups, shared email inboxes, paper agendas, and static websites with a single, GDPR-compliant system for meeting management, resident communication, document publishing, financial transparency, and planning consultation tracking.

### Why ParishHub

Parish and town councils are the most local tier of UK democracy, yet they operate with the least technology. Principal authorities have ModernGov, CMIS, and dedicated governance officers. Parish councils have Word documents, email, and Facebook. The tools that do exist (AdvantEDGE for basic admin, Scribe/RBS Rialtas for accounts, Parish Online for mapping) are narrow, disconnected, and none deliver the structured meeting-and-governance lifecycle that ModernGov provides to larger councils.

ParishHub fills this gap with a single platform that handles the core operational needs of a parish council:

- **Meetings**: agenda creation, minute-taking (AI-assisted), attendance tracking, automatic publication
- **Documents**: standing orders, financial regulations, audit reports — always current, always accessible
- **Residents**: branded portal, issue reporting, newsletter signup, planning application alerts
- **Finance**: income/expenditure dashboard meeting Transparency Code requirements
- **Planning**: auto-import local planning applications, track consultation deadlines, AI-assisted response drafting
- **Compliance**: GDPR, FOI, Transparency Code — built-in, not bolted-on

### Key Differentiators

| Factor | ParishHub | ModernGov | AdvantEDGE | Others |
|--------|-----------|-----------|------------|--------|
| Purpose-built for parish councils | Yes | No (enterprise, principal authorities only) | Yes (but poor UX) | Parish Online (mapping), Scribe (accounts) |
| Meeting lifecycle (agendas → minutes → decisions → actions) | Full lifecycle with AI | Full lifecycle (industry standard) | Basic agenda/minutes | None |
| Public transparency portal | Branded subdomain | Council-hosted portal (dated ASP.NET UI) | No public portal | Hugo Fox (website only) |
| Planning application tracking | Auto-import + AI responses | No | No | Manual monitoring |
| Financial transparency | Automated dashboard | No (governance only) | Yes (finance module) | Scribe (accounts only, no public dashboard) |
| AI-assisted features | Minutes, planning responses, clerk Q&A | None | None | GovMeetings (basic AI) |
| Modern UX | SvelteKit SPA, mobile-first | Dated WebForms UI | Reported slow/glitchy | Variable |
| Pricing for parish budgets | £25-65/month | £15-25K/year (100x more expensive) | Contract-based | Parish Online ~£50-200/yr, Scribe ~£144+/yr |
| Councillor register of interests | Built-in, public | Built-in, public | No | Manual (paper forms) |

---

## 2. Problem Statement

### The Current State

Parish councils are legally required to:
- Publish meeting agendas 3 clear days before meetings
- Record and publish minutes of all meetings
- Maintain a public register of councillors' interests
- Publish annual governance statements and audit reports
- Respond to planning application consultations within 21 days
- Comply with the Transparency Code (if income >£25,000) or Smaller Authorities Transparency (if income ≤£25,000)
- Handle FOI requests within 20 working days
- Comply with GDPR for all resident data

**How they actually do it today:**

| Requirement | Current Reality |
|-------------|----------------|
| Agendas | Word document emailed to councillors, printed for noticeboard |
| Minutes | Clerk types in Word, emails to councillors, uploads PDF to website (if they have one) |
| Planning consultations | Clerk manually checks council planning portal weekly, often misses deadlines |
| Financial transparency | Annual spreadsheet uploaded to website once a year |
| Resident communication | Facebook group (privacy nightmare), occasional paper newsletter |
| Document management | Shared Dropbox/Google Drive or USB stick passed between clerks |
| FOI requests | Ad-hoc email responses with no audit trail |
| Councillor interests | Paper form filed in clerk's filing cabinet |

### The Pain

1. **Clerk overload**: Most parish clerks work 10-20 hours/week and manage everything from meetings to finance to planning to resident complaints. Every manual process steals time from meaningful governance work.

2. **Compliance risk**: Councils that fail transparency requirements face audit qualification, public complaints, and potential intervention. With no tooling to automate compliance, many small councils are technically non-compliant without knowing it.

3. **Democratic deficit**: Residents can't easily find out what their council is doing. Agendas buried in Facebook posts, minutes as PDFs on static websites (if published at all), no way to report issues or track responses.

4. **Knowledge loss**: When a clerk leaves (average tenure ~5 years), institutional knowledge leaves with them. No central system means the new clerk starts from scratch.

5. **Planning failures**: Parish councils miss planning consultation deadlines because there's no automated tracking. By the time the clerk spots an application, the 21-day response window may be half gone.

---

## 3. Market Analysis

### Total Addressable Market (TAM)

| Segment | Count | Avg Price | Annual Revenue |
|---------|-------|-----------|---------------|
| Parish councils (England) | ~10,000 | £40/month | £4,800,000 |
| Town councils (England) | ~500 | £55/month | £330,000 |
| Community councils (Wales) | ~735 | £35/month | £308,700 |
| Community councils (Scotland) | ~1,200 | £30/month | £432,000 |
| **Total TAM** | **~12,435** | | **£5,870,700** |

### Serviceable Addressable Market (SAM)

Focus on England initially (largest, most standardised legal framework):

| Segment | Count | Notes |
|---------|-------|-------|
| Town councils (>£100K budget) | ~300 | Can easily afford £45-65/month, most admin pain |
| Larger parish councils (£25K-100K budget) | ~3,000 | Transparency Code applies, motivated buyers |
| Smaller parish councils (<£25K budget) | ~6,700 | Price-sensitive, simpler needs |
| **SAM** | **~10,000** | |

### Realistic Year 1-3 Targets

| Year | Councils | Penetration | MRR | ARR |
|------|----------|-------------|-----|-----|
| Year 1 | 100-200 | 1-2% | £4,000-8,000 | £48K-96K |
| Year 2 | 500-800 | 5-8% | £20,000-32,000 | £240K-384K |
| Year 3 | 1,500-2,500 | 15-25% | £60,000-100,000 | £720K-1.2M |

### Competitive Landscape

| Competitor | What It Does | Pricing | Limitations |
|------------|-------------|---------|-------------|
#### Governance & Meeting Management

| Competitor | What It Does | Pricing | Users | Strengths & Weaknesses |
|------------|-------------|---------|-------|----------------------|
| **ModernGov** (Civica) | Full meeting lifecycle: agendas, minutes, decisions, councillor profiles, public portal. Industry standard for principal authorities | ~£15-25K/year (G-Cloud procurement) | ~195 principal councils (55-65% market share) | **The benchmark** for what governance software should do. But **enterprise-only** — cost and complexity make it impossible for parishes. Dated ASP.NET WebForms UI. SOAP-only APIs |
| **CMIS** (Astech) | Direct ModernGov competitor for principal councils | Enterprise pricing | Used by Birmingham and others | Similar to ModernGov. Main alternative for large councils |
| **CMISLite** (Astech) | Cut-down version of CMIS specifically for town/parish councils | Unknown (likely £500-2K/year) | Unknown (small) | **Direct competitor** — purpose-built governance for smaller councils. But limited information available on actual adoption and features |
| **AdvantEDGE** (Edge IT) | Cloud-based modular suite — 10 modules including finance, agendas, allotments, CRM | Monthly or 1/3/5-year contracts. Additional users from £108/yr | 330+ councils | Most comprehensive feature set for parishes. But **reported poor UX** — slow, glitchy, hybrid desktop/web that doesn't integrate smoothly |
| **GovMeetings** (Cloudy IT) | Microsoft 365-based, AI-powered meeting management | Unknown (relatively new) | Unknown (new entrant) | Modern approach, AI features. But **requires Microsoft 365** — dependency on existing stack. Limited track record |
| **DigiClerk** (Auxco) | SaaS platform for parish councils — meetings, file storage, finance | Mostly free with paid tiers | Unknown (new) | Modern, SaaS-native. But **early stage** — limited feature depth. Free tier may indicate lack of paying customers |

#### Financial Software

| Competitor | What It Does | Pricing | Users | Strengths & Weaknesses |
|------------|-------------|---------|-------|----------------------|
| **Scribe Accounts** | Cloud-based accounting, purpose-built for parish councils | From £12/month (~£144/yr) | 1,100-1,500+ councils | Modern UI, strong onboarding, largest parish customer base. But **accounting only** — no agenda/minutes, no website, no governance |
| **RBS Rialtas (Omega)** | Desktop/installed accounting. Moving to cloud | Not public (quoted per council). Designed for precept >£150K | 1,000+ councils | Comprehensive financials. But **dated interface**, desktop-centric, expensive, training charges extra |
| **Easy PC Accounts** | Excel-based accounting template | One-off from £50 | Unknown | Very cheap. But **it's a spreadsheet** — no multi-user, no cloud, no audit trail |

#### Websites & Community Platforms

| Competitor | What It Does | Pricing | Strengths & Weaknesses |
|------------|-------------|---------|----------------------|
| **Parish Online** | GIS/mapping + website hosting | Mapping from £50/yr. Websites from £300/yr | Unique mapping capability with OS data. But **no governance, no finance** features |
| **Hugo Fox / 2commune** | Website builders for parish councils | £99-300/year | Websites only, no admin tools |
| **Facebook Groups** | De facto community platform | Free | No governance, privacy nightmare, no audit trail, algorithmic feed |
| **Microsoft Excel** | Still the most common "tool" | Included with Office | No structure, no compliance, no audit trail |

### Competitive Positioning Summary

```
                    HIGH COMPLEXITY / HIGH COST
                            │
              ModernGov ●   │   ● CMIS
              (£15-25K/yr)  │
                            │
          CMISLite ●        │
                            │
   AdvantEDGE ●             │
   (330+ councils)          │
                            │
   GovMeetings ● DigiClerk ●│
   (new, AI)    (new, free) │
                            │
   ★ ParishHub              │
   (target position)        │
                            │
              Scribe ●      │   (finance only)
                            │
                    LOW COMPLEXITY / LOW COST
```

**Key insights**:
1. **ModernGov is the gold standard** for governance — but at 100x the price, parishes can't touch it. ParishHub brings ModernGov-calibre meeting lifecycle management to the parish tier.
2. **CMISLite is the closest direct competitor** — but has minimal visible market traction and limited information. Investigate further before build.
3. **GovMeetings and DigiClerk are new entrants** — validates the market opportunity but neither has significant adoption yet.
4. **AdvantEDGE has 330+ councils** — proving parishes will pay for comprehensive tools, even with poor UX. ParishHub with good UX could capture this market.
5. **Scribe has ~1,500 councils** — the largest parish software install base. Integration (not competition) is the strategy. Import from Scribe, don't replace it.
6. No single tool covers meetings + documents + finance + planning + resident engagement. AdvantEDGE is the closest but has poor UX. **The "ModernGov for parishes" positioning is wide open.**

---

## 4. User Personas

### Primary: The Parish Clerk

**Name**: Sarah (composite)
**Role**: Parish Clerk & Responsible Financial Officer (RFO)
**Hours**: 15-20 hours/week (often part-time, sometimes employed across 2-3 councils)
**Tech literacy**: Moderate — confident with email, Word, basic websites. Can use Facebook. Unlikely to configure APIs or write formulas. Excel remains the dominant tool for many.
**Age**: 45-65 (majority, typically middle-aged or older women based on SLCC demographics)
**Hours**: 92%+ of clerks work more than contracted hours — averaging 3-5 additional unpaid hours per week
**Pay**: NALC/SLCC national pay scales SCP 7-49. Small councils: £12-15/hour. Larger towns: up to £25+/hour
**Turnover**: 25-30% — double the UK average of 12-15%. Attributed to treatment, not ability
**CiLCA qualified**: A minority hold the Certificate in Local Council Administration

**Pain points**:
- Drowning in admin: meeting prep, minutes, finance, planning, FOI, allotments, bus shelters, dog bins — it never ends. **84% say workload has increased** over the past 5 years
- Fear of getting compliance wrong: "Am I publishing everything I'm supposed to?" — Transparency Code, GDPR, FOI, employment law, audit requirements all on one person
- Planning applications: "I check the council website every week but sometimes miss things"
- Handover anxiety: "If I leave, nobody will know where anything is" — high turnover means knowledge loss is constant
- Isolation: often the sole employee, working from home, no HR department
- Difficult councillors: standards and behaviour issues are a major SLCC focus area
- Underpaid relative to the extraordinary breadth of responsibilities (simultaneously administrator, accountant, legal adviser, HR manager, project manager, and communications officer)
- Resident complaints via Facebook: "I can't manage council business on my personal Facebook"

**What she wants**:
- One place for everything council-related
- Automatic compliance: "Tell me what I need to publish and help me do it"
- Less time on admin, more time on actual community work
- A professional-looking public presence that isn't Facebook
- Planning application alerts so she never misses a consultation
- Tools that make handover painless when she eventually moves on

**Buying behaviour**:
- Needs council approval (agenda item, voted on at full council meeting)
- Will compare to current costs (website hosting, accounting software, printing)
- Values simplicity over features — "will I actually use this?"
- Influenced by NALC/CALC recommendations, SLCC Supplier Directory, and what neighbouring councils use
- Budget cycle: precept set in January for April financial year start

### Secondary: The Council Chair

**Name**: David (composite)
**Role**: Chair of the Parish Council (elected councillor, voluntary)
**Hours**: 5-10 hours/week on council business
**Tech literacy**: Variable — some very capable, others barely check email

**Pain points**:
- Can't easily see what's happening across council business
- Relies entirely on the clerk for information
- Agenda preparation is a back-and-forth email chain
- Wants to look professional to residents

**What he wants**:
- Dashboard showing upcoming meetings, outstanding actions, planning deadlines
- Easy way to collaborate on agendas with the clerk
- Professional public-facing council presence

### Tertiary: The Resident

**Name**: Emma (composite)
**Role**: Local resident, occasional community participant
**Tech literacy**: Smartphone-first, expects modern web experiences

**Pain points**:
- "I had no idea the council even meets"
- "A planning application appeared next door and I only found out when building started"
- "Where do I report a broken streetlight?"
- "I want to see what the council spends my precept on"

**What she wants**:
- Planning application alerts for her street/area
- Easy way to report issues
- Access to meeting agendas, minutes, and council decisions
- Transparency on spending

---

## 5. Product Vision & Scope

### Vision Statement

> Make parish councils as easy to run as they are important to communities.

### Product Principles

1. **Clerk-first design**: Every feature must save the clerk time. If it adds work, don't build it.
2. **Compliance by default**: Transparency Code, GDPR, FOI — compliance should be automatic, not an extra task.
3. **Simple enough for the least technical user**: If a councillor can use Facebook, they can use ParishHub.
4. **Public by default, private when needed**: Council business is public. The platform should make publication the default path.
5. **Works on a phone**: Clerks, councillors, and residents all use mobile devices. Everything must be responsive.
6. **Affordable for parish budgets**: Price must be justifiable against current spending (website + accounting + printing).

### Scope

**In scope (MVP — Phase 1)**:
- Council setup and branding
- Meeting management (agendas, minutes, attendance)
- Document library with public/private visibility
- Public-facing council portal (subdomain)
- Councillor directory with register of interests
- Basic resident engagement (contact form, newsletter signup)

**In scope (Phase 2)**:
- Planning application tracker with alerts
- Financial transparency dashboard
- AI-assisted meeting minutes
- Resident issue reporting
- Communication tools (newsletter, notice board)

**In scope (Phase 3)**:
- AI clerk assistant (procedural Q&A, template correspondence)
- Multi-council management (for clerks serving 2-3 councils)
- Allotment management module
- Benchmarking and insights

**Out of scope**:
- Full accounting system (integrate with Scribe/RBS Rialtas instead)
- Payroll management
- Electoral roll management
- Website builder (the portal IS the public presence — don't try to be WordPress)

---

## 6. Functional Requirements

### 6.1 Council Setup & Configuration

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| CS-01 | Council creation wizard: name, type (parish/town/community), location, tier | Must | |
| CS-02 | Branding: council logo, colour scheme, banner image | Must | Applied to portal and emails |
| CS-03 | Subdomain allocation: `councilname.parishhub.co.uk` | Must | Custom domains in Phase 2 |
| CS-04 | Councillor invite flow: email invite → create account → assign role | Must | |
| CS-05 | Clerk/RFO role assignment with elevated permissions | Must | Only clerk can publish/manage |
| CS-06 | Council configuration: meeting schedule, committees, working groups | Should | |
| CS-07 | Custom domain support (e.g., `www.exampleparishcouncil.gov.uk`) | Could | Phase 2 |

### 6.2 Meeting Management

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| MM-01 | Create meetings: type (full council, committee, extraordinary), date, time, venue | Must | |
| MM-02 | Agenda builder: drag-and-drop agenda items with supporting documents | Must | |
| MM-03 | Auto-publish agenda to portal 3+ clear days before meeting (legal requirement) | Must | With noticeboard-ready PDF export |
| MM-04 | Agenda templates: standard items (apologies, declarations of interest, public participation, planning, finance, correspondence) | Must | |
| MM-05 | Councillor attendance tracking per meeting | Must | |
| MM-06 | Minute-taking editor: structured by agenda item, resolution recording | Must | |
| MM-07 | AI-assisted minute drafting: from clerk's rough notes, generate formal minutes | Should | Phase 2 |
| MM-08 | Resolution tracker: decisions logged with vote counts, action owners, deadlines | Must | |
| MM-09 | Action item tracking: auto-extracted from minutes, assigned to councillors/clerk | Should | |
| MM-10 | Auto-publish approved minutes to portal after council sign-off | Must | |
| MM-11 | **Meeting calendar**: multiple views — month grid, week, and agenda/list view (ModernGov pattern). iCal feed export for councillors | Must | ModernGov has 3 calendar views — we need parity |
| MM-12 | Public participation section: residents can register to speak, submit written statements | Could | Phase 2 |
| MM-13 | Archive: full history of all meetings, agendas, minutes, searchable | Must | |
| MM-14 | Extraordinary meeting support: shorter notice period, flagged as extraordinary | Should | |
| MM-15 | **PDF export**: generate print-ready PDF of agenda (for noticeboard) and minutes (for signing). Include council header/branding | Must | Essential — clerks must post physical notices. ModernGov generates "Agenda frontsheet" and "Printed draft minutes" PDFs |
| MM-16 | **Per-meeting declarations of interest**: record which councillors declared interests on which items, linked to their register | Must | Statutory. ModernGov has `mgListDeclarationsOfInterest.aspx` |
| MM-17 | **Committee terms of reference**: text field per committee displayed on portal | Should | ModernGov feature — simple but expected |
| MM-18 | **Meeting contact officer**: display who to contact about each meeting | Should | ModernGov shows this on every meeting page |

### 6.3 Document Library

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| DL-01 | Categorised document storage: Standing Orders, Financial Regulations, Policies, Audit, Plans | Must | |
| DL-02 | Version control: upload new version, previous versions archived | Must | |
| DL-03 | Public/private visibility per document | Must | Default: public for statutory documents |
| DL-04 | Auto-generated "Transparency" page on portal listing all required public documents | Must | |
| DL-05 | Document upload: PDF, Word, Excel. Max 25MB per file | Must | |
| DL-06 | **Search across all documents**: full-text with advanced filters (date range, committee, document type) | Should | Phase 2. ModernGov has `ieDocSearch.aspx` with advanced options |
| DL-07 | Statutory document checklist: "You're missing X required document" | Should | |
| DL-08 | Annual governance and accountability return (AGAR) tracking | Could | Phase 2 |
| DL-09 | FOI request log: track requests, responses, deadlines (20 working days) | Could | Phase 3 |

### 6.4 Public Portal (Resident-Facing)

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| PP-01 | Branded landing page: council name, logo, key info, next meeting, latest news | Must | |
| PP-02 | Meeting calendar: upcoming meetings with agendas, past meetings with minutes | Must | |
| PP-03 | Councillor directory: name, photo, ward, contact info, register of interests | Must | |
| PP-04 | Document library: public documents browsable by category | Must | |
| PP-05 | News/announcements section: clerk can post updates | Should | |
| PP-06 | Contact form: residents can message the clerk | Must | |
| PP-07 | Newsletter signup: residents provide email for council updates | Should | |
| PP-08 | Planning applications section: current applications in the parish area | Should | Phase 2 |
| PP-09 | Issue reporting: residents submit issues with category, location, description | Could | Phase 2 |
| PP-10 | Mobile-responsive design | Must | |
| PP-11 | Accessibility: WCAG 2.1 AA compliance | Must | Public sector requirement |
| PP-12 | No login required for public content | Must | |
| PP-13 | SEO: proper meta tags, structured data, Google-indexable | Should | |
| PP-14 | **What's New / Activity feed**: chronological feed of recently published agendas, minutes, documents, and decisions. Filterable by type | Should | ModernGov's `mgWhatsNew.aspx` — high-value transparency feature |
| PP-15 | **RSS feeds**: per-committee and site-wide RSS for meeting updates | Should | ModernGov offers RSS. Low effort, enables integration with other tools |
| PP-16 | **Breadcrumb navigation**: "Home > Meetings > Finance Committee > 12 March 2027" on every page | Must | Standard UX, ModernGov uses this throughout |
| PP-17 | **Decision register**: searchable log of all council decisions with date, committee, status | Should | Phase 2. ModernGov's core value — simplified for parishes (no call-in/scrutiny) |

### 6.5 Councillor Directory & Interests

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| CD-01 | Councillor profiles: name, photo, ward, contact, bio | Must | |
| CD-02 | Register of interests: DPI (Disclosable Pecuniary Interests) per councillor | Must | Legal requirement |
| CD-03 | Councillors can self-manage their profile and interests (clerk approves) | Should | |
| CD-04 | Public display of register of interests on portal (downloadable as PDF) | Must | Transparency requirement. ModernGov offers PDF download |
| CD-05 | **Find your councillor**: postcode/ward lookup on portal | Should | ModernGov core feature — simple postcode → ward → councillor mapping |
| CD-06 | **Councillor voting record**: public page showing how each councillor voted across all meetings | Should | ModernGov has `mgListRecordedVotes.aspx` — we flip our per-item vote data |
| CD-07 | **VCard download**: download councillor contact as .vcf file | Could | Trivial. ModernGov offers this |
| CD-08 | **Outside Bodies**: track councillor appointments to external organisations | Should | ModernGov has `mgListOutsideBodies.aspx`. Many appointments are statutory |
| CD-09 | **Committee memberships & roles**: show which committees each councillor sits on and role (chair/vice/member) | Must | ModernGov core feature |
| CD-10 | **Multiple browse modes**: view councillors alphabetically, by ward, by party | Should | ModernGov offers all three views |
| CD-11 | Vacancy tracking: show current vacancies, co-option process status | Could | |
| CD-12 | Term tracking: election dates, term expiry | Could | |

### 6.6 Financial Transparency

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FT-01 | Income/expenditure dashboard: visual breakdown by category (precept, grants, s137, maintenance, admin) | Must | Phase 2 |
| FT-02 | Public spending page on portal meeting Transparency Code requirements | Must | Phase 2 |
| FT-03 | Payment/receipt log: manual entry of transactions for public transparency | Should | Phase 2 |
| FT-04 | Import from accounting software: CSV import from Scribe/RBS Rialtas | Could | Phase 3 |
| FT-05 | Budget vs actual comparison chart | Could | Phase 3 |
| FT-06 | AGAR summary page: annual governance and accountability return data | Could | Phase 3 |
| FT-07 | Precept calculator: show residents "your band D contributes £X to the parish" | Could | |

### 6.7 Planning Application Tracker

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| PA-01 | Auto-import planning applications within parish boundary from LPA planning portals | Must | Phase 2, API/scraping approach |
| PA-02 | Alert clerk and relevant councillors when new application detected | Must | Phase 2 |
| PA-03 | Track consultation deadline (21 days from notification) | Must | Phase 2 |
| PA-04 | Status tracking: new → under review → response submitted → decided | Should | Phase 2 |
| PA-05 | AI-assisted response drafting: based on application type, local policies, common objection categories | Should | Phase 2 |
| PA-06 | Response logging: record council's response to each application | Must | Phase 2 |
| PA-07 | Planning committee workflow: delegate to planning committee, record recommendation, escalate to full council if needed | Could | Phase 3 |
| PA-08 | Map view: show applications on a map of the parish area | Could | Phase 3 |
| PA-09 | Resident planning alerts: residents opt-in to alerts for applications near their address | Could | Phase 3 |

### 6.8 Communication Tools

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| CT-01 | Parish newsletter: compose and send to subscriber list | Should | Phase 2 |
| CT-02 | Notice board: post announcements visible on portal | Should | Phase 2 |
| CT-03 | Event listing: community events with date, time, location | Could | Phase 2 |
| CT-04 | Resident email responses: clerk responds to contact form submissions within the platform (audit trail) | Should | Phase 2 |
| CT-05 | SMS alerts for urgent notices (road closures, emergencies) | Could | Phase 3 |

### 6.9 AI Clerk Assistant

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| AI-01 | Procedural Q&A: "Do we need to declare an interest on this?", "What's the co-option process?", "Can we spend s137 money on this?" | Should | Phase 3 |
| AI-02 | Template correspondence: generate standard letters (allotment notices, planning responses, contractor instructions) | Should | Phase 3 |
| AI-03 | Agenda item suggestions: based on outstanding actions, upcoming deadlines, recurring items | Could | Phase 3 |
| AI-04 | Meeting summary: generate a plain-English summary of key decisions for the newsletter | Could | Phase 3 |
| AI-05 | Compliance checker: "Are you meeting all Transparency Code requirements?" with remediation suggestions | Should | Phase 3 |

### 6.10 Multi-Council Management

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| MC-01 | Clerk can manage 2-5 councils from a single login | Should | Phase 3 |
| MC-02 | Switch between councils with one click | Should | Phase 3 |
| MC-03 | Cross-council calendar: see all meetings across managed councils | Could | Phase 3 |
| MC-04 | Shared template library across managed councils | Could | Phase 3 |

---

## 7. Non-Functional Requirements

### 7.1 Performance

| ID | Requirement | Target |
|----|-------------|--------|
| NF-01 | Page load time | <2 seconds on 4G connection |
| NF-02 | Portal load time | <1.5 seconds (public pages are mostly static) |
| NF-03 | Search response time | <500ms |
| NF-04 | Concurrent users per council | 20 (council meeting scenario) |
| NF-05 | Total platform concurrent users | 5,000 (at scale) |

### 7.2 Security & Data Protection

| ID | Requirement | Notes |
|----|-------------|-------|
| NF-06 | GDPR compliance | Parish councils are data controllers; ParishHub is data processor |
| NF-07 | Data Processing Agreement (DPA) | Required for each council |
| NF-08 | Data residency | UK data centres only |
| NF-09 | Encryption at rest | AES-256 for stored data |
| NF-10 | Encryption in transit | TLS 1.3 for all connections |
| NF-11 | Authentication | Email + password with MFA option |
| NF-12 | Role-based access | Clerk (admin), Councillor (member), Resident (public) |
| NF-13 | Audit logging | All admin actions logged with timestamp and user |
| NF-14 | Data export | Council can export all their data at any time (GDPR portability) |
| NF-15 | Data deletion | Full data deletion on account closure (GDPR erasure) |
| NF-16 | Penetration testing | Annual pen test before major releases |

### 7.3 Accessibility

| ID | Requirement | Notes |
|----|-------------|-------|
| NF-17 | WCAG 2.1 AA compliance | Public sector bodies must meet this |
| NF-18 | Screen reader compatible | All portal content |
| NF-19 | Keyboard navigable | Full functionality without mouse |
| NF-20 | Colour contrast ratios | Meet AA minimum (4.5:1 normal text, 3:1 large text) |
| NF-21 | Accessibility statement | Published on each council's portal |

### 7.4 Availability & Reliability

| ID | Requirement | Target |
|----|-------------|--------|
| NF-22 | Uptime SLA | 99.5% (allows ~44 hours downtime/year) |
| NF-23 | Backup frequency | Daily automated backups, 30-day retention |
| NF-24 | Disaster recovery | RTO: 4 hours, RPO: 24 hours |
| NF-25 | Maintenance windows | Scheduled outside UK business hours (10pm-6am) |

---

## 8. Data Model

### Core Entities

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐
│   Council    │────<│  Councillor  │     │   Resident   │
│              │     │              │     │  (subscriber)│
│ name         │     │ name         │     │ email        │
│ type         │     │ ward         │     │ postcode     │
│ subdomain    │     │ role (chair/ │     │ council_id   │
│ logo_url     │     │  vice/member)│     │ alert_prefs  │
│ settings     │     │ interests[]  │     └──────────────┘
│ billing_tier │     │ user_id      │
└──────┬───────┘     └──────────────┘
       │
       │     ┌──────────────┐     ┌──────────────┐
       ├────<│   Meeting    │────<│  AgendaItem  │
       │     │              │     │              │
       │     │ type         │     │ title        │
       │     │ date/time    │     │ description  │
       │     │ venue        │     │ order        │
       │     │ status       │     │ documents[]  │
       │     │ published    │     │ resolution   │
       │     │ attendance[] │     │ vote_for     │
       │     │ minutes_text │     │ vote_against │
       │     └──────────────┘     │ vote_abstain │
       │                          │ action_owner │
       │                          │ action_due   │
       │                          └──────────────┘
       │
       │     ┌──────────────┐
       ├────<│   Document   │
       │     │              │
       │     │ title        │
       │     │ category     │
       │     │ file_url     │
       │     │ version      │
       │     │ visibility   │
       │     │ uploaded_by  │
       │     │ uploaded_at  │
       │     └──────────────┘
       │
       │     ┌──────────────────┐
       ├────<│ PlanningApp      │
       │     │                  │
       │     │ reference        │
       │     │ address          │
       │     │ description      │
       │     │ applicant        │
       │     │ lpa_url          │
       │     │ consultation_end │
       │     │ status           │
       │     │ council_response │
       │     │ response_date    │
       │     └──────────────────┘
       │
       │     ┌──────────────────┐
       ├────<│ Transaction      │
       │     │                  │
       │     │ date             │
       │     │ description      │
       │     │ category         │
       │     │ amount           │
       │     │ type (in/out)    │
       │     │ supporting_doc   │
       │     └──────────────────┘
       │
       │     ┌──────────────────┐
       ├────<│ NewsPost         │
       │     │                  │
       │     │ title            │
       │     │ body             │
       │     │ published_at     │
       │     │ author           │
       │     └──────────────────┘
       │
       │     ┌──────────────────┐
       └────<│ ResidentIssue    │
             │                  │
             │ category         │
             │ description      │
             │ location         │
             │ status           │
             │ response         │
             │ submitted_at     │
             │ resolved_at      │
             └──────────────────┘

┌──────────────┐
│     User     │
│              │
│ email        │
│ password     │
│ name         │
│ role         │
│ councils[]   │  ← many-to-many (clerk can manage multiple councils)
│ mfa_enabled  │
└──────────────┘
```

### Additional Entities (from ModernGov gap analysis)

```
┌──────────────────┐
│ Committee        │
│                  │
│ council_id       │
│ name             │
│ type (full/sub/  │
│   working/joint) │
│ terms_of_ref     │
│ contact_officer  │
│ members[] (M2M)  │
│ meeting_schedule │
└──────────────────┘

┌──────────────────┐     ┌──────────────────┐
│ OutsideBody      │     │ Declaration      │
│                  │     │                  │
│ council_id       │     │ meeting_id       │
│ name             │     │ councillor_id    │
│ description      │     │ agenda_item_id   │
│ category         │     │ interest_type    │
│ appointees[] (M2M│     │ description      │
│  → councillors)  │     │ action (stayed/  │
└──────────────────┘     │  left/dispensation│
                         └──────────────────┘

┌──────────────────┐
│ Decision         │
│                  │
│ council_id       │
│ meeting_id       │
│ agenda_item_id   │
│ reference        │
│ title            │
│ description      │
│ decision_text    │
│ date             │
│ status           │
│ action_owner     │
│ action_due       │
│ action_completed │
└──────────────────┘
```

### Key Relationships

- **Council → Committees**: one-to-many (full council + subcommittees)
- **Committee → Councillors**: many-to-many (with role: chair/vice/member)
- **Committee → Meetings**: one-to-many
- **Council → Councillors**: one-to-many (7-25 per council typically)
- **Council → Meetings**: one-to-many
- **Meeting → AgendaItems**: one-to-many (ordered)
- **Meeting → Declarations**: one-to-many (per-meeting interest declarations)
- **Meeting → Decisions**: one-to-many (extracted from resolutions)
- **AgendaItem → Documents**: many-to-many (supporting docs)
- **Council → Documents**: one-to-many
- **Council → OutsideBodies**: one-to-many
- **OutsideBody → Councillors**: many-to-many (appointments)
- **Council → PlanningApps**: one-to-many
- **Council → Transactions**: one-to-many
- **Council → Residents**: one-to-many (subscribers)
- **User → Councils**: many-to-many (clerk may serve multiple councils)

---

## 9. Technical Architecture

### Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Frontend** | SvelteKit | Fast, lightweight, excellent DX. Shared with cllrtoolkit |
| **ORM** | Drizzle ORM | Type-safe, performant. Shared with cllrtoolkit |
| **Database** | PostgreSQL | Multi-tenant requirement. Managed via Railway |
| **AI** | OpenRouter (Claude) | Minutes assistance, planning responses, clerk Q&A |
| **File Storage** | S3-compatible (Railway volume or Cloudflare R2) | Documents, images, PDFs |
| **Email** | Resend | Transactional emails, newsletter sending |
| **Auth** | Lucia Auth or Auth.js | Session-based, MFA support |
| **Hosting** | Railway | Proven deployment pipeline |
| **CDN** | Cloudflare | Portal caching, DDoS protection |
| **Payments** | Stripe | Subscription billing |

### Architecture Diagram

```
┌─────────────────────────────────────────────────┐
│                  Cloudflare CDN                   │
│         (portal caching, SSL, DDoS)              │
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────┼────────────────────────────┐
│              Railway Platform                    │
│                    │                             │
│  ┌─────────────────┴──────────────────┐         │
│  │        SvelteKit Application        │         │
│  │                                     │         │
│  │  ┌─────────┐  ┌──────────────────┐ │         │
│  │  │ Admin   │  │ Public Portal    │ │         │
│  │  │ (clerk/ │  │ (resident-      │ │         │
│  │  │  cllr)  │  │  facing, SSR)   │ │         │
│  │  └─────────┘  └──────────────────┘ │         │
│  │                                     │         │
│  │  ┌──────────────────────────────┐  │         │
│  │  │      API Routes              │  │         │
│  │  │  /api/meetings               │  │         │
│  │  │  /api/documents              │  │         │
│  │  │  /api/planning               │  │         │
│  │  │  /api/finance                │  │         │
│  │  │  /api/residents              │  │         │
│  │  │  /api/ai/*                   │  │         │
│  │  └──────────────────────────────┘  │         │
│  └─────────────────┬──────────────────┘         │
│                    │                             │
│  ┌─────────────────┼──────────────────┐         │
│  │         Drizzle ORM                │         │
│  └─────────────────┬──────────────────┘         │
│                    │                             │
│  ┌─────────────────┴──────────────────┐         │
│  │         PostgreSQL                  │         │
│  │    (multi-tenant, row-level)        │         │
│  └────────────────────────────────────┘         │
│                                                  │
│  ┌──────────────┐  ┌──────────────────┐         │
│  │ Cron Worker  │  │ Cloudflare R2    │         │
│  │ (planning    │  │ (file storage)   │         │
│  │  import,     │  │                  │         │
│  │  reminders)  │  │                  │         │
│  └──────────────┘  └──────────────────┘         │
└──────────────────────────────────────────────────┘
         │                    │
         ▼                    ▼
┌──────────────┐    ┌──────────────┐
│  OpenRouter  │    │    Resend    │
│  (AI API)    │    │  (email)    │
└──────────────┘    └──────────────┘
```

### Multi-Tenancy Strategy

**Row-level tenancy** with `council_id` on every table. Single database, single application instance. This is appropriate because:
- Data volumes per council are tiny (dozens of meetings, hundreds of documents)
- Cost-efficient for the price point
- Simpler operations than database-per-tenant
- Subdomain routing maps to `council_id` via middleware

### Subdomain Routing

```
examplepc.parishhub.co.uk → public portal (SSR, cached)
app.parishhub.co.uk → admin dashboard (SPA, authenticated)
```

SvelteKit hooks extract the subdomain, resolve to `council_id`, and inject into request context.

---

## 10. Integration Requirements

### Phase 1 (MVP)

| Integration | Type | Notes |
|-------------|------|-------|
| **Stripe** | Payment processing | Subscription billing, council self-service |
| **Resend** | Transactional email | Meeting reminders, newsletter, resident alerts |
| **Cloudflare R2** | File storage | Documents, images |

### Phase 2

| Integration | Type | Notes |
|-------------|------|-------|
| **Planning Portal APIs** | Data import | Auto-import planning applications. Mix of APIs (PlanX, Idox) and structured scraping |
| **Google Maps/Mapbox** | Mapping | Planning application map view, parish boundary display |
| **iCal** | Calendar export | Meeting calendar for councillors |

### Phase 3

| Integration | Type | Notes |
|-------------|------|-------|
| **Scribe Accounts** | CSV import | Import transaction data for transparency dashboard |
| **RBS Rialtas** | CSV import | Alternative accounting software import |
| **GOV.UK Notify** | SMS | Urgent resident notifications (if volume justifies) |
| **OpenRouter** | AI | Minutes assistance, planning response drafting, clerk Q&A |

### Planning Application Data Strategy

This is the most complex integration. **There is no single, comprehensive, real-time national API for UK planning applications.** Data is fragmented across ~340 local planning authorities using different systems (Idox, NEC/Civica, etc.).

#### Data Sources

| Source | Status | Coverage | Notes |
|--------|--------|----------|-------|
| **Planning Data Platform** (planning.data.gov.uk) | Beta — experimental API | National datasets (bulk CSV/JSON/GeoJSON) | Run by MHCLG. Covers planning apps, conservation areas, listed buildings, TPOs. API not production-ready |
| **PlanX** (planx.uk) | Active, growing | **18 Local Planning Authorities** | Open-source CMS for digital planning (MHCLG-funded). Reduced invalid apps by 60%, processing time by 45%. Piloting end-to-end with Barnet, Camden, Lambeth, Medway |
| **Idox Public Access** | Production | Most common LPA portal | No official API. Structured HTML pages can be scraped but fragile |
| **planning.org.uk** | Production | Free alerts within ¼ mile of postcode | Aggregator. Previous services (PlanningAlerts.com) retired due to scraper maintenance burden |
| **Commercial providers** | Production | Comprehensive | Searchland, LandHawk, Glenigan, LandInsight — scrape and aggregate. Commercial rates |

#### Recommended Approach (Phased)

1. **Phase 2 MVP**: Manual entry + AI enrichment. Clerk pastes planning application URL → AI extracts reference, address, description, applicant, dates. Simple but works universally
2. **Phase 2.5**: Email forwarding. Many LPAs email parish councils about new applications. Set up a ParishHub forwarding address that auto-parses notification emails
3. **Phase 3**: Automated import for top LPA portal types (Idox covers the majority). Planning Data Platform API if it matures
4. **Phase 3+**: PlanX integration for the 18+ LPAs using it. Partnership with planning.org.uk for alert data

**Key risk**: Scrapers are fragile and expensive to maintain (this killed previous alerting services). The email-forwarding approach sidesteps this entirely and works with any LPA.

---

## 11. Pricing & Business Model

### Tier Structure

| Tier | Price | Target | Features |
|------|-------|--------|----------|
| **Starter** | £25/month (£250/year) | Small parish councils (<£25K budget) | Meetings, documents, portal, councillor directory, contact form |
| **Standard** | £45/month (£450/year) | Mid-size parish councils (£25K-100K budget) | + Planning tracker, financial transparency, newsletter, resident issues |
| **Professional** | £65/month (£650/year) | Town councils (>£100K budget) | + AI clerk assistant, multi-council, allotments, benchmarking |
| **Association** | £35/council/month | County associations (min 20 councils) | Standard tier features, bulk dashboard, co-branded |

### Pricing Justification

| Current Cost | What They Pay | ParishHub Replaces |
|--------------|---------------|-------------------|
| Website hosting | £10-30/month | Portal replaces static website |
| Accounting display | £0 (not done) | Transparency dashboard |
| Notice printing | £20-50/year | Digital notice board |
| Planning monitoring | £0 (manual) | Automated tracking |
| Newsletter/comms | £0 (Facebook) | Professional newsletter |
| **Total current** | **£15-40/month** | |

ParishHub at £25-45/month replaces fragmented spending with a single, better solution. The value proposition: **"Everything your council needs, for less than your current website costs."**

### Revenue Model

- Monthly/annual subscriptions (primary)
- Annual billing: 2 months free (£25/mo → £250/year)
- County association bulk pricing drives volume
- No per-user charges (councils have 7-25 members — per-user kills adoption)
- Free 30-day trial, no credit card required

### Unit Economics (at scale)

| Metric | Value |
|--------|-------|
| ARPU | ~£40/month |
| Hosting cost per council | ~£2-3/month (shared infrastructure) |
| AI cost per council | ~£1-2/month (limited AI usage) |
| Email cost per council | ~£0.50/month |
| **Gross margin** | **~85-90%** |
| CAC target | <£100 (county association deals) |
| LTV (36-month avg tenure) | £1,440 |
| LTV:CAC ratio | >14:1 |

---

## 12. Go-to-Market Strategy

### Distribution Channels (Priority Order)

#### 1. County Associations (Primary)

There are **36 County Associations of Local Councils (CALCs)** in England, each supporting 100-400 parish councils. They provide training, legal/technical advice, CiLCA delivery, and group procurement (notably the SAAA external audit scheme). Nearly **90% of parish councils are NALC members** (via their CALC), with membership costing 8.34p per elector (capped at £2,137).

**Strategy**:
- Approach 5 CALCs with a pilot offer: free 6-month trial for 10 councils in their area
- If successful, negotiate association-wide deals at the £35/council/month tier
- One association deal = 20-80 councils
- Target: 3 association deals in Year 1 = 60-240 councils

**Pitch**: "Help your member councils meet transparency requirements with modern tools. We'll set up 10 councils for free so you can evaluate."

#### 2. NALC (National Association of Local Councils)

NALC is the **only national representative body** for parish/town councils (est. 1947), representing ~90% of all councils through the 36-CALC network. NALC has secured over **£7.2M in direct funding** for parishes and successfully lobbied on council tax referendum principles and remote meetings. They do not directly endorse software but the **SLCC Supplier Directory** is the closest thing to an approved list.

**Strategy**:
- Seek listing in the **SLCC Supplier Directory** (the de facto "approved vendor" list)
- Seek NALC endorsement or "recommended supplier" status
- Present at NALC Annual Conference (September)
- Write articles for NALC's "The Clerk" magazine
- Offer NALC members a 15% discount

#### 3. SLCC (Society of Local Council Clerks)

SLCC is the professional body for parish clerks. They run training events and have an active online community.

**Strategy**:
- Sponsor SLCC regional training events
- Present "digital tools for modern clerking" workshops
- Advertise in SLCC publications
- Target CILCA-qualified clerks (tech-forward, influential)

#### 4. Organic / Content Marketing

**Strategy**:
- Blog content targeting clerk pain points: "How to meet Transparency Code requirements", "Planning application tracking for parish councils"
- SEO for long-tail terms: "parish council meeting software", "transparency code compliance tool"
- Build publicly on LinkedIn/Twitter — share development progress

#### 5. Word of Mouth

Parish councils are hyper-local but clerks network actively. One happy clerk tells 3-5 others.

**Strategy**:
- Referral programme: £50 credit for each referred council that signs up
- Case studies from early adopters
- "Powered by ParishHub" footer on public portals drives organic discovery

### Launch Strategy

1. **Beta** (Weeks 13-14 of build): 3-5 town councils, free, in exchange for feedback and case studies
2. **Soft launch** (Month 4): open to CALC pilot councils, gather testimonials
3. **Public launch** (Month 6): full marketing push — NALC, SLCC, content marketing, SEO
4. **Association scaling** (Month 6+): systematic outreach to all 36 CALCs

---

## 13. Phased Delivery Plan

### Phase 1: Core Platform (Weeks 1-6)

**Goal**: A working platform where a clerk can set up their council, manage meetings, and publish a public portal.

| Week | Deliverables |
|------|-------------|
| **1** | Project scaffolding: SvelteKit + Drizzle + PostgreSQL + Railway. Auth (Lucia). Multi-tenant middleware (subdomain routing). Database schema for Council, User, Councillor |
| **2** | Council setup wizard. Councillor invite flow. Role-based access (clerk/councillor). Admin dashboard shell |
| **3** | Meeting management: create meeting, agenda builder (drag-and-drop items), attach supporting documents. Meeting list/calendar view |
| **4** | Minute-taking editor: structured by agenda item, resolution recording, attendance tracking. Action item extraction. Publish meeting (agenda + minutes) to portal |
| **5** | Document library: upload, categorise, version, set visibility. Councillor directory with register of interests. Public portal: landing page, meeting calendar, documents, councillor directory |
| **6** | Stripe billing integration. Onboarding flow refinement. Portal branding (logo, colours). Contact form for residents. Newsletter signup |

**Phase 1 Exit Criteria**:
- Clerk can create council, invite councillors, create meetings with agendas, record minutes, publish to portal
- Public portal displays meetings, documents, councillors
- Stripe billing processes subscriptions
- Works on mobile

### Phase 2: Engagement & Compliance (Weeks 7-12)

**Goal**: Planning application tracking, financial transparency, resident engagement, AI-assisted minutes.

| Week | Deliverables |
|------|-------------|
| **7** | Planning application tracker: manual entry with AI-enrichment (paste URL → extract details). Consultation deadline tracking. Council response logging |
| **8** | Financial transparency: transaction entry (income/expenditure), category assignment, public dashboard on portal meeting Transparency Code requirements |
| **9** | AI-assisted meeting minutes: clerk uploads rough notes/audio summary → AI generates formal minutes draft. Clerk edits and approves |
| **10** | Communication tools: parish newsletter composer (WYSIWYG → send via Resend). Notice board on portal. Event listings |
| **11** | Resident engagement: issue reporting form (category, location, description). Issue tracking dashboard for clerk. Response management |
| **12** | Automated planning import for top 3 LPA portal types. Planning application alerts (email to clerk + councillors). Resident planning alerts (opt-in by postcode) |

**Phase 2 Exit Criteria**:
- Planning applications tracked with deadline alerts
- Financial transparency page live on portal
- AI generates minute drafts from clerk notes
- Residents can report issues and sign up for planning alerts
- Clerk can send newsletters

### Phase 3: Intelligence & Scale (Weeks 13-18)

**Goal**: AI clerk assistant, multi-council management, benchmarking, and association-level features.

| Week | Deliverables |
|------|-------------|
| **13** | AI clerk assistant: procedural Q&A ("What's the co-option process?"), template correspondence generator |
| **14** | Multi-council management: clerk dashboard for 2-5 councils, single login, cross-council calendar |
| **15** | Compliance checker: automated audit of Transparency Code requirements, missing document alerts, GDPR compliance status |
| **16** | Association tier: bulk council management dashboard, co-branded portals, association-wide reporting |
| **17** | Benchmarking: anonymous comparisons (precept levels, meeting frequency, planning response rates) across similar councils |
| **18** | Allotment management module: plot tracking, waiting list, tenant communications, rent reminders |

**Phase 3 Exit Criteria**:
- AI clerk assistant answers procedural questions accurately
- Clerk manages multiple councils from one dashboard
- Association tier supports bulk onboarding
- Compliance checker identifies gaps

---

## 14. Risk Register

| # | Risk | Likelihood | Impact | Mitigation |
|---|------|-----------|--------|-----------|
| R1 | **Slow adoption**: Parish councils take 6-12 months to procure | High | High | County association bulk deals bypass individual procurement. Free trials reduce risk perception. Target larger town councils first (faster decisions) |
| R2 | **Clerk tech literacy**: Some clerks struggle with any digital tool | Medium | Medium | Dead-simple UX. If they can use Facebook, they can use ParishHub. Onboarding wizard. Video tutorials. Free setup call for first 50 councils |
| R3 | **Price sensitivity**: Many councils have tiny budgets | Medium | Medium | Starter tier at £25/month is comparable to website hosting alone. Annual billing gives 2 months free. Association tier lowers per-council cost |
| R4 | **Planning API complexity**: No standard API across LPAs | High | Medium | Start with manual entry + AI enrichment. Build automated import incrementally for most common portal types (Idox, NEC). Partner with Open Digital Planning |
| R5 | **Competition emergence**: Existing vendor adds features | Low | Medium | First-mover advantage in purpose-built space. Data lock-in once minutes/documents are in the system. Continuous feature development |
| R6 | **GDPR compliance burden**: Processing resident data | Medium | High | Built-in DPA templates. Data minimisation by design. UK-only hosting. Annual security review |
| R7 | **Clerk turnover**: New clerk doesn't adopt predecessor's tools | Medium | Medium | Onboarding wizard for new clerks. Data persists regardless of who's logged in. Self-service doesn't require training |
| R8 | **WCAG accessibility requirements**: Public sector obligations | Medium | High | Build with accessibility from day 1 (not retrofit). Use accessible component libraries. Test with screen readers during each phase |
| R9 | **Scaling support**: 100+ councils needing help | Low (initially) | Medium | Self-service onboarding. Knowledge base. Community forum for clerks. Support only via email (no phone) |
| R10 | **AI accuracy**: Wrong procedural advice from AI clerk | Medium | High | AI responses clearly marked as "AI-generated, verify with NALC/CALC". Link to authoritative sources. Conservative scope (common procedures only) |

---

## 15. Success Metrics

### Product Metrics

| Metric | Month 3 | Month 6 | Month 12 |
|--------|---------|---------|----------|
| Councils onboarded | 10-20 | 50-100 | 200-400 |
| MRR | £400-800 | £2,000-4,000 | £8,000-16,000 |
| Active clerks (weekly login) | 80%+ | 75%+ | 70%+ |
| Meetings managed per month | 30-60 | 150-300 | 600-1,200 |
| Portal page views (all councils) | 5K | 25K | 100K |
| Resident subscribers | 500 | 3,000 | 15,000 |

### Engagement Metrics

| Metric | Target | Why It Matters |
|--------|--------|---------------|
| Minutes published within 14 days of meeting | >80% | Core value proposition |
| Planning responses submitted before deadline | >90% | Key pain point solved |
| Monthly newsletter sent | >60% of Standard+ councils | Engagement = retention |
| Resident issues resolved within 28 days | >70% | Community value |

### Business Metrics

| Metric | Target |
|--------|--------|
| Monthly churn rate | <2% (aim for <1%) |
| Annual plan adoption | >50% |
| CAC | <£100 |
| LTV:CAC | >10:1 |
| NPS | >40 |
| Association deals closed (Year 1) | 3-5 |
| Referral rate | >15% of new signups from referral |

---

## 16. Appendices

### A. Transparency Code Requirements (Summary)

Parish councils with **gross annual income or expenditure exceeding £25,000** must publish:

1. All items of expenditure above £100
2. End of year accounts
3. Annual governance statement
4. Internal audit report
5. List of councillor or member responsibilities
6. Details of public land and building assets
7. Minutes, agendas, and papers of formal meetings

Smaller authorities (income ≤£25,000) have reduced requirements under the Smaller Authorities Transparency Code.

**ParishHub addresses this by**: auto-generating the Transparency page on the public portal, tracking which required documents are published, and alerting the clerk when documents are missing or outdated.

### B. Meeting Legal Requirements (Detailed)

Primary legislation: **Local Government Act 1972 (Schedule 12, Part II)** and **Public Bodies (Admission to Meetings) Act 1960**.

#### Notice Requirements
- At least **3 clear days** before a meeting, notice of time and place must be **fixed in a conspicuous place in the parish**
- "Clear days" **excludes the day of posting AND the day of the meeting** — so for a Monday meeting, notice must go up by **Thursday at the latest**
- A **summons** specifying the business to be transacted must be sent to each councillor
- **No business may be transacted that is not on the agenda** (except urgent items)
- Agendas and papers should be published online **not later than 3 clear days** before the meeting

#### Public Access
- All meetings must be **open to the public** (Public Bodies (Admission to Meetings) Act 1960)
- The public can only be excluded by resolution where **publicity would be prejudicial to the public interest** (confidential items)
- A **High Court ruling** confirmed that "open to the public" means **physical presence** — live-streaming alone does not satisfy this requirement
- The **Openness of Local Government Bodies Regulations 2014** grants the public the right to **film, photograph, audio-record, and blog** meetings

#### Minutes
- Minutes must be **recorded** for every meeting (LGA 1972 s.228)
- Minutes must be **signed at the next meeting** by the Chairman
- Signed minutes must be available for inspection by **local government electors** at all reasonable hours
- For smaller councils (≤£25K turnover): draft minutes should be published online within **one month** of the meeting

#### Meetings Schedule
- **Annual Meeting**: must be held in **May** each year (within 14 days of election in an election year)
- Must hold at least **3 additional meetings** per year (minimum 4 total including annual meeting)
- **Annual Parish Meeting** (distinct from council meetings): must be held between **1 March and 1 June** — this is a meeting of **electors**, not the council
- **Quorum**: one-third of councillors or three, whichever is greater
- **Voting**: simple majority. Chair has casting vote in case of tie

#### ParishHub Implementation
ParishHub addresses these requirements by:
- **Enforcing the 3-clear-day rule**: auto-calculating the latest publication date (excluding posting day and meeting day) and warning the clerk if publishing too late
- **Agenda lock**: preventing changes after publication without creating a supplementary agenda
- **Attendance tracking against quorum**: warning if quorum is not met
- **Vote recording per agenda item**: for/against/abstain with resolution numbering
- **Auto-publish to portal**: making minutes publicly accessible immediately upon clerk approval
- **Permanent searchable archive**: meeting history, minutes, and decisions accessible at all reasonable hours (24/7 online)

### C. Comparable Pricing Analysis

| Tool | Annual Cost | What You Get |
|------|-----------|-------------|
| Parish Online (Basic) | £50 | Mapping + basic website |
| Parish Online (Pro) | £200 | Mapping + full website + GOV.UK domain |
| Scribe Accounts | £200-400 | Accounting only |
| RBS Rialtas | £200-600 | Accounting + modules |
| Hugo Fox website | £120-360 | Website only |
| Facebook Group | Free | Uncontrolled, no compliance |
| **ParishHub Starter** | **£250** | **Meetings + documents + portal + councillors** |
| **ParishHub Standard** | **£450** | **+ planning + finance + newsletter + issues** |

### D. ModernGov Feature Mapping — What ParishHub Takes and Leaves

ModernGov (Civica) is the industry standard for UK local government governance software (~195 principal councils, ~£15-25K/year). ParishHub adapts the core meeting lifecycle value proposition for the parish tier while deliberately omitting enterprise features that are irrelevant to smaller councils.

#### Features ParishHub Adopts from ModernGov

| ModernGov Feature | ParishHub Equivalent | Adaptation |
|-------------------|---------------------|------------|
| Agenda creation + one-click publish | Agenda builder with auto-publish to portal | Simplified: no complex approval workflows, no supplementary agenda system |
| Minutes production + publication | Minute-taking editor + AI draft assistance | Enhanced: AI-assisted drafting from rough notes (ModernGov has no AI) |
| Meeting calendar (corporate) | Meeting calendar with iCal export | Simplified: fewer meeting types, no cabinet/scrutiny split |
| Decision tracking + digests | Resolution tracker with action items | Simplified: no call-in, no key decision framework |
| Councillor profiles + register of interests | Councillor directory with DPI management | Same scope — statutory requirement at all tiers |
| Attendance tracking | Per-meeting attendance with quorum checking | Same scope + quorum warnings |
| Public-facing transparency portal | Branded subdomain portal (SSR, mobile-first) | **Better**: modern responsive design vs. ModernGov's dated ASP.NET WebForms |
| Document library | Categorised document storage with version control | Same scope, simpler categorisation |
| Email subscription alerts | Resident newsletter + planning alerts | Enhanced: planning-specific alerts (ModernGov doesn't track planning) |
| Search across published documents | Full-text search (Phase 2) | Same scope |

#### Features ParishHub Deliberately Omits

| ModernGov Feature | Why Not Needed for Parishes |
|-------------------|-----------------------------|
| Cabinet/executive decision processes | Parish councils have no cabinet — all decisions at full council or committee |
| Scrutiny and call-in procedures | No scrutiny function at parish level |
| Forward plans and key decisions framework | Not legally required for parishes |
| Complex report workflow (multi-stage approval) | Clerk prepares everything — no approval chain needed |
| Officer delegated decision tracking | Parish clerks don't make delegated decisions in the same way |
| ePetitions | Overkill for parish scale — contact form suffices |
| Ward boundary mapping | Parishes are typically single-ward — no complex boundary system needed |
| Gifts and hospitality register | Statutory for principal authorities, not commonly tracked at parish level |
| SOAP/WSDL API layer | Modern REST/JSON API instead |

#### Features ParishHub Adds Beyond ModernGov

| ParishHub Feature | Why ModernGov Doesn't Have It |
|-------------------|-------------------------------|
| **AI-assisted minutes** | ModernGov predates modern AI — no automated drafting |
| **Planning application tracking** | ModernGov is governance-only — doesn't touch planning consultations |
| **Financial transparency dashboard** | ModernGov is governance-only — doesn't touch finance |
| **Resident issue reporting** | ModernGov serves councillors/officers, not residents directly |
| **AI clerk assistant** (procedural Q&A) | No AI features in ModernGov |
| **Parish-appropriate pricing** (£25-65/month) | ModernGov is £15-25K/year — 100x more expensive |
| **Modern mobile-first UX** | ModernGov uses legacy ASP.NET WebForms with dated URL patterns |
| **Compliance automation** (Transparency Code checker) | ModernGov assumes a dedicated governance officer handles this |
| **Multi-council clerk management** | ModernGov assumes one council per installation |

#### ModernGov API Opportunity

ModernGov's SOAP-based API (`mgWebService.asmx`) is poorly documented and inconsistently enabled. However, it could be a future integration point:
- Parish councils' **parent district/unitary councils** use ModernGov
- ParishHub could potentially pull committee meeting schedules or planning committee decisions from the parent authority's ModernGov installation
- This would allow parish clerks to see relevant district-level decisions without leaving ParishHub
- **Phase 4+ consideration** — requires per-council API access negotiation

### E. WardPulse Synergy (unchanged)

ParishHub and WardPulse (councillor casework platform from March 15 proposals) share:
- **Same buyer persona**: councillors and clerks
- **Same tech stack**: SvelteKit + Drizzle ORM + PostgreSQL
- **Same domain**: UK local government
- **Complementary features**: ParishHub manages council operations, WardPulse manages individual councillor casework

**Cross-sell opportunity**: ParishHub councils → WardPulse for their councillors. WardPulse councillors → ParishHub for their parish council. Shared auth, shared billing, shared data (councillor profiles).

### F. Key Dates & Procurement Cycle

| Date | Event | Relevance |
|------|-------|-----------|
| **January** | Councils set precept (budget) for next financial year | **Buying window opens** — propose for April |
| **April** | Financial year starts | New budget available |
| **May** | Annual meeting of the council (new chair elected) | Good time for new tool adoption |
| **June** | AGAR submission deadline | Transparency pain point — market around this |
| **September** | NALC Annual Conference | Showcase opportunity |
| **November** | SLCC National Conference | Showcase opportunity |

---

*End of BRD — ParishHub v1.0*
