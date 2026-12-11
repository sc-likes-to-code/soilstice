<div align="center">

<img src="public/logo.svg" alt="SOILSTICE" width="88" />

# SOILSTICE

### Precision environmental intelligence & crop rotation planning

*Auditable, evidence-backed agronomic decision support. No fabricated scores, no black boxes.*

[![Live](https://img.shields.io/badge/Live-soilstice.vercel.app-2ea44f?style=for-the-badge)](https://soilstice.vercel.app)

[![Next.js](https://img.shields.io/badge/Next.js-16.4.6-000000?style=flat-square&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Python](https://img.shields.io/badge/Python-3.11%20|%203.13-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Tests](https://img.shields.io/badge/tests-362%20pytest%20·%2027%20vitest-success?style=flat-square)](#testing)
[![License](https://img.shields.io/badge/license-proprietary-lightgrey?style=flat-square)](#license)

[Overview](#overview) · [Capabilities](#capabilities) · [Architecture](#architecture) · [Quick start](#quick-start) · [Data sources](#data-sources) · [Principles](#scientific-principles) · [Docs](#documentation)

</div>

---

## Overview

**SOILSTICE** is an agronomic intelligence platform for regenerative agriculture, soil health assessment and long-term crop rotation planning. It fuses multi-depth soil moisture, federal soil surveys, satellite crop history, elevation modeling and daily agrometeorology into one transparent view of a field.

Every output is traceable to its source. When data is missing or spatially uncalibrated, SOILSTICE **withholds the score and states exactly why**, rather than interpolating silently. Suitability follows Liebig's Law of the Minimum and peer-reviewed agronomic benchmarks.

| | |
| :--- | :--- |
| **For** | Farm operators, agronomists, agricultural researchers |
| **Does** | Field assessment · resilience scoring · crop suitability · multi-year rotation simulation |
| **Guarantees** | No fabricated values · typed missing-data reasons · explicit spatial support per metric |

---

## Capabilities

```mermaid
flowchart LR
    A[Meteomatics<br/>NASA POWER<br/>SSURGO · SRTM · CDL] --> B[Environmental<br/>Intelligence]
    B --> C[Resilience<br/>Composite]
    B --> D[Crop Suitability<br/>Engine]
    D --> E[Rotation Lab]
    C --> F[Field Report]
    D --> F
    E --> F
```

### Environmental intelligence
- **Four-depth soil moisture** from Meteomatics: `-5 cm` germination, `-15 cm` root zone, `-50 cm` subsoil, `-150 cm` deep storage.
- **Agrometeorology** from NASA POWER: precipitation, VPD, humidity, growing degree days, Penman-Monteith ET₀ and the seasonal water balance (P − ET₀).
- **Soil characterization** from USDA NRCS SSURGO: AWC, texture, organic matter, drainage class, pH, hydric status.
- **Terrain risk** from NASA SRTM 30 m: elevation, mean and P90 slope, RUSLE K-factor.
- **Cropland history** from USDA NASS CDL: five-year automated crop sequence classification.

### Agronomic resilience engine
Four equally weighted components (25% each) quantify a field's buffering capacity:

| Component | Drivers |
| :--- | :--- |
| **Soil water buffer** | AWC, root-zone depth, drainage, clay content |
| **Terrain erosion risk** | Slope, P90 slope, soil erodibility |
| **Climate exposure** | 10-year drought return, extreme heat days (Tmax ≥ 35 °C), precipitation volatility |
| **Rotation diversity** | Five-year crop complexity, cover crop integration |

- **Evidence quorum:** a composite needs at least 3 of 4 components. With fewer, it is withheld as `insufficient_data`.
- **Re-normalization:** with 3 valid components, weights rescale to 1/3 each, so missing optional data never penalizes the grower.
- **Bands:** High ≥ 75 · Moderate 55–74 · Low 35–54 · Vulnerable < 35.

### Crop suitability engine
- Evaluates **14 canonical crops**: corn, soybeans, winter and spring wheat, grain sorghum, sunflowers, canola, alfalfa, barley, oats, cereal rye, cotton, peanuts and dry edible beans.
- **Liebig's Law:** the overall score is capped by the single most limiting factor (pH, root depth, drainage, moisture deficit or heat units). Favorable factors cannot average away a fatal one.
- **Hard constraints:** crops that fail a non-negotiable threshold are listed separately as *Outside Agronomic Window*, with the reason.
- Every crop carries scientific nomenclature, water and thermal needs, rotational niche and vulnerabilities.

### Rotation Lab
- **Deterministic ranking:** suitability ↓ → confidence ↓ → limiting factors ↑ → non-repeat preference → name ↑.
- **Scenario simulator (2–8 years)** reporting Shannon diversity (H′), legume frequency and nitrogen balance, monoculture penalties, disease breaks, and ground cover / erosion trajectory.

### Field explorer
- Draw and validate polygons with topology checks (self-intersection, acreage limits, AOI bounds).
- Satellite and vector basemaps via MapLibre GL, plus exportable agronomic reports.

---

## Architecture

| Layer | Stack | Responsibility |
| :--- | :--- | :--- |
| **Frontend** | Next.js 16 (App Router, Turbopack), React 19, TypeScript 5, Tailwind CSS 4 | UI, TanStack Query caching, Recharts charts, MapLibre GL maps |
| **Backend** | FastAPI, Python 3.11 / 3.13, Pydantic v2 | Async REST API, spatial transforms (`shapely`, `pyproj`), provider orchestration |
| **Storage** | SQLite (WAL), in-memory and file response caches | Field geometries, job state, raw-response caching |
| **Contracts** | OpenAPI 3.1 + `openapi-typescript` | Generated types keep backend models and frontend interfaces in lockstep |

<details>
<summary><b>Repository structure</b></summary>

```text
soilstice/
├── backend/                 FastAPI service
│   ├── app/
│   │   ├── analytics/       Resilience engine, agro-climatic scoring
│   │   ├── api/             Routes, handlers, middleware
│   │   ├── contracts/       Pydantic wire contracts
│   │   ├── processing/      Geometry, climate and SSURGO aggregation
│   │   ├── providers/       Meteomatics, POWER, SSURGO, SRTM, CDL clients
│   │   ├── repositories/    SQLite persistence
│   │   ├── services/        Field pipelines, coverage, rotation
│   │   └── suitability/     Crop suitability engine and explainers
│   ├── tests/               Pytest suite
│   └── openapi.json         Exported OpenAPI spec
├── contract/                OpenAPI export and generated TS types
├── src/                     Next.js frontend
│   ├── app/                 Routes
│   ├── components/          layout · shared · ui · views
│   ├── hooks/               TanStack Query hooks
│   ├── lib/                 Agronomic helpers, geometry validation
│   ├── services/            Swappable live API / mock data layer
│   └── types/               Core TypeScript contracts
├── docs/                    Specifications and methodology
├── public/                  Static assets, manifest, SEO files
└── scripts/                 Diagnostics and verification utilities
```

</details>

---

## Quick start

**Prerequisites:** Node.js ≥ 20, Python ≥ 3.11, Git.

### 1. Backend

```bash
cd backend
python -m venv .venv
```

```powershell
# Windows
.venv\Scripts\Activate.ps1
```

```bash
# Linux / macOS
source .venv/bin/activate
```

```bash
pip install -e ".[dev]"
cp .env.example .env
```

Set your credentials in `backend/.env`:

```env
METEOMATICS_USERNAME=your_username
METEOMATICS_PASSWORD=your_password
SOILSTICE_EARTHDATA_TOKEN=your_optional_nasa_token
CORS_ORIGINS=["http://localhost:3000","http://127.0.0.1:3000"]
```

```bash
uvicorn app.main:app --reload --port 8000
```

API: `http://localhost:8000/api/v1` · Swagger UI: `http://localhost:8000/api/v1/docs`

### 2. Frontend

```bash
npm install
cp .env.example .env.local
```

```env
# "api" = live FastAPI backend · "mock" = offline synthetic world
NEXT_PUBLIC_DATA_MODE=api
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000/api/v1
```

```bash
npm run dev
```

Open `http://localhost:3000`.

### Operating modes

| Mode | Setting | Use |
| :--- | :--- | :--- |
| **Live** | `NEXT_PUBLIC_DATA_MODE=api` | Real upstream data through the backend, with disk caching and persistence |
| **Mock** | `NEXT_PUBLIC_DATA_MODE=mock` | Offline development and demos on a deterministic synthetic world (Finney and Reno Counties, KS) |

> In mock mode, simulate failures and latency from the URL: `?mock_error=UPSTREAM_TIMEOUT` or `?mock_latency=800`.

---

## Contract-first development

Python and TypeScript types are generated from one OpenAPI spec.

```bash
npm run contract:openapi   # export spec from FastAPI models
npm run contract:gen       # regenerate TypeScript interfaces
npm run contract:check     # generate + typecheck parity
```

## Testing

```bash
cd backend && pytest       # 362 backend tests (live ones skipped; run with -m live)
npm test                   # 27 frontend tests (Vitest)
npm run typecheck          # TypeScript
npm run lint               # ESLint
npm run build              # production build
```

---

## Data sources

Five core datasets are tracked by the coverage engine:

| Dataset | Provider | Resolution | Cadence | Provides |
| :--- | :--- | :--- | :--- | :--- |
| `meteomatics` | Meteomatics API | Point / grid | Hourly–daily | 4-depth soil moisture, history, elevation |
| `nasa_power_daily_ag` | NASA Langley | ~55 km (0.5°) | Daily | Temperature extremes, radiation, ET₀, precipitation |
| `usda_nrcs_ssurgo_sda` | USDA NRCS | 1:24,000 map units | Dynamic | Taxonomy, AWC, pH, organic matter, drainage |
| `usda_nass_cdl` | USDA NASS | 30 m raster | Annual | Five-year crop rotation history |
| `nasa_srtm_gl1` | NASA JPL / USGS | 30 m raster | Static | Elevation, slope, P90 slope, erosion susceptibility |

---

## Scientific principles

1. **Liebig's Law of the Minimum.** Suitability is bounded by the most limiting factor.
2. **No fabricated data.** Missing values are `null` with a typed `missing_reason` (`UPSTREAM_ERROR`, `INSUFFICIENT_COVERAGE`, …), never zero.
3. **Explicit spatial support.** Each metric declares its class: `F` field polygon, `G` gridded cell (e.g. 30 m), `R` regional point (e.g. ~55 km).
4. **Transparent quorum.** Multi-component indices need ≥ 75% evidence to produce a composite, otherwise they are withheld.

---

## Documentation

| Document | Covers |
| :--- | :--- |
| [Data architecture](docs/SOILSTICE_DATA_ARCHITECTURE.md) | Multi-tier data and provider design |
| [API contracts](docs/SOILSTICE_API_CONTRACTS.md) | OpenAPI and Pydantic envelopes |
| [Scientific specification](docs/SCIENTIFIC_SPECIFICATION.md) | Agronomic logic, criteria, constraints |
| [Crop suitability methodology](docs/CROP_SUITABILITY_METHODOLOGY.md) | Suitability scoring approach |
| [Analytical methodology](docs/ANALYTICAL_METHODOLOGY.md) | Resilience and analytics methods |
| [Environmental pipeline](docs/ENVIRONMENTAL_PIPELINE.md) | Meteomatics-first pipeline guide |
| [UI architecture](docs/SOILSTICE_UI_ARCHITECTURE.md) | Frontend structure and conventions |
| [Backend README](backend/README.md) | Backend layers and local testing |

---

## License

Copyright © 2026 SOILSTICE. All rights reserved. Proprietary software: reproduction, distribution or reverse engineering without permission is prohibited.
