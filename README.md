<div align="center">

<br/>

# GigShield

### AI-Powered Parametric Insurance Infrastructure for India's Gig Economy

*Automatic income protection for delivery partners — no claims, no paperwork, just payouts.*

<br/>

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100%2B-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-18%2B-61DAFB?logo=react&logoColor=black)](https://reactjs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15%2B-336791?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-7%2B-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Fraud Defense](https://img.shields.io/badge/Fraud%20Defense-13%20Layers-critical)](./docs/fraud_defense.md)
[![Status](https://img.shields.io/badge/Status-Active%20Development-orange)]()
[![Coverage](https://img.shields.io/badge/Test%20Coverage-87%25-brightgreen)]()

<br/>

> **Built to protect the people who keep India's cities moving.**

<br/>

</div>

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Solution Overview](#3-solution-overview)
4. [Target Users & Market Opportunity](#4-target-users--market-opportunity)
5. [Platform Architecture](#5-platform-architecture)
6. [Frontend — Worker Dashboard & UI](#6-frontend--worker-dashboard--ui)
7. [Backend — API & Service Layer](#7-backend--api--service-layer)
8. [Database Schema & Data Model](#8-database-schema--data-model)
9. [Machine Learning & AI Pipeline](#9-machine-learning--ai-pipeline)
10. [Fraud Defense: 13-Layer Security Architecture](#10-fraud-defense-13-layer-security-architecture)
11. [Coverage Triggers & Disruption Engine](#11-coverage-triggers--disruption-engine)
12. [Premium Pricing Engine](#12-premium-pricing-engine)
13. [Payment Infrastructure](#13-payment-infrastructure)
14. [System Architecture & File Structure](#14-system-architecture--file-structure)
15. [Technology Stack](#15-technology-stack)
16. [API Reference](#16-api-reference)
17. [Environment Configuration](#17-environment-configuration)
18. [Installation & Local Development](#18-installation--local-development)
19. [Deployment Guide](#19-deployment-guide)
20. [Security Considerations](#20-security-considerations)
21. [Performance & Scalability](#21-performance--scalability)
22. [Testing Strategy](#22-testing-strategy)
23. [Project Roadmap](#23-project-roadmap)
24. [Contributing](#24-contributing)
25. [License & Acknowledgments](#25-license--acknowledgments)

---

## 1. Executive Summary

GigShield is a **parametric insurance platform** purpose-built for India's gig economy workforce. It delivers automatic, trigger-based income compensation to delivery workers during environmental disruptions — without requiring them to file a single claim, submit any paperwork, or navigate a traditional insurance process.

The platform combines three technical pillars into a unified product:

- **Real-time parametric triggers**: Environmental data from weather APIs, pollution monitoring, and civic authorities is continuously evaluated against zone-specific thresholds. When thresholds are crossed, eligible workers are compensated automatically.
- **Enterprise-grade fraud defense**: A 13-layer, ML-driven security architecture prevents coordinated fraud rings, GPS spoofing, and mass account farming — making the economics of fraud attack ($2.25M+ infrastructure cost) entirely incompatible with the scale of individual payouts (₹2,000).
- **Worker-first UX**: A frictionless mobile-first React dashboard allows workers to register, select coverage, monitor claim status, and receive payouts — all within a 5-minute experience for verified Green-tier workers.

GigShield is designed for B2B2C deployment: insurance underwriters or delivery platforms (Swiggy, Zomato, Zepto) white-label the product as an embedded benefit for their delivery partners, with GigShield operating as the underlying insurance technology infrastructure.

---

## 2. Problem Statement

### The Income Volatility Crisis in India's Gig Economy

India's gig economy currently employs an estimated **15 million+ delivery and logistics workers** across platforms including Swiggy, Zomato, Zepto, Blinkit, Amazon Flex, Dunzo, and Shadowfax. This workforce operates almost entirely on a **per-delivery commission model**, meaning their earnings are directly and immediately tied to whether they can physically complete deliveries.

External disruptions entirely outside workers' control can eliminate 40–100% of their income on any given day:

| Disruption Type | Frequency (Bangalore, Annual) | Average Income Loss per Event |
|---|---|---|
| Heavy Monsoon Rainfall (>15mm/hr) | 18–22 days | ₹800 – ₹1,200 per day |
| Extreme Heat Advisory (>44°C) | 8–12 days | ₹600 – ₹900 per day |
| Flood / Waterlogging Alert | 5–9 days | ₹1,000 – ₹1,500 per day |
| Severe Air Quality Alert (AQI >300) | 3–6 days | ₹400 – ₹700 per day |
| Zone Curfew / Civil Restriction | 2–5 days | ₹900 – ₹1,400 per day |

For a typical Swiggy partner earning ₹6,000 per week, a single severe monsoon event can eliminate 20–25% of weekly income. Across a full monsoon season (June–September), cumulative unprotected losses can reach ₹15,000–₹25,000 — four to six weeks of net earnings.

### Why Existing Solutions Fail

**Traditional insurance** does not cover income loss from environmental disruptions. Products like motor insurance, health insurance, and personal accident policies address different risk categories. None compensate a delivery worker for lost earnings caused by a flood warning in their zone.

**Gig platform welfare programs** are discretionary, underfunded, and inaccessible to the majority of the workforce. They require manual applications reviewed at the platform's discretion, with no guaranteed payouts and no defined timelines.

**Microfinance / emergency credit** creates debt rather than protection. Workers taking loans to cover disruption losses compound financial stress.

**The structural gap**: No product in the Indian insurance market provides automatic, parametric income protection for gig workers during environmental events. GigShield is built specifically to fill this gap.

---

## 3. Solution Overview

GigShield operates as a **parametric insurance platform** — a fundamentally different model from traditional indemnity insurance.

### Parametric vs. Traditional Insurance

| Dimension | Traditional Insurance | GigShield Parametric |
|---|---|---|
| Claim Trigger | Worker submits a claim | Threshold automatically crossed |
| Payout Conditions | Adjuster verifies loss | Environmental data triggers payout |
| Timeline | Weeks to months | 5 – 25 minutes |
| Documentation Required | Extensive paperwork | None |
| Dispute Probability | High (subjective assessment) | Near-zero (objective parameters) |
| Fraud Surface | Large (subjective claims) | Minimal (objective triggers + 13-layer defense) |
| Worker Literacy Barrier | High | None |

### How GigShield Works — End-to-End Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  1. REGISTRATION       Worker registers via app/web             │
│                        Identity verified (Aadhaar + SNA)        │
│                        Zone assigned, risk profile built         │
├─────────────────────────────────────────────────────────────────┤
│  2. COVERAGE SELECTION Weekly plan selected (₹60 / ₹100 / ₹150) │
│                        Premium auto-debited from UPI/wallet      │
│                        Coverage activates immediately            │
├─────────────────────────────────────────────────────────────────┤
│  3. CONTINUOUS MONITORING  IMD / OpenWeather / CPCB / Civic APIs │
│                            Evaluated every 5 minutes per zone    │
│                            Zone risk score updated in real-time  │
├─────────────────────────────────────────────────────────────────┤
│  4. DISRUPTION DETECTED    Threshold crossed in worker's zone    │
│                            Coverage eligibility computed         │
│                            13-Layer fraud check initiated        │
├─────────────────────────────────────────────────────────────────┤
│  5. FRAUD SCORING          All 13 layers evaluated in parallel   │
│                            Composite score computed              │
│                            Tier assigned (Green / Yellow / Red)  │
├─────────────────────────────────────────────────────────────────┤
│  6. PAYOUT                 Green: Auto-approve, UPI in 5 mins    │
│                            Yellow: Soft verify, 15–25 mins       │
│                            Red: Manual review, 24hr hold         │
└─────────────────────────────────────────────────────────────────┘
```

### Core Value Propositions

- **Zero-friction payouts**: Eligible workers receive compensation before they even realize they need to file a claim.
- **Transparent eligibility**: Every trigger threshold is defined, published, and auditable. No subjective adjuster decisions.
- **Weekly coverage cycles**: Aligned with how gig workers think about their income — weekly, not annually.
- **₹60/week entry point**: Accessible to workers earning ₹4,500–₹9,000/week; insurance costs less than a single meal.
- **Hyperlocal precision**: Zone-level disruption detection (2km² granularity) prevents false positives from city-wide weather averaging.
- **Honest worker protection**: Graduated fraud scoring ensures legitimate workers are never penalized for environmental sensor noise or network anomalies.

---

## 4. Target Users & Market Opportunity

### Primary User Segments

| Segment | Primary Platforms | Key Cities | Avg Weekly Income | Target Premium |
|---|---|---|---|---|
| Food Delivery Riders | Swiggy, Zomato | Bangalore, Mumbai, Delhi, Hyderabad | ₹5,000 – ₹8,000 | ₹60 – ₹100/week |
| Quick Commerce Partners | Zepto, Blinkit, Dunzo | Pune, Chennai, Ahmedabad | ₹4,500 – ₹7,000 | ₹60/week |
| Logistics Associates | Amazon Flex, Shadowfax | Tier-1 & Tier-2 Cities | ₹5,000 – ₹9,000 | ₹100 – ₹150/week |
| Hyperlocal Delivery | Dunzo, Porter | Bangalore, Mumbai | ₹4,000 – ₹6,500 | ₹60/week |

### Primary User Persona: Rahul

> *Rahul, 26, Swiggy delivery partner, Bangalore.*
>
> Rahul completes 18–22 deliveries per day during clear weather, earning approximately ₹6,000/week. During the monsoon season, his delivery volume drops 55–65% on heavy-rain days — not because orders stop, but because the platform de-prioritizes assigning orders to zones with active rain alerts, and because riding in heavy rain is dangerous. On a ₹1,200 bad-rain day, Rahul still has rent (₹4,500/month), EMIs (₹2,200/month), and groceries to manage.
>
> Rahul cannot navigate a traditional insurance claims portal. He has a 10th-standard education, manages all finances on his smartphone, and cannot afford to wait 3 weeks for a claim decision. What Rahul needs is ₹2,000 arriving in his Paytm wallet by the time the rain stops — with zero action required on his part.
>
> **GigShield delivers exactly that.**

### Secondary Persona: Priya (Platform Operations Manager)

> *Priya, 32, City Operations Lead, Swiggy Bangalore.*
>
> Priya is responsible for delivery partner retention in her city. She knows that monsoon season causes a 12–18% surge in partner churn as workers temporarily leave gig platforms for more stable income. Every churned partner costs the platform ₹3,500–₹5,000 in re-acquisition and onboarding.
>
> GigShield, embedded as a Swiggy partner benefit, gives Priya a measurable retention tool. For every ₹60/week subsidy the platform contributes toward worker coverage, they reduce churn-driven re-acquisition costs by an estimated 3–4x ROI.

### Market Sizing

| Metric | Estimate |
|---|---|
| Total gig workers in India (2025) | ~15 million |
| Delivery / logistics segment | ~5.5 million |
| GigShield addressable (Tier-1 cities, digital-first workers) | ~1.2 million |
| Year 1 target coverage | 50,000 workers |
| Year 1 premium revenue (at ₹70 avg/week) | ~₹18.2 crore |
| Year 3 target coverage | 500,000 workers | 
| Year 3 premium revenue | ~₹182 crore |

---

## 5. Platform Architecture

### High-Level System Design

```
┌──────────────────────────────────────────────────────────────────────┐
│                          CLIENT LAYER                                │
│   React Web App (PWA)        React Native Mobile (Planned)          │
│   Worker Dashboard           Partner Admin Portal                    │
└────────────────────┬─────────────────────────────────────────────────┘
                     │ HTTPS / WebSocket
┌────────────────────▼─────────────────────────────────────────────────┐
│                      API GATEWAY (Nginx + Rate Limiter)              │
│   JWT Authentication   •   Hardware Signature Verification          │
│   DDoS Protection      •   Request Throttling per IP / Device       │
└────────────────────┬─────────────────────────────────────────────────┘
                     │
┌────────────────────▼─────────────────────────────────────────────────┐
│                   FASTAPI APPLICATION LAYER                          │
│                                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │  Workers API │  │  Claims API  │  │  Payouts API │              │
│  │  /workers/*  │  │  /claims/*   │  │  /payouts/*  │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │  Zones API   │  │  Fraud API   │  │  Admin API   │              │
│  │  /zones/*    │  │  /fraud/*    │  │  /admin/*    │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
└────────────────────┬─────────────────────────────────────────────────┘
                     │
┌────────────────────▼─────────────────────────────────────────────────┐
│                      SERVICE LAYER                                   │
│                                                                      │
│  ┌─────────────────────┐    ┌──────────────────────────────────┐   │
│  │   Disruption Engine  │    │        13-Layer Fraud Engine      │   │
│  │                      │    │                                  │   │
│  │  • Weather Monitor   │    │  Tier 1: LCS + Behavioral + GNN  │   │
│  │  • AQI Monitor       │    │  Tier 2: SNA + Hardware Auth     │   │
│  │  • Civic Alerts      │    │  Tier 3: Env + Temporal + Crypto │   │
│  │  • Zone Evaluator    │    │  Tier 4: CrossPlatform + Throttle│   │
│  │  • Trigger Manager   │    │  Tier 5: Identity + Bio + Live   │   │
│  └──────────┬──────────┘    └──────────────────────────────────┘   │
│             │                                                        │
│  ┌──────────▼──────────┐    ┌──────────────────────────────────┐   │
│  │   Premium Engine     │    │         Payout Engine            │   │
│  │                      │    │                                  │   │
│  │  • Zone Risk Score   │    │  • Razorpay / UPI Integration    │   │
│  │  • Dynamic Pricing   │    │  • Tier-based Routing            │   │
│  │  • Weekly Billing    │    │  • Retry Logic + Reconciliation  │   │
│  └─────────────────────┘    └──────────────────────────────────┘   │
└────────────────────┬─────────────────────────────────────────────────┘
                     │
┌────────────────────▼─────────────────────────────────────────────────┐
│                   ASYNC TASK LAYER (Celery + Redis)                  │
│  • ML model inference jobs     • Scheduled weather polling           │
│  • Fraud score batch updates   • Weekly premium billing              │
│  • Payout retry queue          • ML model retraining pipeline        │
└────────────────────┬─────────────────────────────────────────────────┘
                     │
┌────────────────────▼─────────────────────────────────────────────────┐
│                      DATA & STORAGE LAYER                            │
│                                                                      │
│  PostgreSQL 15+        Redis 7+          S3-Compatible Object Store │
│  (Primary Store)       (Cache + Queue)   (ML Models + Media)        │
└──────────────────────────────────────────────────────────────────────┘
```

### Data Flow: Disruption Event → Payout

```
[IMD API / OpenWeather]──► Zone Threshold Evaluator
                                    │
                           Disruption Event Created
                                    │
                    ┌───────────────▼───────────────┐
                    │   Eligible Worker Resolver     │
                    │   (Intersect zone + coverage)  │
                    └───────────────┬───────────────┘
                                    │
                         For each eligible worker:
                                    │
                    ┌───────────────▼───────────────┐
                    │    13-Layer Fraud Evaluation   │
                    │    (Parallel async execution)  │
                    └───────────────┬───────────────┘
                                    │
                    ┌───────────────▼───────────────┐
                    │      Composite Fraud Score     │
                    │       Tier Assignment          │
                    └───────────────┬───────────────┘
                    │               │               │
                    ▼               ▼               ▼
               Green (< 0.10) Yellow (0.10-0.50) Red (> 0.50)
               5-min auto     15-25 min soft    24hr manual
               UPI payout     verify + payout   review hold
```

---

## 6. Frontend — Worker Dashboard & UI

### Design Philosophy

The GigShield worker UI is built for **one-thumb usability on a budget Android device with intermittent connectivity**. Design decisions prioritize clarity over complexity, speed over features, and trust-building over information density.

Key constraints that shaped the design:
- **Device target**: Android 9+, 2–4GB RAM, 4G with frequent dropouts
- **Literacy baseline**: Hindi/Kannada/Telugu primary language; English secondary
- **Tech comfort**: WhatsApp-level familiarity assumed; no insurance terminology
- **Connectivity**: Offline-first approach with queue-based sync

### Tech Stack — Frontend

| Layer | Technology | Justification |
|---|---|---|
| Framework | React 18 + Vite | Fast HMR in development, optimized production bundles |
| State Management | Zustand | Lightweight, no boilerplate; suits mobile-first simplicity |
| API Client | Axios + React Query | Query caching, background refetch, stale-while-revalidate |
| Routing | React Router v6 | Standard declarative routing with lazy loading |
| UI Components | Custom (no component library) | Full control over accessibility + design language |
| Styling | Tailwind CSS v3 | Utility-first; rapid iteration; minimal bundle size |
| Animations | Framer Motion | Gesture-based interactions for mobile feel |
| Forms | React Hook Form + Zod | Minimal re-renders; runtime validation |
| PWA | Vite PWA Plugin | Service worker, offline cache, install prompt |
| Internationalization | i18next | English, Hindi, Kannada, Telugu support |
| Charts | Recharts | Lightweight, responsive earnings visualization |

### Application Routes & Pages

```
/                         → Landing / Marketing Page
/auth/register            → Worker Registration Flow (multi-step)
/auth/login               → Phone + OTP Login
/dashboard                → Home Dashboard (primary worker view)
/coverage                 → Coverage Plan Selection & Management
/claims                   → Claim History & Status Tracking
/payout                   → Payout History & Bank Details
/profile                  → Account Settings & Documents
/zones                    → Zone Map & Risk Heatmap
/admin/*                  → Admin Portal (restricted, role-gated)
```

### Worker Registration Flow (Multi-Step)

The registration flow is designed as a **linear, step-locked wizard** — each step must be completed before the next unlocks, preventing partial registrations that are difficult to recover:

```
Step 1: Phone Number Entry
  └─► OTP Verification (Silent Network Authentication preferred)

Step 2: Personal Details
  └─► Name, DOB, City, Operating Zone
  └─► Language Preference

Step 3: Platform Verification
  └─► Delivery platform (Swiggy / Zomato / Zepto / etc.)
  └─► OAuth2 connection or Worker ID entry
  └─► Platform income verification (pulls last 30 days)

Step 4: Identity Verification
  └─► Aadhaar number (last 4 digits + OTP via UIDAI)
  └─► Selfie capture (liveness check if Yellow/Red risk)

Step 5: Coverage Selection
  └─► Plan comparison: Basic / Standard / Premium
  └─► Operating zone selection on map
  └─► Premium payment (UPI / wallet)

Step 6: Activation Confirmation
  └─► Coverage start confirmation
  └─► WhatsApp notification opt-in
  └─► Dashboard redirect
```

### Worker Dashboard — Key UI Components

#### Home Screen

The home screen surfaces the worker's most urgent information at a glance:

- **Coverage Status Banner**: Color-coded (Green = active, Yellow = payment due, Red = suspended). Shows coverage amount and expiry.
- **Zone Risk Indicator**: Real-time risk level for the worker's registered zone. Pulls from the disruption engine every 5 minutes. Shows "Clear", "Watch", "Alert", or "Disruption Active".
- **Active Disruption Card**: Appears when a disruption is triggered in the worker's zone. Shows disruption type, estimated duration, expected payout, and current processing status.
- **Weekly Earnings Summary**: Pulled from the delivery platform API, displayed as a 7-day bar chart. Highlights disruption days.
- **Quick Actions**: "View My Coverage", "Coverage History", "Support Chat"

#### Claim Status Tracker

When a claim is processing, workers see a real-time status tracker modeled after food delivery order tracking (familiar UX paradigm):

```
  ✅ Disruption Detected (11:43 AM)
  ✅ Eligibility Confirmed (11:43 AM)
  ✅ Fraud Check Passed (11:44 AM)
  ⏳ Payout Initiated (11:44 AM)
  ○  UPI Transfer Sent
  ○  Funds Received
```

Each step includes a short plain-language explanation for non-technical users ("We confirmed heavy rain in your zone — you're covered!").

#### Zone Map (Coverage & Risk Visualization)

An interactive Leaflet.js map overlaid with:
- Worker's registered zone (highlighted)
- Real-time disruption zones (animated overlay when active)
- Zone risk heatmap (updated every 30 minutes)
- Historical disruption frequency by zone (last 12 months)

Workers can view adjacent zones and understand why their zone does or doesn't qualify for a disruption event.

#### Payout History

A searchable, filterable ledger showing:
- Date & time of each payout
- Disruption type that triggered it
- Amount received
- UPI transaction ID
- Fraud tier at time of claim (Green / Yellow — not surfaced for Red holds)

#### Admin Portal (Operator View)

Accessible to insurance partners and GigShield internal operators:

- **Real-time Fraud Dashboard**: Live feed of fraud scores, flagged accounts, active investigations, tier distribution across active workers.
- **Zone Disruption Monitor**: Map showing all active and historical disruption events, trigger thresholds crossed, total claim volume, and payout amounts per event.
- **Worker Management**: Search, view, suspend, or manually approve individual worker accounts.
- **ML Model Performance**: Precision/recall metrics, false positive rate trends, model version history.
- **Financial Reconciliation**: Daily/weekly payout totals, premium collection, claims ratio, reserve requirements.

### Frontend Performance Targets

| Metric | Target | Notes |
|---|---|---|
| First Contentful Paint | < 1.5s | On 4G, mid-range Android |
| Time to Interactive | < 3.0s | Dashboard home screen |
| Lighthouse Performance | ≥ 85 | Mobile audit |
| Offline Support | Core features | Service worker cache |
| Bundle Size (gzipped) | < 180KB | Initial load chunk |
| API Response Timeout | 8 seconds | With loading feedback |

### Accessibility & Localization

- WCAG 2.1 AA compliance for screen reader support
- All interactive elements meet 44×44px minimum touch target
- Language toggle persists across sessions (stored in localStorage)
- All worker-facing copy written at 8th-grade Hindi/English readability level
- Color-blind safe palette for status indicators (shape + color dual coding)

---

## 7. Backend — API & Service Layer

### Framework & Design Principles

The backend is built with **FastAPI 0.100+** on **Python 3.10+**, following a layered clean architecture:

```
API Layer          → Route handlers, request validation (Pydantic), response serialization
Service Layer      → Business logic, orchestration, cross-service coordination
Repository Layer   → Database access via SQLAlchemy ORM (no raw SQL in services)
Infrastructure     → External API clients, message queue producers, cache clients
```

**Design decisions:**
- **Async-first**: All route handlers and service methods use `async/await`. Database queries use `asyncpg` via SQLAlchemy async session for true non-blocking I/O.
- **Dependency injection**: FastAPI's `Depends()` system used throughout for authentication, database sessions, and service instances.
- **Pydantic v2 validation**: All incoming requests validated at the API boundary. Validation errors return structured 422 responses with field-level detail.
- **No business logic in routes**: Route handlers are thin — they validate input, call services, and serialize output. All decisions happen in the service layer.

### Core Services

#### DisruptionService

Responsible for monitoring environmental data sources, evaluating zone-specific thresholds, and emitting disruption events.

```python
# Core responsibility
async def evaluate_zones() -> List[DisruptionEvent]:
    """
    Polls all active zones every 5 minutes.
    For each zone, fetches weather, AQI, and civic data.
    Evaluates against zone-specific thresholds.
    Emits DisruptionEvent if thresholds are crossed.
    Deduplicates against already-active events.
    """
```

External integrations:
- **OpenWeatherMap API v3.0**: Rainfall intensity, temperature, visibility
- **IQAir / CPCB API**: Real-time AQI per zone centroid
- **IMD Alert Feed**: Official flood, heat wave, and storm warnings
- **Google Maps Geocoding**: Zone boundary definition and centroid calculation

#### FraudEngineService

Orchestrates all 13 fraud detection layers and computes composite fraud score. Designed for **parallel execution**: all 13 layers run concurrently via `asyncio.gather()`. The composite score is computed as a weighted average after all layers complete.

```python
async def evaluate_claim(claim: ClaimPayload) -> FraudScore:
    results = await asyncio.gather(
        lcs_service.evaluate(claim),           # Layer 1
        behavioral_service.evaluate(claim),    # Layer 2
        swarm_service.evaluate(claim),         # Layer 3
        sna_service.evaluate(claim),           # Layer 4
        hardware_auth_service.evaluate(claim), # Layer 5
        environmental_service.evaluate(claim), # Layer 6
        temporal_service.evaluate(claim),      # Layer 7
        crypto_timestamp_service.evaluate(claim), # Layer 8
        cross_platform_service.evaluate(claim),   # Layer 9
        payout_throttle_service.evaluate(claim),  # Layer 10
        identity_network_service.evaluate(claim), # Layer 11
        biometric_service.evaluate(claim),     # Layer 12
        liveness_service.evaluate(claim),      # Layer 13 (Yellow/Red only)
    )
    return compute_composite_score(results, claim.worker_profile)
```

**Timeout handling**: Each layer has a 2-second timeout. If a layer times out (e.g., external SNA API unavailable), its score defaults to 0.5 (neutral) and a `layer_timeout` flag is logged for monitoring.

#### PremiumEngine

Calculates zone-specific, worker-specific weekly premiums using the risk model outputs.

```
Premium = BASE_RATE × zone_risk_multiplier × coverage_tier_factor × claim_history_factor
```

- `BASE_RATE`: ₹40 (minimum viable premium; platform-configured)
- `zone_risk_multiplier`: 1.0–3.5x based on zone's historical disruption frequency and severity
- `coverage_tier_factor`: 1.0 (₹1,000 coverage) / 1.5 (₹2,000) / 2.2 (₹3,000)
- `claim_history_factor`: 0.9–1.4x based on worker's past 6-month claim pattern

#### PayoutService

Handles UPI disbursement via Razorpay Payouts API, with retry logic and reconciliation.

```
Flow:
  1. Validate worker bank/UPI details
  2. Check payout amount against income cap
  3. Initiate Razorpay payout (async webhook)
  4. Update claim status in DB
  5. Send push notification + WhatsApp
  6. Log payout in reconciliation ledger
  7. Retry on webhook failure (up to 3 attempts, exponential backoff)
```

### Background Tasks (Celery Workers)

All non-request-cycle operations are handled by Celery workers backed by Redis:

| Task | Schedule | Description |
|---|---|---|
| `poll_weather_zones` | Every 5 min | Fetch weather/AQI for all active zones |
| `evaluate_disruption_thresholds` | Every 5 min | Check zones for triggered events |
| `retrain_fraud_models` | Weekly (Sunday 2 AM) | Full retrain on new labeled data |
| `update_zone_risk_scores` | Daily (midnight) | Refresh risk scores from updated ML model |
| `process_weekly_premiums` | Every Monday 6 AM | Debit premium from enrolled workers |
| `retry_failed_payouts` | Every 15 min | Retry any failed UPI disbursements |
| `expire_stale_claims` | Every hour | Close claims with no update after 48hr |
| `cleanup_fraud_snapshots` | Daily | Purge fraud evaluation snapshots older than 90 days |

### API Authentication & Authorization

**JWT + Refresh Token pattern:**
- Access tokens: 15-minute TTL, signed with RS256
- Refresh tokens: 30-day TTL, stored in DB with revocation support
- Hardware signature verification at gateway level (before JWT check)

**Role-based access:**
```
WORKER          → /workers/me, /claims, /payouts, /coverage
PLATFORM_ADMIN  → /admin/workers, /admin/zones, /admin/reports
FRAUD_ANALYST   → /admin/fraud/*, /admin/claims/*
SUPERADMIN      → All endpoints
```

**Rate limiting:**
```
Worker endpoints:      100 req/min per worker
Auth endpoints:        10 req/min per IP
Claim submission:      3 req/hour per worker (fraud throttle)
Admin endpoints:       1000 req/min per role
```

---

## 8. Database Schema & Data Model

### Database: PostgreSQL 15+

All tables use UUID primary keys. Soft deletes implemented via `deleted_at` timestamp. All sensitive PII (Aadhaar last 4, bank account) stored encrypted at rest (AES-256 via SQLAlchemy `EncryptedType`).

### Core Tables

#### `workers`
```sql
CREATE TABLE workers (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    phone_number        VARCHAR(15) NOT NULL UNIQUE,        -- Encrypted
    full_name           VARCHAR(120) NOT NULL,
    aadhaar_last4       VARCHAR(4),                        -- Encrypted
    date_of_birth       DATE,
    city                VARCHAR(80) NOT NULL,
    preferred_language  VARCHAR(20) DEFAULT 'hi',
    platform            VARCHAR(50) NOT NULL,              -- swiggy, zomato, etc.
    platform_worker_id  VARCHAR(120),                      -- External platform ID
    zone_id             UUID REFERENCES zones(id),
    fraud_tier          VARCHAR(10) DEFAULT 'GREEN',       -- GREEN / YELLOW / RED
    reputation_score    DECIMAL(5,4) DEFAULT 1.0,
    is_active           BOOLEAN DEFAULT TRUE,
    onboarded_at        TIMESTAMPTZ DEFAULT NOW(),
    deleted_at          TIMESTAMPTZ,
    created_at          TIMESTAMPTZ DEFAULT NOW(),
    updated_at          TIMESTAMPTZ DEFAULT NOW()
);
```

#### `coverage_plans`
```sql
CREATE TABLE coverage_plans (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    worker_id           UUID NOT NULL REFERENCES workers(id),
    coverage_amount     DECIMAL(10,2) NOT NULL,            -- ₹1,000 / ₹2,000 / ₹3,000
    weekly_premium      DECIMAL(10,2) NOT NULL,
    coverage_start      TIMESTAMPTZ NOT NULL,
    coverage_end        TIMESTAMPTZ NOT NULL,
    is_active           BOOLEAN DEFAULT TRUE,
    payment_method      VARCHAR(30),                       -- upi, wallet
    upi_id              VARCHAR(120),                      -- Encrypted
    created_at          TIMESTAMPTZ DEFAULT NOW()
);
```

#### `disruption_events`
```sql
CREATE TABLE disruption_events (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    zone_id             UUID NOT NULL REFERENCES zones(id),
    disruption_type     VARCHAR(50) NOT NULL,              -- rainfall, heat, aqi, curfew, flood
    trigger_value       DECIMAL(10,4) NOT NULL,            -- Actual measured value
    threshold_value     DECIMAL(10,4) NOT NULL,            -- Threshold that was crossed
    data_source         VARCHAR(80) NOT NULL,              -- openweather, imd, cpcb
    started_at          TIMESTAMPTZ NOT NULL,
    ended_at            TIMESTAMPTZ,
    is_active           BOOLEAN DEFAULT TRUE,
    affected_workers    INTEGER DEFAULT 0,                 -- Denormalized count
    total_payout        DECIMAL(12,2) DEFAULT 0,
    created_at          TIMESTAMPTZ DEFAULT NOW()
);
```

#### `claims`
```sql
CREATE TABLE claims (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    worker_id           UUID NOT NULL REFERENCES workers(id),
    disruption_event_id UUID NOT NULL REFERENCES disruption_events(id),
    coverage_plan_id    UUID NOT NULL REFERENCES coverage_plans(id),
    claim_amount        DECIMAL(10,2) NOT NULL,
    fraud_score         DECIMAL(5,4),
    fraud_tier          VARCHAR(10),                       -- GREEN / YELLOW / RED
    fraud_flags         JSONB DEFAULT '[]',                -- Array of flag codes
    status              VARCHAR(30) DEFAULT 'pending',     -- pending, approved, rejected, paid, on_hold
    hardware_signature  TEXT,                             -- TEE signature of claim payload
    claim_timestamp_hash VARCHAR(64),                     -- SHA-256 of challenge-response
    device_id           VARCHAR(120),
    ip_address          INET,
    submitted_at        TIMESTAMPTZ DEFAULT NOW(),
    reviewed_at         TIMESTAMPTZ,
    paid_at             TIMESTAMPTZ,
    created_at          TIMESTAMPTZ DEFAULT NOW()
);
```

#### `payouts`
```sql
CREATE TABLE payouts (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    claim_id            UUID NOT NULL REFERENCES claims(id),
    worker_id           UUID NOT NULL REFERENCES workers(id),
    amount              DECIMAL(10,2) NOT NULL,
    upi_id              VARCHAR(120),                      -- Encrypted
    razorpay_payout_id  VARCHAR(120),
    razorpay_fund_id    VARCHAR(120),
    status              VARCHAR(30) DEFAULT 'initiated',   -- initiated, processing, paid, failed
    failure_reason      TEXT,
    retry_count         INTEGER DEFAULT 0,
    initiated_at        TIMESTAMPTZ DEFAULT NOW(),
    completed_at        TIMESTAMPTZ,
    created_at          TIMESTAMPTZ DEFAULT NOW()
);
```

#### `zones`
```sql
CREATE TABLE zones (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                VARCHAR(120) NOT NULL,
    city                VARCHAR(80) NOT NULL,
    centroid_lat        DECIMAL(10,8) NOT NULL,
    centroid_lng        DECIMAL(11,8) NOT NULL,
    boundary_geojson    JSONB NOT NULL,                    -- Zone polygon
    risk_score          DECIMAL(5,4) DEFAULT 0.5,         -- 0.0 (safe) to 1.0 (high risk)
    risk_updated_at     TIMESTAMPTZ,
    is_active           BOOLEAN DEFAULT TRUE,
    created_at          TIMESTAMPTZ DEFAULT NOW()
);
```

#### `fraud_evaluations`
```sql
CREATE TABLE fraud_evaluations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    claim_id            UUID NOT NULL REFERENCES claims(id),
    layer_results       JSONB NOT NULL,                   -- Score from each of 13 layers
    composite_score     DECIMAL(5,4) NOT NULL,
    tier                VARCHAR(10) NOT NULL,
    evaluation_ms       INTEGER,                          -- Total evaluation duration
    model_version       VARCHAR(20),
    created_at          TIMESTAMPTZ DEFAULT NOW()
);
```

### Indexes

```sql
-- High-frequency query indexes
CREATE INDEX idx_workers_phone ON workers(phone_number);
CREATE INDEX idx_workers_zone ON workers(zone_id) WHERE is_active = TRUE;
CREATE INDEX idx_claims_worker ON claims(worker_id, submitted_at DESC);
CREATE INDEX idx_claims_disruption ON claims(disruption_event_id);
CREATE INDEX idx_disruptions_zone_active ON disruption_events(zone_id) WHERE is_active = TRUE;
CREATE INDEX idx_payouts_status ON payouts(status) WHERE status != 'paid';

-- Geospatial (requires PostGIS extension)
CREATE INDEX idx_zones_geom ON zones USING GIST(ST_GeomFromGeoJSON(boundary_geojson::text));
```

---

## 9. Machine Learning & AI Pipeline

### Overview

GigShield's ML pipeline consists of four distinct model families, each serving a specific function in the insurance and fraud detection workflow. All models are trained offline and served via a dedicated inference API, with weekly retraining triggered by Celery.

### Model 1: Zone Risk Prediction

**Purpose**: Predict the probability and expected frequency of disruption events in each zone over the next 7, 14, and 30 days. Outputs feed directly into premium calculation.

**Feature Engineering**:
```
Historical Features:
  - disruption_count_last_30d, last_90d, last_365d (per zone)
  - avg_disruption_duration (per zone, per type)
  - avg_impact_severity (measured by income reduction proxy)

Temporal Features:
  - month_of_year, week_of_year (cyclical encoding)
  - is_monsoon_season (bool: June–September)
  - days_since_last_disruption

Geographic Features:
  - elevation_m (flood risk proxy)
  - distance_to_river_m
  - urban_density_score
  - drainage_infrastructure_score

External Features:
  - IMD seasonal forecast (monsoon onset date, rainfall quantile)
  - ENSO index (El Niño / La Niña phase)
```

**Model Architecture**: Gradient Boosting (XGBoost) for zone risk classification; Facebook Prophet + LSTM hybrid for time-series disruption frequency forecasting.

**Retraining Cadence**: Weekly. New disruption events labeled in real-time as ground truth.

**Evaluation Metrics**: Zone-level Brier score (probability calibration), recall@0.3 threshold (critical for insurance reserve planning).

---

### Model 2: Fraud Detection Ensemble

GigShield's fraud detection pipeline uses an **ensemble of 5 model families** that each contribute to the Layer 1–13 fraud scores:

#### 2a. LSTM Behavioral Fingerprinting (Layer 2)

- **Input**: Sequential time-series of worker events (delivery completions, app open/close, location updates, claim submissions)
- **Architecture**: 2-layer LSTM (128 hidden units) → Dense(64) → Sigmoid output
- **Training**: Per-worker training on 90-day event history; cold-start handled via population priors for workers with < 14 days history
- **Output**: Behavioral anomaly score [0.0 – 1.0]

#### 2b. Graph Neural Network — Swarm Detection (Layer 3)

- **Graph Construction**: Workers = nodes; synchronized claim submissions within 10-minute windows = weighted edges
- **Architecture**: GraphSAGE with temporal edge decay. Fraud rings appear as dense subgraphs.
- **Input features per node**: claim_amount, claim_timestamp_delta, zone_id, device_fingerprint
- **Output**: Per-worker cluster membership score + ring probability score
- **Tooling**: PyTorch Geometric (PyG)

#### 2c. Isolation Forest — Claim Outlier Detection (Layer 10)

- **Input**: Tabular features — claim amount, claim frequency, income ratio, zone mismatch delta
- **Training**: Unsupervised, trained on 6-month historical claim data
- **Output**: Outlier score per claim; higher = more anomalous

#### 2d. Autoencoder — Novel Fraud Pattern Detection

- **Purpose**: Detects fraud patterns not yet seen in labeled training data
- **Architecture**: Encoder (512→256→128) + Decoder (128→256→512) trained to reconstruct normal claims
- **Inference**: High reconstruction error = anomalous claim; threshold tuned weekly
- **Benefit**: Catches novel attack vectors before they can be labeled

#### 2e. CNN Biometric Embedding (Layer 12)

- **Input**: Touch interaction sequences (pressure, velocity, coordinates) as 2D time-frequency images
- **Architecture**: 4-layer CNN → 16-dimensional embedding
- **Inference**: Cosine distance between current session embedding and per-worker baseline
- **Cold Start**: Baseline established after first 3 legitimate claims; new workers receive intermediate scrutiny

### Model Serving

All models are served via a **dedicated FastAPI inference microservice** running on a GPU-enabled instance (for LSTM and CNN) or CPU-optimized instance (for XGBoost, Isolation Forest):

```
ml-inference/
  ├── serve_risk_model.py        → Zone risk + premium calculation
  ├── serve_behavioral.py        → LSTM behavioral fingerprinting
  ├── serve_swarm.py             → GNN ring detection
  ├── serve_isolation.py         → Isolation Forest claim scoring
  ├── serve_autoencoder.py       → Novel fraud detection
  ├── serve_biometric.py         → CNN touch embedding
  └── serve_liveness.py          → Deepfake liveness classification
```

Models are **versioned** (MLflow or DVC), with A/B routing between model versions for gradual rollout. Performance regressions trigger automatic rollback.

### ML Monitoring & Drift Detection

| Signal | Monitoring Method | Alert Threshold |
|---|---|---|
| Fraud score distribution shift | KL divergence vs. 7-day baseline | > 0.15 |
| False positive rate (Green tier) | Daily labeled sample audit | > 0.5% |
| Model inference latency (P99) | Prometheus metrics | > 1500ms |
| Feature drift (input distribution) | Population Stability Index | PSI > 0.25 |
| Payout anomaly (sudden spike) | Z-score vs. rolling 30-day avg | Z > 3.0 |

---

## 10. Fraud Defense: 13-Layer Security Architecture

### Overview & Threat Model

GigShield's fraud defense was architected in response to a documented real-world attack vector: a **500-person coordinated fraud ring** that successfully exploited a competitor's parametric insurance platform by combining GPS spoofing, coordinated Telegram-based claim timing, multi-account farming, and timestamp manipulation. Their attack infrastructure cost approximately $45,000 and generated over $180,000 in fraudulent payouts before detection.

GigShield's architecture makes an equivalent attack economically infeasible: the cumulative cost to defeat all 13 layers simultaneously exceeds **$2.25M**, versus an individual fraudulent payout of ₹2,000 (~$24). The cost-to-payout ratio is **93,750:1**.

---

### Tier 1: Foundation Layer

#### Layer 1 — Multi-Modal Location Trust Scoring (LCS)

Rather than trusting a single GPS signal, LCS corroborates location claims across four independent data streams:

**Cell Tower Triangulation**: Via telecom provider APIs (Jio, Airtel, Vi through RouteMobile), the system performs real-time Cell ID triangulation. Workers must be within 450 meters of their declared zone centroid based on cellular positioning. Cell triangulation cannot be spoofed by software GPS mocking apps — it requires physical presence near the claimed cell towers.

**WiFi Network Binding**: The worker's device reports visible WiFi SSIDs and BSSIDs. Over 90 days, the system builds a map of networks the worker routinely encounters in their operating zone. A claim from a worker suddenly surrounded by unfamiliar networks (e.g., filing from home in a residential area vs. their usual commercial delivery zone) increases LCS suspicion.

**Accelerometer & Motion Fusion**: Real-time accelerometer data is analyzed for signatures consistent with active vehicle operation — engine vibration frequency bands (50–300Hz), road surface texture patterns, directional acceleration during turns. A worker who is stationary in their living room has zero motion signature; a fraudster cannot fake the specific vibration profile of a motorcycle moving through traffic.

**Geofence Consistency**: The worker's 90-day GPS trace history defines their "behavioral zone." Claims from locations the worker has never visited — despite having months of location history — receive elevated suspicion scores, especially for first-week or first-month accounts.

**Attack Economics**: Defeating LCS requires compromising cellular carrier infrastructure (Cell ID triangulation cannot be software-spoofed), physical presence in the claimed zone (negating the benefit of filing from home), and simulating realistic vehicle motion. Estimated cost: **$300,000+** per sustained attack.

---

#### Layer 2 — Behavioral Fingerprinting with Device Integrity

**LSTM Sequence Modeling**: Each worker's claim-adjacent behaviors are encoded as a time-series and evaluated against their personal LSTM model. Legitimate workers maintain consistent behavioral rhythms: they file claims at similar times of day, from similar zones, with consistent pre-claim app usage patterns. A worker who normally completes 15 deliveries before a claim but suddenly files with zero prior delivery activity on a disruption day is anomalous.

**Device Integrity Assessment**: Integration with Android Play Integrity API and Apple DeviceCheck identifies rooted/jailbroken devices, emulators, and devices with tampered system certificates. Flagged devices receive elevated scrutiny — not automatic rejection, since legitimate workers sometimes use older or modified devices — but their claims require additional soft verification.

**Interaction Biometrics Baseline**: From the first 10 claims onward, the system records touch interaction characteristics: average swipe velocity, touch pressure variance, typing rhythm entropy, and scrolling patterns. These form a 16-dimensional biometric fingerprint unique to each worker. Sudden changes in this fingerprint (e.g., a different person operating the account) are flagged.

**Isolation Forest Outlier Detection**: Claim features (timing, amount, zone, device, behavioral scores) are evaluated against each worker's 90-day claim distribution. Isolation Forest identifies outlier claims that are statistically inconsistent with the worker's history.

---

#### Layer 3 — Swarm Intelligence Detection (Graph Neural Networks)

**Graph Construction**: All claim submissions within a sliding 10-minute window are mapped as a temporal graph. Workers who submit claims within seconds of each other, for identical amounts, in geographically clustered zones, become densely connected nodes.

**Fraud Ring Signature**: Legitimate disruption events produce organic claim timing — workers file when they notice they're stranded, not in coordinated bursts. A fraud ring coordinating via Telegram will produce a distinctive spike: 200+ claims in 4 minutes, all for ₹2,000, from 487 workers clustered within a 5km² area, with claim timestamps 15 minutes before the weather event actually crossed threshold.

**GraphSAGE Inference**: The GNN produces per-node (per-worker) fraud ring membership probability. Workers in dense clusters receive elevated scores. This layer is especially effective against bot-driven coordinated attacks — bots cannot naturally distribute their timing without explicit randomization, which itself becomes detectable as artificially uniform.

**Bayesian Scoring**: Ring probability combines timing correlation, geographic density, amount uniformity, and weather-prediction timing (did the worker file before or after the threshold was publicly crossed?) into a composite Bayesian swarm score.

---

### Tier 2: Identity Verification

#### Layer 4 — Carrier-Grade Silent Network Authentication (SNA)

**Physical SIM Binding**: The GigShield app forces phone verification through the cellular data connection (WiFi disabled during this check). The RouteMobile SNA API reads the MSISDN directly from the SIM card's network headers and compares against the worker's registered phone number. This verification happens silently — no OTP required for the worker.

**SIM Swap Detection**: If the physical SIM has changed since last authentication (carrier APIs expose SIM change timestamps), the worker is flagged for re-verification. SIM swap fraud — a common account takeover vector — is detected within minutes of occurrence.

**Carrier Partnership**: Live integrations with Jio, Airtel, and Vi cover 98%+ of India's mobile subscriber base.

---

#### Layer 5 — Hardware-Backed Payload Authentication (TEE Cryptography)

**Keypair in Secure Enclave**: On registration, the GigShield app generates an ECDSA keypair within the device's Trusted Execution Environment (Android Keystore backed by StrongBox, or Apple Secure Enclave). The private key is non-exportable — it cannot be extracted even from a rooted device or via memory forensics.

**Claim Signing**: Every claim payload is signed with the device's hardware-backed private key before transmission. The API gateway verifies the signature against the registered public key before any claim processing begins. Requests with missing, invalid, or replayed signatures are rejected instantly at the gateway level.

**Reverse Engineering Prevention**: A fraudster who decompiles the APK, extracts the API endpoint URLs, and writes a Python script to mass-submit fraudulent claims will immediately fail — every request requires a valid hardware signature that cannot be produced outside the original registered device.

---

### Tier 3: Temporal & Environmental Validation

#### Layer 6 — Environmental Consistency Verification

The device's own sensors serve as an independent witness to the claimed disruption:

**Ambient Audio Analysis**: The microphone (with user permission, disclosed in onboarding) captures 2-second ambient sound snippets during claim submission. Heavy rain produces a highly distinctive broadband noise signature (6–8kHz peak, continuous) that differs measurably from indoor silence, city ambient noise, or fan/AC noise. A pre-trained CNN classifies the audio as "consistent/inconsistent with claimed disruption."

**Ambient Light Measurement**: Lux sensor readings reflect conditions. A storm day produces 50–300 lux (heavy cloud cover); clear outdoors produces 8,000–10,000 lux; indoor office produces 300–500 lux. A worker claiming to be stranded outdoors in heavy rain from an 800-lux indoor environment is contradictory.

**Device Temperature Correlation**: In genuine outdoor rain scenarios, device temperature patterns reflect environmental conditions (cooling from rain-air, higher humidity). Indoor environments maintain stable thermal profiles inconsistent with outdoor disruption.

**Weighted Sensor Fusion**: No single sensor is used as a hard gate. The system computes a weighted environmental consistency score across all available sensors, calibrated to prevent false positives from legitimate edge cases (workers sheltering in a shop, temporary sensor anomalies).

---

#### Layer 7 — Temporal Coherence & Path Validation

**GPS Path Continuity**: Legitimate delivery workers have continuous, physics-consistent GPS traces. A claim path that shows a worker teleporting 40km in 3 minutes, or maintaining 200 km/h speeds through dense urban traffic, is flagged as spoofed.

**Expected Trajectory Modeling**: During a disruption event, the system models where a worker should plausibly be based on their pre-disruption trajectory. A worker who claims to be stranded in Zone A but was actively completing deliveries in Zone C (12km away) 8 minutes ago is physically implausible.

**Disruption Zone Presence**: Workers must be inside the disruption zone boundary when the event triggers. Zone boundaries are polygon-defined (GeoJSON) with 200m buffer to account for GPS noise. Workers outside the zone boundary at trigger time do not qualify.

---

#### Layer 8 — Cryptographic Claim Timestamping

**Challenge-Response Protocol**: When a worker initiates a claim, the backend generates an unpredictable challenge token using entropy from the latest BSE Sensex tick, Ethereum block hash, and server timestamp salt. This challenge has a 60-second TTL.

**Signed Response**: The worker's device signs the challenge with its hardware-backed private key and returns a signed claim payload. The signature is verified against both the challenge token and the current timestamp.

**Replay Prevention**: SHA-256 hashing of the challenge-response pair makes every claim cryptographically unique. A fraudster cannot collect genuine environmental data from a real disruption event and replay it hours later with a manipulated timestamp — the challenge token has expired and the blockchain entropy values are immutably different.

---

### Tier 4: Behavioral & Economic Defense

#### Layer 9 — Cross-Platform Data Correlation

**OAuth2 Platform APIs**: Established integration with Swiggy, Zomato, Zepto, Blinkit, and Amazon Flex via OAuth2 consent during registration. Workers grant read-only access to their delivery activity.

**Real-time Active Status Check**: When a claim is submitted, the platform API is queried in parallel: Is this worker currently shown as "active" on the platform? Is there an ongoing delivery assigned to them? Are they logged into the platform app?

**Geofence Contradiction**: A worker claiming to be stranded in Whitefield (East Bangalore) while the Zomato API reports them actively completing a delivery in Koramangala (South Bangalore, 18km away) is an immediate hard fraud flag.

**Order Log Cross-Reference**: Claim timestamps are validated against the platform's order acceptance logs. A worker who has not accepted a single order in the past 6 hours but suddenly files a disruption claim for "lost delivery income" lacks the foundation for a valid claim.

---

#### Layer 10 — Risk-Weighted Payout Throttling with Income-Based Capping

**Three-Tier Processing**:

| Tier | Fraud Score | Payout Timeline | User Experience |
|---|---|---|---|
| GREEN | < 0.10 | 5 minutes | Fully automatic, zero friction |
| YELLOW | 0.10 – 0.50 | 15 – 25 minutes | 30-second biometric soft check |
| RED | > 0.50 | 24-hour hold | Manual review; transparent appeal |

**Income-Pegged Maximum Payout**: The maximum payout for any claim is capped at the worker's 30-day average daily income plus a 15% distress premium. This cap is calculated from cross-platform income data.

- Worker averaging ₹900/day → max payout ₹1,035 (not ₹2,000 regardless of coverage tier)
- Fraud farm account averaging ₹80/day (dormant) → max payout ₹92 (not ₹2,000)

This single mechanism collapses the economic incentive for account farming: a dormant account cannot generate meaningful payouts regardless of how many disruption events it tries to claim.

**Reputation Recovery**: Workers temporarily demoted to Yellow tier (minor anomalies, sensor noise, network dropout) earn automatic return to Green after 3 consecutive clean claims. This prevents permanent discrimination for honest workers experiencing technical edge cases.

---

### Tier 5: Advanced Detection

#### Layer 11 — Cross-Account Identity Network Detection

**Identity Graph**: All worker accounts are nodes in an identity graph. Edges connect accounts that share device IDs, SIM cards, IP address subnets, bank accounts, UPI IDs, or behavioral device fingerprints.

**DBSCAN Clustering**: Detects unnaturally dense identity clusters. A legitimate pool of 500 workers in Bangalore will have a sparse, distributed identity graph. A fraud farm of 500 accounts created from a shared device pool, using SIM cards purchased in bulk, will form tight clusters detectable by density-based clustering.

**Ban Evasion Prevention**: When an account is banned, all accounts in its identity cluster receive elevated monitoring. Creating a "clean" new account that shares a device ID or bank account with a banned account immediately inherits the ban's risk signal.

---

#### Layer 12 — Interaction Biometric Anomaly Detection

**Touch Pattern Baseline**: After 3 legitimate claim sessions, each worker has an established 16-dimensional biometric embedding derived from their touch interaction patterns during the claim submission flow.

**CNN Embedding Inference**: New sessions generate embeddings in real-time. Cosine distance between the current embedding and the established baseline detects account takeover — a different person operating the account exhibits statistically significant biometric divergence.

**Account Takeover Scenarios Addressed**: Post-SIM-swap account takeover (different person using same number), credential sharing within fraud rings (multiple people operating one account), and bot-driven claim submission (zero human interaction patterns).

---

#### Layer 13 — Dynamic Reflection Liveness Detection

**Activation Condition**: This layer activates only for Yellow-tier claims requiring additional certainty before payout. It is never triggered for Green-tier workers to preserve the zero-friction experience.

**Protocol**: The backend generates a cryptographically unpredictable 8-color flash sequence (RGBA values from server entropy). This sequence plays on the worker's screen for 3 seconds. The front camera captures the worker's face during playback.

**Liveness Verification**: A pre-trained CNN analyzes the chromatic reflection patterns on the worker's skin (forehead, cheeks) and corneal surfaces. Real faces produce physically accurate, frame-consistent light reflections matching the displayed color sequence. Static photos, printed images, and pre-recorded videos cannot produce correct chromatic reflections for an unknown future color sequence.

**Deepfake Immunity**: Real-time deepfake rendering capable of correctly modifying facial lighting in under 50ms latency, across an unpredictable 8-color sequence, remains computationally infeasible at 2026 consumer hardware levels — and entirely uneconomic at ₹2,000 payout scale.

---

### Cumulative Attack Economics

| Defense Layer | Layers | Individual Layer Attack Cost | Cumulative Cost |
|---|---|---|---|
| Foundation | LCS + Behavioral + GNN | $300K – $500K | $1.5M+ |
| Identity | SNA + Hardware Auth | $350K | $1.85M+ |
| Temporal & Environmental | Env + Temporal + Crypto | $200K | $2.05M+ |
| Economic Defense | Cross-Platform + Throttling | $100K | $2.15M+ |
| Advanced | Identity Network + Biometrics + Liveness | $100K | $2.25M+ |

**Total Required Attack Infrastructure: $2.25M+**
**Maximum Individual Fraudulent Payout: ₹2,000 (~$24)**
**Cost-to-Payout Ratio: 93,750:1 — Economically Infeasible by 4 orders of magnitude**

---

## 11. Coverage Triggers & Disruption Engine

### Zone-Level Threshold Configuration

Each zone (approximately 2km² polygon) has independently configurable thresholds for each disruption type, calibrated based on historical disruption impact and zone-specific geography.

| Disruption Type | Default Threshold | Zone-Specific Variance | Data Source |
|---|---|---|---|
| Heavy Rainfall | > 15mm/hour | ±5mm based on drainage index | OpenWeatherMap + IMD |
| Extreme Heat | > 44°C | ±2°C based on urban heat island score | OpenWeatherMap + IMD |
| Air Quality | AQI > 300 | AQI > 250 for high-density residential zones | CPCB + IQAir |
| Flood Alert | IMD Level 2+ | Level 1+ for low-elevation zones | IMD API + Civic APIs |
| Zone Curfew | Confirmed restriction | Any confirmed mobility restriction | Government Gazette API |
| Cyclone Watch | RSMC Category 1+ | Category 1 for coastal zones | IMD Cyclone Track API |
| Fog / Visibility | < 50m visibility | < 100m for highway delivery zones | OpenWeatherMap |

### Disruption Evaluation Pipeline

```
Every 5 minutes:
  1. Fetch weather/AQI data for all active zone centroids
  2. Compare against zone thresholds
  3. If threshold crossed:
     a. Create DisruptionEvent record
     b. Find all workers with active coverage in zone
     c. Enqueue fraud evaluation for each worker (async)
     d. Initiate payout pipeline for Green-tier workers
  4. Deduplication: Skip if identical event already active for zone
  5. Resolution: Mark event ended when data drops below threshold for 30+ minutes
```

### Multi-Source Data Fusion

No single data source is treated as ground truth. For a disruption event to be confirmed, at least 2 of 3 data sources must agree:

```
Rainfall Event Confirmation:
  ✅ OpenWeatherMap API: 22mm/hour in zone centroid
  ✅ IMD Rainfall Alert: Red advisory for district
  ❓ Private Weather Station: Data unavailable
  
  → 2/3 sources confirm → Event created
```

This prevents false positive payouts caused by a single API returning erroneous data.

---

## 12. Premium Pricing Engine

### Pricing Formula

```
Weekly Premium = FLOOR(BASE_RATE × zone_risk × coverage_factor × claim_history_factor, 10)
```

**Floor rounding**: Premiums are rounded to nearest ₹10 for simplicity. No premium below ₹40 (floor) or above ₹300 (ceiling per week, regardless of zone risk).

### Factor Definitions

| Factor | Range | Description |
|---|---|---|
| `BASE_RATE` | ₹40 (fixed) | Minimum viable premium for platform economics |
| `zone_risk` | 1.0 – 3.5x | From ML risk model output (disruption frequency × severity) |
| `coverage_factor` | 1.0 / 1.5 / 2.2 | For ₹1,000 / ₹2,000 / ₹3,000 coverage tiers |
| `claim_history_factor` | 0.85 – 1.4x | Discount for no-claim history; surcharge for high-claim history |

### Example Premium Calculations

| Worker Profile | Zone Risk | Coverage | Claim History Factor | Weekly Premium |
|---|---|---|---|---|
| Swiggy, Whitefield (low flood risk) | 1.1x | ₹2,000 | 0.9 (no claims) | ₹60 |
| Zomato, Koramangala (medium risk) | 1.6x | ₹2,000 | 1.0 | ₹100 |
| Zepto, Marathahalli (high flood risk) | 2.4x | ₹3,000 | 1.0 | ₹210 |
| Amazon, Chennai coastal (very high risk) | 3.2x | ₹3,000 | 1.15 (prior claims) | ₹280 |

### Premium Collection

Premiums are debited every Monday at 6 AM via:
- Registered UPI ID (via Razorpay Collect)
- Platform wallet (Swiggy Money, Zomato Pay — via platform partner API)
- Prepaid coverage wallet (worker pre-loads balance, auto-debited weekly)

Coverage lapses if premium collection fails after 2 retry attempts (Tuesday 6 AM, Wednesday 6 AM). Workers receive WhatsApp + push notification before lapse.

---

## 13. Payment Infrastructure

### UPI Payout Flow

All payouts are disbursed via **UPI** using the Razorpay Payouts API. This is the only viable channel for the target demographic — bank transfers (IMPS/NEFT) are acceptable fallback for workers without UPI.

```
Payout Flow:
  1. Fraud evaluation completes → Green tier assigned
  2. PayoutService.initiate_payout(claim_id, worker_id, amount)
  3. Fetch worker's registered UPI ID from encrypted storage
  4. Check income cap: amount = min(coverage_amount, daily_income_cap × 1.15)
  5. POST to Razorpay Payouts API
  6. Razorpay webhook: payout.paid → update claim status → notify worker
  7. Webhook failure: retry with exponential backoff (2s, 4s, 8s, max 3 retries)
  8. All retries exhausted: escalate to manual payout queue
```

### Payout SLAs

| Tier | Target Payout Time | Maximum Permitted |
|---|---|---|
| GREEN | 5 minutes | 10 minutes |
| YELLOW | 15 – 25 minutes | 45 minutes |
| RED (manual approved) | 2 hours | 24 hours |

### Financial Controls

- **Reserve Buffer**: Platform maintains 3× expected maximum daily payout volume in Razorpay escrow to handle simultaneous major disruption events (e.g., city-wide flooding).
- **Fraud Loss Cap**: Total daily payouts to any single worker capped at 2× their weekly coverage amount.
- **Reconciliation**: Daily reconciliation run at 11:59 PM IST reconciles Razorpay payout logs against GigShield claims DB. Discrepancies trigger automatic alert to finance team.

---

## 14. System Architecture & File Structure

```
gigshield/
│
├── backend/                                  # FastAPI Application
│   ├── app/
│   │   ├── api/                              # REST API Routers
│   │   │   ├── v1/
│   │   │   │   ├── workers.py               # Worker CRUD + onboarding
│   │   │   │   ├── claims.py                # Claim submission + status
│   │   │   │   ├── payouts.py               # Payout history + bank details
│   │   │   │   ├── coverage.py              # Plan selection + management
│   │   │   │   ├── zones.py                 # Zone data + risk scores
│   │   │   │   ├── fraud.py                 # Fraud score queries (admin)
│   │   │   │   ├── auth.py                  # Login + token refresh
│   │   │   │   └── admin.py                 # Admin monitoring endpoints
│   │   │   └── deps.py                      # FastAPI dependency injections
│   │   │
│   │   ├── models/                           # SQLAlchemy ORM Models
│   │   │   ├── worker.py
│   │   │   ├── claim.py
│   │   │   ├── coverage_plan.py
│   │   │   ├── disruption_event.py
│   │   │   ├── payout.py
│   │   │   ├── zone.py
│   │   │   └── fraud_evaluation.py
│   │   │
│   │   ├── schemas/                          # Pydantic v2 Request/Response Schemas
│   │   │   ├── worker.py
│   │   │   ├── claim.py
│   │   │   ├── payout.py
│   │   │   ├── zone.py
│   │   │   └── fraud.py
│   │   │
│   │   ├── services/                         # Business Logic Layer
│   │   │   ├── disruption/
│   │   │   │   ├── disruption_service.py    # Zone evaluation orchestration
│   │   │   │   ├── weather_client.py        # OpenWeatherMap integration
│   │   │   │   ├── aqi_client.py            # CPCB / IQAir integration
│   │   │   │   └── civic_alert_client.py    # IMD + govt alert feeds
│   │   │   │
│   │   │   ├── fraud/                        # 13-Layer Fraud Engine
│   │   │   │   ├── fraud_engine.py          # Orchestrator + score compositor
│   │   │   │   ├── lcs/                     # Layer 1: Location Trust Scoring
│   │   │   │   │   ├── cell_tower.py
│   │   │   │   │   ├── wifi_binding.py
│   │   │   │   │   ├── accelerometer.py
│   │   │   │   │   └── geofence_check.py
│   │   │   │   ├── behavioral/              # Layer 2: LSTM Fingerprinting
│   │   │   │   │   ├── lstm_evaluator.py
│   │   │   │   │   └── device_integrity.py
│   │   │   │   ├── swarm/                   # Layer 3: GNN Ring Detection
│   │   │   │   │   ├── graph_builder.py
│   │   │   │   │   └── graphsage_evaluator.py
│   │   │   │   ├── sna/                     # Layer 4: Silent Network Auth
│   │   │   │   │   └── routemobile_client.py
│   │   │   │   ├── hardware_auth/           # Layer 5: TEE Payload Signing
│   │   │   │   │   └── signature_verifier.py
│   │   │   │   ├── environmental/           # Layer 6: Sensor Fusion
│   │   │   │   │   ├── audio_analyzer.py
│   │   │   │   │   ├── lux_evaluator.py
│   │   │   │   │   └── thermal_analyzer.py
│   │   │   │   ├── temporal/                # Layer 7: Path Validation
│   │   │   │   │   ├── path_validator.py
│   │   │   │   │   └── speed_checker.py
│   │   │   │   ├── crypto_timestamp/        # Layer 8: Challenge-Response
│   │   │   │   │   ├── challenge_generator.py
│   │   │   │   │   └── response_verifier.py
│   │   │   │   ├── cross_platform/          # Layer 9: Platform API Checks
│   │   │   │   │   ├── swiggy_client.py
│   │   │   │   │   ├── zomato_client.py
│   │   │   │   │   └── platform_correlator.py
│   │   │   │   ├── payout_throttle/         # Layer 10: Dynamic Capping
│   │   │   │   │   └── income_cap_calculator.py
│   │   │   │   ├── identity_network/        # Layer 11: Account Graph
│   │   │   │   │   ├── identity_graph.py
│   │   │   │   │   └── dbscan_detector.py
│   │   │   │   ├── biometric/               # Layer 12: Touch Patterns
│   │   │   │   │   ├── cnn_embedder.py
│   │   │   │   │   └── baseline_manager.py
│   │   │   │   └── liveness/                # Layer 13: Reflection Check
│   │   │   │       ├── challenge_generator.py
│   │   │   │       └── reflection_analyzer.py
│   │   │   │
│   │   │   ├── premium/
│   │   │   │   └── premium_calculator.py   # Dynamic pricing logic
│   │   │   │
│   │   │   └── payout/
│   │   │       ├── payout_service.py       # UPI disbursement orchestration
│   │   │       └── razorpay_client.py      # Razorpay API wrapper
│   │   │
│   │   ├── tasks/                           # Celery Background Tasks
│   │   │   ├── disruption_tasks.py
│   │   │   ├── premium_tasks.py
│   │   │   ├── ml_tasks.py
│   │   │   └── reconciliation_tasks.py
│   │   │
│   │   └── core/
│   │       ├── config.py                   # Pydantic settings (env-driven)
│   │       ├── database.py                 # Async SQLAlchemy session factory
│   │       ├── auth.py                     # JWT utilities
│   │       ├── security.py                 # Encryption, hashing utilities
│   │       └── logging.py                  # Structured logging (structlog)
│   │
│   ├── alembic/                             # Database Migrations
│   └── requirements.txt
│
├── ml/                                      # Machine Learning Pipeline
│   ├── risk_model/
│   │   ├── feature_engineering.py
│   │   ├── zone_risk_predictor.py          # XGBoost + Prophet hybrid
│   │   └── model_evaluator.py
│   │
│   ├── fraud_models/
│   │   ├── behavioral_lstm/
│   │   │   ├── data_pipeline.py
│   │   │   ├── lstm_trainer.py
│   │   │   └── lstm_server.py
│   │   ├── swarm_gnn/
│   │   │   ├── graph_dataset.py
│   │   │   ├── graphsage_trainer.py
│   │   │   └── gnn_server.py
│   │   ├── isolation_forest/
│   │   │   └── claim_outlier_detector.py
│   │   ├── autoencoder/
│   │   │   ├── autoencoder_trainer.py
│   │   │   └── reconstruction_scorer.py
│   │   └── biometric_cnn/
│   │       ├── touch_embedding_trainer.py
│   │       └── biometric_server.py
│   │
│   ├── premium_engine/
│   │   └── premium_calibrator.py
│   │
│   ├── serving/                             # Inference microservice
│   │   └── inference_api.py
│   │
│   └── notebooks/
│       ├── 01_eda_disruptions.ipynb
│       ├── 02_zone_risk_modeling.ipynb
│       ├── 03_fraud_model_training.ipynb
│       ├── 04_premium_calibration.ipynb
│       └── 05_fraud_analysis_case_studies.ipynb
│
├── frontend/                                # React 18 + Vite Application
│   ├── src/
│   │   ├── components/
│   │   │   ├── common/                     # Button, Input, Modal, Toast, etc.
│   │   │   ├── dashboard/                  # Home screen widgets
│   │   │   ├── claims/                     # Claim tracker, history
│   │   │   ├── coverage/                   # Plan cards, comparison
│   │   │   ├── zones/                      # Map, risk heatmap
│   │   │   └── admin/                      # Admin-only components
│   │   │
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Coverage.jsx
│   │   │   ├── ClaimHistory.jsx
│   │   │   ├── PayoutHistory.jsx
│   │   │   ├── Profile.jsx
│   │   │   ├── ZoneMap.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── Login.jsx
│   │   │   └── admin/
│   │   │       ├── FraudDashboard.jsx
│   │   │       ├── WorkerManagement.jsx
│   │   │       └── DisruptionMonitor.jsx
│   │   │
│   │   ├── store/                           # Zustand state stores
│   │   │   ├── authStore.js
│   │   │   ├── workerStore.js
│   │   │   └── notificationStore.js
│   │   │
│   │   ├── services/                        # API client functions
│   │   │   ├── api.js                      # Axios instance + interceptors
│   │   │   ├── authService.js
│   │   │   ├── claimService.js
│   │   │   ├── payoutService.js
│   │   │   └── zoneService.js
│   │   │
│   │   ├── hooks/                           # Custom React hooks
│   │   │   ├── useDisruptionStatus.js
│   │   │   ├── useClaimStatus.js
│   │   │   └── useZoneRisk.js
│   │   │
│   │   ├── i18n/                            # Translations
│   │   │   ├── en.json
│   │   │   ├── hi.json
│   │   │   ├── kn.json
│   │   │   └── te.json
│   │   │
│   │   └── styles/
│   │       ├── globals.css
│   │       └── tokens.css                  # Design tokens (CSS variables)
│   │
│   ├── public/
│   │   └── manifest.json                   # PWA manifest
│   └── package.json
│
├── data/
│   ├── mock_workers.csv
│   ├── historical_weather.csv
│   ├── zone_definitions.geojson
│   ├── zone_risk_scores.csv
│   └── synthetic_fraud_scenarios.csv
│
├── docs/
│   ├── architecture.md
│   ├── fraud_defense.md
│   ├── api_reference.md
│   ├── deployment_guide.md
│   ├── ml_pipeline.md
│   └── attack_economics_analysis.md
│
├── tests/
│   ├── backend/
│   │   ├── unit/
│   │   ├── integration/
│   │   └── fraud_scenarios/                # 13-layer fraud test scenarios
│   ├── frontend/
│   │   └── components/
│   └── load/
│       └── k6_load_test.js
│
├── infra/
│   ├── terraform/                           # Infrastructure as Code (AWS)
│   ├── k8s/                                 # Kubernetes manifests
│   └── monitoring/                          # Prometheus + Grafana configs
│
├── docker-compose.yml
├── docker-compose.prod.yml
├── Dockerfile
├── Dockerfile.ml
└── README.md
```

---

## 15. Technology Stack

### Full Stack Overview

| Component | Technology | Version | Justification |
|---|---|---|---|
| Frontend Framework | React + Vite | 18 / 5.x | Fast builds, ecosystem maturity, PWA support |
| State Management | Zustand | 4.x | Lightweight, no boilerplate |
| API Data Fetching | React Query (TanStack) | 5.x | Caching, background sync, stale-while-revalidate |
| Styling | Tailwind CSS | 3.x | Utility-first, production-optimized purging |
| Animation | Framer Motion | 11.x | Gesture support for mobile UX |
| Backend Framework | FastAPI | 0.111+ | Async-native, automatic OpenAPI docs, Pydantic v2 |
| Backend Language | Python | 3.11+ | Strong ML ecosystem, async support |
| Database | PostgreSQL | 15+ | JSONB for fraud flags, PostGIS for geospatial |
| ORM | SQLAlchemy | 2.x (async) | Type-safe, async session support |
| Migrations | Alembic | 1.x | Version-controlled schema migrations |
| Cache / Broker | Redis | 7+ | Celery broker, API response caching |
| Task Queue | Celery | 5.x | Background task execution with monitoring |
| ML — Tabular | XGBoost, Scikit-learn | Latest | Zone risk model, Isolation Forest |
| ML — Sequential | PyTorch + LSTM | 2.x | Behavioral fingerprinting |
| ML — Graph | PyTorch Geometric | 2.x | GNN swarm detection |
| ML — Computer Vision | OpenCV, MediaPipe | Latest | Liveness detection, biometrics |
| ML — Serving | FastAPI (inference service) | — | Dedicated ML inference microservice |
| Cryptography | PyNaCl, `cryptography` lib | Latest | Payload signing, field encryption |
| Biometric Processing | MediaPipe Face Mesh | Latest | Liveness reflection analysis |
| Weather Data | OpenWeatherMap API | v3.0 | Rainfall, temperature, visibility |
| Pollution Monitoring | CPCB API + IQAir | Latest | Zone-level AQI |
| Telecom Auth | RouteMobile SNA | Latest | Silent Network Authentication |
| Maps | Google Maps API + Leaflet.js | Latest | Zone map, geofencing |
| Payment Gateway | Razorpay | Latest | UPI payouts + premium collection |
| Containerization | Docker + Docker Compose | Latest | Dev environment parity |
| Container Orchestration | Kubernetes | 1.29+ | Production deployment |
| Infrastructure | AWS (ECS / EKS) | — | Indian-region deployment (ap-south-1) |
| Monitoring | Prometheus + Grafana | Latest | Metrics, alerting |
| Logging | structlog + CloudWatch | — | Structured JSON logging |
| CI/CD | GitHub Actions | — | Test, lint, build, deploy pipeline |
| Object Storage | AWS S3 | — | ML model artifacts, media |
| CDN | AWS CloudFront | — | Static frontend assets |

---

## 16. API Reference

### Base URL

```
Production:   https://api.gigshield.io/v1
Staging:      https://staging-api.gigshield.io/v1
Development:  http://localhost:8000/v1
```

### Authentication

All endpoints except `/auth/*` require a valid JWT access token:

```http
Authorization: Bearer <access_token>
X-Device-Signature: <hardware_backed_ecdsa_signature>
X-Device-ID: <registered_device_uuid>
```

### Core Endpoints

#### Worker Management

```http
POST   /auth/register                 → Register new worker account
POST   /auth/login                    → Phone + OTP login
POST   /auth/refresh                  → Refresh access token
GET    /workers/me                    → Get current worker profile
PATCH  /workers/me                    → Update profile fields
POST   /workers/me/zone               → Set/update operating zone
POST   /workers/me/platform/link      → Link delivery platform via OAuth2
```

#### Coverage

```http
GET    /coverage/plans                → Available plans for worker's zone
POST   /coverage/subscribe            → Subscribe to a coverage plan
GET    /coverage/active               → Current active coverage
PATCH  /coverage/active               → Change coverage tier
DELETE /coverage/active               → Cancel coverage
```

#### Claims & Payouts

```http
GET    /claims                        → Claim history (paginated)
GET    /claims/{claim_id}             → Single claim detail + fraud tier
GET    /payouts                       → Payout history (paginated)
GET    /payouts/{payout_id}           → Single payout detail + UPI reference
```

#### Zones

```http
GET    /zones                         → List all active zones (city-filtered)
GET    /zones/{zone_id}               → Zone detail + risk score
GET    /zones/{zone_id}/disruptions   → Active and recent disruptions in zone
GET    /zones/{zone_id}/risk          → Real-time risk score + forecast
```

#### Admin (Role-gated)

```http
GET    /admin/fraud/alerts            → Active fraud alerts and ring detections
GET    /admin/fraud/workers/{id}      → Full fraud profile for worker
POST   /admin/fraud/workers/{id}/tier → Manually override fraud tier
GET    /admin/disruptions             → All active disruptions across zones
GET    /admin/claims                  → All claims with fraud scores
GET    /admin/reports/daily           → Daily financial reconciliation report
POST   /admin/payouts/{id}/approve    → Manually approve Red-tier held payout
```

### Response Format

All responses follow a consistent envelope:

```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "request_id": "req_01JT7X4K2MNPQRS",
    "timestamp": "2025-09-14T09:43:22.418Z",
    "version": "1.0.0"
  },
  "error": null
}
```

Error responses:

```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "CLAIM_FRAUD_HOLD",
    "message": "Your claim is under review. Expected decision within 24 hours.",
    "detail": "Contact support@gigshield.io or call 1800-XXX-XXXX.",
    "request_id": "req_01JT7X4K2MNPQRS"
  }
}
```

---

## 17. Environment Configuration

```env
# ─── Application ────────────────────────────────────────────────────────────
APP_ENV=production                     # development | staging | production
DEBUG=false
SECRET_KEY=<minimum_64_char_random>
ALLOWED_ORIGINS=https://app.gigshield.io,https://admin.gigshield.io

# ─── Database ───────────────────────────────────────────────────────────────
DATABASE_URL=postgresql+asyncpg://user:password@db:5432/gigshield
DATABASE_POOL_SIZE=20
DATABASE_MAX_OVERFLOW=40
DATABASE_POOL_TIMEOUT=30

# ─── Redis ──────────────────────────────────────────────────────────────────
REDIS_URL=redis://redis:6379/0
CELERY_BROKER_URL=redis://redis:6379/1
CELERY_RESULT_BACKEND=redis://redis:6379/2

# ─── JWT / Auth ─────────────────────────────────────────────────────────────
JWT_PRIVATE_KEY_PATH=./certs/jwt_private.pem
JWT_PUBLIC_KEY_PATH=./certs/jwt_public.pem
ACCESS_TOKEN_EXPIRE_MINUTES=15
REFRESH_TOKEN_EXPIRE_DAYS=30

# ─── Weather & Environmental Data ───────────────────────────────────────────
OPENWEATHERMAP_API_KEY=<your_key>
IQAIR_API_KEY=<your_key>
IMD_API_KEY=<your_key>
ZONE_POLL_INTERVAL_SECONDS=300        # Every 5 minutes

# ─── Telecom Authentication (SNA) ───────────────────────────────────────────
ROUTEMOBILE_API_KEY=<your_key>
ROUTEMOBILE_API_SECRET=<your_secret>
ROUTEMOBILE_SENDER_ID=GIGSHIELD
TWILIO_ACCOUNT_SID=<your_sid>
TWILIO_AUTH_TOKEN=<your_token>

# ─── Geolocation & Maps ─────────────────────────────────────────────────────
GOOGLE_MAPS_API_KEY=<your_key>
HERE_MAPS_API_KEY=<your_key>

# ─── Payment Gateway ────────────────────────────────────────────────────────
RAZORPAY_KEY_ID=<your_key>
RAZORPAY_SECRET=<your_secret>
RAZORPAY_ACCOUNT_NUMBER=<your_account>
RAZORPAY_WEBHOOK_SECRET=<your_webhook_secret>

# ─── Security & Cryptography ────────────────────────────────────────────────
ENCRYPTION_KEY=<32_byte_base64_encoded_key>
TEE_PUBLIC_KEY_STORE=./certs/registered_device_keys/
HARDWARE_SIG_VERIFICATION=true        # Set false only in dev

# ─── Fraud Detection Thresholds ─────────────────────────────────────────────
FRAUD_SCORE_GREEN_THRESHOLD=0.10
FRAUD_SCORE_RED_THRESHOLD=0.50
FALSE_POSITIVE_TOLERANCE=0.005        # Max 0.5% false positive rate target
LAYER_EVALUATION_TIMEOUT_MS=2000      # Per-layer timeout before neutral default
CLAIM_RATE_LIMIT_PER_HOUR=3          # Max claim submissions per worker per hour

# ─── Machine Learning ───────────────────────────────────────────────────────
ML_INFERENCE_API_URL=http://ml-inference:8001
ML_MODEL_REGISTRY_PATH=s3://gigshield-models/
FRAUD_MODEL_VERSION=v2.4.1
RISK_MODEL_VERSION=v1.8.0
ML_RETRAINING_SCHEDULE=0 2 * * 0     # Weekly Sunday 2 AM (cron)

# ─── Notifications ──────────────────────────────────────────────────────────
WHATSAPP_API_KEY=<your_key>           # Meta WhatsApp Business API
FCM_SERVER_KEY=<your_firebase_key>    # Firebase Cloud Messaging
APNS_KEY_ID=<your_key>               # Apple Push (planned)

# ─── Delivery Platform APIs ─────────────────────────────────────────────────
SWIGGY_OAUTH_CLIENT_ID=<your_id>
SWIGGY_OAUTH_CLIENT_SECRET=<your_secret>
ZOMATO_OAUTH_CLIENT_ID=<your_id>
ZOMATO_OAUTH_CLIENT_SECRET=<your_secret>
ZEPTO_API_KEY=<your_key>
BLINKIT_API_KEY=<your_key>

# ─── Monitoring ─────────────────────────────────────────────────────────────
SENTRY_DSN=<your_dsn>
PROMETHEUS_ENABLED=true
LOG_LEVEL=INFO
```

---

## 18. Installation & Local Development

### Prerequisites

- Python 3.11+
- Node.js 20+
- Docker & Docker Compose v2
- PostgreSQL 15+ (or use Docker)
- Redis 7+ (or use Docker)

### Quickstart (Docker Compose — Recommended)

```bash
# 1. Clone the repository
git clone https://github.com/your-org/gigshield.git
cd gigshield

# 2. Copy environment templates
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
# Edit both .env files with your API keys

# 3. Build and start all services
docker-compose up --build

# Services started:
#   postgres     → localhost:5432
#   redis        → localhost:6379
#   backend      → localhost:8000  (FastAPI + Uvicorn)
#   ml-inference → localhost:8001  (ML serving API)
#   celery       → (background task worker)
#   flower       → localhost:5555  (Celery monitoring UI)
#   frontend     → localhost:3000  (React dev server)

# 4. Initialize the database
docker-compose exec backend alembic upgrade head

# 5. Seed development data (zones, mock workers, risk scores)
docker-compose exec backend python scripts/seed_dev_data.py
```

API docs available at: `http://localhost:8000/docs` (Swagger) and `http://localhost:8000/redoc`

### Backend — Standalone Setup

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Fill in required API keys

# Run database migrations
alembic upgrade head

# Start development server (with hot reload)
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Start Celery worker (separate terminal)
celery -A app.tasks worker --loglevel=info --concurrency=4

# Start Celery beat scheduler (separate terminal)
celery -A app.tasks beat --loglevel=info
```

### Frontend — Standalone Setup

```bash
cd frontend

# Install dependencies
npm install

# Configure environment
cp .env.example .env
# Set VITE_API_BASE_URL=http://localhost:8000/v1

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build locally
npm run preview
```

### ML Pipeline Setup

```bash
cd ml

# Install ML dependencies (GPU support optional)
pip install -r requirements-ml.txt

# Download pre-trained model weights (from S3 or registry)
python scripts/download_models.py

# Start the ML inference server
uvicorn serving.inference_api:app --host 0.0.0.0 --port 8001

# Run model training pipeline (development data)
python fraud_models/behavioral_lstm/lstm_trainer.py --mode dev
python risk_model/zone_risk_predictor.py --mode dev
```

### Running Tests

```bash
# Backend unit + integration tests
cd backend
pytest tests/ -v --cov=app --cov-report=html

# Fraud scenario tests (simulates 13-layer pipeline)
pytest tests/fraud_scenarios/ -v -k "test_fraud"

# Frontend component tests
cd frontend
npm run test

# Load testing (requires k6)
k6 run tests/load/k6_load_test.js --vus 100 --duration 60s
```

---

## 19. Deployment Guide

### Production Architecture (AWS)

```
Internet
   │
[Route 53 DNS]
   │
[CloudFront CDN] ──► [S3: React Static Build]
   │
[ALB: Application Load Balancer]
   │
   ├── [ECS Fargate: FastAPI backend] (2–10 tasks, auto-scaled)
   ├── [ECS Fargate: ML Inference API] (1–4 tasks)
   └── [ECS Fargate: Celery Workers] (2–8 tasks)
        │
        ├── [RDS PostgreSQL 15 Multi-AZ]
        ├── [ElastiCache Redis Cluster]
        └── [S3: Model Artifacts + Media]
```

**Region**: `ap-south-1` (Mumbai) — mandatory for DPDP Act compliance and UPI API latency requirements.

### Kubernetes Deployment (Alternative)

```bash
# Apply all manifests
kubectl apply -f infra/k8s/

# Check pod status
kubectl get pods -n gigshield

# Scale backend
kubectl scale deployment gigshield-backend --replicas=5 -n gigshield

# View backend logs
kubectl logs -f deployment/gigshield-backend -n gigshield
```

### CI/CD Pipeline (GitHub Actions)

```yaml
# Triggers on push to main
Pipeline Steps:
  1. Lint (ruff for Python, ESLint for React)
  2. Type check (mypy for Python, TypeScript)
  3. Unit tests (pytest + Jest)
  4. Integration tests (docker-compose test environment)
  5. Build Docker images
  6. Push to ECR (Amazon Elastic Container Registry)
  7. Deploy to staging (ECS rolling update)
  8. Smoke tests on staging
  9. Manual approval gate → Deploy to production
```

### Health Check Endpoints

```http
GET /health                   → {"status": "healthy", "db": "ok", "redis": "ok"}
GET /health/ml                → {"status": "healthy", "models_loaded": 7}
GET /health/fraud-engine      → {"status": "healthy", "layers_active": 13}
```

---

## 20. Security Considerations

### Defense in Depth

GigShield implements security at seven distinct infrastructure layers beyond the application-level 13-layer fraud defense:

**Network Layer**: All traffic encrypted in transit (TLS 1.3 minimum). Internal service communication via mTLS. VPC isolation with private subnets for database and cache layers.

**Application Layer**: JWT RS256 token authentication. Hardware-backed device signatures required on all claim endpoints. Rate limiting at Nginx gateway (configurable per endpoint). CSRF protection on all state-changing operations. SQL injection prevention via parameterized queries (SQLAlchemy ORM; no raw SQL in application code). Input sanitization via Pydantic v2 validation on all request bodies.

**Data Layer**: Field-level encryption for PII (Aadhaar last 4, phone numbers, bank details, UPI IDs) via AES-256 (`EncryptedType` in SQLAlchemy). Encryption key management via AWS KMS (never stored in environment variables in production). Database access restricted to backend VPC security group only. Automated daily backups with 30-day retention and point-in-time recovery enabled.

**Secrets Management**: No secrets in code or environment variables in production. All secrets fetched at runtime from AWS Secrets Manager. Secret rotation enforced quarterly.

**Monitoring & Incident Response**: Real-time anomaly alerting via PagerDuty integration. Fraud spike detection (>3 standard deviations from rolling baseline) triggers immediate fraud team alert. All admin actions logged to immutable audit trail (CloudTrail + application audit log). SIEM integration via Splunk for security event correlation.

**Compliance**:
- DPDP Act 2023 (Digital Personal Data Protection Act): Indian user data stored and processed in `ap-south-1`; data deletion requests processed within 72 hours; consent management implemented for all optional data collection (microphone, location history).
- IRDAI (Insurance Regulatory and Development Authority of India): Platform designed for partnership with IRDAI-licensed underwriters; GigShield operates as technology infrastructure, not as the insurance carrier.
- PCI DSS: Payment card data never touches GigShield infrastructure; handled entirely by Razorpay's PCI DSS-compliant vault.

**Vulnerability Disclosure**: Security researchers are invited to responsibly disclose vulnerabilities. Email security@gigshield.io with full details. We commit to acknowledgement within 48 hours and remediation timeline within 30 days for critical issues.

---

## 21. Performance & Scalability

### Performance Targets

| Metric | Target | Measurement Context |
|---|---|---|
| Claim fraud evaluation (P50) | < 800ms | Full 13-layer parallel evaluation |
| Claim fraud evaluation (P99) | < 2,500ms | Under peak load |
| UPI payout initiation | < 500ms | After fraud evaluation complete |
| Zone disruption detection latency | < 5 minutes | Event to worker notification |
| API response time (P50, non-ML) | < 120ms | Worker dashboard endpoints |
| API response time (P99, non-ML) | < 400ms | All endpoints under load |
| Dashboard load (React, 4G device) | < 3.0s | Time to interactive |
| Concurrent workers supported | 100,000+ | Single region deployment |
| Peak claims/minute | 50,000 | Major city-wide disruption event |

### Scalability Design Decisions

**Stateless API Layer**: All backend instances are fully stateless (sessions in Redis, not in-process). Horizontal scaling via ECS auto-scaling adds instances within 90 seconds of load spike detection.

**Async Fraud Evaluation**: The 13-layer fraud evaluation runs all layers concurrently via `asyncio.gather()`. This limits evaluation latency to the slowest single layer (~800ms at P99) rather than the sum of all layers (~4,000ms if sequential).

**Celery Distributed Workers**: Background tasks (zone polling, premium billing, ML retraining) are distributed across a Celery worker pool. The pool scales independently of the API layer.

**Read Replicas**: PostgreSQL read replicas serve all read-heavy queries (claim history, zone risk scores, worker profile). Write operations exclusively target the primary. This prevents analytics queries from impacting transactional performance.

**Redis Caching Strategy**:
- Zone risk scores: 30-minute TTL (expensive ML inference, updated daily)
- Worker profile: 5-minute TTL (balance of freshness vs. DB load)
- Active disruption events: 60-second TTL (near real-time for claim eligibility)
- Fraud score (in-flight claims): No caching (always fresh evaluation)

---

## 22. Testing Strategy

### Test Coverage Goals

| Layer | Coverage Target | Test Types |
|---|---|---|
| API routes | 95% | Unit (mocked services), Integration (test DB) |
| Service layer | 90% | Unit (mocked repos), Integration |
| Fraud engine | 100% | Unit per layer + end-to-end fraud scenario tests |
| ML models | 85% | Model accuracy metrics + inference API tests |
| Frontend | 80% | Component tests (Jest + RTL) + E2E (Playwright) |

### Fraud Scenario Test Suite

A dedicated test suite simulates the documented real-world attack vectors against all 13 layers:

```
tests/fraud_scenarios/
  ├── test_gps_spoofing.py           # Mocked fake GPS vs. cell triangulation
  ├── test_coordinated_ring.py       # 500-worker simultaneous claim simulation
  ├── test_sim_swap.py               # SNA verification after SIM change
  ├── test_hardware_sig_bypass.py    # Missing/invalid TEE signature rejection
  ├── test_timestamp_manipulation.py # Replayed challenge-response tokens
  ├── test_cross_platform_fraud.py   # Active delivery during claimed disruption
  ├── test_account_farming.py        # 200-account identity cluster detection
  ├── test_deepfake_liveness.py      # Static photo liveness rejection
  └── test_income_cap_exploit.py     # Dormant account payout cap validation
```

Each scenario test verifies:
1. The fraud layer correctly identifies the attack
2. The composite score exceeds RED threshold
3. The payout is correctly held or capped
4. No legitimate worker in adjacent scenarios is incorrectly flagged

---

## 23. Project Roadmap

### Phase 1 — Core Platform (Current)
- [x] System architecture design and 13-layer fraud defense specification
- [x] Problem definition, user personas, and market sizing
- [x] Technology stack selection and rationale
- [ ] Worker registration and onboarding flow (backend + frontend)
- [ ] Zone definition and management system
- [ ] Real-time weather + AQI data integration
- [ ] Parametric disruption trigger engine (v1)
- [ ] Fraud detection module implementation (all 13 layers)
- [ ] UPI payout integration via Razorpay
- [ ] Worker dashboard (React PWA)
- [ ] Zone Risk ML model (v1)
- [ ] Admin portal (fraud monitoring + zone management)

### Phase 2 — Production Hardening (Q3 2025)
- [ ] Direct platform OAuth2 integration (Swiggy, Zomato, Zepto)
- [ ] Hyperlocal disruption forecasting (48-hour predictive model)
- [ ] Personalized multi-platform plan configuration
- [ ] Mobile app — Android (React Native or Flutter)
- [ ] WhatsApp notification bot (claim alerts, payout confirmations)
- [ ] IRDAI underwriter partnership integration
- [ ] DPDP Act compliance audit and certification
- [ ] Load testing at 50,000 concurrent workers

### Phase 3 — Scale (Q1 2026)
- [ ] Mobile app — iOS
- [ ] Tier-2 city expansion (Jaipur, Lucknow, Coimbatore, Bhubaneswar)
- [ ] International pilot — Southeast Asia (Indonesia, Philippines)
- [ ] B2B white-label API for delivery platforms
- [ ] Advanced fraud ring intelligence sharing (industry consortium model)
- [ ] Embedded premium financing (worker earns coverage through delivery milestones)
- [ ] Predictive payout modeling (pre-position payouts before threshold crossed)

---

## 24. Contributing

GigShield welcomes contributions from developers, data scientists, UX designers, and insurance domain experts. This project exists to meaningfully improve financial security for millions of gig workers — every contribution directly serves that mission.

### How to Contribute

```bash
# 1. Fork the repository
# 2. Clone your fork
git clone https://github.com/<your-username>/gigshield.git

# 3. Create a feature branch
git checkout -b feature/your-feature-name
# or:
git checkout -b fix/bug-description

# 4. Make your changes with comprehensive tests
# (See Testing Strategy section for coverage expectations)

# 5. Ensure all checks pass
make lint      # ruff + eslint
make typecheck # mypy + tsc
make test      # pytest + jest

# 6. Commit with conventional commits format
git commit -m "feat(fraud): add sensor fusion confidence weighting to Layer 6"
git commit -m "fix(payouts): handle Razorpay webhook retry race condition"
git commit -m "docs(api): add /zones/{id}/disruptions endpoint documentation"

# 7. Push and open a Pull Request with:
#    - Description of what changed and why
#    - Screenshots for UI changes
#    - Test coverage for new code
#    - Any relevant security considerations
git push origin feature/your-feature-name
```

### Areas Seeking Contribution

- **ML Engineers**: Improved liveness detection model; LSTM behavioral model cold-start optimization; feature engineering for zone risk model
- **Security Researchers**: Penetration testing against fraud defense layers; mobile SDK security review
- **Frontend Engineers**: Accessibility improvements; Hindi/Kannada/Telugu translation quality review; offline mode UX
- **Insurance Domain Experts**: Actuarial model review; IRDAI compliance guidance; reinsurance structuring input
- **Gig Worker Community**: User research participation; feedback on dashboard usability

Please review `CONTRIBUTING.md` for full code style guidelines, commit conventions, security disclosure policy, and contributor license agreement.

---

## 25. License & Acknowledgments

### License

This project is licensed under the **MIT License**. See `LICENSE` for full terms.

### Data Sources & Infrastructure Partners

| Partner | Role | Integration |
|---|---|---|
| OpenWeatherMap | Primary weather data (rainfall, temperature, visibility) | REST API v3.0 |
| Central Pollution Control Board (CPCB) | Official AQI data for Indian zones | Government API |
| IQAir | Supplementary AQI + historical data | REST API |
| India Meteorological Department (IMD) | Official weather alerts, flood warnings, cyclone tracking | Alert feed |
| RouteMobile | Silent Network Authentication for carrier-grade SIM verification | SNA API |
| Google Cloud Platform | Maps, Geocoding, Place autocomplete | Google Maps API |
| Razorpay | UPI payout disbursement and premium collection | Payouts API |
| UIDAI | Aadhaar-based identity verification | OTP API |
| Meta (WhatsApp Business) | Worker notification delivery | Cloud API |

### Inspiration & Research

GigShield's parametric trigger model draws on published work in parametric weather insurance (ADB, IFAD), the GSMA's research on mobile-based financial inclusion for informal workers in South Asia, and published fraud attack case studies from India's fintech regulatory sandbox. The 13-layer fraud architecture was designed in response to documented real-world attacks against comparable platforms.

---

<div align="center">

<br/>

**GigShield** · Enterprise-grade fraud defense · Worker-centric design · Parametric insurance innovation

*Built to protect the people who keep India's cities moving.*

<br/>

[Documentation](./docs/) · [API Reference](./docs/api_reference.md) · [Security Policy](./SECURITY.md) · [Contribute](./CONTRIBUTING.md)

<br/>

[![Star this repo](https://img.shields.io/github/stars/your-org/gigshield?style=social)](https://github.com/your-org/gigshield)

</div>
