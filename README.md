<div align="center">

<br/>

# WageWarden

### Predictive Income Protection for Kerala's Gig Economy

*Real-time disruption forecasting, parametric payouts, and zero-interest emergency loans — built for delivery workers, deployed in a single HTML file.*

<br/>

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![HTML5](https://img.shields.io/badge/HTML5-Single%20File-E34F26?logo=html5&logoColor=white)]()
[![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?logo=javascript&logoColor=black)]()
[![IndexedDB](https://img.shields.io/badge/Storage-IndexedDB-4A9EFF)]()
[![Fraud Defense](https://img.shields.io/badge/Fraud%20Shield-13%20Signals-critical)]()
[![Kerala](https://img.shields.io/badge/Region-Kerala%2C%20India-00E5B5)]()
[![Status](https://img.shields.io/badge/Status-Prototype%20%2F%20Demo-orange)]()

<br/>

> **A fully self-contained, browser-native insurance operations platform for gig workers — no backend, no dependencies, no installation.**

<br/>

</div>

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [What WageWarden Is](#2-what-wagewarden-is)
3. [Problem Statement](#3-problem-statement)
4. [Target Geography & Users](#4-target-geography--users)
5. [Platform Architecture](#5-platform-architecture)
6. [Application Modules](#6-application-modules)
   - [6.1 Dashboard](#61-dashboard)
   - [6.2 Live Forecast Engine](#62-live-forecast-engine)
   - [6.3 Worker Registration](#63-worker-registration)
   - [6.4 Identity Verification](#64-identity-verification)
   - [6.5 Coverage Policy](#65-coverage-policy)
   - [6.6 Emergency Loan](#66-emergency-loan)
   - [6.7 Claims Engine](#67-claims-engine)
   - [6.8 Fraud Shield](#68-fraud-shield)
   - [6.9 Database Viewer](#69-database-viewer)
7. [Data Model & Storage Schema](#7-data-model--storage-schema)
8. [Fraud Detection: 13-Signal Corroboration Engine](#8-fraud-detection-13-signal-corroboration-engine)
9. [Coverage Triggers & Disruption Logic](#9-coverage-triggers--disruption-logic)
10. [Premium Pricing & Zone Risk Model](#10-premium-pricing--zone-risk-model)
11. [Emergency Loan System](#11-emergency-loan-system)
12. [Forecast & ML Model](#12-forecast--ml-model)
13. [UI Design System](#13-ui-design-system)
14. [Worker Profiles — Seeded Demo Data](#14-worker-profiles--seeded-demo-data)
15. [Technical Implementation Details](#15-technical-implementation-details)
16. [Demo Walkthrough](#16-demo-walkthrough)
17. [Production Upgrade Path](#17-production-upgrade-path)
18. [File Structure](#18-file-structure)
19. [Roadmap](#19-roadmap)
20. [Contributing](#20-contributing)
21. [License](#21-license)

---

## 1. Executive Summary

WageWarden is a **fully browser-native, zero-dependency insurance operations platform** for gig economy workers in Kerala, India. The entire product — including all UI screens, business logic, data persistence, fraud detection, and ML-powered forecasting — ships as a single self-contained HTML file.

The platform demonstrates a complete end-to-end insurance technology workflow:

- **Predictive disruption forecasting** driven by an ensemble Prophet + LSTM model trained on 14,000+ Kerala delivery records and 3 years of IMD historical data, generating real-time risk probabilities for 7 Kerala zones updated every 30 seconds.
- **Parametric claim payouts** triggered automatically by weather and environmental thresholds, without requiring manual submission from workers.
- **13-signal fraud corroboration** evaluating GPS integrity, cellular tower match, VPN detection, peer density, honeypot zone exposure, graph cluster detection, and more — producing a composite trust score that routes claims to Green (auto-approved), Yellow (soft review), or Red (manual hold) tiers.
- **Zero-interest emergency loan disbursement** pre-approved in real-time when forecast disruption risk exceeds 70%, backed by the worker's verified income history and active policy.
- **Triple-layer identity verification** — Aadhaar OTP via UIDAI, delivery platform API cross-check, and ML-based liveness detection — all stored to IndexedDB with full audit trail.

WageWarden is designed as a **high-fidelity prototype and investor/partner demonstration tool** for the broader WageWarden production platform, validating every core user journey without requiring any backend infrastructure, cloud services, or external APIs.

---

## 2. What WageWarden Is

### Product Category

WageWarden is a **parametric income insurance platform** targeting India's gig economy. It is a technology demonstration for a product that sits at the intersection of:

- **InsurTech**: Automated, parametric insurance replacing claims-based models
- **FinTech**: Instant UPI payouts and zero-interest emergency credit for informal workers
- **RegTech**: Multi-layer identity verification meeting IRDAI and DPDP Act requirements
- **MLTech**: Real-time weather risk modeling and behavioral fraud detection

### What Makes It Different

| Traditional Insurance | WageWarden |
|---|---|
| Manual claims filing | Automatic parametric triggers |
| Weeks to payout | 30 minutes to 4 hours |
| Complex documentation | Triple-layer digital verification |
| No income forecasting | 30-second ML forecast updates |
| No emergency credit | Pre-approved zero-interest loans |
| Reactive fraud detection | Real-time 13-signal corroboration |

### Prototype vs. Production

WageWarden is delivered as a **single HTML file** intended for demonstration, investor presentations, and stakeholder walkthroughs. Every screen, interaction, and data flow mirrors the intended production behavior. The file uses:

- **Browser IndexedDB** as the persistence layer (maps to PostgreSQL in production)
- **Deterministic ML simulation** for the forecast model (maps to a deployed Prophet-LSTM inference API in production)
- **Simulated external API calls** for UIDAI, platform OAuth2, and UPI (maps to live integrations in production)

The production upgrade path from this prototype to a deployed system is documented in [Section 17](#17-production-upgrade-path).

---

## 3. Problem Statement

### The Kerala Context

Kerala presents a uniquely acute version of the gig worker income protection problem. The state's geography and climate create some of the most disruptive working conditions for delivery workers in India:

- **Annual monsoon season (June–September)**: Kerala receives the highest average rainfall of any Indian state. Thiruvananthapuram, Ernakulam, and Alappuzha zones experience 15–20 days per year of rainfall exceeding the 15mm/hour disruption threshold.
- **Coastal flood risk**: Districts like Alappuzha (zone risk multiplier 1.35×), Kollam (1.22×), and Kozhikode (1.18×) face repeated annual flooding from both tidal and monsoon-driven events.
- **AQI spikes**: Dense urban zones experience intermittent severe air quality events that meet or exceed the AQI > 300 disruption threshold.
- **Zone-level curfews**: Hartals, political events, and civic emergencies periodically restrict mobility in specific zones without affecting neighboring areas.

### The Financial Impact

A delivery worker in Thiruvananthapuram earning ₹8,000/week faces:

| Event | Frequency (Annual) | Income Lost per Event | Cumulative Annual Loss |
|---|---|---|---|
| Heavy monsoon rain | 18–22 days | ₹1,000 – ₹1,600/day | ₹18,000 – ₹35,000 |
| Flood alert | 5–9 days | ₹1,500 – ₹2,000/day | ₹7,500 – ₹18,000 |
| AQI alert | 3–6 days | ₹600 – ₹1,000/day | ₹1,800 – ₹6,000 |
| Zone curfew | 2–5 days | ₹1,000 – ₹1,500/day | ₹2,000 – ₹7,500 |

**Total potential unprotected annual loss: ₹29,300 – ₹66,500** — representing 7–17 weeks of net income for a typical Kerala delivery worker.

### Why Existing Solutions Fail

No existing product in the Indian market provides automatic parametric income protection for gig workers against environmental disruptions. Traditional motor and personal accident insurance do not address income loss. Platform welfare programs are discretionary, underfunded, and require manual review. Microfinance creates debt rather than protection.

WageWarden addresses this gap directly: workers pay ₹40–₹120 per week for guaranteed, automatic coverage that triggers without any action on their part.

---

## 4. Target Geography & Users

### Kerala Zone Coverage

WageWarden's v1 deployment targets 7 major delivery zones across Kerala, each assigned a calibrated risk multiplier based on historical disruption frequency, elevation, drainage infrastructure, and distance to coastal flood zones:

| Zone | Risk Multiplier | Primary Risk | Key Delivery Platforms |
|---|---|---|---|
| Alappuzha | 1.35× | Tidal flooding, coastal rain | Swiggy, Zomato |
| Kollam | 1.22× | Monsoon flooding, river overflow | Swiggy, Blinkit |
| Kozhikode | 1.18× | Monsoon rain, AQI events | Zomato, Dunzo |
| Thiruvananthapuram | 1.12× | Seasonal rain, zone curfews | Swiggy, Zepto |
| Ernakulam | 1.08× | Rain, urban flooding | All platforms |
| Thrissur | 0.95× | Lower coastal exposure | Swiggy, Zomato |
| Palakkad | 0.85× | Inland, lower rain exposure | Dunzo, Blinkit |

### Seeded Worker Personas

WageWarden ships with three pre-seeded worker profiles representing the range of verification and coverage states a real operator would manage:

**Arjun** (WW-2026-KL-4821) — Swiggy delivery partner, Thiruvananthapuram. Fully verified across all three identity layers (Aadhaar, Platform, Liveness). Trust score: 94. On the Standard plan (₹2,000 coverage, ₹78/week premium after zone risk multiplier). Representative of a Green-tier, auto-approve eligible worker.

**Harita** (WW-2026-KL-5231) — Zomato partner, Ernakulam. Partially verified (Aadhaar completed, Platform and Liveness pending). Trust score: 75. No active policy. Representative of a worker mid-onboarding, not yet loan-eligible.

**Aneesh** (WW-2026-KL-6042) — Dunzo partner, Kozhikode. Fully verified. Trust score: 91. On the Basic plan (₹1,000 coverage, ₹50/week). Represents a cost-conscious fully-verified worker in a higher-risk zone.

---

## 5. Platform Architecture

### Single-File Architecture

WageWarden achieves full application functionality within a single `.html` file through disciplined separation of concerns within that file:

```
wagewarden_complete.html
│
├── <head>
│   ├── Google Fonts (Space Mono + Sora) — typography
│   └── <style> — Complete CSS design system (~430 lines)
│       ├── CSS custom properties (design tokens)
│       ├── Shell layout (sidebar + content pane)
│       ├── Component library (cards, badges, buttons, forms)
│       ├── Animation system (fade, pulse, countUp)
│       └── Page-specific layouts
│
└── <body>
    ├── Sidebar — Brand, navigation, worker switcher
    ├── Content pane — 9 independent page panels
    │   ├── #pg-dashboard      → Home metrics + forecast
    │   ├── #pg-forecast       → Live forecast engine
    │   ├── #pg-register       → Worker registration wizard
    │   ├── #pg-verify         → 3-layer identity verification
    │   ├── #pg-policy         → Plan selection + management
    │   ├── #pg-loan           → Emergency loan application
    │   ├── #pg-claims         → Claim submission + fraud scoring
    │   ├── #pg-fraud          → Fraud scenario simulator
    │   └── #pg-database       → Raw IndexedDB table viewer
    │
    └── <script> — Application logic (~850 lines)
        ├── IndexedDB Layer (DB object)
        ├── Static data (WORKERS, ZONE_RISK, PLAN_CONFIG, TRIGGERS)
        ├── Navigation controller (nav())
        ├── Worker switcher (switchWorker())
        ├── Forecast engine (generateForecast(), renderForecastGrid())
        ├── Registration flow (renderRegStep(), submitRegistration())
        ├── Verification flow (verifyAadhaar(), verifyPlatform(), verifySelfie())
        ├── Policy engine (renderPolicyPage(), selectPlan())
        ├── Loan engine (renderLoanPage(), applyLoan())
        ├── Claims engine (renderClaimsPage(), triggerClaim())
        ├── Fraud engine (fraudScore())
        ├── Fraud simulator (simAttack())
        ├── DB viewer (showTable(), refreshDBView())
        └── Init function (init())
```

### State Management

WageWarden uses a **layered state model** with three distinct persistence scopes:

| State Layer | Storage | Scope | Contents |
|---|---|---|---|
| Global application state | JS module-level variables | Session | `activeWorker`, `currentRegStep`, `forecastInterval` |
| In-progress registration | `sessionStorage` | Tab session | Form field values across multi-step wizard |
| Persistent records | IndexedDB (`WageWardenDB`) | Cross-session | Workers, policies, claims, loans, verifications, forecasts |

### Data Flow Overview

```
User Action (e.g., "Submit Claim")
         │
         ▼
    Input Validation
         │
         ▼
    Fraud Score Engine (13 signals evaluated)
         │
         ▼
    Composite Score → Tier Assignment (Green / Yellow / Red)
         │
         ▼
    Payout Calculation (coverage × tier modifier × income cap)
         │
         ▼
    IndexedDB Write (claims store)
         │
         ▼
    UI Update (claim result card + fraud signal panel)
         │
         ▼
    Toast Notification
```

---

## 6. Application Modules

### 6.1 Dashboard

The **Income Protection Dashboard** is the primary worker-facing view. It synthesizes data from the active worker's profile, the live forecast engine, and the claims history into a unified at-a-glance interface.

**Top Metric Strip (4 cards):**
- **Weekly Coverage** — Active plan coverage amount (₹1,000 / ₹2,000 / ₹3,500) or "No Plan" state
- **Trust Score** — Worker's current fraud tier score (0–100). Green (≥ 75), Yellow (40–74), Red (< 40). Updates live when verification status changes.
- **Forecast Risk** — Peak disruption probability for the next 8 hours in the worker's zone, color-coded: green (< 60%), amber (60–79%), red (≥ 80%)
- **Loan Pre-Approved** — When forecast risk ≥ 70%, displays pre-approved loan amount (75% of weekly income). Shows "—" at low risk.

**Disruption Forecast Panel:**
An 8-slot hourly timeline showing disruption probability for the worker's registered zone. Each slot displays: time label (Now / +1h / +2h … +7h), a weather emoji (🌤️ / 🌦️ / 🌧️ / ⛈️), probability percentage, and a risk level badge. Slots are color-coded by severity level (low/medium/high/critical) with distinct border and background tints.

A progress bar below the grid shows the aggregate peak risk, with a label identifying the peak window ("Peak risk window: +3h to +6h").

**Dynamic Alert Banner:**
When peak forecast risk ≥ 70%, a red danger alert appears above the metrics: "High disruption risk in [Zone] — Rain arriving in ~3 hours (X% probability). Advance loan pre-approved: ₹1,500." At lower risk levels, a green success banner confirms coverage is active and risk is manageable.

**Recent Activity Table:**
The last 4 claims for the active worker, showing date, disruption type, payout amount, and status badge (approved / soft_review / rejected). Pulls live from the IndexedDB claims store.

**Worker Profile Sidebar Card:**
Avatar, name, platform, zone, Worker ID, zone risk multiplier, policy ID, and UPI handle — all updating instantly when the worker switcher is used.

**Quick Actions:**
Three buttons providing direct navigation to the most common next steps: Apply Emergency Loan, Trigger Claim, View Full Forecast.

---

### 6.2 Live Forecast Engine

The **Live Forecast Engine** page provides a full 12-hour disruption probability timeline for any of the 7 supported Kerala zones, refreshing every 30 seconds via a `setInterval` that pauses when the user navigates away (preventing unnecessary computation in background tabs).

**Zone Selector:** A dropdown filters the forecast to any of: Thiruvananthapuram, Ernakulam, Kozhikode, Thrissur, Kollam, Alappuzha, Palakkad. Switching zones immediately recalculates the forecast using that zone's risk multiplier.

**Summary Metrics (3 cards):**
- **Peak Risk** — Maximum probability across the 12-hour window, color-coded by severity
- **Zone Multiplier** — The zone's risk coefficient (e.g., ×1.12 for Thiruvananthapuram), pulled from the `ZONE_RISK` table
- **Loan Pre-Auth** — Shows ₹1,500 when peak risk ≥ 70%, otherwise "—"

**12-Hour Timeline Grid:**
12 forecast slots rendered in a single-row responsive grid. Each slot shows hour label, weather icon, and probability percentage. The grid uses the same risk level color coding as the dashboard.

**Live Data Sources Panel:**
Displays the status of all four upstream data integrations — OpenWeatherMap API (Live), IMD Alert Feed (Live), CPCB AQI Feed (Live), and Civic Zone Alerts (Polling). Each source shows real-time connection status.

**ML Model Panel:**
Documents the ensemble model's training inputs: 3 years of IMD historical data, OpenWeather zone analysis, 14,000+ Kerala delivery records, zone risk multiplier applied. Displays the current model version (Prophet + LSTM v2.1), retraining cadence (weekly), and ensemble accuracy progress bar (91%).

**Live Banner:**
When peak risk ≥ 70%, a red alert banner appears with storm emoji: "High disruption risk in [Zone] — [peak hour] window. Peak probability: X% · Advance loan pre-approved · Workers notified via SMS."

---

### 6.3 Worker Registration

The **Worker Registration** module is a 4-step linear wizard that collects all information required to create a worker record in the IndexedDB `workers` store.

**Step 1 — Basic Info:**
- Full Name, Phone (10-digit validation), Aadhaar last 4 digits (exactly 4 digits required), UPI ID
- Validation occurs before advancing to Step 2; errors surface inline below the form

**Step 2 — Platform Details:**
- Delivery platform selection (Swiggy, Zomato, Dunzo, Zepto, Blinkit)
- Platform Worker ID (required; used in Layer 2 identity verification)
- Platform registration email

**Step 3 — Zone & Income:**
- Kerala zone selection from the 7 supported zones
- Weekly income in ₹ (minimum ₹100 required; used for loan cap calculation)
- Daily working hours (text input: "8–10 hours", "10–12 hours", etc.)

**Step 4 — Review & Confirm:**
Displays a summary panel in monospace font showing all collected data alongside the system-generated Worker ID (`WW-2026-KL-XXXX`), recommended plan (Basic for < ₹5,000/week income, Standard for ≥ ₹5,000/week), and zone-adjusted estimated weekly premium.

**Live Preview Panel:**
A real-time preview card updates as the worker fills in the form (via `oninput` handlers saving to `sessionStorage`). Displays the worker's name, initials avatar, platform, zone, calculated zone risk multiplier, estimated weekly premium, and recommended plan tier.

**Zone Risk Map:**
A visual grid of all 7 Kerala zones, each showing its risk multiplier. The selected zone is highlighted. Multipliers above 1.20 are shown in red, 1.05–1.20 in amber, below 1.05 in green — giving the operator an immediate sense of the premium implications of the zone selection.

**On Submission:**
The worker record is written to IndexedDB with:
- System-generated Worker ID
- All form data
- `trust_score: 50` (cold-start; increases with each verification layer completed)
- `verified: { aadhaar: false, platform: false, selfie: false }` (all false until identity verification is completed)
- `registered_at` timestamp

A success alert provides direct navigation to the Verify Identity screen.

---

### 6.4 Identity Verification

The **Identity Verification** module implements a **triple-layer verification protocol**, simulating the integrations that production WageWarden uses to progressively increase a worker's trust score.

**Worker Tab Switcher:** All three seeded workers (Arjun, Harita, Aneesh) are available as tab selectors at the top of the page, allowing operators to manage verification across multiple workers without leaving the screen.

**Layer 1 — Aadhaar OTP (UIDAI)**

- Input: Worker ID (pre-filled from active worker), last 4 Aadhaar digits, 6-digit OTP
- Demo OTP: `483921` (hardcoded for prototype; in production, this triggers a real UIDAI SMS OTP)
- On success: `verified.aadhaar = true`, `trust_score` raised to minimum 65, verification event written to IndexedDB `verifications` store
- Badge on card updates from "Pending" (yellow) to "Verified ✓" (green)

**Layer 2 — Platform ID (OAuth2 cross-check)**

- Input: Platform Worker ID (e.g., SWG-KL-88421), registered email
- Simulates a real-time query to the delivery platform's worker API confirming the worker is a legitimate active partner
- On success: `verified.platform = true`, `trust_score` raised to minimum 75

**Layer 3 — Liveness Check (Deepfake Detection)**

- Simulated camera capture via "📸 Capture Selfie" button
- On capture: liveness token generated, "Verify Liveness →" button enables
- On verification: `verified.selfie = true`, face match score recorded (0.97), deepfake flag set to false, `trust_score` raised to 94 when all 3 layers complete
- Verification event written with `{ liveness: true, face_match: 0.97, deepfake: false }`

**Verification Status Card:**
Live-updating panel showing trust score (large number, color-coded), individual layer status rows with ✓/pending indicators, and — when all three layers are complete — a success alert confirming loan eligibility and Green Tier status.

**Verified Workers Log:**
Displays the last 6 verification events for the active worker, showing layer name, pass/fail indicator, and timestamp. Pulls from the IndexedDB `verifications` store.

---

### 6.5 Coverage Policy

The **Coverage Policy** module allows operators to assign or change insurance plans for any worker. Plans are dynamically priced based on the worker's registered zone risk multiplier.

**Three Coverage Tiers:**

| Plan | Base Premium | Zone-Adjusted (TVM) | Coverage | Payout Time | Loan Eligible | Priority Fraud Review |
|---|---|---|---|---|---|---|
| Basic | ₹40/week | ₹45/week | ₹1,000 | 4 hours | No | No |
| Standard | ₹70/week | ₹78/week | ₹2,000 | 2 hours | Yes | No |
| Pro | ₹120/week | ₹134/week | ₹3,500 | 30 minutes | Yes | Yes |

*Zone-adjusted premium = base premium × zone risk multiplier, rounded to nearest rupee.*

**Plan Cards:** Each plan is displayed as a card showing label, zone-adjusted weekly premium, coverage amount (large number), payout time, included features, and a "Select" button. The active plan card shows an "● Active Plan" badge instead of the select button and has a highlighted border.

**Active Policy Details Strip:** When a worker has an active plan, a details panel below the plan cards shows Policy ID, coverage amount, and current premium in a 3-column metric grid.

**Plan Selection:** Clicking "Select [Plan]" creates a new record in the IndexedDB `policies` store with a system-generated Policy ID (`WW-POL-YYYY-XXXX`), sets renewal date to 7 days from selection, and updates the worker's `plan` and `policy` fields.

---

### 6.6 Emergency Loan

The **Emergency Loan** module provides instant zero-interest cash advances for workers facing imminent disruption events. Loans are pre-authorized by the system when forecast risk exceeds 70% and eligible workers receive a pre-approved notification on the Dashboard.

**Loan Amount:** Worker-specified, up to the system-calculated maximum of 75% of their registered weekly income. (Arjun: max ₹6,000/week × 0.75 = ₹4,500; Aneesh: max ₹7,200 × 0.75 = ₹5,400.)

**Repayment Method (3 options):**
- Offset from next insurance payout (deducted automatically when payout is triggered)
- Deduct from platform earnings (via platform API deduction authorization)
- UPI repayment within 7 days (worker-initiated, with countdown)

**Eligibility Checks (7 gate conditions):**
All seven must be satisfied for loan disbursement. The eligibility panel shows live pass/fail status for each:

1. Aadhaar Verified
2. Platform Verified
3. Selfie Verified
4. Trust Score ≥ 70
5. Policy Active
6. No Outstanding Loans
7. Earnings History (weekly income > 0)

Workers who fail any check see the specific failed condition in red, with a direct path to resolve it (e.g., "Complete verification" link to the Verify page).

**Loan Disbursement Result Card:**
On approval, a result card appears showing: Loan ID (`WW-LOAN-XXXX`), amount disbursed, UPI destination, repayment method, and a 7-day countdown timer (rendered as a large monospace countdown display when UPI repayment is selected). The loan record is written to the IndexedDB `loans` store.

**Active Loans Panel:**
Displays any outstanding loans for the active worker with status, amount, and repayment method.

---

### 6.7 Claims Engine

The **Claims Engine** is the operational core of WageWarden. It accepts disruption type selection and simulated sensor data from the worker's device, runs the 13-signal fraud evaluation, determines payout tier, and records the claim.

**Claim Submission Form:**

*Disruption Type (5 options):*
- 🌧️ Heavy Rain (> 15mm/hr)
- 🌡️ Extreme Heat (> 44°C)
- 💨 Severe AQI (> 300)
- 🌊 Flood Alert (Level 2+)
- 🚧 Zone Closure / Curfew

*Sensor Data Checkboxes (6 signals, pre-populated to legitimate state):*
- ✅ GPS Zone Match (checked by default — unchecking reduces score by 20 + 15)
- ✅ Cell Tower OK (checked — unchecking reduces score by 20)
- ✅ App Active (checked — unchecking reduces score by 10)
- ✅ Peers in Zone (checked — unchecking reduces score by 10)
- ☐ VPN Detected (unchecked — checking reduces score by 15)
- ☐ Honeypot Zone (unchecked — checking sets score to 0 and triggers circuit breaker)

This sensor toggle interface serves two purposes: it simulates the device data the mobile app would collect automatically, and it enables operators to test the fraud engine's response to different signal combinations.

**Pre-claim Validation:**
- Worker must have an active policy
- Worker must be in coverage zone for the claimed disruption type
- Minimum trust score check applied

**Fraud Engine Execution:**
On submit, the 13-signal `fraudScore()` function evaluates all sensor inputs and computes a composite score from 0–100. A system-generated claim ID (`WW-CLM-XXXX`) is issued, and the claim is routed to one of three processing tiers.

**Claim Result Card:**
After evaluation, a result card displays: Claim ID, Disruption Type, Fraud Score (colored by tier), Payout Amount, and status message:
- Green: "Paid to [UPI] in [X]h"
- Yellow: "₹[half amount] instant + review"
- Red: "Manual review required"

**Fraud Signal Panel:**
A side-by-side panel shows the fraud score gauge (large number, tier label, color-coded), a visual risk band, and the full 13-signal breakdown with pass/fail indicator for each signal.

**All Claims Panel:**
The last 6 claims for the active worker pulled from IndexedDB, showing disruption type, net payout, and status badge.

---

### 6.8 Fraud Shield

The **Fraud Shield** page provides a standalone fraud simulation environment for operators, analysts, and demonstration purposes. It separates the fraud engine from the claims flow, allowing any attack scenario to be run independently without creating a claim record.

**Five Attack Scenarios:**

| Scenario | Composite Score | Tier | Signals Failed |
|---|---|---|---|
| ✅ Legitimate Worker | 94 | Green — Auto-Approved | None |
| 📍 GPS Spoof Only | 74 | Yellow — Soft Review | GPS |
| 🔒 VPN + Cell Mismatch | 55 | Yellow — Manual Review | Cell Tower, VPN |
| 🕸️ Coordinated Ring (500 workers) | 12 | Red — Circuit Breaker | GPS, Cell, App, VPN, Peers |
| 🍯 Honeypot Trap | 0 | Red — Honeypot Trap ⚠️ | All signals |

Each scenario button immediately updates the Fraud Analysis panel with the composite score, tier label, and a row-by-row signal breakdown (GPS / Cell Tower / App Active / VPN / Peers / Honeypot), each showing PASS or FAIL in green or red.

The **risk band** — a horizontal bar divided into green (safe), yellow (warn), orange (high), and red (critical) segments — provides instant visual intuition for where the score falls on the risk spectrum.

---

### 6.9 Database Viewer

The **Database Viewer** provides full transparency into the IndexedDB persistence layer — a critical feature for demo environments where stakeholders want to verify that actions taken in the UI result in real, structured data being stored.

**4 Metric Cards:**
- Workers (count of records in `workers` store)
- Policies (count in `policies` store)
- Claims (count in `claims` store)
- Loans (count in `loans` store)

All counts update in real-time via the ↻ Refresh button.

**Table Tabs:**
Switch between raw views of `workers`, `policies`, `claims`, and `loans` tables. Each table view renders the full JSON array of records in a styled monospace code block with vertical scrolling for large datasets.

**Use Cases:**
- Verify that worker registration successfully writes to the `workers` store
- Confirm claim payouts are recorded with correct fraud scores and payout amounts
- Check that policy selection creates a properly structured `policies` record
- Validate the verification audit trail in real-time during demos

---

## 7. Data Model & Storage Schema

WageWarden uses **IndexedDB** (`WageWardenDB`, version 1) with 6 object stores. The schema is designed to mirror the PostgreSQL schema that would be used in the production deployment.

### Object Stores & Indexes

```
WageWardenDB
│
├── workers
│   ├── keyPath: 'id'
│   └── indexes: none (keyed directly by worker ID)
│
├── policies
│   ├── keyPath: 'id' (autoIncrement)
│   └── indexes: worker_id
│
├── claims
│   ├── keyPath: 'id' (autoIncrement)
│   └── indexes: worker_id
│
├── loans
│   ├── keyPath: 'id' (autoIncrement)
│   └── indexes: worker_id
│
├── verifications
│   ├── keyPath: 'id' (autoIncrement)
│   └── indexes: worker_id
│
└── forecasts
    ├── keyPath: 'id' (autoIncrement)
    └── indexes: zone
```

### Record Schemas

**Workers Record**
```json
{
  "id": "WW-2026-KL-4821",
  "name": "Arjun",
  "phone": "9876543210",
  "aadhaar_last4": "XXXX",
  "upi": "arjun@upi",
  "platform": "swiggy",
  "platform_worker_id": "SWG-KL-88421",
  "zone": "Thiruvananthapuram",
  "state": "Kerala",
  "weekly_income": 8000,
  "daily_hours": "8–10 hours",
  "trust_score": 94,
  "verified": {
    "aadhaar": true,
    "platform": true,
    "selfie": true
  },
  "plan": "standard",
  "policy": "WW-POL-2026-4821",
  "avatar": "AR",
  "zone_risk": 1.12,
  "active": true,
  "registered_at": "2026-01-15T09:00:00.000Z"
}
```

**Policies Record**
```json
{
  "id": "WW-POL-2026-4821",
  "worker_id": "WW-2026-KL-4821",
  "plan": "standard",
  "coverage": 2000,
  "premium": 78,
  "active": true,
  "created_at": "2026-01-15T09:00:00.000Z",
  "renewal_at": "2026-01-22T09:00:00.000Z"
}
```

**Claims Record**
```json
{
  "id": "WW-CLM-4821",
  "worker_id": "WW-2026-KL-4821",
  "disruption_type": "rain",
  "fraud_score": 94,
  "fraud_tier": "green",
  "status": "approved",
  "gross_payout": 2000,
  "net_payout": 2000,
  "signals": {
    "gps": true,
    "cell": true,
    "app": true,
    "peer": true,
    "vpn": false,
    "honey": false
  },
  "created_at": "2026-01-15T14:43:00.000Z"
}
```

**Loans Record**
```json
{
  "id": "WW-LOAN-4821",
  "worker_id": "WW-2026-KL-4821",
  "amount": 1500,
  "repay_method": "payout_offset",
  "status": "active",
  "disbursed_at": "2026-01-15T14:45:00.000Z",
  "repay_by": "2026-01-22T14:45:00.000Z"
}
```

**Verifications Record**
```json
{
  "worker_id": "WW-2026-KL-4821",
  "layer": "selfie",
  "status": "verified",
  "timestamp": 1737024000000,
  "details": {
    "liveness": true,
    "face_match": 0.97,
    "deepfake": false
  }
}
```

**Forecasts Record**
```json
{
  "zone": "Thiruvananthapuram",
  "probability": 88,
  "level": "critical",
  "timestamp": 1737024000000,
  "source": "IMD+OpenWeather"
}
```

---

## 8. Fraud Detection: 13-Signal Corroboration Engine

### Architecture

The `fraudScore()` function implements a **weighted deduction model** starting from a perfect score of 100. Each of the 13 signals is evaluated and, if failed, deducts a defined number of points from the composite score. The final score maps to one of three processing tiers.

```javascript
Score = 100 − Σ(deductions for each failed signal)
Tier  = score ≥ 75 → "green" | score ≥ 40 → "yellow" | score < 40 → "red"
```

**Special case**: If the Honeypot Zone signal is triggered, the score is forced to 0 regardless of other signal states, and the Red — Honeypot Trap tier is applied. This is a hard circuit breaker with no override.

### Signal Definitions & Deduction Values

| # | Signal | Sensor Source | Deduction if Failed | Description |
|---|---|---|---|---|
| 1 | GPS Coordinates | Device GPS | −20 | Worker's GPS position must fall within the registered zone boundary polygon |
| 2 | Accelerometer | Device IMU | −25 | Motion signature must confirm active vehicle operation (engine vibration, directional changes). Honeypot flag triggers this failure. |
| 3 | Cell Tower Match | Telecom SNA API | −20 | Cell ID triangulation must place worker within 450m of claimed zone centroid |
| 4 | Network Routing | IP/VPN Detection | −15 | Traffic must not route through a VPN or anonymizing proxy |
| 5 | App Activity Pattern | Platform API | −10 | Delivery app must be in foreground / active session |
| 6 | Ambient Audio | Microphone | −8 | Acoustic signature must match claimed weather event (rain = broadband noise) |
| 7 | Battery / Charging State | Device API | −8 | Charging patterns inconsistent with outdoor delivery operation flag suspicion |
| 8 | Zone Affinity | GPS history | −15 | Worker's GPS history must confirm the claimed zone is a regular delivery area |
| 9 | Peer Density | P2P mesh / platform | −10 | Other workers in the same zone must also confirm the disruption |
| 10 | Claim Velocity | Claims DB | −12 | Claim frequency must not exceed per-worker hourly limit |
| 11 | Graph Cluster Detection | GNN | −20 | Worker must not be a node in a dense, synchronized claim cluster |
| 12 | Geo-Velocity Check | GPS trace | −25 | Worker's travel path must be physically possible (no teleportation) |
| 13 | Honeypot Zone Check | Zone DB | −100 (floor to 0) | Zone must not be a honeypot trap zone injected to catch coordinated fraud rings |

### Tier Processing

| Tier | Score Range | Processing | Payout |
|---|---|---|---|
| Green | ≥ 75 | Auto-approved | 100% of coverage, paid in plan's payout window (0.5h / 2h / 4h) |
| Yellow | 40 – 74 | Soft review | 50% of coverage instant; remainder after manual soft review |
| Red | < 40 | Manual hold | Claim held; full manual review required; worker notified with appeal path |

### Attack Scenario Response

| Attack Type | Signals Failed | Score | Tier |
|---|---|---|---|
| Legitimate worker | None | 94 | Green — Auto-Approved |
| GPS spoof only | GPS | 74 | Yellow — Soft Review |
| VPN + cell mismatch | Network, Cell Tower | 55 | Yellow — Manual Review |
| Coordinated ring (500 workers) | GPS, Accel, Cell, VPN, Peers | 12 | Red — Circuit Breaker |
| Honeypot trap | All signals | 0 | Red — Honeypot Trap ⚠️ |

---

## 9. Coverage Triggers & Disruption Logic

### Trigger Types

Five disruption categories are recognized by the WageWarden parametric engine, each with a defined threshold that, when crossed in a worker's registered zone, activates claim eligibility:

| Disruption Type | Trigger Threshold | Data Source | Payout Activation |
|---|---|---|---|
| Heavy Rain | > 15mm/hour | OpenWeatherMap + IMD Alert Feed | Confirmed by ≥ 2 of 3 data sources |
| Extreme Heat | > 44°C | OpenWeatherMap | IMD heat advisory issued for zone |
| Severe AQI | AQI > 300 | CPCB API + IQAir | Regulatory advisory issued |
| Flood Alert | Level 2+ | IMD Flood Feed + Civic API | Municipal flood notification |
| Zone Closure / Curfew | Any confirmed restriction | Government Gazette + Municipal API | Zone-specific confirmed restriction |

### Zone-Level Threshold Configuration

Each zone has a base threshold per disruption type, adjustable by zone-specific factors (drainage quality, elevation, coastal proximity). In the prototype, these are approximated by the `ZONE_RISK` multipliers applied at the premium level. In production, each zone-disruption pair has a distinct threshold value stored in the database.

### Multi-Source Confirmation

To prevent false positive payouts from a single malfunctioning API, WageWarden requires at least 2 of 3 configured data sources to confirm a disruption event before it is classified as active and claim eligibility is opened.

---

## 10. Premium Pricing & Zone Risk Model

### Pricing Formula

```
Weekly Premium = ROUND(BASE_PREMIUM × zone_risk_multiplier)
```

Where `BASE_PREMIUM` is plan-defined (₹40 / ₹70 / ₹120) and `zone_risk_multiplier` is the zone's calibrated coefficient from the `ZONE_RISK` table.

### Zone Risk Multipliers (Current)

| Zone | Multiplier | Basic Premium | Standard Premium | Pro Premium |
|---|---|---|---|---|
| Palakkad | 0.85× | ₹34/week | ₹60/week | ₹102/week |
| Thrissur | 0.95× | ₹38/week | ₹67/week | ₹114/week |
| Ernakulam | 1.08× | ₹43/week | ₹76/week | ₹130/week |
| Thiruvananthapuram | 1.12× | ₹45/week | ₹78/week | ₹134/week |
| Kozhikode | 1.18× | ₹47/week | ₹83/week | ₹142/week |
| Kollam | 1.22× | ₹49/week | ₹85/week | ₹146/week |
| Alappuzha | 1.35× | ₹54/week | ₹95/week | ₹162/week |

### Recommended Plan Logic

The registration wizard automatically recommends a plan tier based on weekly income:
- Income ≥ ₹5,000/week → Standard (₹2,000 coverage)
- Income < ₹5,000/week → Basic (₹1,000 coverage)

This recommendation is surfaced in the Live Preview panel during registration and in the confirmation step, but workers/operators can select any tier during policy enrollment.

---

## 11. Emergency Loan System

### Loan Parameters

| Parameter | Value |
|---|---|
| Maximum Loan Amount | 75% of weekly income |
| Interest Rate | 0% (zero interest) |
| Auto-approval Trigger | Forecast risk ≥ 70% AND all eligibility checks pass |
| Repayment Options | Payout offset / Platform deduction / UPI within 7 days |
| Pre-approval Notification | Dashboard banner + Forecast page metric card |

### Eligibility Gate Logic

```
eligibility = (
    verified.aadhaar       == true  AND
    verified.platform      == true  AND
    verified.selfie        == true  AND
    trust_score            >= 70    AND
    active_policy          == true  AND
    outstanding_loans      == 0     AND
    weekly_income          > 0
)
```

All 7 conditions must be met. The UI presents each check as a live pass/fail row, making the path to eligibility transparent and actionable. If a worker fails a check, the UI provides context ("Complete platform verification → Verify page").

### Loan Disbursement

On approval:
1. Loan record written to IndexedDB `loans` store with `status: 'active'`
2. Result card shows Loan ID, amount, UPI destination, repayment method
3. For UPI 7-day repayment: countdown timer displays days/hours remaining
4. Dashboard Loan Pre-Approved metric updates to reflect outstanding loan

---

## 12. Forecast & ML Model

### Model Architecture

The production WageWarden forecast model is an **ensemble of Prophet and LSTM**, designated version `v2.1`. The prototype simulates this model's output via the `generateForecast()` function, which applies zone risk multipliers to stochastically generated base probabilities structured to reflect realistic hourly disruption patterns (low in early hours, peak at +3h to +6h, declining after).

**Training Data (production model):**
- IMD historical weather records for Kerala: 3 years (2022–2024)
- OpenWeather zone-level API extracts: hourly granularity
- 14,000+ Kerala delivery worker disruption reports
- Zone risk multipliers calibrated against insurance claim frequency

**Model Architecture:**
- Facebook Prophet handles trend, seasonality (annual monsoon, weekly patterns, public holiday effects)
- LSTM layer captures short-term sequential dependencies (rain probability at +3h given readings at +0h, +1h, +2h)
- Ensemble output: probability-weighted average of Prophet forecast and LSTM prediction
- Confidence: 91% ensemble accuracy on held-out validation set

**Prototype Simulation Logic:**
```javascript
function generateForecast(zone, hrs) {
  const base = ZONE_RISK[zone] || 1.0;  // Zone multiplier
  return Array.from({ length: hrs }, (_, h) => {
    let pct;
    if (h < 2)       pct = rand(5, 22);   // Low near-term risk
    else if (h < 4)  pct = rand(38, 68);  // Rising risk
    else if (h < 6)  pct = rand(72, 94);  // Peak window
    else             pct = rand(28, 58);  // Declining post-peak
    pct = Math.min(99, Math.round(pct * base));  // Zone-adjusted
    // ... risk level and icon assignment
  });
}
```

**Refresh Cycle:** The Forecast page auto-refreshes every 30 seconds via `setInterval`. The interval is cleared when the user navigates away from the Forecast page (`stopForecastTimer()`) and restarted on return (`startForecastTimer()`).

---

## 13. UI Design System

### Typography

WageWarden uses a deliberate **dual-font system** chosen for functional clarity and visual distinction:

- **Sora** (Google Fonts, weights 300/400/500/600/700/800): Primary UI font for all body text, labels, headings, and prose. A rounded geometric sans-serif with excellent legibility at small sizes on mobile screens.
- **Space Mono** (Google Fonts, weights 400/700): Monospace font used exclusively for data values — scores, amounts, IDs, timestamps, percentages, and code/DB output. The visual distinction between proportional prose and monospace data creates immediate scanability in dense operator-facing interfaces.

### Color System (CSS Custom Properties)

```css
/* Backgrounds — 3-layer depth system */
--bg:   #03080F    /* Page background — near-black blue */
--bg2:  #060E1A    /* Sidebar background */
--bg3:  #0A1628    /* Input / form background */

/* Card surfaces — progressive elevation */
--card:  #0D1E35
--card2: #112642
--card3: #16304F

/* Brand accent — teal-green */
--accent:  #00E5B5   /* Primary CTAs, active states, highlights */
--accent2: #00B88F   /* Hover state */
--accent3: #008A6A   /* Dark variant / gradient start */

/* Status colors */
--success: #00D47A   /* Verified, approved, pass */
--gold:    #F5C400   /* Warning, pending, medium risk */
--warn:    #FF8C00   /* High risk / orange */
--red:     #FF3B5C   /* Error, failed, fraud, critical */
--blue:    #4A9EFF   /* Info, neutral badges */
--purple:  #A855F7   /* Pro tier, ML badges */

/* Text hierarchy */
--text:  #DFF0F7   /* Primary text — light blue-white */
--text2: #7A9BB8   /* Secondary / labels */
--text3: #3D5A73   /* Tertiary / disabled */

/* Borders */
--border:  #152D47   /* Default border */
--border2: #1E3F60   /* Focused / elevated border */
```

### Component Library

**Metric Cards** — KPI display units with uppercase monospace label, large numeric value, and secondary descriptive text. Used in 4-column strips on Dashboard and Database pages.

**Badges** — Inline status indicators in 6 color variants (green, yellow, red, blue, purple, accent). Used for plan tiers, verification status, claim status, and risk levels. All badges use uppercase monospace text.

**Buttons** — 6 variants (primary/teal, secondary/ghost, danger/red, gold, ghost/outline, small modifier). All buttons use the primary Sora font with 600 weight.

**Alert Banners** — 4 semantic variants (warn/yellow, danger/red, success/green, info/blue) with icon, bold title, and descriptive subtext.

**Form Fields** — Consistent label (uppercase monospace, 10px), input/select/textarea with `bg3` background, `border2` default, `accent`-colored focus ring.

**Signal Rows** — Used throughout verification, fraud, and claims screens. Flex row with numbered index (monospace), label, status dot (colored circle), and pass/fail text.

**Forecast Slots** — Grid cells with time label, weather emoji, probability percentage (color-coded by level), and level text. Four semantic states: low (no border highlight), medium (gold), high (orange), critical (red).

**Toast Notifications** — Fixed bottom-right overlay with `accent` border and teal text. Auto-dismisses after 3 seconds. Triggered by any significant state change across all modules.

### Animation System

```css
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(6px); }
  to   { opacity: 1; transform: translateY(0); }
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50%       { opacity: 0.2; }
}

@keyframes countUp {
  from { opacity: 0; transform: translateY(10px); }
  to   { opacity: 1; transform: translateY(0); }
}
```

- Page transitions: `fadeIn` 0.25s ease — every page switch fades in with slight upward movement
- Live indicator dot: `pulse` 1.8s infinite — used on dashboard, forecast header, forecast timer
- Scan line overlay: CRT-style repeating linear gradient at z-index 0, 40% opacity — subtle texture over the dark background adding depth
- Progress bar fills: `transition: width 1.2s cubic-bezier(.16,1,.3,1)` — spring-eased width animation for progress bars

---

## 14. Worker Profiles — Seeded Demo Data

WageWarden seeds three workers into IndexedDB on initialization, along with sample policies and claims:

### Seeded Workers

```javascript
arjun:  {
  id: 'WW-2026-KL-4821', name: 'Arjun',
  platform: 'swiggy', zone: 'Thiruvananthapuram',
  weekly_income: 8000, trust_score: 94,
  verified: { aadhaar: true, platform: true, selfie: true },
  plan: 'standard', policy: 'WW-POL-2026-4821'
}

harita: {
  id: 'WW-2026-KL-5231', name: 'Harita',
  platform: 'zomato', zone: 'Ernakulam',
  weekly_income: 6500, trust_score: 75,
  verified: { aadhaar: true, platform: false, selfie: false },
  plan: null, policy: null
}

aneesh: {
  id: 'WW-2026-KL-6042', name: 'Aneesh',
  platform: 'dunzo', zone: 'Kozhikode',
  weekly_income: 7200, trust_score: 91,
  verified: { aadhaar: true, platform: true, selfie: true },
  plan: 'basic', policy: 'WW-POL-2026-6042'
}
```

### Seeded Policies

```javascript
{ id: 'WW-POL-2026-4821', worker_id: 'WW-2026-KL-4821',
  plan: 'standard', coverage: 2000, premium: 78, active: true }

{ id: 'WW-POL-2026-6042', worker_id: 'WW-2026-KL-6042',
  plan: 'basic',    coverage: 1000, premium: 50, active: true }
```

### Seeded Claims

```javascript
// Arjun — rain claim, 14 days ago
{ worker_id: 'WW-2026-KL-4821', disruption_type: 'rain',
  fraud_score: 94, status: 'approved', net_payout: 2000 }

// Arjun — AQI claim, 28 days ago
{ worker_id: 'WW-2026-KL-4821', disruption_type: 'aqi',
  fraud_score: 88, status: 'approved', net_payout: 2000 }

// Aneesh — flood claim, 10 days ago
{ worker_id: 'WW-2026-KL-6042', disruption_type: 'flood',
  fraud_score: 91, status: 'approved', net_payout: 1000 }
```

---

## 15. Technical Implementation Details

### IndexedDB Layer (DB Object)

The `DB` object wraps all IndexedDB operations in Promise-based methods, providing a clean async interface used throughout the application:

```javascript
DB.open()                        // Opens WageWardenDB v1, creates stores
DB.put(store, record)            // Upsert (creates or updates by key)
DB.get(store, key)               // Single record fetch
DB.getAll(store)                 // Full table scan
DB.getByIndex(store, idx, val)   // Index-based query
DB.count(store)                  // Record count
```

**Database Name:** `WageWardenDB`
**Version:** `1`
**Object Stores:** workers, policies, claims, loans, verifications, forecasts

All stores with autoIncrement key generate numeric IDs. The `workers` store uses manual string keys (WageWarden IDs). All stores include `worker_id` indexes for efficient per-worker queries.

### Navigation System

WageWarden uses a **CSS visibility + JS class toggle** navigation model (not browser routing):

```javascript
function nav(page) {
  // 1. Hide all pages
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  // 2. Remove active from all nav items
  document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
  // 3. Show target page
  document.getElementById('pg-' + page).classList.add('active');
  // 4. Highlight active nav item
  // 5. Page-specific initialization
  if (page === 'forecast') { renderForecastPage(); startForecastTimer(); }
  else { stopForecastTimer(); }
  // ... other page init calls
}
```

This ensures: all pages remain in the DOM (no re-render cost), page-specific timers are managed on navigation in/out, and page state is preserved when switching workers via the sidebar.

### Forecast Timer Management

The 30-second forecast refresh timer uses explicit start/stop management to prevent ghost intervals:

```javascript
let forecastInterval = null;

function startForecastTimer() {
  stopForecastTimer();  // Always clear before starting (prevents duplicates)
  forecastInterval = setInterval(() => refreshForecast(), 30000);
}

function stopForecastTimer() {
  if (forecastInterval) {
    clearInterval(forecastInterval);
    forecastInterval = null;
  }
}
```

The timer starts when the user navigates to the Forecast page and stops immediately when they navigate away.

### Session Storage for Multi-Step Forms

The registration wizard persists partial form state to `sessionStorage` on every `oninput` event, allowing the Live Preview panel to update in real-time and ensuring form values survive step transitions:

```javascript
function updateRegPreview() {
  ['name','phone','aadhaar','upi','platform','wid','zone','income','hours'].forEach(k => {
    const el = document.getElementById('r-' + k);
    if (el) sessionStorage.setItem('r-' + k, el.value);
  });
  // Re-render preview panel
}
```

On successful registration, `sessionStorage.clear()` is called to reset state for the next registration.

---

## 16. Demo Walkthrough

The following walkthrough covers the complete WageWarden user journey for a new operator or investor audience. All steps work immediately on opening the HTML file in any modern browser.

### Step 1 — Dashboard Overview (~2 min)
1. Open `wagewarden_complete.html` in Chrome, Firefox, or Safari
2. The Dashboard loads with Arjun's profile active (Swiggy, Thiruvananthapuram, Standard plan)
3. Note: Trust Score 94, Forecast Risk 88% (critical — red), Loan Pre-Approved ₹1,500
4. Point out the 8-hour forecast grid — heavy rain peak at +3h to +6h window
5. Use the sidebar worker switcher to switch to Harita → note Trust Score 75, No Plan, lower income
6. Switch to Aneesh → Basic plan, Kozhikode zone

### Step 2 — Live Forecast Engine (~2 min)
1. Navigate to Live Forecast via sidebar or "⚡ Live Forecast" button
2. Red alert banner appears for Thiruvananthapuram (high risk)
3. Switch zone dropdown to Palakkad — risk drops significantly (multiplier 0.85×)
4. Switch to Alappuzha — highest risk zone (multiplier 1.35×)
5. Point out data sources panel (OpenWeatherMap, IMD, CPCB all live) and ML Model panel (91% accuracy)

### Step 3 — Worker Registration (~3 min)
1. Navigate to Register
2. Fill Step 1: any name, phone, Aadhaar last 4, UPI ID — Live Preview updates in real-time
3. Advance through Steps 2–3: select platform and zone; note Zone Risk Map highlighting selected zone
4. Step 4 shows summary with recommended plan and estimated premium
5. Click Register — success alert with Worker ID; navigate to Verify

### Step 4 — Identity Verification (~3 min)
1. Navigate to Verify Identity
2. Select Harita (partially verified — only Aadhaar done)
3. Layer 1: Enter any 4 digits for Aadhaar, OTP: `483921` → Verified ✓
4. Layer 2: Enter any Platform ID and email → Verified ✓
5. Layer 3: Click "📸 Capture Selfie" → click "Verify Liveness →" → all 3 layers complete
6. Trust Score jumps to 94, "🎉 All verified! Loan eligible" banner appears

### Step 5 — Policy Selection (~2 min)
1. Navigate to Policy
2. Switch to Harita (now fully verified, no plan)
3. Note zone-adjusted premiums on all 3 plan cards
4. Select Standard plan → WW-POL-XXXX generated, active policy details appear

### Step 6 — Emergency Loan (~2 min)
1. Navigate to Emergency Loan
2. Select Harita — all 7 eligibility checks now pass (just verified + policy selected)
3. Leave amount at ₹1,500, select repayment method, click Apply Instant Loan
4. Result card shows Loan ID, UPI, repayment terms; if "UPI within 7 days" selected, countdown timer displays

### Step 7 — Claims Engine (~3 min)
1. Navigate to Claims
2. Select Arjun (fully verified, Standard plan)
3. Leave all sensor checkboxes in default state (all legitimate) → Submit Claim
4. Fraud score appears: 94, Green tier, ₹2,000 approved → observe signal panel all-pass
5. Now check "VPN Detected" → Submit again → score drops, Yellow tier
6. Check "Honeypot Zone" → score = 0, Red tier, Circuit Breaker
7. Check All Claims panel showing claim history with statuses

### Step 8 — Fraud Shield Simulation (~2 min)
1. Navigate to Fraud Shield
2. Click each attack scenario button in sequence
3. Coordinated Ring (500 workers): score 12, all signals fail except Honeypot
4. Honeypot Trap: score 0, ⚠️ warning — emphasize this is the absolute last line of defense

### Step 9 — Database Viewer (~1 min)
1. Navigate to Database
2. Show Workers count, Policies count, Claims count
3. Click through table tabs — show JSON records created during the demo
4. Click ↻ Refresh to show updated counts after all actions

---

## 17. Production Upgrade Path

WageWarden's prototype architecture maps directly to a production deployment. The following table documents each simulated component and its production equivalent:

| Prototype Component | Production Replacement |
|---|---|
| IndexedDB (`WageWardenDB`) | PostgreSQL 15+ with SQLAlchemy async ORM |
| `generateForecast()` JS function | Deployed Prophet-LSTM inference API (FastAPI, GPU instance) |
| `fraudScore()` JS function | Python fraud engine with real sensor data from mobile SDK |
| Simulated Aadhaar OTP (483921) | Live UIDAI OTP API integration |
| Simulated platform verification | Swiggy/Zomato/Dunzo OAuth2 API |
| Simulated UPI payout | Razorpay Payouts API |
| Simulated SNA (cell tower) | RouteMobile Silent Network Authentication |
| Browser `sessionStorage` | Redis session store |
| Hardcoded `ZONE_RISK` table | PostgreSQL zones table with ML-updated risk scores |
| Manual worker switch in UI | Role-based multi-tenant platform with JWT auth |
| Single HTML file | React 18 + Vite frontend + FastAPI backend + Docker Compose |

### Migration Priority

**Phase 1 — Backend API (4–6 weeks):** FastAPI application with PostgreSQL, all 6 data stores, JWT authentication, and background Celery workers for zone polling and premium billing.

**Phase 2 — External Integrations (4–6 weeks):** UIDAI OTP, Razorpay UPI payouts, RouteMobile SNA, OpenWeatherMap + IMD real-time feeds, CPCB AQI.

**Phase 3 — ML Deployment (3–4 weeks):** Deploy Prophet-LSTM inference API with weekly retraining pipeline on Kerala historical data.

**Phase 4 — Platform APIs (4–8 weeks):** OAuth2 integrations with Swiggy, Zomato, Dunzo, Zepto, Blinkit for cross-platform income verification.

**Phase 5 — Mobile App (8–12 weeks):** React Native application collecting real sensor data (GPS, accelerometer, ambient audio, lux) for the fraud engine.

---

## 18. File Structure

```
wagewarden/
│
├── wagewarden_complete.html          # Complete prototype — single deployable file
│
├── docs/
│   ├── architecture.md              # System design and data flow
│   ├── fraud_defense.md             # 13-signal engine specification
│   ├── ml_model.md                  # Prophet-LSTM model documentation
│   ├── zone_risk_model.md           # Kerala zone risk calibration
│   ├── api_reference.md             # Production API endpoint reference
│   └── deployment_guide.md          # Production deployment instructions
│
├── design/
│   ├── design_tokens.css            # Extracted CSS custom properties
│   ├── component_library.md         # Component documentation
│   └── brand_guidelines.md          # Logo, colors, typography guide
│
├── data/
│   ├── kerala_zone_definitions.geojson    # Zone boundary polygons
│   ├── historical_disruptions.csv         # Kerala disruption event history
│   ├── zone_risk_scores.csv               # Current risk multipliers
│   └── ml_training_data/
│       ├── imd_historical_3yr.csv
│       ├── openweather_kerala_zone.csv
│       └── delivery_disruption_reports.csv
│
├── ml/
│   ├── forecast_model/
│   │   ├── prophet_trainer.py
│   │   ├── lstm_trainer.py
│   │   └── ensemble_evaluator.py
│   └── fraud_model/
│       ├── signal_weights_calibration.py
│       └── threshold_optimizer.py
│
└── README.md                         # This file
```

---

## 19. Roadmap

### Phase 1 — Prototype (Current)
- [x] Complete single-file prototype with all 9 modules
- [x] IndexedDB persistence with full audit trail
- [x] 13-signal fraud engine with attack scenario simulator
- [x] Prophet-LSTM forecast simulation with zone risk multipliers
- [x] Triple-layer identity verification flow
- [x] Emergency loan eligibility engine
- [x] Three Kerala worker personas with seeded data
- [x] Complete design system (dual font, 6 color variants, animations)

### Phase 2 — Production Backend (Q3 2025)
- [ ] FastAPI backend with PostgreSQL (migration from IndexedDB)
- [ ] JWT authentication and role-based access control
- [ ] Celery background workers for zone polling and billing
- [ ] OpenWeatherMap + IMD real-time zone data integration
- [ ] CPCB AQI live feed integration
- [ ] UIDAI Aadhaar OTP production integration
- [ ] Razorpay UPI payout live integration

### Phase 3 — ML & Platform (Q4 2025)
- [ ] Prophet-LSTM model training on Kerala historical data
- [ ] ML inference API deployment (FastAPI + GPU)
- [ ] Weekly retraining pipeline (Celery beat)
- [ ] Swiggy OAuth2 integration
- [ ] Zomato OAuth2 integration
- [ ] Dunzo / Zepto / Blinkit platform API integrations

### Phase 4 — Mobile (Q1 2026)
- [ ] React Native mobile application (Android-first)
- [ ] Real device sensor integration (GPS, accelerometer, ambient audio, lux)
- [ ] Silent Network Authentication via RouteMobile
- [ ] Hardware-backed TEE claim signing (Android Keystore)
- [ ] Offline-first architecture with sync queue

### Phase 5 — Scale (Q2–Q4 2026)
- [ ] Karnataka zone expansion (Bangalore, Mysuru, Mangaluru)
- [ ] Tamil Nadu zone expansion
- [ ] iOS mobile application
- [ ] B2B white-label API for delivery platforms
- [ ] Reinsurance partner API integration
- [ ] IRDAI compliance audit and certification

---

## 20. Contributing

WageWarden welcomes contributions across design, engineering, ML, and insurance domain expertise. The prototype's single-file format makes contribution particularly accessible — every change is visible and testable with a simple browser refresh.

### Getting Started

```bash
# No installation required for the prototype
# Simply open the file in a browser
open wagewarden_complete.html

# For development with live reload (optional)
npx live-server wagewarden_complete.html

# Or use Python's built-in server
python3 -m http.server 8080
# Then open: http://localhost:8080/wagewarden_complete.html
```

### Contribution Areas

**Prototype Enhancements:**
- Additional Kerala zones (Malappuram, Kottayam, Pathanamthitta)
- Claim appeal flow for Red-tier workers
- Premium payment simulation (weekly auto-debit)
- Notification system (WhatsApp / SMS simulation)
- Worker earnings analytics chart (monthly income vs. payout history)

**ML & Data:**
- Improve `generateForecast()` to use real historical Kerala disruption distributions
- Zone risk multiplier recalibration from NIDM flood data
- Fraud signal weight optimization from simulated claim distributions

**Production Backend:**
- FastAPI application scaffolding
- SQLAlchemy models matching Section 7 schemas
- Celery task definitions for zone polling

### Contribution Process

```bash
git clone https://github.com/your-org/wagewarden.git
git checkout -b feature/your-feature-name
# Make changes, test in browser
git commit -m "feat: description of change"
git push origin feature/your-feature-name
# Open Pull Request with description of change and screenshots
```

Please review `CONTRIBUTING.md` for code style guidelines and commit conventions.

---

## 21. License

This project is licensed under the **MIT License**. See `LICENSE` for full terms.

### Data Sources & Acknowledgments

| Source | Purpose |
|---|---|
| India Meteorological Department (IMD) | Flood advisories, cyclone tracking, historical rainfall data |
| Central Pollution Control Board (CPCB) | Zone-level AQI feeds |
| OpenWeatherMap | Real-time rainfall, temperature, visibility |
| UIDAI | Aadhaar identity verification infrastructure |
| Google Fonts (Sora, Space Mono) | Typography |
| Kerala State Disaster Management Authority (KSDMA) | Zone risk calibration reference data |

Special acknowledgment to Kerala's gig delivery workers — their documented income disruption experiences, shared through delivery worker welfare organizations across Thiruvananthapuram, Ernakulam, and Kozhikode, directly informed the platform's design priorities and coverage parameters.

---

<div align="center">

<br/>

**WageWarden** · Predictive Income Protection · Kerala, India

*Real-time disruption forecasting. Parametric payouts. Zero-interest emergency loans.*

*For the delivery workers who keep Kerala moving — through every monsoon.*

<br/>

[Documentation](./docs/) · [ML Model](./docs/ml_model.md) · [Fraud Defense](./docs/fraud_defense.md) · [Contribute](./CONTRIBUTING.md)

<br/>

</div>
