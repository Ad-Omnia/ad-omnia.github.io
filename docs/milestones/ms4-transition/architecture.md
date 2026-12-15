---
date: 2026-12-08
order: 2
description: Architecture as built at MS4, with the changes since the MS2 design, the isolation boundaries and the tech stack
---

# Architecture

<p class="ad-lede">This page describes the architecture that runs today. It replaces the diagram drawn at MS2, which is kept unchanged in the <a href="../ms2-elaboration/architecture.md">MS2 architecture</a> as the record of that milestone. The biggest changes are the split into a private and a public side, data sources that are now plugins, and a plugin broker that holds every plugin to its manifest.</p>

## What changed since MS2

| Area | MS2 design | Now | Why |
| --- | --- | --- | --- |
| Deployment | One system | Two systems: a **private side** (control room) and a **public side** (citizens), in separate repositories and Docker stacks | The public side never has an address, a route or credentials for the private side. Data only moves one way, when an operator publishes it |
| Data sources | One ingestion worker with the sources built in | Each source is an **ingestion (connector) plugin** in its own container. The worker is the only door into the platform | Sources are installed, configured and switched off from the app, without a deployment, and a broken or hostile connector reaches nothing but the ingest gateway |
| From Real Time DB to Global DB | Not defined | The **Promoter** in the CoreAPI copies new rows every 2 s and runs **data quality checks**, holding implausible records for the operator | Threat model PT6: a false position or a stale update never reaches the map unnoticed |
| Plugins | Plugin Manager, Plugin Client and a validation broker | Three kinds of plugin (connector, service and web). The broker validates bundles, builds and runs their containers, and checks every answer against the contract | Third-party code runs without touching the core, and only what its manifest declares passes |
| Web plugins | Not in the design | Panels that run in a sandboxed iframe on their own origin and talk to the app only through `postMessage` | Plugins add UI without their code ever entering `frontend-private` |
| AI service | gRPC | HTTP (FastAPI) with a service token, on a network that only the CoreAPI reaches | Simpler to test and monitor. The isolation is given by the network, not by the protocol |
| Optimization | "Optimization System" without a defined role | The **dispatch engine** (CP-SAT from OR-Tools, with a greedy fallback) | Decided in [Resource allocation and routing](resource-allocation.md) |
| Routing | Not in the diagram | **Road Router** (self-hosted Valhalla over OpenStreetMap) | Routes and arrival times without internet access (NFR-AVL-3) |
| Real-time updates | Not defined | **Event Bus** in the CoreAPI, sent to the browser as Server-Sent Events | The map, alerts and plugin feeds update without polling |
| Authentication | Not defined | Station licences, sessions with CSRF protection, and login throttling. Each station belongs to an agency, named in its session | A licence identifies the station, never the operator |
| Event Dispatch | Separate component | Became the Event Bus and the Background Jobs | Same responsibility, now with a precise scope |

## Diagram

![Architecture diagram](./images/architecture.png)

## Simplified diagram (used for MS4 presentation)
![Simplified Architecture diagram](./images/architecture-simple.png)

### Color coding

The colors are the same as at MS2, with one addition.

- **Blue:** user-facing; shown to the user or client.
- **Green:** business logic and data flow.
- **Purple:** integration with everything outside the core (data and AI).
- **Grey:** external systems, not part of Ad Omnia.
- **Dashed border:** sandboxed code, installed at run time.

## Components: private side

The private side is the control room application. It runs on-premises, its proxy is bound to `localhost`, and it is served over HTTPS only.

### Frontend

- **Private Web App:** the operator's application: map, incidents, resources, warnings, AI forecasts and recommendations, simulations and plugins. The map uses self-hosted vector tiles, so it works without internet access.
- **Web plugins:** UI panels uploaded as a `.zip`. Each one runs in a sandboxed iframe on its own origin (`https://<id>.plugins.<app host>`) with a CSP that allows only its own files. It cannot read the app's page, storage or API, and it talks to the app only through `postMessage` (plugin API version 1), which grants only the permissions its manifest lists.
- **Reverse Proxy:** the only container with a published port. It serves the web app at `/` and forwards `/api` to the CoreAPI, with rate limits and security headers.

