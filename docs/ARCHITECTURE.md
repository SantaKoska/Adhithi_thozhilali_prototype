# Adhithi Thozhilali: Architecture Proposal

> A government-backed portal where guest workers from other states register, get verified by the police, and are hired directly by citizens and government agencies in Kerala, without middlemen.

**Status:** Prototype (fake data + mock government integrations)
**Stack:** Next.js (frontend) · Python / FastAPI (backend) · PostgreSQL + PostGIS

![System architecture](diagrams/architecture.png)

---

## 1. Problems we are solving

| # | Problem today | What the platform does |
|---|---|---|
| 1 | Hirers know nothing about the worker: no ID, no address, no history | Every worker has a verified digital **Work Card** with photo, masked Aadhaar, police status and work history |
| 2 | Some workers have criminal records that nobody checks | **Mandatory police verification** (Aadhaar eKYC + crime-record check + home-state police check) before anyone can hire them |
| 3 | Police cannot see who is working where | Police get a live dashboard by station, district and worksite |
| 4 | Middlemen take a cut (for example ₹300 of a ₹1,200 daily wage, so the worker gets ₹800–900) | **Direct hiring and direct payment** to the worker's bank or UPI account, with the full wage breakdown shown to both sides |
| 5 | No grievance channel for workers or hirers | A **grievance cell** for both sides, with time limits (SLA) and escalation to the Labour Department or the police |
| 6 | Government departments hire daily-wage labour informally | An **agency portal** for bulk or short-term hiring of verified workers |

---

## 2. Who uses it (actors)

| Actor | What they do |
|---|---|
| **Guest worker** (from another state) | Registers, does Aadhaar eKYC, adds skills and languages, sets availability, accepts jobs, gets paid directly, raises grievances |
| **Citizen hirer** | Searches verified workers near their location, filters by skill, gender, language and rating, posts a requirement, books, pays, rates, raises grievances |
| **Government agency / LSG / PSU** | Posts bulk or short-term daily-wage work, hires verified workers, keeps attendance, pays through DBT |
| **Kerala Police** (station level) | Verification queue, approves or rejects workers, flags people, scans Work Card QR codes in the field |
| **Labour Department** | Sets minimum wages, licenses agents (if any are allowed), runs the grievance cell, sees analytics |
| **Admin** | Master data, user roles, configuration |

---

## 3. Core user flows

### 3.1 Worker registration and police verification

```mermaid
stateDiagram-v2
    [*] --> Registered: Mobile OTP sign-up
    Registered --> EKYC_Verified: Aadhaar eKYC (UIDAI)
    EKYC_Verified --> Submitted: Photo, skills, home & Kerala address
    Submitted --> Police_Review: Auto-routed to police station by Kerala address
    Police_Review --> Home_State_Check: CCTNS/ICJS crime-record check clear
    Police_Review --> Flagged: Record found / mismatch
    Home_State_Check --> Approved: Home-state police confirms
    Flagged --> Rejected
    Flagged --> Approved: Officer clears with remarks
    Approved --> [*]: Digital Work Card (QR), valid 12 months
    Approved --> Police_Review: Yearly re-verification / new complaint
```

- Workers can register on their own phone (a PWA in Hindi, Bengali, Odia, Assamese, Tamil and Malayalam, with voice help), or with help at **Akshaya centres**, labour camps, railway stations (Aluva, Ernakulam) or through employers who bring many workers at once.
- The case is routed to the **police station that covers the worker's Kerala address**.
- When approval is given, the worker gets a **Work Card with a QR code**. Anyone (a hirer or a police officer) can scan it to see the worker's live status.

### 3.2 Hiring (example: "I need someone to clean my house today")

```mermaid
sequenceDiagram
    actor H as Hirer
    participant FE as Next.js Hirer Portal
    participant API as FastAPI
    participant GEO as Discovery (PostGIS)
    participant W as Worker PWA
    participant PAY as Wage & Payments
    H->>FE: "House cleaning, today, female preferred, within 5 km"
    FE->>API: POST /jobs
    API->>GEO: verified workers near (lat,lng), skill, gender, available
    GEO-->>FE: Ranked list (distance, rating, jobs done)
    H->>FE: Opens profile (masked Aadhaar, Police-verified ✓, history, ratings)
    H->>API: Book worker
    API->>W: Job offer (SMS / push / WhatsApp)
    W->>API: Accept
    Note over H,W: Check-in at site with OTP / QR → attendance logged
    H->>PAY: Pay ₹1,200
    PAY->>W: ₹1,200 directly to worker's UPI/bank (no middleman)
    H->>API: Rate worker · W->>API: Rate hirer
```

