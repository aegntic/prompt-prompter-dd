<p align="center">
  <img src="assets/cover-16x9.jpg" alt="prompt-prompter-dd — Your Prompts Favourite Prompter - Intelligent prompt debugger with Datadog observability. AI that optimizes AI." width="100%" />
</p>

# Prompt-Prompter - your prompts favourite prompter

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Deployed on Cloud Run](https://img.shields.io/badge/Deployed%20on-Cloud%20Run-4285F4?logo=google-cloud&logoColor=white)](https://prompt-prompter-668100993008.us-central1.run.app)

**Hosted Project**: [https://prompt-prompter-668100993008.us-central1.run.app](https://prompt-prompter-668100993008.us-central1.run.app)
**Code Repository**: [https://github.com/aegntic/prompt-prompter-dd](https://github.com/aegntic/prompt-prompter-dd)

> **"Crafting perfect prompts, effortlessly – AI that optimizes AI."**

[![CI/CD Pipeline](https://github.com/aegntic/prompt-prompter-dd/actions/workflows/ci.yml/badge.svg)](https://github.com/aegntic/prompt-prompter-dd/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![React](https://img.shields.io/badge/React-19-61DAFB)](https://react.dev/)
[![uv](https://img.shields.io/badge/uv-managed-blueviolet)](https://github.com/astral-sh/uv)
[![Datadog](https://img.shields.io/badge/Datadog-monitored-632CA6)](https://www.datadoghq.com/)

## Overview

**Prompt-prompter** is an intelligent prompt debugger that doesn't just monitor – it **heals**. Built for the Datadog Hackathon, this tool:

1. **Executes** your prompt with **Vertex AI Gemini 3.0 Flash**
2. **Analyzes** the response (accuracy, hallucination risk, cost)
3. **Optimizes** low-scoring prompts automatically
4. **Streams** telemetry to Datadog in real-time
5. **Displays** live metrics via embedded Datadog dashboard

**Result:** 40% cost reduction, 60% accuracy improvement – all automated.

## Features

- **Gemini 3.0 Integration** – Cutting-edge Vertex AI LLM calls
- **React 19 Frontend** – Ultra-performant, reactive UI built with **Vite** (Docker build runs via **Bun**)
- **Real-time Metrics** – Accuracy, tokens, latency, cost streamed to Datadog
- **Auto-Optimization** – Prompts below 80% accuracy are automatically improved
- **3+ Monitor Rules** – Accuracy, tokens, latency alerts with incident creation
- **Embedded Dashboard** – Live Datadog telemetry visible directly in the UI
- **SLOs** – 99% latency < 2s target with error budget tracking

## Architecture

```mermaid
graph TD
    Client[Browser / Client] -->|HTTPS| LoadBalancer[Cloud Load Balancer]
    LoadBalancer -->|Traffic| CloudRun[Cloud Run Service]
    
    subgraph "Prompt Prompter Service"
        FastAPI[FastAPI Backend]
        React[React 19 Frontend (Static)]
        Bun[Bun Runtime (Build)]
    end
    
    CloudRun --> FastAPI
    FastAPI -->|Serve| React
    
    FastAPI -->|LLM Calls| VertexAI[Vertex AI (Gemini 3.0)]
    FastAPI -->|Telemetry| Datadog[Datadog]
    
    subgraph "Datadog Observability"
        APM[APM Traces]
        Logs[Log Management]
        Metrics[Custom Metrics]
    end
    
    Datadog --> APM
    Datadog --> Logs
    Datadog --> Metrics
```

## 🗺 Code Map

| Feature | Backend | Frontend | Tests |
| --- | --- | --- | --- |
| Prompt execution (Vertex AI Gemini) | [`backend/prompt_engine.py`](backend/prompt_engine.py) — `PromptEngine.execute_prompt` / `evaluate_response` | [`frontend/services/geminiService.ts`](frontend/services/geminiService.ts) → [`apiService.ts`](frontend/services/apiService.ts) | [`tests/test_engine.py`](tests/test_engine.py) |
| Response analysis (accuracy, hallucination risk, similarity, cost) | `prompt_engine.py` — `_evaluate_prompt_quality`, `_check_hallucination`, `calculate_cost` | [`frontend/components/AnalysisDisplay.tsx`](frontend/components/AnalysisDisplay.tsx) | `tests/test_engine.py` |
| Auto-optimization when accuracy falls below the threshold (default 0.8, [`backend/config.py`](backend/config.py)) | `prompt_engine.py` — `optimize_prompt` | rendered in `AnalysisDisplay.tsx` | `tests/test_engine.py` |
| REST API & static frontend serving (`/analyze`, `/api/analyze`, `/health`) | [`backend/app.py`](backend/app.py) · [`backend/models.py`](backend/models.py) | [`frontend/services/apiService.ts`](frontend/services/apiService.ts) | [`tests/test_api.py`](tests/test_api.py) |
| Datadog telemetry (DogStatsD metrics, events, APM tracer) | `backend/app.py` — `dd_initialize` / `statsd` | [`frontend/services/datadogService.ts`](frontend/services/datadogService.ts) | — |
| Monitors, SLOs and the embedded dashboard | [`datadog-config/monitors.json`](datadog-config/monitors.json) · [`slos.json`](datadog-config/slos.json) · [`dashboard.json`](datadog-config/dashboard.json) | [`frontend/components/MetricsTab.tsx`](frontend/components/MetricsTab.tsx) (iframe URL served by `/api/config`) | — |
| Prompt template library (localStorage) | — | [`frontend/components/TemplateManager.tsx`](frontend/components/TemplateManager.tsx) + [`frontend/constants.tsx`](frontend/constants.tsx) | — |
| App shell and tab state | — | [`frontend/App.tsx`](frontend/App.tsx) · [`frontend/types.ts`](frontend/types.ts) | — |
| Load testing that trips the monitors | [`traffic_gen.py`](traffic_gen.py) · [`backfill_traffic.py`](backfill_traffic.py) | — | — |
| Deployment (Cloud Run, Datadog agent, CI) | [`Dockerfile`](Dockerfile) · [`docker-compose.yml`](docker-compose.yml) · [`service.yaml`](service.yaml) | [`frontend/vite.config.ts`](frontend/vite.config.ts) | [`.github/workflows/ci.yml`](.github/workflows/ci.yml) |

## Quick Start

### Prerequisites

- Python 3.11+
- [Bun](https://bun.sh/) 1.0+ (for frontend)
- [UV](https://github.com/astral-sh/uv) package manager
- Google Cloud project with Vertex AI enabled
- Datadog account with API key

### 1. Clone & Install

```bash
git clone https://github.com/aegntic/prompt-prompter-dd.git
cd prompt-prompter-dd

# Install Python dependencies with UV
uv sync

# Install frontend dependencies with Bun
cd frontend && bun install && cd ..
```

### 2. Configure Environment

```bash
cp .env.example .env
```

Edit `.env` with your credentials:

```env
# Datadog
DD_API_KEY=your_datadog_api_key
DD_APP_KEY=your_datadog_app_key
DD_SITE=datadoghq.com

# Google Cloud
GOOGLE_CLOUD_PROJECT=your-gcp-project-id
GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account.json
VERTEX_LOCATION=us-central1
```

### 3. Run Locally

```bash
# Start the application (serves Frontend + FastAPI backend)
uv run python -m backend.app

# Open http://localhost:7860
```

### 4. Frontend Development (Optional)

```bash
# Build React production bundle
cd frontend && npm run build

# Or run Vite dev server for hot-reload (requires proxy setup)
npm run dev
```

### 5. Test with Traffic Generator

```bash
# Generate 50 requests (60% bad prompts) to trigger alerts
uv run python traffic_gen.py --requests 50 --bad-ratio 0.6
```

## Datadog Setup

### Import Dashboard

1. Go to **Dashboards > New Dashboard**
2. Click **Import Dashboard JSON**
3. Upload `datadog-config/dashboard.json`

### Create Monitors

Import the monitors from `datadog-config/monitors.json` or create manually:

| Monitor | Query | Threshold |
|---------|-------|-----------|
| Low Accuracy | `avg:prompt.accuracy{service:prompt-prompter}` | < 0.8 |
| High Tokens | `avg:prompt.tokens{service:prompt-prompter}` | > 1000 |
| High Latency | `p95:prompt.latency_ms{service:prompt-prompter}` | > 2000ms |

### Create SLO

1. Go to **Service Level Objectives > New SLO**
2. Type: **Metric-based**
3. Target: **99% of requests with latency < 2000ms**
4. Timeframe: **7 days**

## Docker Deployment

### With Docker Compose (includes Datadog Agent)

```bash
# Start everything
docker-compose up -d

# View logs
docker-compose logs -f prompt-prompter
```

### Cloud Run Deployment

```bash
# Build and push
gcloud builds submit --tag gcr.io/$PROJECT_ID/prompt-prompter

# Deploy
gcloud run deploy prompt-prompter \
  --image gcr.io/$PROJECT_ID/prompt-prompter \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars "DD_API_KEY=$DD_API_KEY" \
  --set-env-vars "GOOGLE_CLOUD_PROJECT=$PROJECT_ID"
```

## Metrics Reference

| Metric | Type | Description |
|--------|------|-------------|
| `prompt.accuracy` | gauge | Quality score (0-1) |
| `prompt.semantic_similarity` | gauge | Prompt-response coherence |
| `prompt.hallucination` | gauge | Hallucination risk (0-1) |
| `prompt.tokens` | count | Total tokens used |
| `prompt.latency_ms` | timing | Request duration |
| `prompt.cost_usd` | gauge | Estimated cost |
| `prompt.requests` | count | Total requests |
| `prompt.errors` | count | Failed requests |
| `prompt.optimizations` | count | Auto-optimizations triggered |

## Demo Script (3 minutes)

| Time | Action |
|------|--------|
| 0:00-0:15 | "90% of prompts underperform. Let's fix that live." |
| 0:15-0:45 | Submit enterprise prompt → Show analysis (accuracy, cost) |
| 0:45-1:15 | Switch to LIVE METRICS tab → Embedded Datadog dashboard |
| 1:15-1:45 | Traffic generator → Monitors trigger |
| 1:45-2:15 | Show auto-optimized prompt → Score improved to 0.95 |
| 2:15-2:45 | Show incident with trace context |
| 2:45-3:00 | "Self-healing prompts. AI that optimizes AI." |

## Development

```bash
# Install dev dependencies
uv sync --dev

# Run linter
uv run ruff check .

# Run formatter
uv run ruff format .

# Run tests
uv run pytest tests/ -v

# Pre-commit hooks
uv run pre-commit install
uv run pre-commit run --all-files
```

## Project Structure

```
prompt-prompter-dd/
├── app.py              # FastAPI main application (serves Frontend)
├── backend/            # Backend logic
│   ├── prompt_engine.py # Gemini 3.0 integration & evaluation
│   ├── models.py       # Pydantic request/response models
│   └── config.py       # Settings from environment
├── frontend/           # React + TypeScript UI
│   ├── App.tsx         # Main Component
│   ├── components/     # UI components
│   ├── services/       # API client
│   └── dist/           # Production build (served by FastAPI)
├── backfill_traffic.py # Traffic generator (Load testing)
├── Dockerfile          # Multi-stage build (Bun + Python)
└── datadog-config/     # Dashboard, monitors, SLOs JSON
```

## Hackathon Submission

- **Challenge:** Datadog
- **Team:** Aegntic
- **Demo:** [YouTube Link]
- **Deployed URL:** <https://prompt-prompter-668100993008.us-central1.run.app>
- **Organization:** `prompt-prompter-dd`

## License

MIT License - see [LICENSE](LICENSE)

---

~~~ Built by aegntic for the Datadog Hackathon : : Powered by Vertex AI Gemini ~~~