### CoreAPI

The CoreAPI keeps the three layers of the MS2 design. A layer only imports the one below it, and the rule is checked by tests and by import-linter.

- **Presentation Layer**
  - **API Routers:** the REST API (`/api/*`). Request and response schemas are plain data, so an endpoint can never return a database row by accident.
  - **Event Stream:** Server-Sent Events (`/api/stream`) with live incidents, assets, alerts, warnings, data quality flags and source status.
  - **Station Auth:** login with a station licence, sessions with idle and absolute expiry, CSRF tokens, and blocking of an address after repeated failures.
  - **Plugin Gateway:** the routes through which the app installs, configures and switches plugins (`/api/plugins`) and reads their layers, datasets and panels (`/api/plugin-services/*`).
- **Business Layer**
  - **Domain Services:** the core business rules: incidents, assets and assignments, public warnings, alerts, recommendations and their decisions, simulations, risk and the audit log.
  - **Promoter:** copies new data from the Real Time DB into the Global DB, matching each record by `(source, external id)`, and holds a record that fails a data quality check (outside the territory, impossible movement, older than the current one, possible duplicate). See [Promoter design notes](promoter.md).
  - **Plugin Manager:** installs, switches and removes plugins, keeps their settings (secrets sealed with AES-256-GCM), and sends each connector the assignments of its own assets.
  - **Event Bus:** in-process events that feed the Event Stream, the alerts and the core data feed to plugins.
  - **Background Jobs:** tasks that run on their own: the incident forecast and zone risk refreshers, the risk ratings, the AI monitoring and the publisher of the public outbox.
- **Persistence and Integration Layer**
  - **AI Client:** the only code that talks to the AI service, over HTTP with the service token.
  - **Road Router Client:** asks the Road Router for routes and arrival times, adjusted for the traffic reported by plugins.
  - **Repositories:** SQL access to the Global DB (read and write) and to the Real Time DB (read only), each with its own least-privilege database role.
  - **Plugin Broker Client:** the only way from the core to a plugin, over HTTP with the broker token.
  - **Public Publisher:** signs the messages of the publication outbox with this instance's Ed25519 key and pushes them to the public side. Database triggers queue each message in the same transaction as the change, so nothing is lost and the private application never waits for the public side.

### AI Service

The AI service is on a network that only the CoreAPI joins, with no way out. Its container is read-only and has CPU, memory and process limits, and every route except `/health` needs the service token.

- **Prediction System:** LightGBM models for incident risk, incident progression, occurrence risk per zone and the historical risk rating of every zone. See [Prediction API](prediction-api.md), [Occurrence risk](occurrence-risk.md) and [Incident severity](incident-severity.md).
- **Optimization System:** the dispatch engine. It proposes which units to send to an incident, solved by CP-SAT under a short time limit, with a greedy fallback that uses the same costs. See [Dispatch recommendations](dispatch-recommendations.md).
- **Training and Monitoring:** builds datasets from snapshots of the Global DB, trains models, and checks calibration and drift. See [Training dataset](training-dataset.md) and [AI monitoring](ai-monitoring.md).
- **Synthetic Generator:** draws incidents and a fleet from the history for the simulations. See [Simulation](simulation.md).
- **AI Models:** the models in production, mounted read-only. A model reaches it only when a person promotes it with the `ai_model_admin` tool, and the service checks the SHA-256 of every file against `registry.json` before it starts.

### Road Router

Valhalla over the OpenStreetMap extract of Portugal, prepared on the first start and held locally. If it is not ready yet, the core answers that there are no routes, and the rest of the application keeps working.

### Data

- **Global DB:** the operational record and the long-term history (incidents, assets, assignments, warnings, recommendations, audit log, plugins, stations). The schema is applied by a one-off `global_migrate` step, so the CoreAPI's own role cannot change tables or their triggers. The entities added since the data model milestone are in [Core extensions](core-extensions.md).
- **Real Time DB:** the landing zone of ingestion, one JSON row per record and natural key. The ingestion worker can only insert into it, and the CoreAPI can only read it.

### Ingestion