### 3.3 Grievance cell (both sides)

`Raised → Assigned (Labour Officer) → In progress → Resolved / Escalated (District Labour Officer → Police if criminal)`
Categories include unpaid wages, harassment, misconduct, theft, false accusation and unsafe work. Every ticket has an SLA timer, and the person who raised it can track it.

### 3.4 Government agency hiring
Agency posts a work order (for example "40 workers × 10 days, road clearing, Kakkanad"). The system shortlists verified workers nearby. The agency confirms the team, attendance is logged daily, and wages are paid through **DBT / PFMS**.

---

## 4. System architecture

### 4.1 Frontend: Next.js (TypeScript)

One Next.js app (App Router) with **role-based areas**:

| Area | Route | Notes |
|---|---|---|
| Worker app | `/worker` | PWA, installable, works on cheap Android phones and slow networks, multilingual (`next-intl`), large icons, voice prompts |
| Hirer portal | `/hire` | Map search (MapLibre + OpenStreetMap), filters, booking, payment, ratings |
| Agency portal | `/agency` | Bulk work orders, team attendance, DBT payment export |
| Police console | `/police` | Verification queue, worker search, flags, QR scan, station heat-map |
| Labour / grievance | `/labour` | Grievance tickets, minimum-wage settings, analytics |
| Admin | `/admin` | Users, roles, master data |

Libraries: Tailwind CSS + shadcn/ui, TanStack Query for API calls, Zod for validation, NextAuth or custom JWT session.

### 4.2 Backend: Python (FastAPI)

For the prototype, the backend is a **modular monolith**: one FastAPI app split into clear modules. Each module can be moved into its own microservice later without changing the frontend.

| Module | Responsibility |
|---|---|
| **Identity & Auth** | Mobile OTP login, JWT, role-based access control (worker, hirer, agency, police, labour, admin) |
| **Worker Registry** | Profiles, skills, languages, addresses, documents, availability |
| **Verification Engine** | eKYC, police workflow (state machine above), CCTNS/ICJS checks, home-state checks, Work Card + QR, re-verification |
| **Discovery & Geo-Match** | "Near me" search with PostGIS, filters (skill, gender, language, rating), ranking |
| **Jobs & Booking** | Job posts, offers, accept/decline, agency work orders |
| **Wage & Payments** | Minimum-wage floor, direct UPI/bank payout, DBT for agencies, transparent wage breakdown, optional capped commission for licensed agents |
| **Attendance & Ratings** | OTP/QR check-in, work logs, two-way ratings, employment history |
| **Grievance Cell** | Tickets, SLA, escalation rules, evidence upload |
| **Notifications** | SMS, WhatsApp, push, IVR (voice calls for workers who cannot read) |
| **Audit & Analytics** | Tamper-evident log of who viewed what; dashboards for police and the Labour Department |

Supporting pieces:
- **Celery + Redis** for slow or background work (verification calls, notifications, re-verification reminders)
- **SQLAlchemy + Alembic** for the database models and migrations
- **Pydantic** schemas shared with the frontend through the generated OpenAPI spec

### 4.3 Data layer

| Store | Holds |
|---|---|
| **PostgreSQL + PostGIS** | All core data: workers, hirers, jobs, bookings, verification cases, grievances, ratings; worker locations for geo search |
| **Aadhaar Data Vault** | Aadhaar numbers are stored only here, encrypted and replaced by a reference token (as UIDAI requires). Other modules only see the token and the last 4 digits |
| **Object storage** (MinIO / S3-compatible) | Photos and documents, encrypted |
| **Redis** | OTPs, cache, task queue |
| **Audit log** | Append-only log of every view of a profile and every police decision |

### 4.4 External integrations (adapter pattern)

Each government or external system sits behind an **adapter interface**. In the prototype every adapter is a **mock** that returns realistic fake answers. For the pilot we replace the mock with the real API, and **no other code changes**.

| Adapter | Real system (pilot / production) | Prototype |
|---|---|---|
| `AadhaarAdapter` | UIDAI eKYC (through a licensed AUA/KUA) | Mock: any 12-digit number passes, the details come from the fake dataset |
| `CrimeRecordAdapter` | CCTNS / ICJS (Kerala Police, NCRB) | Mock: about 3% of fake workers have a "record found" result |
| `HomeStatePoliceAdapter` | Home-state police verification request | Mock: approves after a random delay |
| `EShramAdapter` | e-Shram national database of unorganised workers | Mock lookup |
| `PaymentAdapter` | NPCI UPI / bank payout / PFMS DBT | Mock ledger |
| `MessagingAdapter` | SMS gateway, WhatsApp Business, IVR | Prints to console / dev inbox |
| `MapsAdapter` | OpenStreetMap / Bhuvan | Same (free) |

