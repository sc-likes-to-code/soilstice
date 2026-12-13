<p align="center">
  <img src="assets/readme/hero.svg" alt="SOILSTICE: field intelligence for crop rotation planning. Draw a field; it pulls NASA, USDA and Meteomatics data, scores resilience, ranks 14 crops and plans 2–5 year rotations." width="100%">
</p>

<p align="center">
  <a href="https://soilstice.vercel.app"><b>Try it live</b></a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#the-science">The science</a> ·
  <a href="#run-it-locally">Run it locally</a> ·
  <a href="#team">Team</a> ·
  <a href="#documentation">Docs</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/tests-389%20passing-2f5a3f" alt="389 tests passing">
  <img src="https://img.shields.io/badge/Next.js-16-1b221d?logo=nextdotjs" alt="Next.js 16">
  <img src="https://img.shields.io/badge/FastAPI-Python%203.11+-2f5a3f?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/NASA-POWER%20·%20SRTM-0b3d91?logo=nasa&logoColor=white" alt="NASA POWER and SRTM">
  <img src="https://img.shields.io/badge/USDA-SSURGO%20·%20CDL-c99a3e" alt="USDA SSURGO and CDL">
  <img src="https://img.shields.io/badge/OpenAPI-contract--first-6ba539?logo=openapiinitiative&logoColor=white" alt="OpenAPI contract-first">
</p>

<br>

Deciding what to plant next on a field means weighing soil, water, slope, weather and what grew there before, and that data is scattered across a handful of government and commercial sources. **SOILSTICE** pulls it together for any field you draw on a map and turns it into three answers: **how resilient is this field, which crops suit it, and which rotation should come next.**

It was built for the **NASA Space Apps Challenge 2026** (*Field Shift*). Its rule is simple: **no number without a source.** When the data isn't there, SOILSTICE leaves the score out and says why, instead of filling the gap with a guess.

<table>
<tr>
<td width="33%" valign="top">

**Field resilience**<br>
<sub>A 0–100 score from soil water, erosion risk, climate exposure and rotation diversity, each with its evidence.</sub>

</td>
<td width="33%" valign="top">

**Crop suitability**<br>
<sub>14 crops ranked for this field. Each score is capped by its single most limiting factor, and hard failures are listed with the reason.</sub>

</td>
<td width="33%" valign="top">

**Rotation Lab**<br>
<sub>Searches 2–5 year sequences and scores agronomic fit, rotation benefit, water risk and diversity.</sub>

</td>
</tr>
</table>

<br>

## How it works

<p align="center">
  <img src="assets/readme/pipeline.svg" alt="Five datasets (Meteomatics, NASA POWER, USDA SSURGO, NASA SRTM, USDA NASS CDL) become environmental indicators, which feed the resilience, crop suitability and rotation engines and then a field report" width="100%">
</p>

1. **Draw a field.** The polygon is checked for self-intersection, acreage limits and coverage bounds.
2. **Fetch the evidence.** The backend queries each provider for that geometry, caches the raw responses and records the job.
3. **Build indicators.** Every indicator carries a value, unit, source and spatial class, or `null` with a typed reason such as `UPSTREAM_ERROR` or `INSUFFICIENT_COVERAGE`. It is never a silent zero.
4. **Score and plan.** The resilience, suitability and rotation engines read only those indicators, and the report shows which ones each result depends on.

<details>
<summary><b>What each dataset provides</b></summary>
<br>

| Dataset | Provider | Resolution | Cadence | Provides |
| :--- | :--- | :--- | :--- | :--- |
| `meteomatics` | Meteomatics API | Point / grid | Hourly–daily | 4-depth soil moisture, history, elevation |
| `nasa_power_daily_ag` | NASA Langley | ~55 km (0.5°) | Daily | Temperature extremes, radiation, ET₀, precipitation |
| `usda_nrcs_ssurgo_sda` | USDA NRCS | 1:24,000 map units | Dynamic | Taxonomy, AWC, pH, organic matter, drainage |
| `usda_nass_cdl` | USDA NASS | 30 m raster | Annual | Five-year crop rotation history |
| `nasa_srtm_gl1` | NASA JPL / USGS | 30 m raster | Static | Elevation, slope, P90 slope, erosion susceptibility |

</details>

<br>

## The science

<p align="center">
  <img src="assets/readme/resilience.svg" alt="Resilience is the average of four components scored 0 to 100; it needs at least three valid components, otherwise it is withheld" width="100%">
</p>

**Resilience.** Four equally weighted parts, each scored 0–100 from published agronomic breakpoints:

| Component | Driven by |
| :--- | :--- |
| Soil water buffer | Available water storage in the root zone |
| Terrain erosion risk | 90th-percentile slope across the field |
| Climate exposure | Drought, extreme-heat days (≥ 35 °C), precipitation swings |
| Rotation diversity | Distinct crops, longest monoculture run, Shannon diversity of the last five years |

