# AI Threat Detection

**Hemadharshini** · Project guide and visual walkthrough

[![Python](https://img.shields.io/badge/Python-3.14+-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED?style=flat&logo=docker)](https://www.docker.com)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)](https://pytorch.org)

Follow a request from an nginx access log to a severity label in the React dashboard. The backend combines rule matches with three machine learning models so analysts can review suspicious HTTP activity.

[Quick start](#quick-start) · [Scoring walkthrough](#scoring-walkthrough) · [API](#api) · [Tests](#tests) · [Project structure](#project-structure)

![Four stages of detection from parsing nginx logs to dispatching alerts](assets/pipeline.gif)

## What it does

- Parses access logs and converts request attributes into numerical features.
- Checks for patterns associated with SQL injection, cross-site scripting, path traversal and other suspicious requests.
- Runs exported models with ONNX Runtime and blends the ensemble score with the rule score in hybrid mode.
- Displays event details, model status and a WebSocket alert feed for analysts.

The system assigns a severity to observed requests. A high score is a reason to investigate, not evidence that a request was blocked.

## Quick start

Install Docker with Compose v2. Extract the project and open a terminal in the directory containing [dev.compose.yml](dev.compose.yml).

1. Copy `.env.example` to `.env` with `Copy-Item .env.example .env` in PowerShell or `cp .env.example .env` on macOS and Linux. Keep any existing local configuration.
2. Replace the sample API key and database password. Keep the password in `DATABASE_URL` consistent with `POSTGRES_PASSWORD`. Keep `.env` out of version control.
3. Build and start the development services.

```bash
docker compose -f dev.compose.yml up -d --build
docker compose -f dev.compose.yml ps
```

| Open locally | What to check |
| --- | --- |
| [Dashboard](http://localhost:46969) | View statistics, threats and model status |
| [Health](http://localhost:36969/health) | Confirm that the API responds |
| [Readiness](http://localhost:36969/ready) | Check whether the service is ready |

The first startup may take longer while models initialize. Use `docker compose -f dev.compose.yml logs -f backend` to inspect progress. An empty dashboard can mean the log volume has no incoming requests.

### Local sample traffic

The [development log service](dev-log/compose.yml) provides an nginx source for the dashboard. With the development stack running, start the sample service and generate ordinary traffic using Python.

```bash
docker compose -f dev-log/compose.yml up -d
python dev-log/simulate.py normal -n 20
```

Normal requests may produce no alerts. Check request activity separately from high-severity findings.

## Scoring walkthrough

These animations illustrate the repository’s scoring functions with sample numbers. They are not live dashboard recordings or benchmark results.

### 1. Combine model scores

The [ingestion pipeline](backend/app/core/ingestion/pipeline.py) sets the default model weights. The [ensemble utilities](backend/app/core/detection/ensemble.py) calculate a weighted mean over available scores.

| Model | Sample normalized score | Weight | Contribution |
| --- | ---: | ---: | ---: |
| Autoencoder | 0.90 | 40% | 0.36 |
| Random Forest | 0.80 | 40% | 0.32 |
| Isolation Forest | 0.70 | 20% | 0.14 |
| **Ensemble** | | **100%** | **0.82** |

![Model weights produce an ensemble score of 0.82](assets/ensemble.gif)

### 2. Blend the model and rule scores

In hybrid mode, the default blend gives 70% weight to the ensemble and 30% to the rules. With a rule score of 0.60, the final score is **0.754**.

```text
(0.82 × 0.70) + (0.60 × 0.30) = 0.754
```

![Hybrid scoring example with a final high severity score of 0.754](assets/hybrid.gif)

### 3. Assign severity

The classifier assigns **LOW** below 0.50, **MEDIUM** from 0.50 up to but excluding 0.70, and **HIGH** at 0.70 or above. The animation shows the boundary cases.

![Four example events on either side of the medium and high thresholds](assets/severity.gif)

## Architecture

```mermaid
flowchart LR
    A[nginx logs] --> B[Parser]
    B --> C[Feature extraction]
    C --> D[Rule engine]
    C --> E[ONNX models]
    D --> F[Scoring]
    E --> F
    F --> G[Alert dispatcher]
    G --> H[(PostgreSQL)]
    G --> I[WebSocket alerts]
    H --> J[FastAPI]
    J --> K[React dashboard]
    I --> K
```

The backend uses FastAPI, PostgreSQL and Redis. Training code uses PyTorch and scikit-learn. The frontend uses React, TypeScript and Vite.

## API

The development API defaults to `http://localhost:36969`. Supply the configured `X-API-Key` header for protected endpoints.

| Method and path | Purpose |
| --- | --- |
| `GET /health` and `GET /ready` | Check service health and readiness |
| `GET /stats` | Inspect aggregate statistics |
| `GET /threats` | Browse filtered events |
| `GET /threats/{threat_id}` | Inspect an individual event |
| `GET /models/status` | Check detection mode and model metadata |
| `POST /models/retrain` | Request a training job |
| `POST /ingest/batch` | Submit a batch of log lines |
| `WS /ws/alerts` | Subscribe to live alerts |

## Tests

With the Python 3.14 backend environment and test dependencies installed, run these commands from the repository root.

```bash
cd backend
python -m pytest tests/test_ensemble.py -q
python -m pytest tests -q
```

The focused [ensemble tests](backend/tests/test_ensemble.py) cover normalization, partial model availability, score blending and severity boundaries.

## Project structure

| Directory | Contents |
| --- | --- |
| [backend/app](backend/app/) | FastAPI routes, log ingestion, features, scoring and alerts |
| [backend/ml](backend/ml/) | Data preparation, training, validation and ONNX export |
| [backend/tests](backend/tests/) | Unit and integration tests |
| [frontend/src](frontend/src/) | Dashboard, threat details and model pages |
| [dev-log](dev-log/) | Local nginx demo environment |
| [infra](infra/) | Container builds, nginx and Redis configuration |
| [assets](assets/) | Four animated walkthroughs for this guide |

## Stop the development services

If you started the sample log service, stop it first. These commands retain named volumes.

```bash
docker compose -f dev-log/compose.yml down
docker compose -f dev.compose.yml down
```

## License

Distributed under the [MIT License](LICENSE). Original copyright and source credits are preserved.
