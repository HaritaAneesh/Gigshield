<div align="center">

# 🛵 GigShield

### AI-Powered Parametric Insurance for Gig Workers

*Automatic income protection for delivery partners — no claims, no paperwork, just payouts.*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100%2B-009688?logo=fastapi)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-18%2B-61DAFB?logo=react)](https://reactjs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15%2B-336791?logo=postgresql)](https://www.postgresql.org/)
[![Status](https://img.shields.io/badge/Status-In%20Development-orange)]()

</div>

---

## 📌 The Problem

India's gig economy employs millions of delivery workers on platforms like **Swiggy, Zomato, Zepto, Blinkit, and Amazon**. Their income is entirely dependent on completing deliveries — and entirely at the mercy of the environment.

> A single day of heavy rain in Bangalore can wipe out ₹800–₹1,200 from a delivery worker's weekly income.

When disruptions strike — floods, extreme heat, pollution alerts, sudden curfews — gig workers bear the full financial blow with **zero safety net**. Traditional insurance doesn't cover income loss from external disruptions. Filing manual claims is slow, opaque, and often fruitless.

**GigShield changes that.**

---

## 💡 What is GigShield?

GigShield is a **parametric insurance platform** built specifically for gig workers. Unlike traditional insurance:

- ✅ **No claim forms.** Payouts are triggered automatically.
- ✅ **No ambiguity.** Predefined thresholds determine eligibility.
- ✅ **No delays.** Compensation is processed within hours of a disruption event.
- ✅ **Affordable.** Premiums as low as ₹60/week, aligned with weekly earning cycles.

The platform uses real-time environmental data, AI-based risk modeling, and automated fraud detection to deliver reliable income protection at scale.

---

## 🎯 Target Users

| Persona | Platform | City | Avg. Weekly Income |
|---|---|---|---|
| Delivery Rider | Swiggy / Zomato | Bangalore, Mumbai, Delhi | ₹5,000 – ₹8,000 |
| Quick Commerce Partner | Zepto / Blinkit | Hyderabad, Chennai, Pune | ₹4,500 – ₹7,000 |
| Logistics Associate | Amazon / Shadowfax | Tier-1 & Tier-2 cities | ₹5,000 – ₹9,000 |

### Meet Rahul — Our Core Persona

> **Rahul**, 26, rides for Swiggy in Bangalore. He earns around ₹6,000 a week — enough to cover rent, groceries, and send money home. When the monsoon hits, his deliveries drop by 60%, and he loses over ₹1,500 in a single week. GigShield gives Rahul ₹2,000 in coverage for just ₹60/week — automatically, the moment a disruption threshold is crossed in his zone.

---

## ⚙️ How It Works

```
┌─────────────────────────────────────────────────────────────┐
│                        GIGSHIELD FLOW                       │
├──────────────┬──────────────────────────┬───────────────────┤
│   WORKER     │       PLATFORM           │    AUTOMATION     │
├──────────────┼──────────────────────────┼───────────────────┤
│  Registers   │  AI builds risk profile  │                   │
│  & selects   │  Calculates premium      │                   │
│  weekly plan │  Activates coverage      │                   │
├──────────────┼──────────────────────────┼───────────────────┤
│              │  Real-time monitoring    │  Weather APIs     │
│  Works as    │  of disruption signals   │  AQI feeds        │
│  normal      │  across all active zones │  Traffic data     │
├──────────────┼──────────────────────────┼───────────────────┤
│              │  Disruption threshold    │  Auto-trigger     │
│  Receives    │  crossed → zone flagged  │  Fraud check      │
│  payout 💸   │  → eligible workers ID'd │  UPI payout       │
└──────────────┴──────────────────────────┴───────────────────┘
```

### Disruption Triggers

| Trigger Type | Threshold Example | Coverage Activates When... |
|---|---|---|
| 🌧️ Rainfall | > 15mm/hr | Heavy rain disrupts delivery zones |
| 🌡️ Extreme Heat | > 44°C | Heat advisory in operating area |
| 🌫️ Air Quality | AQI > 300 | Severe pollution alert issued |
| 🚧 Traffic / Curfew | Zone closure | City-wide or zone blockage confirmed |
| 🌊 Flooding | Flood alert Level 2+ | IMD or municipal flood notification |

---

## 🧠 AI & ML Components

### 1. Zone Risk Prediction Model
Predicts disruption probability for each delivery zone using:
- Historical weather patterns
- Seasonal flooding data
- Zone-level disruption frequency
- City-level event calendars

**Models used:** Random Forest, Gradient Boosting, Time-Series Forecasting (Prophet / LSTM)

### 2. Dynamic Premium Calculation

```
Premium = Base Rate × Risk Score × Coverage Multiplier × Zone Adjustment Factor
```

Workers in higher-risk zones (e.g., low-lying flood-prone areas) pay slightly more. Workers in stable zones pay less. Premiums recalibrate weekly.

### 3. Fraud Detection Engine

An anomaly detection layer prevents gaming the system by flagging:
- Fake or spoofed GPS location signals
- Abnormal claim frequency relative to historical behavior
- Duplicate identities or SIM swapping patterns
- Sudden income inflation before claiming

**Methods:** Isolation Forest, Autoencoder-based Anomaly Detection, Behavioral Baselining

---

## 🗂️ Project Structure

```
gigshield/
│
├── backend/                  # FastAPI application
│   ├── app/
│   │   ├── api/              # Route handlers
│   │   ├── models/           # Database models (SQLAlchemy)
│   │   ├── schemas/          # Pydantic schemas
│   │   ├── services/         # Business logic
│   │   │   ├── risk_engine/  # AI risk scoring
│   │   │   ├── disruption/   # Parametric trigger logic
│   │   │   ├── fraud/        # Anomaly detection
│   │   │   └── payout/       # Claim processing & UPI
│   │   └── core/             # Config, DB connection, auth
│   └── requirements.txt
│
├── ml/                       # Machine Learning models
│   ├── risk_model/           # Zone risk prediction
│   ├── fraud_model/          # Anomaly detection
│   ├── premium_engine/       # Dynamic pricing logic
│   └── notebooks/            # EDA and training notebooks
│
├── frontend/                 # React web app (or Flutter)
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── services/         # API integrations
│   └── package.json
│
├── data/                     # Sample / mock datasets
│   ├── mock_workers.csv
│   ├── historical_weather.csv
│   └── zone_risk_scores.csv
│
├── docs/                     # Architecture diagrams, specs
│   ├── architecture.png
│   └── api_reference.md
│
├── docker-compose.yml
└── README.md
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18 / Flutter |
| **Backend** | Python 3.10+, FastAPI |
| **Database** | PostgreSQL 15 |
| **ML / AI** | Scikit-learn, TensorFlow, PyTorch |
| **Weather Data** | OpenWeatherMap API |
| **Pollution Data** | CPCB AQI API / IQAir |
| **Traffic / Zones** | Google Maps API / HERE Maps |
| **Payments** | Razorpay (Test Mode), UPI Simulation |
| **Task Queue** | Celery + Redis |
| **Containerization** | Docker + Docker Compose |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- Node.js 18+
- PostgreSQL 15
- Docker (optional but recommended)

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/gigshield.git
cd gigshield
```

### 2. Backend Setup

```bash
cd backend
python -m venv venv
source venv/bin/activate       # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env           # Add your API keys here
uvicorn app.main:app --reload
```

### 3. Frontend Setup

```bash
cd frontend
npm install
npm start
```

### 4. Run with Docker (Recommended)

```bash
docker-compose up --build
```

The app will be available at `http://localhost:3000` and the API at `http://localhost:8000/docs`.

---

## 🔑 Environment Variables

```env
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/gigshield

# API Keys
OPENWEATHER_API_KEY=your_key_here
GOOGLE_MAPS_API_KEY=your_key_here
IQAIR_API_KEY=your_key_here

# Payment Gateway
RAZORPAY_KEY_ID=your_key_here
RAZORPAY_SECRET=your_secret_here

# Auth
SECRET_KEY=your_jwt_secret_here
```

---

## 📊 Sample Insurance Plan

| Parameter | Value |
|---|---|
| Worker | Rahul, Swiggy Partner, Bangalore |
| Weekly Income | ₹6,000 |
| Coverage Amount | ₹2,000 |
| Weekly Premium | ₹60 |
| Premium Rate | ~1% of weekly income |
| Payout Trigger | Disruption event in operating zone |
| Payout Time | < 4 hours post-disruption confirmation |

---

## 🗺️ Roadmap

- [x] Core architecture design
- [x] Problem definition & persona mapping
- [ ] Worker registration & onboarding flow
- [ ] Zone risk scoring model (v1)
- [ ] Real-time weather + AQI integration
- [ ] Parametric trigger engine
- [ ] Fraud detection module (v1)
- [ ] UPI payout simulation
- [ ] Frontend dashboard for workers
- [ ] Admin panel for claim monitoring
- [ ] Direct gig platform API integration (Swiggy / Zomato)
- [ ] Hyperlocal disruption forecasting (v2)
- [ ] Personalized multi-platform insurance plans

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "feat: add your feature"`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for code style guidelines and contribution norms.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgements

- [OpenWeatherMap](https://openweathermap.org/) for weather data APIs
- [CPCB India](https://cpcb.nic.in/) for pollution index data
- India's gig worker community, whose resilience inspired this project

---

<div align="center">

Built with ❤️ to protect the people who keep our cities moving.

**⭐ Star this repo if you believe gig workers deserve better protection.**

</div>