The composite needs at least **3 of the 4**. With three, it averages those three, so missing optional data doesn't drag the score down. With fewer, it's withheld as `insufficient_data`. Bands: **high** above 70 · **moderate** 40–70 · **low** below 40.

<p align="center">
  <img src="assets/readme/liebig.svg" alt="Liebig's law: a crop's suitability is capped by its most limiting factor; averaging would give 75, SOILSTICE gives 41, limited by moisture deficit" width="100%">
</p>

**Crop suitability.** Fourteen crops are scored against the field: corn, soybean, winter wheat, spring wheat, grain sorghum, cotton, rice, barley, cereal rye, oats and alfalfa, plus three cover crops (hairy vetch, crimson clover and oilseed radish).

- Following **Liebig's law of the minimum**, each score is capped by its most limiting factor: pH, root depth, drainage, moisture deficit or heat units.
- A crop that fails a hard threshold, such as badly drained soil for alfalfa, is classed **unsuitable**, and the reason is shown.
- The crop knowledge base cites **212 evidence records**, each linked to its source (USDA, university extension services, peer-reviewed papers).
- Growing degree days use crop-specific base and cap temperatures (McMaster & Wilhelm, 1997), computed from daily NASA POWER data.

**Rotation Lab.** Candidate sequences of 2–5 years are searched and scored on four separate dimensions: agronomic fit, rotation benefit (crop-to-crop compatibility, disease breaks and pest cycles), water risk and diversity. Ranking is deterministic, so the same field always gives the same plan.

**Spatial honesty.** Every metric declares whether it describes your **F**ield polygon, a **G**rid cell (such as a 30 m pixel) or a **R**egional point (such as NASA POWER's ~55 km cell), so a regional weather value is never passed off as field-level truth.

The formulas, thresholds and citations are in [docs/ANALYTICAL_METHODOLOGY.md](docs/ANALYTICAL_METHODOLOGY.md) and [docs/CROP_SUITABILITY_METHODOLOGY.md](docs/CROP_SUITABILITY_METHODOLOGY.md).

<br>

## Architecture

| Layer | Stack | Responsibility |
| :--- | :--- | :--- |
| **Frontend** | Next.js 16 (App Router, Turbopack), React 19, TypeScript 5, Tailwind CSS 4 | UI, TanStack Query caching, Recharts charts, MapLibre GL maps |
| **Backend** | FastAPI, Python 3.11+, Pydantic v2 | Async REST API, spatial transforms (`shapely`, `pyproj`), provider orchestration |
| **Storage** | SQLite (WAL), in-memory and file response caches | Field geometries, job state, raw-response caching |
| **Contracts** | OpenAPI 3.1 + `openapi-typescript` | Generated types keep the backend models and frontend interfaces in step |

**Contract-first.** The FastAPI models export one OpenAPI spec, and the frontend's TypeScript types are generated from it, so the two sides can't drift apart:

```bash
npm run contract:openapi   # export the spec from the FastAPI models
npm run contract:gen       # regenerate the TypeScript types
npm run contract:check     # regenerate and typecheck for parity
```

<details>
<summary><b>Repository map</b></summary>
<br>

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

<br>

## Run it locally

You need Node.js 20+ and Python 3.11+. Without Meteomatics credentials you can still run the whole app in **mock mode**, on a deterministic synthetic world (Finney and Reno Counties, Kansas).

```bash
# backend
cd backend
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\Activate.ps1
pip install -e ".[dev]"
cp .env.example .env               # add METEOMATICS_USERNAME / _PASSWORD; a NASA Earthdata token is optional
uvicorn app.main:app --reload --port 8000

# frontend, in a second terminal
npm install
cp .env.example .env.local         # NEXT_PUBLIC_DATA_MODE=api, or mock to run offline
npm run dev
```

Open http://localhost:3000. The API is at http://localhost:8000/api/v1, with Swagger UI at `/api/v1/docs`.

In mock mode, you can simulate failures and latency from the URL: `?mock_error=UPSTREAM_TIMEOUT` or `?mock_latency=800`.

## Testing

**389 tests**: 362 backend tests (pytest) and 27 frontend tests (Vitest), all passing. Tests that call the live providers are excluded by default; run them with `pytest -m live`.

```bash
cd backend && pytest     # backend
npm test                 # frontend
npm run typecheck && npm run lint && npm run build
```

<br>

## Team

| | |
|---|---|
| **Shourjya Chakraborty** | [@sc-likes-to-code](https://github.com/sc-likes-to-code) |
| **Aishi Mukhopadhyay** | [@AM-Coder51](https://github.com/AM-Coder51) |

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

## License

Copyright © 2026 SOILSTICE. All rights reserved. Proprietary software: reproduction, distribution or reverse engineering without permission is prohibited.

<p align="center">
  <sub>Built by Shourjya Chakraborty and Aishi Mukhopadhyay for the NASA Space Apps Challenge 2026 · <a href="https://soilstice.vercel.app">soilstice.vercel.app</a></sub>
</p>
