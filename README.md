# Store Intelligence Platform

> AI-assisted retail analytics platform built for the **Purplle Engineering Hiring Challenge**. Processes anonymised CCTV footage and surfaces real-time operational insights — visitor analytics, conversion funnels, queue monitoring, heatmaps, and POS-linked metrics.

---

## North Star Metric

```
Offline Store Conversion Rate = visitors who completed billing ÷ total unique visitors
```

---

## Features

- **Visitor Detection & Tracking** — YOLOv8n + ByteTrack with re-entry handling via appearance fingerprinting
- **Staff/Customer Classification** — lightweight heuristics to filter out staff from visitor counts
- **Queue Monitoring** — depth estimation, dwell persistence, and abandonment detection
- **Conversion Funnel Analytics** — zone-level drop-off tracking end-to-end
- **Zone Heatmaps** — spatial dwell aggregation across store layout
- **POS Correlation** — links behavioural events to transaction data
- **Idempotent Event Ingestion** — safe to replay event streams without duplicate inflation
- **React + Vite Dashboard** — live web UI with 4 pages
- **Terminal Dashboard** — rich CLI view for quick ops monitoring
- **Dockerised Deployment** — single `docker compose up` to run everything

---

## Architecture

```
CCTV Clips
    │
    ▼
YOLOv8n Detection
    │
    ▼
ByteTrack Tracking + Re-ID
    │
    ▼
Structured Event Stream
    │
    ▼
POST /events/ingest
    │
    ▼
SQLite Analytics Store
    │
    ├── /metrics
    ├── /funnel
    ├── /heatmap
    ├── /anomalies
    └── /health
    │
    ▼
React Dashboard + Terminal Dashboard
```

---

## Quick Start (Local)

### 1. Clone the Repository

```bash
git clone <repo-url>
cd store-intelligence
```

### 2. Install Git LFS (Required)

The CCTV clips are stored via Git LFS. Skipping this step leaves `.mp4` files as tiny pointer files and causes OpenCV/FFmpeg to fail with `moov atom not found`.

```bash
# macOS
brew install git-lfs

# Linux
sudo apt install git-lfs

# Windows
winget install GitHub.GitLFS
```

Then pull the actual footage:

```bash
git lfs install
git lfs pull
```

### 3. Create a Virtual Environment

```bash
# Linux / macOS
python3 -m venv .venv
source .venv/bin/activate

# Windows PowerShell
python -m venv .venv
.venv\Scripts\activate

# Windows Git Bash
python -m venv .venv
source .venv/Scripts/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt \
            -r requirements-pipeline.txt \
            -r requirements-dashboard.txt
```

### 5. Start the Backend API

```bash
bash start.sh --api-only
```

| URL | Purpose |
|-----|---------|
| `http://localhost:8000` | API base |
| `http://localhost:8000/docs` | Swagger UI |
| `http://localhost:8000/health` | Health check |

### 6. Start the Web Dashboard

```bash
cd web
npm install
npm run dev
```

Dashboard: `http://localhost:5173`

---

## Docker Setup

```bash
docker compose up --build
```

Optional profiles:

```bash
docker compose --profile dashboard up   # include web dashboard
docker compose --profile pipeline up    # include detection pipeline
```

Pre-generated event streams under `events/` are auto-seeded at startup.

---

## Detection Pipeline

### Single Clip

```bash
python pipeline/detect.py \
    --video "Updated-resorces/Store 1/CAM 1 - zone.mp4" \
    --store-id STORE_BLR_001 \
    --camera-id CAM_ENTRY_01 \
    --layout store_layout.json \
    --output events/output.jsonl \
    --clip-start 2026-04-10T10:00:00Z \
    --api-url http://localhost:8000
```

### Full Store Processing

```bash
bash pipeline/run.sh --store 1
bash pipeline/run.sh --store 2
```

### Batch Event Ingestion

```bash
python pipeline/ingest_batch.py \
    --events events/output.jsonl \
    --api-url http://localhost:8000 \
    --batch-size 500
```

---

## API Reference

