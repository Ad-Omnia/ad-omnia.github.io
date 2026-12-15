---
order: 3
---

# Promoter: design notes

The Promoter copies data from the Real Time DB into the Global DB every 2 s and emits a change event for each real change (FR-ING-3).

- **Real Time DB** is the Ingestion Worker's landing zone: JSONB rows keyed by natural key, with no foreign keys and no ids. `rt_state` holds the latest version of each row (upsert), `rt_series` holds append-only readings.
- **Global DB** is the operational state: relational tables, catalogs and ids. This is where operators assign assets, issue orders and so on.
- Events go to the in-memory Event Dispatch (`app/business/events`), which streams them to the COP over SSE. The bus lives in the same process, so CoreAPI runs with **one** uvicorn worker.

These notes come from the original code comments, moved here during the layered migration.

## What is promoted

| Data | From | How |
| --- | --- | --- |
| plugin | `rt_state` | First in order. A plugin seen before its own row is created with version `unknown`; the plugin row corrects it later. A plugin's version and label (the manifest's name) follow what it reports; `enabled` belongs to the operator and is never changed here. |
| source (+ status) | `rt_state`, `rt_source_status` | A source seen before its own row is created provisionally with type `unknown`. Status reports for a source not yet registered are skipped; the worker reports every 10 s, so the next report catches it. |
| incident (+ incident_source) | `rt_state` | Matched by `(source, external_id)`, e.g. `fogos:20261560861`, so updates never duplicate. Rows without a location are skipped: the Global DB requires one. A row that fails a [data quality check](#data-quality-checks) is held back. |
| asset | `rt_state` | One row per aircraft or vehicle, matched by `(source, external_id)`, e.g. the ICAO24. Without an `agency_ref` (OpenSky) it belongs to the agency "ADS-B (sem agência atribuída)" and its callsign is the ICAO24; the flight callsign, which repeats across aircraft, goes to `source_specific_attributes`. Rows without a position are skipped. A row that fails a [data quality check](#data-quality-checks) is held back. |
| observation | `rt_state` (earthquakes, weather and forecast, the latest position of each aircraft and vessel, upsert), `rt_series` (resources history, station readings, append) | Matched by `(source, external_id)`: a repeated reading never duplicates, and a revised one (a corrected earthquake) updates its content. A newer reading of the same observation (an aircraft's latest position) also moves its `observed_time`, so a layer of the last minutes keeps it; an older one, re-read in the overlap, never undoes it. A missing location is allowed. An observation whose content has an `incident_key` (the resources history of the Fogos.pt plugin, type `incident_resources`) is linked to that incident through `observation.incident`; the incident is promoted before the series, and a row whose incident is not known yet stays unlinked. |
| plugin tables (`fogos_incident_detail`, `ipma_*`, `adsb_track_point`, ...) | never | They stay in the Real Time DB; the core never references them (data-model rule). The API reads them from there for incident `extensions`: any non-core table whose rows carry `incident_key`. |

The OpenSky plugin sends every aircraft in its boxes as an `aircraft_position` observation (since 2026-11-30: air traffic on the COP), but an Asset only for the aircraft its list marks as its own (`asset: true`), with the agency, type and call sign from the list; the Fogos.pt fleet keeps its Fogos.pt Asset. An OpenSky asset without an agency in the list still belongs to the unassigned agency. AISstream vessels are only observations (`vessel_position`), never Assets. TomTom road traffic never reaches the Promoter: it is ephemeral and stays in the plugin broker's memory (see the connector contract).

For the Fogos.pt fleet (`asset: false`) OpenSky sends a row with `position_of` set to the Fogos.pt asset's external id (`fogos:<icao24>`). The Promoter only moves that asset, when the position is newer than the asset's `last_update`, after the territory and movement checks; it never creates the asset from such a row nor changes its callsign, type, agency or status. A position that is not newer is dropped silently. The asset records who moved it in `source_specific_attributes.position_from`, so a Fogos.pt row that is merely older than an OpenSky position is not held as `older_than_current`; once Fogos.pt sends a newer position of its own, the check works as before.

## How a cycle works

Each cycle is **one** Global DB transaction, cursors included: either everything advances or nothing does.

1. Read `rt_state` rows with `updated_at >= cursor - overlap` (overlap 30 s by default), in pages of 500, and apply them in dependency order: plugin, source, incident, incident_source, asset, observation.
2. Read `rt_series` rows the same way by `ingested_at`. Re-reading a row already seen is harmless because the write to the core is idempotent.
3. Each row runs inside a savepoint. A row with bad data (no location, a CHECK violation) is skipped and counted, so it never blocks the queue. A row that fails a data quality check is held as a flag in the same savepoint and not applied; it never blocks the queue either.
4. Sync source statuses from `rt_source_status`. Only a change of status is an event; `last_success_at` moves on every ingestion.
5. Hand the cycle's `incident.change` events to `on_changes` (the alerts), still in the transaction. See [Change detection and alerts](#change-detection-and-alerts).
6. Save the three cursors (`rt_state`, `rt_series`, `rt_source_status`) in the same transaction, then commit.
7. Publish the events, only after the commit.

**Why the overlap.** A worker transaction can commit after a newer one, because `updated_at` is the `now()` at the start of the transaction. Re-reading the window catches it. Writes are idempotent, and an UPDATE or event only happens when something really changed, so re-reading is harmless.

**Failures.** A data problem skips the row. An infrastructure error aborts the whole cycle, which is retried with backoff (1 s, doubling up to 30 s); the Promoter never dies. Cursors survive restarts in the `ingest_cursor` table. Flags are written in the cycle transaction, so a cycle that fails leaves no flag behind.

**Catalogs.** Values for `incident_type`, `asset_type`, `observation_type` and the other catalogs are not fixed by the team yet. A new value from a plugin is created on the fly instead of breaking ingestion, and logged at INFO for review. The lookup uses its own transaction, so a cached id survives a cycle rollback.

**Event timing.** An `incident.created` event is built right after the incident row is written, before the same cycle updates the `incident_source` link timestamps, so `first_seen`/`last_seen` can still be `null` in that event.

## Change detection and alerts

Issue #76 (UC-31) and issue #77 (UC-09, UC-10).

- **What counts as a change.** When an incident from an external source is written, its previous state (none if it is new) is compared with the new one (`app/business/domain/changes.py`). A new incident, or a different `status` or `severity`, is one `incident.change` event with the source, its external id, `[previous, new]` for each field that changed, the detection time and the source's own time. Anything else that changes (description, location, times, attributes) updates the map with `incident.updated` but is not a change. The same data again is nothing. A record held by the quality checks is nothing until the operator applies it: applying is a new incident, merging is at most a change of the incident it joins.
- **The hook.** `Promoter(on_changes=...)` is called with the cycle's changes **inside its transaction**, before the commit, in `cycle()` and in an operator's decision. Whatever it writes is committed with the data it describes; if it fails, nothing is committed or published and the next cycle finds the same changes again. The events it returns are published with the cycle's, after the commit.
- **Alerts.** The CoreAPI wires `AlertService.on_changes` (`app/business/services/alerts.py`). Each change is one alert (`app/business/domain/alerts.py`): `new_incident`; `severity_change` when the severity changed, even with the status; `status_change` when only the status did. The alert keeps every field that changed. See the README, "Incident alerts".
- **New means new to the platform.** An incident is new the first time the Global DB sees it, whatever its start date. The first load of a source (or of an empty Global DB) makes one `new_incident` alert for every incident the source lists.

## Operator-owned fields

The operator owns what is theirs: a source that does not carry a field never overwrites it.

- Incident severity, validation and publication are kept. A new incident without severity gets `unknown`, because the Global DB requires one.
- Asset status is kept; a new asset without one gets `unknown`. Without an `agency_ref`, the owning agency and the callsign are kept too.
- Once a station has set an asset's status (`asset.status_set_by`, issue #72), the source's status is ignored: its position, type and callsign still update.
- An asset whose only change is `last_update` (a parked aircraft) is updated without an event.
- Source-specific attributes are merged, never replaced.
- An incident `end_date` before its `start_date` is clamped to the `start_date`.
- A source's `trust_level` only changes when the source sends one; new sources default to 3.

## Data quality checks

Threat model PT6 asks that implausible data be flagged instead of applied silently (issue #86). The ingestion worker already rejects malformed records (see the connector contract), but it cannot judge plausibility: that needs the last known state, which lives in the Global DB. So the Promoter, the gate between the landing zone and the operational picture, checks every `incident` and `asset` row before applying it.

A row that fails a check is **held, not applied**: the Global DB keeps the previous state, no change event is emitted, and the row is stored as a [Data Quality Flag](./core-extensions.md#data-quality-flag) with the rule and a readable reason. The Real Time DB is not changed: it keeps what the source sent.

### Rules

The checks run in this order, and the first that fails flags the row.

| Rule | Applies to | Fails when |
| --- | --- | --- |
| `older_than_current` | incident, asset already in the Global DB | The row's `last_update` is strictly older than the last one the same source sent: for an incident, `incident_source.source_updated_at` (not `incident.last_update`, which an operator's edit also moves); for an asset, its `last_update`. A row without `last_update`, or with the same one (the overlap re-reads), is not checked. |
| `outside_territory` | incident, asset | The position is farther from the Portuguese territory (mainland, Madeira, Azores) than the margin. |
| `impossible_movement` | asset already in the Global DB | Moving from the stored position to the new one would need a speed above the limit for the asset type. Moves under 1 km are ignored (GPS noise). A move of 1 km or more with no time elapsed, or with time going backwards, also fails. |
| `possible_duplicate` | new incident (no link to its source yet) | An incident that is not closed, from another source or created manually, has the same type, is within 2 km and started within 3 h of the new one. Duplicates within one source are already prevented by the `(source, external_id)` link, and two incidents of the same source are never compared. An incident whose location is an area is compared by a point inside it. |

Series rows (`rt_series`) and observations are not checked: they are readings, not state, and an old reading is normal there.

### Settings

The limits are settings with defaults, so changing them needs no code change: set them in `.env`, and `docker-compose.yml` passes them to the CoreAPI (an empty value means the default). The values below are assumptions until the team confirms them (`ASSUNÇÃO` in the code).

| Setting | Default | Meaning |
| --- | --- | --- |
| Territory | `app/business/domain/territory.geojson` | Polygons of the mainland, Madeira (with the Selvagens) and the Azores, WGS 84: the Natural Earth 1:10m Admin 0 map units (public domain), simplified to about 200 m |
| `QUALITY_ASSET_MARGIN_M` | 30000 | Margin around the territory for assets: firefighting aircraft may operate near or across the border |
| `QUALITY_INCIDENT_MARGIN_M` | 2000 | Margin around the territory for incidents. At 1:10m the coastline is only accurate to a few hundred metres (Ponta Delgada and Cabo da Roca fall just outside it), so an incident on the coast must not be flagged |
| `QUALITY_MAX_SPEED_KMH` | `helicopter=350,airplane=900,ground_vehicle=200,*=900` | Speed limit per asset type, in km/h; `*` is any other type, which gets the most permissive limit. A malformed list stops the CoreAPI at startup. |
| `QUALITY_MIN_MOVE_M` | 1000 | Moves shorter than this are never flagged |
| `QUALITY_DUPLICATE_DISTANCE_M` | 2000 | Distance for a possible duplicate |
| `QUALITY_DUPLICATE_WINDOW_S` | 10800 | Difference between start dates for a possible duplicate |

### One flag per record and rule

A source that keeps sending the same implausible record (an aircraft over Spain, read every 5 minutes) must not fill the list.

- There is at most one **open** flag per rule, table, source and external id. A newer row that fails the same rule updates it: the held record, `last_seen` and `occurrences` change, and no new event is emitted.
- A row already seen (the overlap re-reads the same `rt_state` row) never changes a flag.
- When a newer row of the same record passes every check, it is applied as usual and the open flag becomes `superseded`: the source corrected itself.
- After a flag is resolved, only a newer row that fails again opens a new one.

### What the operator can do

Flags are visible through the API and over SSE (`quality.flagged` and `quality.resolved` carry the whole flag); the COP shows them once it is integrated with the backend. To see the checks on a running stack without the COP, follow the demonstration, see instructions for it in the project. 

| Action | Effect |
| --- | --- |
| `GET /api/quality/flags` | List the flags, most recently seen first, filtered by status (open by default, `all` for every status), rule and source |
| `GET /api/quality/flags/{id}` | One flag |
| `POST /api/quality/flags/{id}/apply` | Apply the held record as it was received, without the checks except `older_than_current`: a held record older than the current state is refused (409). For a possible duplicate, this creates a separate incident. |
| `POST /api/quality/flags/{id}/merge` | Only for `possible_duplicate` (otherwise 409): link the record's source to the existing incident (`incident_source` with its external id) and apply the held record to it, so this and every later update of it go to that incident |
| `POST /api/quality/flags/{id}/dismiss` | Discard the held record |

The three decisions need `X-Station-Id`, and a flag that is no longer open answers 409. Applying and merging go through the Promoter, in one transaction with the flag: only `older_than_current` is still checked, and an `audit_log` entry (`quality.applied` or `quality.merged`) is written on the incident or asset that changed, by the station. Dismissing changes nothing but the flag.

Each decision records the station and the time, and emits a `quality.resolved` event; so does a flag that becomes `superseded`. A new open flag emits `quality.flagged`; an open flag updated by a newer row emits nothing. Like every event, they are published only after the transaction that produced them commits (the cycle, or the operator's decision). The Promoter snapshot counts the flags raised in `flagged`, next to `skipped`.

Applying is decided per record: a later row of the same record is checked again. A row skipped for bad data (no location, a CHECK violation) is still only logged and counted, as before.

### Limits

- The Berlengas are not in the territory (Natural Earth leaves them out at 1:10m), so an incident there is flagged; the operator applies it.
- The checks only protect the Global DB. Plugin tables in the Real Time DB (such as `adsb_track_point`) keep what the source sent; anything that shows them must not treat them as validated.
- Incidents promoted before these checks have no `source_updated_at` yet, so `older_than_current` starts checking them after their next update.
- `impossible_movement` compares with the last **applied** position. If a wrong position was applied before these checks existed, the first correct one after it may be flagged; applying it fixes the state.
- The checks read what is in `rt_state`, which keeps the last row written, not the newest by `fetched_at`. Rows of one feed reach the Real Time DB in order (the Kafka key is `plugin/job`), but two feeds that write the same record (the Fogos.pt incidents and burned areas feeds both write `fogos_burn_area`) go through different partitions, so an older row can be written after a newer one. For incidents and assets, `older_than_current` holds that row back. Plugin tables are not checked and may show the older version until the source changes again. Guarding the `rt_state` trigger with `fetched_at` was considered and left out: a worker clock that goes back would make it drop new data without any trace.
- `possible_duplicate` only looks at new incidents. Two incidents already in the Global DB that turn out to be the same are for the operator to relate (`incident_relation`, "duplicate of" / "merged into"); there is no API for that yet, and it is outside issue #86.

## Where the code lives

| Concern | Module |
| --- | --- |
| Cycle logic, caches, diffs, events | `app/business/services/promoter.py` |
| Data quality rules (pure functions, no database) | `app/business/domain/quality.py` |
| Data quality limits read from the environment | `app/config.py` (`quality_limits_from_env`) |
| Territory polygons | `app/business/domain/territory.geojson` |
| Operator actions on flags | `app/business/services/quality.py` |
| Change detection (pure function) | `app/business/domain/changes.py` |
| Which alert a change makes, and who receives it (pure functions) | `app/business/domain/alerts.py` |
| Writing, listing and acknowledging alerts; station preferences | `app/business/services/alerts.py` |
| Alert storage, acknowledgement and muted types | `app/persistence/repositories/alerts.py` |
| Alert schema extensions (types, `changes`, `source`, `alert_mute`) | `app/persistence/schema_alerts.sql` |
| Alerts API | `app/presentation/routers/alerts.py` |
| All promotion SQL, transaction and savepoints | `app/persistence/repositories/promotion.py` |
| Flag storage and queries | `app/persistence/repositories/quality.py` |
| Catalog lookups (create on the fly) and id-or-name resolution | `app/persistence/repositories/catalogs.py` |
| Ingest schema extensions (`external_id`, `ingest_cursor`, `source_updated_at`, `data_quality_flag`) | `app/persistence/schema_ingest.sql` |
| Flags API | `app/presentation/routers/quality.py` |
| Event bus and event types | `app/business/events/__init__.py` |
| SSE serialization | `app/presentation/routers/stream.py` |