---

## 5. Where the data comes from

**Prototype (now):**
- A seed script (Python + `Faker` with Indian locale) generates about **2,000 fake workers** across Kerala's 14 districts. More are placed where guest workers actually concentrate (Ernakulam, including Perumbavoor; Thiruvananthapuram; Kozhikode). Each fake worker gets a realistic home state (West Bengal, Assam, Odisha, Bihar, Jharkhand, UP, Tamil Nadu), skills, languages and GPS location.
- It also creates about 300 hirers, 20 agencies, 50 police stations (with jurisdictions), and past jobs, ratings and grievances, so that the dashboards have data to show.
- **No real Aadhaar numbers or personal data** are used.

**Pilot / production:**
1. **Self-registration** by workers (app or Akshaya centres)
2. **Employer and contractor onboarding**: construction firms and contractors must register their workforce
3. **Government sources**: UIDAI eKYC, CCTNS/ICJS, e-Shram, Kerala's existing migrant worker registrations (for example under the Inter-State Migrant Workmen Act / OSH Code), welfare board records
4. **Home-state police** verification responses
5. **Data the platform generates itself**: attendance, job history, ratings, grievances, which together build a trusted work history over time

---

## 6. Privacy, security and legal

- **Aadhaar is never shown in full to hirers.** Hirers see "Aadhaar verified ✓" and the last 4 digits. Only authorised police users see full eKYC details, and every view is logged. (Aadhaar Act and UIDAI regulations require this.)
- **Criminal history is shown as a status**, not raw case data: *Police-verified*, *Under review*, or *Not cleared*. Case details are visible only to police. This protects the system legally (privacy is a fundamental right) while still keeping hirers safe.
- Follows the **Digital Personal Data Protection Act, 2023**: consent at registration, use only for the stated purpose, workers can see and correct their own data, data is kept only for a fixed period.
- Role-based access, encryption in transit (TLS) and at rest, audit logs, rate limits, and OTP for sensitive actions.
- **Safety for both sides:** SOS button during a booking, booking details shared with police on request, two-way ratings, and protection against false complaints (evidence plus officer review).

---

## 7. Deployment

**Prototype:** `docker compose up` brings up:
`frontend (Next.js)` · `api (FastAPI)` · `worker (Celery)` · `postgres+postgis` · `redis` · `minio`

**Production (proposal):** Kerala State Data Centre or MeghRaj (Government of India cloud). Kubernetes, API gateway + WAF, HSM-backed Aadhaar Data Vault, daily backups, a disaster-recovery site, and monitoring with Prometheus + Grafana.

---

## 8. Proposed repository layout

```
Adhithi_thozhilali_prototype/
├── frontend/                  # Next.js (TypeScript)
│   ├── app/(worker)/ (hire)/ (agency)/ (police)/ (labour)/ (admin)/
│   ├── components/  lib/api/  messages/ (i18n)
├── backend/                   # Python FastAPI
│   ├── app/
│   │   ├── api/v1/            # routers per module
│   │   ├── modules/           # identity, registry, verification, discovery,
│   │   │                      # jobs, payments, attendance, grievance, notify
│   │   ├── adapters/          # aadhaar, crime_record, eshram, payment, messaging
│   │   │   ├── mock/          # used in prototype
│   │   │   └── real/          # filled in during pilot
│   │   ├── models/  schemas/  core/ (config, security, db)
│   ├── seed/generate_fake_data.py
│   └── tests/
├── docs/                      # this architecture, diagrams, video script
└── docker-compose.yml
```

---

## 9. Roll-out plan

| Phase | Scope |
|---|---|
| **0. Prototype** (now) | All flows working with fake data and mock adapters; demo for the government |
| **1. Pilot** | One district (Ernakulam, which has the highest number of guest workers), with real eKYC and CCTNS through Kerala Police, and Akshaya centres for registration |
| **2. State-wide** | All 14 districts, agency/DBT integration, home-state police integrations, IVR |
| **3. Mandatory** | Registration becomes compulsory for guest workers by Government Order; contractors must hire only verified workers |