- **Connector Plugins:** one container per data source (Fogos.pt, IPMA, Open-Meteo, OpenSky, AISstream, TomTom and FIWARE). Each one reaches the internet and the ingest gateway, and nothing else: no database, no Kafka, no core, no other plugin. The FIWARE connector also sends the assignments made in Ad Omnia back to the fleet's context broker. The contract is in [Connector contract](connector-contract.md).
- **Ingestion Worker:** its ingest gateway receives each connector's manifest, batches and status, authenticated with a token derived for that connector alone. It validates every record again, asks the plugin broker whether the batch matches the connector's manifest, and writes it to the event log, then to the Real Time DB.
- **Event Log:** Kafka topics between the gateway and the Real Time DB. `ingestion.raw` keeps everything that is stored. `ingestion.ephemeral` holds data that must not be stored, such as TomTom traffic, and Kafka drops it after 15 minutes.

### Plugins

- **Plugin Validation Broker:** the only component that joins both the core network and the internal plugin network. It validates uploaded bundles, builds and runs their service containers through the Docker API, hands them their data imports, and checks every answer against the contract: unknown keys are dropped, records outside the data model are left out and logged, and each plugin has its own rate and deadline. See [Plugin extensions](plugin-extensions.md).
- **Service Plugins (sandboxed):** services that add map layers, datasets and panels (today `active-incidents` and Aveiro Tech City Living Lab). They keep the three layers of the template and run read-only, as non-root, without Linux capabilities and with CPU, memory and process limits, on a network with no internet access.
- **Plugin DB:** the plugins' own database, which the core never reads.

## Components: public side

The public side is the citizens' emergency map. It stores only what an operator has published, and it has no way to reach the private side.

- **Public Web App:** the emergency map with published incidents and warnings.
- **Reverse Proxy:** HTTPS only, with rate limits and security headers. It sends `GET /api/public/*` to the Public API and `POST /api/ingest/*` to the Publish API, and anything else under `/api/` gets a 404.
- **Public API:** read-only API for the web app, with a database account that can only `SELECT`. Field definitions are in [Public incident fields](public-incident-fields.md).
- **Publish API:** the only service that can write to the Public DB. It accepts a message only if it is signed by a registered private instance.
- **Public DB:** published incidents and warnings, and nothing else.
- **Snapshot:** the last published state, rewritten after every publication. The proxy serves it, so citizens still see the last state if the APIs are down.

## External systems

- **External Data APIs:** the providers behind the connectors. Their licences and attribution are in [Data source licenses](../ms3-construction/data-source-licenses.md) and [Source attributions](source-attributions.md).
- **FIWARE Context Broker (NGSI-LD):** the system where a brigade's fleet publishes positions and reads its orders. In the demo it is the fleet simulator (`ad-omnia-fleet-simulator`: Orion-LD, MongoDB and OSRM), which stands in for a brigade's internal system.

## Main flows

**From a source to the operator's map**

1. A connector fetches data from its provider and sends a batch to the ingest gateway.
2. The worker validates it, the broker checks it against the connector's manifest, and it goes through Kafka into the Real Time DB.
3. The Promoter copies it into the Global DB, or holds it as a data quality flag.
4. The Event Bus announces the change, and the Event Stream shows it on every station's map.

**From an operator's decision to the public map**

1. An operator publishes an incident or issues a warning.
2. A database trigger queues the public payload in the outbox, in the same transaction.
3. The Public Publisher signs it and pushes it to the Publish API, retrying while the public side is unreachable.
4. The Publish API checks the signature, writes the Public DB and rewrites the snapshot, and the Public API serves it to citizens.

**From an incident to a dispatch**

1. The CoreAPI sends the active incidents and resources to the AI service.
2. The dispatch engine returns the suggested units, each with a justification and an estimated arrival.
3. The operator accepts, adjusts or rejects them. Nothing is applied without that decision.
4. For assets that came from a connector that `receives` assignments, such as FIWARE, the core sends the assignment to the connector through the broker, and the connector passes it to the fleet.

## Isolation boundaries

Each stack separates its services into Docker networks, and the tests of each repository check which service joins which network and which one can see which database.