**Base URL:** `http://localhost:8000`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/events/ingest` | Batch event ingestion |
| `GET` | `/stores/{id}/metrics` | Visitor + conversion metrics |
| `GET` | `/stores/{id}/funnel` | Funnel analytics |
| `GET` | `/stores/{id}/heatmap` | Zone heatmap + dwell |
| `GET` | `/stores/{id}/anomalies` | Queue/conversion anomalies |
| `GET` | `/stores/{id}/cameras` | Camera-level analytics |
| `GET` | `/stores/{id}/pos` | POS analytics |
| `GET` | `/health` | Feed + service health |

**Example:**

```bash
curl "http://localhost:8000/stores/STORE_BLR_001/metrics?date=2026-04-10"
```

---

## Dashboard

The React dashboard visualises:

- Unique visitors and conversion rate
- Queue depth and revenue metrics
- Camera activity and heatmap analytics
- Funnel drop-offs and zone dwell time
- Re-entry tracking

**Pages:** Dashboard · Cameras · Analytics · POS Sales

### Terminal Dashboard

```bash
python dashboard/live.py \
    --store-id STORE_BLR_001 \
    --api-url http://localhost:8000
```

Shows visitor count, conversion rate, queue depth, top dwell zones, active anomalies, and funnel metrics in the terminal.

---

## Running Tests

```bash
pip install -r requirements-test.txt
pytest
```

Specific suites:

```bash
pytest tests/test_pipeline.py -v
pytest tests/test_metrics.py -v
pytest tests/test_anomalies.py -v
```

Coverage report:

```bash
pytest --cov=app --cov=pipeline --cov-report=html
```

Test coverage includes: event ingestion, deduplication, zero-purchase stores, re-entry handling, anomaly generation, empty store periods, and health endpoint validation.

---

## Engineering Notes

### Why YOLOv8n?

Best latency/accuracy tradeoff for CPU-based real-time inference. The challenge prioritises engineering judgement and operational reliability over benchmark-heavy model selection.

### Re-entry Handling

The pipeline combines ByteTrack temporal continuity, torso HSV histograms, appearance fingerprinting, and cosine similarity matching to suppress duplicate visitor inflation during short exits and re-entries.

### Queue Detection

Queue anomalies are estimated using billing-zone occupancy, dwell persistence, rolling queue depth, and abandonment heuristics — lightweight but stable enough for operational signals.

### Frame Skipping

Running inference on every frame saturated CPU during testing. `FRAME_STEP=3` is the default compromise between real-time responsiveness, stable tracking, and acceptable event fidelity.

---

## Real Issues Encountered

**Git LFS pointer files** — Downloading via ZIP gave invalid `.mp4` pointer files instead of actual clips. Fixed with `git lfs install && git lfs pull`.

**Windows venv paths** — Startup scripts assumed Unix paths (`.venv/bin/python`), which break under Git Bash where Python lives at `.venv/Scripts/python.exe`. Validated and fixed across PowerShell, Git Bash, and Docker.

---

## Project Structure

```
store-intelligence/
├── pipeline/           # Detection + ingestion scripts
├── app/                # FastAPI backend
├── web/                # React + Vite dashboard
├── dashboard/          # Terminal dashboard
├── tests/              # Test suites
├── docs/               # DESIGN.md, CHOICES.md
├── events/             # Pre-generated event streams
├── Updated-resorces/   # CCTV footage (via Git LFS)
├── docker-compose.yml
├── start.sh
└── README.md
```

Detailed architecture and engineering decisions: [`docs/DESIGN.md`](docs/DESIGN.md) · [`docs/CHOICES.md`](docs/CHOICES.md)

---

## AI Usage

Claude and ChatGPT were used for evaluating architecture tradeoffs, refining schema design, reviewing edge cases, debugging deployment issues, and validating real-time analytics behaviour.

All final implementation decisions, debugging, testing, and tradeoff evaluations were manually reviewed and validated locally.

---

> Built exclusively for the Purplle Engineering Hiring Challenge. CCTV footage is anonymised and challenge-scoped only.
