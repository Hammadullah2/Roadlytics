<div align="center">

# 🛰️ Roadlytics

### AI-driven road quality & connectivity assessment from satellite imagery

Roadlytics fetches Sentinel-2 satellite imagery, segments the road network, classifies road
condition, analyses connectivity, and surfaces everything on a live interactive map — so remote
and rural road infrastructure can be assessed without a ground survey.

<br>

![Go](https://img.shields.io/badge/Go-1.25-00ADD8?logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Celery-009688?logo=fastapi&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-DeepLabV3-EE4C2C?logo=pytorch&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Status](https://img.shields.io/badge/status-Final%20Year%20Project-blueviolet)

<em>Final Year Project · School of Mathematics & Computer Science, IBA Karachi</em>

</div>

---

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [How it works](#how-it-works)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Repository structure](#repository-structure)
- [Getting started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Quick start with Docker](#quick-start-with-docker)
  - [Full setup](#full-setup)
  - [Running locally without Docker](#running-locally-without-docker)
- [The ML pipeline, standalone](#the-ml-pipeline-standalone)
- [Documentation](#documentation)
- [Team](#team)
- [Acknowledgements](#acknowledgements)
- [License](#license)

---

## Overview

Rural and remote road networks are costly and slow to survey on the ground, which leaves planners
without the data they need to prioritise maintenance and investment. **Roadlytics** closes that gap
by turning freely available satellite imagery into actionable road-condition and connectivity data.

Given an area of interest, the platform:

1. **Fetches** the least-cloudy recent Sentinel-2 scene for the region.
2. **Segments** the road network from the imagery with a deep-learning model.
3. **Classifies** each road segment as *Good*, *Damaged* or *Unpaved*.
4. **Analyses** connectivity as a graph (centrality, connected components, reachability).
5. **Reports** results as an interactive map, downloadable GIS layers and a PDF.

It was built as a Final Year Project with a focus on **rural Sindh, Pakistan**, but the pipeline is
region-agnostic.

---

## Features

- 🛰️ **Automated imagery ingestion** — SentinelHub integration with cloud-cover filtering and
  least-cloudy scene selection.
- 🧠 **Deep-learning road extraction** — DeepLabV3 segmentation with an OpenStreetMap-mask fallback.
- 🛣️ **Condition classification** — EfficientNet-B0 (with a K-Means baseline) labels roads
  *Good / Damaged / Unpaved*.
- 🕸️ **Connectivity analysis** — NetworkX graph construction, centrality and connected-component
  metrics over the extracted network.
- 🗺️ **Interactive dashboard** — React + Leaflet map with GeoJSON overlays, projects, processing
  jobs and reports.
- ⚡ **Real-time progress** — Celery background jobs stream live status to the UI over WebSockets.
- 📄 **GIS-ready exports** — GeoTIFF masks, shapefiles, GraphML topology, CSVs and a PDF report.
- 🔐 **Auth & multi-tenancy** — Supabase Auth (email + Google OAuth), admin approval flow and
  Postgres Row-Level Security.
- 🐳 **One-command Docker setup** — the whole stack (and all native GDAL dependencies) runs in
  containers.

---

## How it works

The ML pipeline runs in six stages:

| Stage | Name | What happens |
|:---:|---|---|
| **P1–P2** | Preprocess | Validate, reproject to EPSG:32642, cloud-mask and normalise imagery |
| **P3** | Segment | Road-pixel segmentation (DeepLabV3), sliding-window inference |
| **P4** | Classify | Per-segment condition classification (EfficientNet-B0 / K-Means) |
| **P5** | Graph | Build a road graph, compute centrality & connected components |
| **P6** | Report | Generate thematic maps, a PDF report and shapefile exports |

See [`docs/ml-pipeline/ML_PIPELINE_REFERENCE.md`](docs/ml-pipeline/ML_PIPELINE_REFERENCE.md) and
[`docs/inference-server.md`](docs/inference-server.md) for the full reference.

---

## Architecture

<div align="center">

![Roadlytics architecture](docs/assets/architecture.svg)

</div>

A React dashboard talks to a Go API over REST + WebSocket. The Go backend orchestrates inference
jobs via goroutines and persists everything to Supabase. The Python inference server pulls imagery
from SentinelHub, runs the `road_pipeline` ML stages on Celery workers, and writes results back to
Supabase for the UI to render.

| Service | Tech | Default port |
|---|---|:---:|
| Frontend | React 18 · Vite 5 · TypeScript · Leaflet | 5173 |
| Backend | Go 1.25 · chi · gorilla/websocket | 8080 |
| Inference server | FastAPI · Celery · Python 3.10 | 8000 |
| Task broker | Redis 7 | 6379 |
| Database | Supabase (managed PostgreSQL) | — |

Deeper dives live in [`docs/architecture/`](docs/architecture).

---

## Tech stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, Vite 5, TypeScript, Tailwind CSS, Leaflet / React-Leaflet, Zustand, React Router |
| **Backend** | Go 1.25, chi router, gorilla/websocket, JWT auth |
| **Inference** | Python 3.10, FastAPI, Celery, Redis, Uvicorn |
| **Machine learning** | PyTorch, DeepLabV3 (segmentation), EfficientNet-B0 (classification), NetworkX |
| **Geospatial** | Rasterio, GeoPandas, Shapely, Pyproj, GDAL |
| **Data & auth** | Supabase (PostgreSQL, Auth, Storage, Row-Level Security) |
| **Imagery** | SentinelHub (Sentinel-2 L2A), OpenStreetMap |
| **Infrastructure** | Docker, Docker Compose |

---

## Repository structure

```
Roadlytics/
├── backend/                  Go API — chi router, Supabase, WebSocket, goroutine orchestrator
├── frontend/                 React 18 + Vite 5 + TypeScript dashboard (Leaflet map)
├── inference_server_project/ FastAPI + Celery inference server (P1–P6 pipeline)
├── road_pipeline/            Python ML pipeline package
│   ├── segmentation/         DeepLabV3 (deeplab) + OSM mask (osm)
│   ├── classification/       EfficientNet (efficientnet) + K-Means (kmeans)
│   └── postprocess/          Raster → vector → QGIS shapefiles
├── database/schemas/         SQL migrations 001–007 (schema, RLS, storage, auth, realtime)
├── notebooks/                Google Colab training & inference scripts
├── scripts/                  Helper scripts
├── docs/                     Architecture, API, ML and deployment docs
├── docker-compose.yml
├── .env.example
└── README.md
```

> `weights/` (model files) and `data/` (imagery) are not tracked in git — see
> [Full setup](#full-setup).

---

## Getting started

### Prerequisites

| Tool | Minimum version | Needed for |
|---|---|---|
| Git | any | cloning |
| Docker Desktop | 24+ | the recommended path (includes Compose v2) |
| Go | 1.25 | local non-Docker dev only |
| Node.js | 20 | local non-Docker dev only |
| Python | 3.10 | local non-Docker dev only |
| Supabase account | — | database & auth (free tier works) |

### Quick start with Docker

Frontend + backend only, no ML inference — the fastest way to see the app:

```bash
git clone https://github.com/Hammadullah2/Roadlytics.git
cd Roadlytics
cp .env.example .env     # fill in your Supabase values (see Full setup)
docker compose up --build
```

- Frontend → <http://localhost:5173>
- Backend health → <http://localhost:8080/api/v1/health>

No `weights/` folder or SentinelHub credentials are needed for this mode. For the full ML stack, see
below.

### Full setup

<details>
<summary><strong>1 · Obtain model weights</strong></summary>

Model weight files are too large for GitHub. Request them by email:
**hammad23bh@gmail.com**, then place them here:

```
Roadlytics/
└── weights/
    ├── road segmentation.pth      # DeepLabV3 segmentation model (~192 MB)
    └── road_condition_model.pth   # EfficientNet classification model (~30 MB)
```

The inference server will not start without these files.

</details>

<details>
<summary><strong>2 · Set up Supabase</strong></summary>

1. Create a free project at [supabase.com](https://supabase.com).
2. In **SQL Editor**, run the migrations in order:
   `001_initial_schema.sql` → `002_supabase_setup.sql` → `003_rls_policies.sql` →
   `004_storage_policies.sql` → `005_auth_triggers.sql` → `006_realtime.sql` →
   `007_admin_settings.sql` (all under `database/schemas/`).
3. In **Storage**, create three **private** buckets: `geojson-uploads`, `satellite-images`,
   `reports`.

</details>

<details>
<summary><strong>3 · Configure environment variables</strong></summary>

```bash
cp .env.example .env
```

Fill in every value in `.env`:

**Supabase** (Dashboard → Settings → API / Database)

| Variable | Where to find it |
|---|---|
| `DATABASE_URL` | Database → Connection string (Transaction mode) |
| `SUPABASE_URL` | API → Project URL |
| `SUPABASE_ANON_KEY` | API → anon / public key |
| `SUPABASE_SERVICE_ROLE_KEY` | API → service_role key |
| `SUPABASE_JWT_SECRET` | API → JWT Secret |

**Backend**

| Variable | Value |
|---|---|
| `PORT` / `SERVER_PORT` | `8080` |
| `SERVER_ENV` | `development` or `production` |
| `FRONTEND_URL` | `http://localhost:5173` (local) or your domain |
| `INTERNAL_SECRET` | output of `python -c "import secrets; print(secrets.token_hex(32))"` |

**Frontend** (embedded at build time)

| Variable | Value |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | same as `SUPABASE_URL` |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | same as `SUPABASE_ANON_KEY` |
| `NEXT_PUBLIC_API_URL` | `http://localhost:8080/api/v1` (local) or your domain |
| `NEXT_PUBLIC_WS_URL` | `ws://localhost:8080/ws` (local) or `wss://…` |
| `NEXT_PUBLIC_MAP_TILE_URL` | `https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png` |

**Inference server** (only with `--profile inference`)

| Variable | Value |
|---|---|
| `INFERENCE_SERVER_URL` | `http://inference:8000` |
| `INFERENCE_DEVICE` | `cpu` or `cuda` |
| `SH_CLIENT_ID` / `SH_CLIENT_SECRET` / `SH_INSTANCE_ID` | SentinelHub OAuth client ([dashboard](https://apps.sentinel-hub.com/dashboard)) |
| `PLANET_API_KEY` | Planet Labs key (optional fallback) |

</details>

<details>
<summary><strong>4 · Run the full ML stack</strong></summary>

Requires `weights/` populated (step 1) and SentinelHub credentials in `.env`:

```bash
docker compose --profile inference up --build
```

This starts `backend`, `frontend`, `inference` (FastAPI), `inference-worker` (Celery) and `redis`.

```bash
# Stop everything
docker compose --profile inference down

# Follow logs for one service
docker compose logs -f inference

# Rebuild one service after a code change
docker compose --profile inference up --build inference

# Full reset (removes volumes)
docker compose --profile inference down -v
```

</details>

### Running locally without Docker

<details>
<summary><strong>Backend, frontend & inference server without containers</strong></summary>

**Backend (Go)**
```bash
cd backend
go mod download
go run ./cmd/server          # → http://localhost:8080
```

**Frontend (React / Vite)**
```bash
cd frontend
npm install
npm run dev                  # → http://localhost:5173
```

**Inference server (Python / FastAPI)**
```bash
cd inference_server_project
pip install -r requirements.txt        # use a virtualenv

uvicorn inference_server.api:app --host 0.0.0.0 --port 8000 --reload
# in another terminal — the Celery worker:
celery -A inference_server.api:celery_app worker --loglevel=info --concurrency=1
```

Redis must be running (`docker run -d -p 6379:6379 redis:7-alpine`) with
`REDIS_URL=redis://localhost:6379/0` in your environment.

</details>

---

## The ML pipeline, standalone

The `road_pipeline` package can run on its own, without the full stack:

```bash
cd "training files python"

# Set the data root BEFORE importing (config.py reads it at import time)
export DRIVE_ROOT=/path/to/data          # Linux / macOS
# set DRIVE_ROOT=C:\path\to\data         # Windows CMD

python -m road_pipeline --segmenter osm --classifier kmeans
```

Outputs (GeoTIFF masks + QGIS-ready shapefiles) are written to `road_pipeline/output/`. For
GPU-accelerated runs, use the Colab script in `notebooks/` — mount your Drive and run all cells.

---

## Documentation

Full documentation lives in [`docs/`](docs) ([index](docs/README.md)):

| Topic | Start here |
|---|---|
| System architecture | [docs/architecture/system-overview.md](docs/architecture/system-overview.md) |
| API reference | [docs/api/endpoints.md](docs/api/endpoints.md) |
| ML pipeline | [docs/ml-pipeline/ML_PIPELINE_REFERENCE.md](docs/ml-pipeline/ML_PIPELINE_REFERENCE.md) |
| Inference server | [docs/inference-server.md](docs/inference-server.md) |
| First Docker run | [docs/deployment/first-run.md](docs/deployment/first-run.md) |
| Production deployment | [docs/deployment/production.md](docs/deployment/production.md) |

---

## Team

Built at the **School of Mathematics & Computer Science, IBA Karachi**.

| Role | Name |
|---|---|
| Developer | Ghulam Murtaza Tunio (27150) |
| Developer | Hammadullah Muazam (27033) |
| Developer | Isht Dev (27164) |
| Supervisor | Ms. Tasbiha Fatima |
| Co-supervisor | Mr. Abdul Wahab |

For model weights or questions: **hammad23bh@gmail.com**

---

## Acknowledgements

- [Sentinel-2](https://sentinel.esa.int/web/sentinel/missions/sentinel-2) imagery via
  [SentinelHub](https://www.sentinel-hub.com/).
- [OpenStreetMap](https://www.openstreetmap.org/) road data and map tiles.
- [DeepLabV3](https://arxiv.org/abs/1706.05587) and
  [EfficientNet](https://arxiv.org/abs/1905.11946) architectures.

---

## License

This project was developed as an academic Final Year Project. No formal open-source license has been
set yet — please contact the team before reusing or redistributing the code.
