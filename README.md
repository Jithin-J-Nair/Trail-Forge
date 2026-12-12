# TrailForge

Plan a walking tour from a place name, a theme, and a duration. TrailForge uses real OpenStreetMap places, checks every Japanese and English sentence against those OSM tags, and previews the route in a dusk 3D scene.

[![CI](https://github.com/Jithin-J-Nair/Trail-Forge/actions/workflows/ci.yml/badge.svg)](https://github.com/Jithin-J-Nair/Trail-Forge/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/github/license/Jithin-J-Nair/Trail-Forge)](LICENSE)
[![Node.js](https://img.shields.io/badge/node-%3E%3D22-339933)](package.json)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6)](package.json)

日本語の概要: [README_ja.md](README_ja.md)

Map data © OpenStreetMap contributors (ODbL). Application code is MIT.

## What it is

You enter an area, one of five themes, and how long you want to walk. The API geocodes the area, fetches places and building footprints from OpenStreetMap, and asks a language model to draft bilingual notes. A grounding check compares each sentence with the OSM tags on that place. Places the model invents are removed. A sentence with no citation, a citation to a missing tag, or a number or URL that is not in the cited tags stays visible as `needs_review`. The stop order is computed in code. The web app draws the route over a 3D city preview and exports verified or human-approved places as GeoJSON or CSV.

The model may draft wording. The program decides which places are real, which notes still need a person, and the order of the walk.

The interface is English and Japanese. `?lang=ja` or `?lang=en` selects the UI; otherwise a browser language starting with `ja` uses Japanese.

## Features

- **Tour request.** Area text, theme (`culture`, `food`, `nature`, `shopping`, `nightlife`), duration 30–240 minutes, radius 300–800 meters.
- **Map data.** Nominatim geocoding with a Photon fallback, Overpass for places, buildings, and roads. Up to 12 named places and 2,000 buildings per scene. Memory and disk cache, timeouts, and at most one Nominatim request per second.
- **Grounded copy.** Mock, Claude, or Ollama. OSM tags go to the model as JSON in a delimited data block. Japanese and English sentences are checked against those tags. Failures are marked `needs_review`. Invented places are rejected. Wikidata and Wikipedia summaries are attached only when a place already has those tags.
- **Route in code.** Nearest-neighbor plus 2-opt, scored for proximity, theme, walkability, and duration, trimmed to the time budget at 80 m/min. Pedestrian distance uses OpenRouteService or GraphHopper when a key is set; otherwise the response is labeled as euclidean distance × 1.3.
- **3D preview.** React Three Fiber scene of merged OSM footprint extrusions, with aerial, follow, and first-person cameras, solar day/night lighting, keyboard selection, and a message when WebGL is unavailable. Motion respects `prefers-reduced-motion`.
- **Optional photoreal tiles.** With `GOOGLE_MAPS_API_KEY` on the API, the browser loads Google Photorealistic 3D Tiles through a server proxy. Extrusions stay until the tileset actually loads. A MapTiler or Cesium ion key does not switch the renderer; the coverage badge stays on extrusions.
- **Review and export.** A place marked `needs_review` can be edited, approved, or removed. GeoJSON and CSV include verified or human-approved places, plus OpenStreetMap attribution.
- **Optional accounts.** Register, sign in, and save itineraries when `DATABASE_URL` and `JWT_SECRET` are both set. Generate works without a database.
- **Labeled demo.** `http://localhost:5173/app?demo=1` or `VITE_DEMO_MODE=true` shows a **DEMO DATA** badge. `LOCAL_DEV_DATA_SOURCE=true` serves labeled API fixtures. Live generate does not silently substitute sample cities.

There is no deployed demo URL in this repository.

## Tech stack

| Area                   | What the repo uses                                                                           |
| ---------------------- | -------------------------------------------------------------------------------------------- |
| Web                    | Vite, React 18, TypeScript, Tailwind CSS, three.js, React Three Fiber, Zustand, React Router |
| API                    | Node.js 22+, Express, Zod, Pino, Helmet, express-rate-limit                                  |
| Shared                 | Zod schemas in `packages/shared` (`@trailforge/shared`)                                      |
| Map and reference data | OpenStreetMap (Nominatim, Overpass), Photon, optional Wikidata and Wikipedia                 |
| Language models        | Mock (default), Claude (`@anthropic-ai/sdk`), Ollama                                         |
| Tests                  | Vitest, Testing Library; Playwright smoke is optional                                        |
| CI and run             | GitHub Actions, npm workspaces, Docker image for the API                                     |

## Quick start

Requires Node.js 22 or newer (see `engines` in `package.json`).

```bash
npm ci
cp apps/api/.env.example apps/api/.env
npm run dev
```

Optional UI flags: `cp apps/web/.env.example apps/web/.env`.

| Surface | URL                                                 |
| ------- | --------------------------------------------------- |
| Web     | http://localhost:5173                               |
| API     | http://localhost:3001 (`/api` is proxied from Vite) |
| Health  | http://localhost:3001/api/health                    |
| Ready   | http://localhost:3001/api/ready                     |

`LLM_PROVIDER` defaults to `mock`, so the first run does not need an Anthropic key.

Serve the built UI and the API from one process:

```bash
npm ci
cp apps/api/.env.example apps/api/.env
npm start
```

`npm start` builds `@trailforge/web`, then starts the API with `NODE_ENV=production` on `PORT` (default 3001) and serves `apps/web/dist`. Same-origin browser calls do not need the Vite proxy. Set `CORS_ORIGIN` when the UI is hosted on another origin. `SERVE_WEB=true` forces static serving; `SERVE_WEB=false` disables it; `WEB_DIST_PATH` overrides the dist directory.

API-only container (does not build the web UI):

```bash
docker compose up --build api
```

## Configuration

Copy examples. Do not commit `.env` files. Names only; set values locally.

| File                    | Role                                 |
| ----------------------- | ------------------------------------ |
| `apps/api/.env.example` | API process                          |
| `apps/web/.env.example` | Publishable `VITE_*` flags           |
| `.env.example`          | Operator mirror of the API variables |

API variables that the server reads:

| Variable                   | Role                                                                 |
| -------------------------- | -------------------------------------------------------------------- |
| `PORT`                     | Listen port. Default `3001`.                                         |
| `NODE_ENV`                 | `development`, `test`, or `production`.                              |
| `LOG_LEVEL`                | Pino level. Default `info`.                                          |
| `CORS_ORIGIN`              | Allowed browser origin. Default `http://localhost:5173`.             |
| `SERVE_WEB`                | `true` or `false` overrides production static serving.               |
| `WEB_DIST_PATH`            | Absolute path to the built web app.                                  |
| `LLM_PROVIDER`             | `mock` (default), `claude`, or `ollama`.                             |
| `ANTHROPIC_API_KEY`        | Claude. Server only.                                                 |
| `ANTHROPIC_MODEL`          | Claude model name.                                                   |
| `OLLAMA_HOST`              | Ollama base URL. Server only.                                        |
| `OLLAMA_MODEL`             | Ollama model name.                                                   |
| `LOCAL_DEV_DATA_SOURCE`    | `true` uses labeled fixtures instead of live OSM.                    |
| `REDIS_URL`                | Optional shared cache.                                               |
| `GEOAPIFY_API_KEY`         | Optional Geoapify geocode and places.                                |
| `MAPBOX_ACCESS_TOKEN`      | Optional Mapbox geocode and places.                                  |
| `OPENROUTESERVICE_API_KEY` | Optional pedestrian routing.                                         |
| `GRAPHHOPPER_API_KEY`      | Optional pedestrian routing.                                         |
| `GOOGLE_MAPS_API_KEY`      | Server-only Google Photorealistic 3D Tiles proxy.                    |
| `DATABASE_URL`             | Optional Postgres for auth and saved itineraries.                    |
| `JWT_SECRET`               | Required at boot when `DATABASE_URL` is set. At least 16 characters. |
| `DB_POOL_MAX`              | Postgres pool size. Default 10.                                      |

Browser variables:

| Variable                | Role                                                                      |
| ----------------------- | ------------------------------------------------------------------------- |
| `VITE_API_ORIGIN`       | Declared for Vite. The client calls relative `/api` and does not read it. |
| `VITE_DEMO_MODE`        | `true` shows the labeled demo scene.                                      |
| `VITE_WEATHER_PROVIDER` | Set to `openmeteo` to fetch live Open-Meteo weather. Off by default.      |
| `VITE_MAPTILER_KEY`     | Read for the coverage badge. Does not enable a MapLibre layer.            |
| `VITE_CESIUM_ION_TOKEN` | Read for the coverage badge. Does not enable a Cesium renderer.           |

`OPENWEATHER_API_KEY`, `MAPTILER_KEY`, and `CESIUM_ION_TOKEN` appear as comments in the API env examples. The server does not read them. Weather in the UI is the Open-Meteo opt-in above.

LLM, routing, database, and Google Maps keys stay on the API. Do not put them in `VITE_*` variables.

## Project structure

```text
apps/web/             Vite + React client (landing, generate, saved, profile)
apps/api/             Express API (OSM, grounding, routing, auth)
packages/shared/      Zod request and response schemas
docs/                 Architecture, routing, spatial coverage, deploy, eval
e2e/                  Optional Playwright smoke
scripts/              Mock eval and live OSM smoke
.github/workflows/    CI on pull requests and pushes to main; nightly Mock eval
```

Deeper notes: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/ROUTING.md](docs/ROUTING.md), [docs/SPATIAL.md](docs/SPATIAL.md), [docs/ENVIRONMENT.md](docs/ENVIRONMENT.md), [docs/PERFORMANCE.md](docs/PERFORMANCE.md), [docs/DEPLOY.md](docs/DEPLOY.md), [docs/SECURITY.md](docs/SECURITY.md).

## Development

```bash
npm run typecheck
npm run lint
npm test
npm run build
npm run eval            # Mock provider; rewrites docs/EVAL.md
npm run smoke:live      # live Nominatim/Overpass; not used in CI
npm run test:e2e        # optional; install Playwright Chromium first
```

Continuous integration (`.github/workflows/ci.yml`) runs `npm ci`, typecheck, lint, test, build, and a non-blocking `npm audit --omit=dev` on every pull request and on pushes to `main`.

## Roadmap

These items are already called out in the code or docs. Nothing else is scheduled here.

- Generate uses `apps/api/src/ai`. A second provider tree in `apps/api/src/llm` still serves `/api/v1/llm/generate`. [docs/PRODUCT_AUDIT.md](docs/PRODUCT_AUDIT.md) and [docs/ENGINEERING_REPORT.md](docs/ENGINEERING_REPORT.md) describe consolidating them.
- MapLibre (MapTiler) and Cesium renderers are not wired. Keys only change the coverage badge ([docs/SPATIAL.md](docs/SPATIAL.md)).
- A MapLibre minimap was left out of the reconstruction plan ([docs/MASTER_IMPLEMENTATION_PLAN.md](docs/MASTER_IMPLEMENTATION_PLAN.md), Phase 2).
- `OPENWEATHER_API_KEY` is reserved for a future server proxy. Live weather today is Open-Meteo only ([docs/ENVIRONMENT.md](docs/ENVIRONMENT.md)).

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Open or claim an issue first for anything that is not a trivial fix. Behavior toward other people is covered by [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). Vulnerability reports go through GitHub Security Advisories ([SECURITY.md](SECURITY.md)), not public issues.

## License

Application code is [MIT](LICENSE), Copyright (c) 2026 Jithin J Nair.

OpenStreetMap data is © OpenStreetMap contributors, licensed under the [Open Database License](https://www.openstreetmap.org/copyright). See [NOTICE](NOTICE). The UI footer shows the same attribution.

## Author

Built by [Jithin J Nair](https://github.com/Jithin-J-Nair).