| Network | Members | Internet |
| --- | --- | --- |
| `private_ingress` | Proxy | Published on `localhost` only |
| `private_edge` | Proxy, web app, CoreAPI | No (internal) |
| `private_core` | CoreAPI, ingestion worker, Kafka, Global DB, Real Time DB, Road Router, plugin broker | Yes |
| `private_ai` | CoreAPI, AI service | No (internal) |
| `plugin` | Plugin broker, service plugins, Plugin DB | No (internal) |
| `connectors` | Ingestion worker, connector plugins | Yes, for the providers |
| `public_ingress` | Public proxy | Published |
| `public_edge` | Public proxy, public web app, Public API, Publish API | No (internal) |
| `public_data` | Public API, Publish API, Public DB | No (internal) |

| Database | Role | Allowed |
| --- | --- | --- |
| Global DB | `core_app` (CoreAPI) | Read and write data; only insert and read on the audit log; no schema changes |
| Real Time DB | `ingest_writer` (worker) | Insert only |
| Real Time DB | `core_reader` (CoreAPI) | Read only |
| Public DB | Public API account | `SELECT` only |
| Public DB | Publish API account | Read and write data; no schema changes |

The threats these boundaries answer are in the [Threat model](../ms3-construction/threat_model.md).

## Repositories and deployment

| Repository | Contents |
| --- | --- |
| `ad-omnia-private` | Ties the private side together: `frontend-private`, `backend-private` (CoreAPI, AI service, ingestion worker, plugin broker, databases, nginx and the compose file) and `plugins` |
| `ad-omnia-public` | Ties the public side together: `frontend-public` and `backend-public` (Public API, Publish API, Public DB, nginx) |
| `ad-omnia-fleet-simulator` | The simulated brigade fleet used in the demo |

Each side starts with `docker compose up --build`. `docker-compose.demo.yml` in `ad-omnia-private` starts both sides on one machine, and the `docker-compose.deploy.yml` files use the images published to GHCR instead of building them.

## Tech stack

![Tech stack diagram](./images/tech-stack.png)

| Component | Technology |
| --- | --- |
| Private and public web apps | React 19, TypeScript, Vite, MapLibre GL, self-hosted PMTiles, Zustand, i18next, Tailwind CSS |
| Reverse proxies and static files | nginx 1.27 (unprivileged image) |
| CoreAPI | Python 3.12, FastAPI, Pydantic, SQLAlchemy (async) with asyncpg, Argon2id, Ed25519 (`cryptography`) |
| AI service | Python 3.12, FastAPI, LightGBM, Google OR-Tools (CP-SAT) |
| Road Router | Valhalla 3.9 over OpenStreetMap (Geofabrik extract of Portugal) |
| Ingestion worker and connector plugins | Python 3.12, Apache Kafka 3.9 (KRaft, no ZooKeeper) |
| Plugin broker and service plugins | Python 3.12, FastAPI, Docker Engine API |
| Global DB | PostgreSQL 16 with PostGIS |
| Real Time DB | TimescaleDB on PostgreSQL 16 |
| Plugin DB | PostgreSQL 16 |
| Public API and Publish API | PHP 8.3, Slim 4, php-fpm |
| Public DB | MySQL 8.4 |
| Fleet simulator (demo) | FIWARE Orion-LD, MongoDB, OSRM |
| Containers | Docker and Docker Compose 2.20 or newer |
| Quality and security checks | pytest, Ruff, import-linter, Vitest, Playwright with axe-core, dependency-cruiser, deptrac, SonarQube, Gitleaks. Supply chain in CI: actions pinned by commit and images by digest, hashed lock files, pip-audit, npm audit, Composer audit, Trivy image scans, an OWASP ZAP scan and Dependabot |

## Not built yet

These parts of the design are decided but do not run yet, so they are not in the diagram:

- The slow loop of the recommendation engine (future value of each unit, repositioning). Today's dispatch engine also uses straight-line travel times; the Road Router is used for the routes shown to the operator. See [Resource allocation and routing](resource-allocation.md).
- Local refinement of models and their automatic comparison on recent local data. Today a person promotes each model.
- Sharing events between agencies' instances.
