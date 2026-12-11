# AI-Powered Cyber Threat Intelligence System Using NLP and FastAPI

## Introduction

The **AI-Powered Cyber Threat Intelligence System** is an end-to-end platform that ingests unstructured cybersecurity reports, advisories, and incident logs, extracts Indicators of Compromise (IOCs), classifies threat categories using Machine Learning, predicts explainable severity levels, and persists historical intelligence in a relational database for interactive SOC analytics.

## Features

- **NLP Preprocessing & Defanged IOC Refanging**: Normalizes text, converts defanged indicators (`hxxp://`, `[.]`) back to standard form, and preserves security tokens such as CVE IDs and IPv4 addresses.
- **Automated IOC Extraction (NER + Regex)**: Extracts IPv4 addresses, URLs, domains, CVE identifiers, non-overlapping MD5/SHA1/SHA256 hashes, malware families, and threat actors.
- **ML Threat Classification**: `TfidfVectorizer` + `LogisticRegression` pipeline trained on a documented 70-sample dataset (`data/threat_training_dataset.csv`) across 7 categories (`Phishing`, `Malware`, `Ransomware`, `Advanced Persistent Threat (APT)`, `Vulnerability Exploitation`, `DDoS`, `Other`).
- **Explainable Severity Prediction**: Assigns `Critical`, `High`, `Medium`, or `Low` severity with a `0.0–1.0` risk score and factor-by-factor breakdown.
- **Relational Persistence**: SQLAlchemy 2.x ORM (`ThreatRecord` and `ExtractedIOC` with cascade delete) backed by SQLite locally.
- **SOC Command Dashboard**: Dark-themed responsive web interface with sidebar navigation, KPI cards, live threat analyzer, Chart.js analytics, CSV batch upload, and searchable threat repository.

## Technology Stack

- **Backend**: Python 3.11+, FastAPI, Uvicorn, Pydantic v2
- **Database**: SQLAlchemy 2.x, SQLite (with optional PostgreSQL extension)
- **NLP & ML**: spaCy, Scikit-learn, Joblib
- **Frontend**: HTML5, CSS3, JavaScript (ES6+), Chart.js
- **Testing & Deployment**: Pytest, pytest-cov, Docker, Docker Compose

## Project Structure

```text
cti-nlp-system/
├── backend/
│   ├── main.py                # FastAPI entry point, logging, CORS, exception handlers
│   ├── config.py              # Environment configuration
│   ├── schemas.py             # Pydantic validation schemas
│   ├── preprocessing.py       # Text normalization, refanging & spaCy tokenization
│   ├── threat_ner.py          # IOC regex & spaCy EntityRuler extraction
│   ├── classifier.py          # TF-IDF + Logistic Regression classifier
│   ├── severity_predictor.py  # Explainable severity scoring
│   └── routes/
│       ├── analytics.py       # GET /analytics
│       ├── health.py          # GET /health
│       └── threats.py         # /analyze, /threats, /upload_csv
├── database/
│   ├── database.py            # SQLAlchemy engine & session factory
│   ├── models.py              # ThreatRecord & ExtractedIOC ORM models
│   └── services.py            # CRUD & analytics queries
├── frontend/
│   ├── index.html             # SOC Command Center UI
│   ├── style.css              # Responsive dark navy/cyan theme
│   └── script.js              # REST API integration & Chart.js charts
├── data/
│   ├── threat_training_dataset.csv
│   ├── sample_threats.csv
│   └── DATASET.md
├── docs/
│   └── DEPLOYMENT.md
├── models/                    # Saved .joblib model & metadata
├── scripts/
│   └── train_model.py
├── tests/                     # Pytest unit & integration tests
├── requirements.txt
├── .env.example
├── .gitignore
├── .dockerignore
├── Dockerfile
├── docker-compose.yml
└── README.md
```

## Installation

```bash
cd cti-nlp-system
python -m venv .venv
# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# Linux/macOS:
# source .venv/bin/activate

pip install -r requirements.txt
python -m spacy download en_core_web_sm  # Optional (falls back to spacy.blank("en"))
cp .env.example .env
```

## Running Locally

1. **(Optional) Train the classifier** (also auto-trains on first startup):
   ```bash
   python scripts/train_model.py
   ```
2. **Start the FastAPI server**:
   ```bash
   uvicorn backend.main:app --reload --host 127.0.0.1 --port 8000
   ```
3. **Access the application**:
   - SOC Dashboard: `http://127.0.0.1:8000/`
   - Swagger API Docs: `http://127.0.0.1:8000/docs`
   - Health Check: `http://127.0.0.1:8000/health`

## Docker Instructions

```bash
cd cti-nlp-system
docker compose up --build
```

See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for production profile options (PostgreSQL & Redis) and security hardening.

## API Documentation

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/analyze` | Analyze threat text, extract IOCs, classify, score severity, and persist |
| `GET` | `/threats` | List historical threats with `skip`, `limit`, `category`, `severity`, `search` |
| `GET` | `/threats/{id}` | Retrieve a single threat record with IOCs and severity explanation |
| `DELETE` | `/threats/{id}` | Delete a threat record and cascade-delete linked IOCs |
| `GET` | `/analytics` | Retrieve aggregate threat counts, distributions, and recent activity |
| `POST` | `/upload_csv` | Batch-analyze a CSV file and return processed, skipped, and failed counts |
| `GET` | `/health` | Verify API, database, and ML model readiness |

Interactive OpenAPI/Swagger documentation is available at `/docs`.

## Testing Instructions

Run all unit and API integration tests with coverage:

```bash
cd cti-nlp-system
python -m pytest -v --cov=backend --cov=database --cov-report=term-missing
```

## Known Limitations

- **Model predictions are probabilistic**: Threat category and severity outputs are ML/heuristic estimates trained on a compact 70-sample dataset, not verified threat attribution or incident assessments.
- **Entity extraction scope**: Malware and APT actor recognition relies on regex + spaCy `EntityRuler` dictionaries; novel malware names outside the list require expanding `KNOWN_MALWARE_FAMILIES` or training a custom NER model.
- **SQLite concurrency**: SQLite is ideal for local/single-instance execution; high-concurrency production deployments should switch `DATABASE_URL` to PostgreSQL.
