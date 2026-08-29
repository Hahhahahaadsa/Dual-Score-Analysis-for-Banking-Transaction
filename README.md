# Dual-Score Analysis for Banking Transactions

A full-stack fraud detection system that scores every banking transaction on **two independent axes** instead of returning a single binary label:

| Score | What it measures | Where it comes from |
|---|---|---|
| **Risk Score** | The probability that the transaction is fraudulent | A trained classifier (Logistic Regression / Random Forest / Gradient Boosting) |
| **Confidence Score** | How anomalous the transaction is relative to that customer's own history | Behavioural z-scores (amount, device, timing) plus identity-mismatch penalties |

Separating the two lets an analyst distinguish a *model says fraud, but the behaviour is perfectly normal* case from a *model says fraud and this customer has never acted like this before* case — the second is far more actionable.

The repository contains three subsystems:

- **`backend/ai`** — the research notebook: EDA, feature engineering, model training and evaluation on the BankSim and IEEE-CIS datasets.
- **`backend/webapp`** — a FastAPI service that serves the trained models, persists transactions in PostgreSQL, and exposes a JWT-protected REST API.
- **`frontend`** — a React + Vite + Tailwind dashboard for reviewing scored transactions and visualising score distributions over time.

---

## Table of Contents

- [Architecture](#architecture)
- [Repository Structure](#repository-structure)
- [Scoring Model](#scoring-model)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [1. Database](#1-database)
  - [2. Backend](#2-backend)
  - [3. Frontend](#3-frontend)
  - [4. Seed Some Data](#4-seed-some-data)
- [API Reference](#api-reference)
- [Data Model](#data-model)
- [Testing](#testing)
- [Model Training](#model-training)
- [Troubleshooting](#troubleshooting)

---

## Architecture

```
┌──────────────────┐        JWT / JSON        ┌─────────────────────┐
│  React frontend  │ ───────────────────────▶ │   FastAPI backend   │
│  (Vite, :5173)   │ ◀─────────────────────── │      (:8000)        │
└──────────────────┘                          └──────────┬──────────┘
                                                         │
                                     ┌───────────────────┼───────────────────┐
                                     ▼                   ▼                   ▼
                            ┌────────────────┐  ┌─────────────────┐  ┌──────────────┐
                            │  PostgreSQL    │  │ saved_models/   │  │  Welford     │
                            │  (SQLModel)    │  │ *.joblib +      │  │  running     │
                            │                │  │ feature JSON    │  │  statistics  │
                            └────────────────┘  └─────────────────┘  └──────────────┘
```

When a transaction is submitted, the backend:

1. Upserts the merchant, device and customer records.
2. Updates the customer's running mean/variance for **amount**, **inter-transaction time** and **device frequency** using [Welford's online algorithm](https://en.wikipedia.org/wiki/Algorithms_for_calculating_variance#Welford's_online_algorithm) — no full history scan needed.
3. Builds a feature vector (log amount, rolling 5-transaction mean/std, amount z-score, merchant novelty, recent transaction burst count, one-hot age/gender/category) and reindexes it against `feature_columns.json`.
4. Runs the classifier to get the **risk score** and the behavioural formula to get the **confidence score**.
5. Auto-blocks (`risk > 0.85 && conf > 0.85`) or auto-approves (`risk < 0.4 && conf < 0.4`); everything in between is left for a human reviewer.

---

## Repository Structure

```
.
├── backend/
│   ├── ai/
│   │   ├── datawork_modeling.ipynb    # EDA, training, evaluation
│   │   ├── ReadMe.md                  # Detailed ML documentation
│   │   └── saved_models/              # Trained artefacts produced by the notebook
│   └── webapp/
│       ├── main.py                    # FastAPI app + lifespan model loading
│       ├── models.py                  # SQLModel tables & Pydantic schemas
│       ├── db.py                      # Engine + table creation
│       ├── core/
│       │   ├── config.py              # Pydantic settings (.env)
│       │   ├── deps.py                # Session & current-user dependencies
│       │   └── security.py            # JWT + password hashing (pwdlib)
│       ├── routes/
│       │   ├── auth.py                # register / token / me
│       │   ├── transactions.py        # create, list, mock generator
│       │   ├── reviews.py             # analyst approve / block
│       │   ├── graphs.py              # time-series & scatter data
│       │   └── stats.py               # dashboard KPIs
│       ├── services/
│       │   ├── ml_pipeline.py         # Feature build + both scores
│       │   └── transactions.py        # Upserts + Welford updates
│       ├── utils/
│       │   ├── statistics.py          # Welford, z-scores, age buckets
│       │   └── load_components.py     # joblib / JSON loaders
│       ├── saved_models/              # Runtime copy of the model artefacts
│       ├── tests/                     # pytest API tests
│       └── requirement.txt
├── frontend/
│   └── src/app/
│       ├── features/
│       │   ├── auth/                  # Login, Register, AuthContext, ProtectedRoute
│       │   ├── dashboard/             # KPI cards, transaction table, detail modal
│       │   ├── analytics/             # Score-over-time charts
│       │   └── transactions/          # Manual transaction creation form
│       ├── shared/                    # MainLayout, fetch helpers
│       └── routes.tsx
├── bs140513_032310.zip                # BankSim dataset
├── train_transaction.zip              # IEEE-CIS transactions
└── train_identity.zip                 # IEEE-CIS identity attributes
```

---

## Scoring Model

### Risk score

`predict_proba(...)[:, 1]` from the selected model, rounded to two decimals. The model is chosen per request via the `model_key` field (`"log"` is loaded by default in `main.py`; add more entries to `app.state.models` to expose Random Forest or Gradient Boosting).

### Confidence score

```
confidence = 0.4 · cap(z_amount) + 0.3 · cap(z_device) + 0.3 · cap(z_time) + penalties
```

where `cap(z) = min(|z|, 5) / 5` normalises each z-score to `[0, 1]`, and penalties are added for identity and behaviour mismatches:

| Condition | Penalty |
|---|---|
| Submitted DOB ≠ stored DOB | +0.50 |
| Submitted gender ≠ stored gender | +0.40 |
| Device differs from the customer's primary device | +0.15 |
| Category differs from the customer's usual category | +0.05 |

The result is clamped to a maximum of `1.0`.

### Auto-decisioning

| Risk | Confidence | Outcome |
|---|---|---|
| > 0.85 | > 0.85 | Auto-**blocked** |
| < 0.40 | < 0.40 | Auto-**approved** |
| otherwise | otherwise | Queued for manual review |

---

## Getting Started

### Prerequisites

- **Python 3.11+** (the notebook was developed on 3.13)
- **Node.js 18+**
- **PostgreSQL 14+**

### 1. Database

Create two databases — one for the app, one for the test suite:

```bash
createdb fraud_db
createdb fraudtest_db
```

Tables are created automatically on backend startup via `SQLModel.metadata.create_all`.

### 2. Backend

```bash
cd backend/webapp

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirement.txt
```

Create a `.env` file in `backend/webapp/` (see `.env.example`):

```dotenv
DB_URL=postgresql://postgres:password@localhost:5432/fraud_db
SECRET_KEY=replace-me-with-a-long-random-string
TOKEN_EXPIRES_IN=60
```

| Variable | Type | Description |
|---|---|---|
| `DB_URL` | string | SQLAlchemy PostgreSQL connection string |
| `SECRET_KEY` | string | HS256 signing key for JWTs — long and random |
| `TOKEN_EXPIRES_IN` | int | Access-token lifetime in **minutes** |

Run the server **from inside `backend/webapp`** (model artefacts are loaded from the relative path `saved_models/`):

```bash
uvicorn main:app --reload
```

Interactive docs: <http://localhost:8000/docs>

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

The dev server runs on <http://localhost:5173>, which is the only origin allowed by the backend's CORS configuration. The API base URL is read from `frontend/.env`:

```dotenv
VITE_API_URL=http://localhost:8000
```

### 4. Seed Some Data

A fresh database has no transactions, so the dashboard will be empty. The backend ships a synthetic generator that produces realistic customer behaviour with ~15% injected anomalies (amount spikes, unseen merchants, unseen devices, rapid bursts):

```bash
# Register and log in first to obtain a token
curl -X POST http://localhost:8000/auth/register \
  -H 'Content-Type: application/json' \
  -d '{"email":"analyst@example.com","name":"Analyst","password":"secret123"}'

TOKEN=$(curl -s -X POST http://localhost:8000/auth/token \
  -H 'Content-Type: application/json' \
  -d '{"email":"analyst@example.com","password":"secret123"}' | jq -r .access_token)

curl "http://localhost:8000/transactions/mock?count=500" \
  -H "Authorization: Bearer $TOKEN"
```

---

## API Reference

All routes except `/auth/register` and `/auth/token` require an `Authorization: Bearer <token>` header.

### Auth

| Method | Path | Description |
|---|---|---|
| `POST` | `/auth/register` | Create an account — `{ email, name, password }` |
| `POST` | `/auth/token` | Log in, returns `{ access_token, token_type }` |
| `GET` | `/auth/me` | Current user profile |

### Transactions

| Method | Path | Description |
|---|---|---|
| `GET` | `/transactions/` | Paginated list, newest first (`page`, `limit` ≤ 100) |
| `POST` | `/transactions/` | Score and store a transaction |
| `GET` | `/transactions/mock` | Generate `count` synthetic transactions (1–5000) |

`POST /transactions/` body:

```json
{
  "amount": 129.99,
  "time": "2026-08-29T14:12:00Z",
  "category": "es_tech",
  "merchant_name": "BestBuy",
  "device_name": "Phone",
  "customer_id": 42,
  "customer_dob": "1991-04-17",
  "customer_gender": "M",
  "model_key": "log"
}
```

`time` may be omitted (defaults to now) but must be **after** `SIMULATION_START` and after the customer's last transaction.

### Reviews

| Method | Path | Description |
|---|---|---|
| `POST` | `/review/{transaction_id}` | Analyst decision — `{ "status": "approved" \| "blocked" }` |

A transaction that already carries a non-null review status returns `400`.

### Stats & Graphs

| Method | Path | Returns |
|---|---|---|
| `GET` | `/stats/dashboard` | `avg_amount_24h`, `txn_count_24h`, `high_conf_high_risk_txn_count` |
| `GET` | `/stats/visualization` | `avg_risk_score_24h`, `avg_conf_score_24h` |
| `GET` | `/graphs/risk-over-time` | `[{ x: timestamp, y: risk_score }]` |
| `GET` | `/graphs/conf-over-time` | `[{ x: timestamp, y: confidence_score }]` |
| `GET` | `/graphs/conf-over-risk` | `[{ x: risk_score, y: confidence_score }]` |

---

## Data Model

| Table | Purpose |
|---|---|
| `users` | Analyst accounts (email, name, Argon2/bcrypt hash, UUID) |
| `customers` | Identity plus Welford running statistics: `avg_amount` / `amount_M2`, `avg_time_between_txn` / `time_M2`, `avg_device_freq` / `device_M2`, counters |
| `merchants` | Name and global frequency |
| `devices` | Name and global frequency |
| `transactions` | Amount, time, category, FKs, `risk_score`, `confidence_score`, optional `review_id` |
| `reviews` | Decision (`approved` / `blocked`), reviewing user, timestamp — auto-created reviews have a null `user_uuid` |
| `customer_devices` | Per-customer device usage frequency |
| `customer_categories` | Per-customer category usage frequency |

Categories follow the BankSim taxonomy (`es_food`, `es_health`, `es_tech`, `es_travel`, …), which is why the enum values carry the `es_` prefix.

---

## Testing

The suite runs against a **separate database** and drops/recreates all tables on each session.

```bash
cd backend/webapp
cp .env.test.local.example .env.test.local   # then fill in the values
pip install pytest
pytest
```

`.env.test.local` must point `DB_URL` at your test database (e.g. `fraudtest_db`) — never at the development database, since `conftest.py` calls `drop_all` on startup.

---

## Model Training

Training lives entirely in `backend/ai/datawork_modeling.ipynb`. See **[`backend/ai/ReadMe.md`](backend/ai/ReadMe.md)** for the full walkthrough: dataset descriptions, feature engineering, SMOTE handling of the ~1.2% fraud rate, evaluation metrics, and reproducibility notes (`random_state=42` throughout).

In short:

```bash
unzip bs140513_032310.zip -d data/
unzip train_transaction.zip -d data/
unzip train_identity.zip -d data/

pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn jupyter
jupyter notebook backend/ai/datawork_modeling.ipynb
```

The notebook writes its artefacts to `backend/ai/saved_models/`. To deploy a retrained model, copy them over `backend/webapp/saved_models/` and restart the API — `feature_columns.json` and `feature_engineering_constants.json` must be copied alongside the `.joblib` files or the runtime feature vector will not line up.

---

## Troubleshooting

**`FileNotFoundError: saved_models/log_model.joblib` on startup**
`utils/load_components.py` uses paths relative to the working directory. Start uvicorn from `backend/webapp`, not from the repository root.

**`pip install -r requirement.txt` fails with a decoding or "Invalid requirement" error**
`requirement.txt` is stored as UTF-16. Convert it first:

```bash
python -c "open('req.txt','w').write(open('requirement.txt',encoding='utf-16').read())"
pip install -r req.txt
```

**CORS errors in the browser**
`main.py` allows only `http://localhost:5173`. If Vite picks a different port (or you use `--host` and hit the machine's LAN address), add that origin to the `origins` list.

**`400 Cannot make a transaction before simulation time`**
`SIMULATION_START` defaults to seven days before process start. Transactions must be timestamped after it, and after the customer's most recent transaction. Restarting the backend moves the window forward, so historical seed data can become invalid.

**Dashboard KPIs all read zero**
`/stats/*` aggregates over the last 24 hours only. Generate fresh transactions via `/transactions/mock`.
