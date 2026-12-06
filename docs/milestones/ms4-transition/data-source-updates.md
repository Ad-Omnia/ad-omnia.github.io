---
date: 2026-12-06
order: 12
description: What changed about each external data source after the data source licenses milestone, with dates and where each fact came from
---

# Data source updates

[Data source licenses](../ms3-construction/data-source-licenses.md) records what was known about each source on 18 October 2026 and is kept unchanged as the record of that milestone. This page lists what was learned or decided afterwards, newest first. When a source is reviewed again, its entry here is the current state; the licenses document still explains the original reasoning.

## All sources

### 2026-11-30: validated incidents published to the public application (issue #85)

Publishing is implemented. Every change of an incident that an operator validated is queued in the Global DB
(`publication_outbox`) and sent by the CoreAPI's publisher (`core_api/app/business/services/publisher.py`) to
`backend-public`, over HTTPS, each request signed (`PUBLIC_INGEST_URL`, `PUBLIC_INGEST_KEY_ID`, `PUBLIC_INGEST_KEY_FILE`).
Public warnings written by a station go the same way. This replaces the note of the OpenSky entry of 2026-11-21, which
said nothing reached the public application yet.

- Only an allow-list of fields leaves: for an incident, its type, severity, status, start time and a point rounded to
  about 100 m. The source of the incident is never sent.
- No source's data is published directly: only incidents an operator validated, and warnings a station wrote.
  Aircraft, vessels and road traffic (OpenSky, AISstream, TomTom, all `public_display=False`) never become incidents, so
  they never reach the public application.
- **Open action.** The publisher does not yet send the `attributions` of each incident that the public side accepts
  (see source attributions, *What the publisher sends*), so the public application shows the map credits but not the
  source of each incident (Fogos.pt, for its incidents).

### 2026-11-30: connectors become ingestion plugins, configured in the app

Each source is now an ingestion plugin installed from the app, running in its own container, and its keys and options
(`FOGOS_API_KEY`, `OPENSKY_*`, `AISSTREAM_API_KEY`, `TOMTOM_*`, `OPENMETEO_BACKFILL_FROM`) are set in Plugins →
Configurar instead of `.env`. Keys are stored encrypted and reach only that plugin's container. The plugin code moved to
the plugins repo (`ingestion/<id>/service/`): paths to `ingestion_worker/app/<id>_plugin.py` and
`ingestion_worker/app/config/` in the older entries below now point there. Nothing changes in what is read from each
source or in its terms.

### 2026-11-30: air, sea and road traffic layers

The COP gained three traffic layers, off by default (Layers, Filters tab), each with an "emergency only" mode for air
and sea traffic.

- **OpenSky: all traffic is stored again.** This reverses the storage part of issue #93 at the team's request: every
  aircraft in the boxes is kept as track points and as the latest `aircraft_position` observation, to show air traffic
  and to filter the emergency aircraft. Assets and takeoffs/landings stay limited to the aircraft list. The personal
  data concern of the licenses document (ICAO24 and call signs of private aircraft) applies again; `public_display`
  stays `False`. The credits are unchanged: the box costs the same with or without `?icao24=`.
- **AISstream (vessels)**, deferred in the licenses document, is now an optional plugin, disabled without
  `AISSTREAM_API_KEY`. Its site publishes no license or terms beyond the documentation's technical rules (read on
  2026-11-30): free key, no SLA, backend-only connections, bounding boxes required, compression needed. The data is
  stored (positions and tracks) and never published. Open action: ask AISstream about storage and attribution.
- **TomTom (road traffic).** No open road traffic source that allows storage was found for Portugal on 2026-11-30:
  Infraestruturas de Portugal forbids reproduction without written consent, the national access point needs an approved
  registration, motorway events stay with the concessionaires, and Porto's open data is daily, city-only and has no
  license on the dataset. TomTom's developer terms could not be read automatically; secondary sources say caching is
  limited and building a database from its content is forbidden. The team decided to use TomTom **without storing
  anything**: the `tomtom` connector is ephemeral (see the connector contract, *Ephemeral feeds*). Open action: read
  the TomTom terms in a browser, confirm the free quota (2 500 requests a day assumed) and the attribution required.

### 2026-11-28: open actions of the licenses document (issue #92)

Status of the "Open actions" table of the licenses document, as of this date:

| Action | Source | Status |
| --- | --- | --- |
| Request the API token, describing both applications | Fogos.pt | Done. Access authorized; the plugin uses the token and the User-Agent assigned to the team. |
| Confirm the authentication header (`X-API-Key` or `FOGOS-PT-AUTH`) | Fogos.pt | Done: `X-API-Key` (see the Fogos.pt entry below). |
| Email webmaster@ipma.pt about use and future reuse | IPMA | Open, not sent. The published terms (free use without profit-making purposes, citing the source with the IPMA logo and link) cover the proof of concept, including the public application, which shows the logo. Send it before any release outside the academic project. |
| Create an OpenSky account for the 4000 credits per day | OpenSky | Open. The plugin already accepts `OPENSKY_CLIENT_ID` and `OPENSKY_CLIENT_SECRET` (see the OpenSky entry below). |
| Read the HERE platform terms and Acceptable Use Policy, and evaluate self-hosted routing | HERE | Closed: HERE is not used. The COP's routes are computed ahead of time from OpenStreetMap data with OSRM (`frontend-private/scripts/fetch-routes.mjs`, public OSRM server) and credited in the map footer. Self-hosting OSRM stays the option if routes are ever computed live. |
| Record the license of each dataset before import | dados.gov.pt | Done for the datasets imported so far: provider, license and attribution are in the dataset package (`ai_service/dataset/package.py`, `LICENSES`), including CAOP 2025 (DGT, CC BY 4.0) and the INE 2021 census. Keep doing it for each new import. |
| Ask VOST Portugal and ANEPC about reuse of the occurrences feed | VOST / ANEPC | Not asked. The team reads the published Fogos.pt API terms as allowing this non-commercial use, and the occurrences feed of section 11 of the licenses document is still not integrated. Publishing to the public application follows the rule of the next entry. |
| Ask for ATCLL API access for academic use, and for its terms of use, data available and data controller | ATCLL | Not requested. The ATCLL plugin uses the dataset distributed with the challenge (files linked in the challenge PDF), not the API, and is credited as "Fonte: Aveiro Tech City Living Lab, Instituto de Telecomunicações". Its data is never published to the public application. |
| Fill `commercial_use`, `public_display` and attribution in each plugin manifest as answers arrive | All plugins | Attributions done (next entry, issue #95). OpenSky is `public_display=False` (issue #93); Open-Meteo and OpenSky are `commercial_use=False`. IPMA and Fogos.pt stay `None` until they answer; `None` is published with attribution. |

### 2026-11-27: attributions in Portuguese, with link and logo (issue #95)

Every manifest now declares the attribution text in Portuguese ("Fonte: ..."), its link, and, for IPMA, a logo, as its terms require. The texts are those of the attribution table of the licenses document, translated: "Fonte: IPMA", "Fonte: Fogos.pt" (it was "Fonte: Fogos.pt (dados ANEPC)"), "Fonte: The OpenSky Network" (it was in English) and "Fonte: Open-Meteo.com (CC BY 4.0)" (it was "Weather data by Open-Meteo.com", without the license). They reach `rt_source_status` and `/api/sources` with every status report. Fields, current values and how to add one: [source attributions](./source-attributions.md).

Publishing rule for the public application, decided on the same day: data from a source with `public_display=None` (still to confirm) may be published with its attribution, and only `public_display=False` blocks it. This replaces the publishing note of the OpenSky entry below (issue #93), which allowed only `public_display=True`. OpenSky is unaffected, since it is `False`.

## Fogos.pt

### 2026-11-21: remaining endpoints, shared budget and authentication (issue #94)

**Authentication.** The header is `X-API-Key` (secret `FOGOS_API_KEY`), sent with the identifiable User-Agent assigned to the team on every request. Without the token the plugin registers as disabled: the anonymous limit is 1 request per hour.

**Endpoints.** Besides the active occurrences (`/v2/incidents/active?all=true`, every 120 s), the plugin reads the aircraft fleet (`/v2/planes`, 180 s) and its recent tracks (`/v2/planes/recent`, hourly), the satellite perimeters and the uncorrelated detections (`/v2/fire/perimeters` and `/uncorrelated`, 600 s), the PyroCast simulation (`/v2/fire/simulation`, 600 s) and the large burned areas (`/v2/incidents/1000ha-burned`, daily). Data from every endpoint is linked to the same incident, without duplicates.

**Rate limit.** All endpoints share one request budget, because the limit of 300 requests per 60 s applies to the token as a whole. The plugin keeps to half of it (150 per 60 s) and slows a feed down instead of exceeding it.

**To confirm before showing in the public application.** Aircraft positions come from third-party ADS-B tracking, and the perimeters and detections come from a satellite processor (MTG FRP, 2 to 4 km pixels): they are not official ANEPC data. Confirm with VOST Portugal the license and the notice the application must show. Aircraft are never published to the public application in any case.

Source: the plugin (then `ingestion_worker/app/fogos_plugin.py`, now `ingestion/fogos/service/fogos_plugin.py` of the plugins repo) and the API terms at https://fogos.pt/pt/api-termos.

## Open-Meteo

### 2026-12-03: forecast of the latest days

Besides the daily archive (ERA5), the plugin now reads the forecast API (`api.open-meteo.com`): the last 3 days, today
and the next 3, for the whole grid every 3 h, as observations of type `weather_forecast_daily`. The archive arrives
about two days late, so the CoreAPI completes the latest days of the risk forecast with it. It adds about 1 700 calls a
day (208 points, 8 times a day, one call per point), within the free tier of 10 000. The terms are unchanged:
non-commercial use, CC BY 4.0, "Fonte: Open-Meteo.com (CC BY 4.0)".

Source: the plugin (`ingestion/openmeteo/service/openmeteo_plugin.py` of the plugins repo).

## OpenSky Network

### 2026-11-21: traffic stored before the filter removed (issue #93)

Until the aircraft list filter, the plugin stored every aircraft in its box (about 70 at a time over mainland Portugal), as track points in the Real Time DB and as Assets in both databases. `backend-private/tools/opensky_cleanup/` has two idempotent SQL scripts that remove it: OpenSky track points not marked as known assets, and OpenSky assets outside the list (in the Global DB, assets that an assignment, order, recommendation, observation or simulation refers to are kept). The raw payloads of that period expire with the 30-day retention of the Real Time DB. Each deployment that ran the plugin before the filter should run both scripts once.

### 2026-11-21: never shown in the public application (issue #93)

The manifest now declares `public_display=False` (it was `None`, "to confirm"). The decision itself was already taken in the licenses document: aircraft are not shown in the public application. It reaches `rt_source_status` and `/api/sources` with every status report.

At the time of writing (superseded on 2026-11-30, see *validated incidents published to the public application* above), publishing to the public application was not implemented: `PUBLIC_INGEST_URL` and `PUBLIC_INGEST_TOKEN` are passed to the CoreAPI by the compose files, but no code reads them. Nothing reaches the public application yet. Whoever implements publishing must follow threat model PT8: publish only the public schema (incidents and warnings, with an allowlist of fields), never sources with `public_display` other than `true`, and add contract tests on the published messages.

### 2026-11-21: credits, aircraft filter and configuration (issue #93)

**Credits.** The OpenSky REST API documentation, read on 21 November 2026, splits credits into separate daily balances: `/states/*`, `/tracks/*` and `/flights/*` each have their own. The daily allowance is unchanged (400 anonymous, 4000 with an account, 8000 with a receiver feeding the network). A `/states/all` call still costs 1 credit for a box up to 25 square degrees, and filtering by `icao24` does not change the cost. A `/flights/*` request for the previous day (one calendar-day partition) costs 30 credits. The licenses document gave the 30 credits but not the separate balances.

**Only listed aircraft.** The plugin no longer ingests every aircraft in its box. It follows only the aircraft in `ingestion_worker/app/config/opensky_aircraft.json` (now `ingestion/opensky/service/config/opensky_aircraft.json` of the plugins repo), generated from the Fogos.pt fleet and edited by hand, and asks OpenSky only for them (`?icao24=...`). Unrelated traffic is never stored, not even in the raw payload. This also reduces the personal data concern noted in the licenses document (ICAO24 addresses and call signs of private aircraft).

**Budget and configuration.** Regions, interval, airport radius and flight airports are set with `OPENSKY_*` variables (then in `.env.example`; since 2026-11-30 in Plugins → Configurar). The plugin works out its daily credits per balance when it starts and disables itself, with the reason, when they exceed the limit of its mode. The default configuration (one region every 300 s) uses 288 credits a day.

**Open action.** Creating an OpenSky account is still open. With an account, an interval of 60 s (1440 credits a day) is recommended, because takeoffs and landings are detected from consecutive readings.

Source: https://openskynetwork.github.io/opensky-api/rest.html (read on 2026-11-21).
