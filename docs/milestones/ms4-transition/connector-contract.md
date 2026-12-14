---
date: 2026-12-06
order: 9
description: How a data connector plugs into the ingestion worker, what the contract guarantees, how its data reaches the API, and how to write a new one
---

# Connector plugin contract

A connector brings one external data source into Ad Omnia. The contract is the only thing a connector has to know: it fetches raw data and translates it to the [common data model](../ms2-elaboration/data-model.md). Scheduling, retries, health, validation, de-duplication and delivery belong to the **host**, and promotion to the core database and the API belong to the **Promoter**, so a new source can be added without changes to the core platform.

Source: `ingestion_worker/app/connector.py` (contract and host), `models.py` (rows), `common.py` (HTTP helpers), `connector_runner.py` (what runs a connector in its container), `gateway.py` (the worker's door for those containers), `broker_gate.py` (the plugin broker check), `mock_connector.py` (living example). The connectors themselves are in `ingestion/<id>/` of the plugins repo. The Promoter is `core_api/app/business/services/promoter.py`.

## Connectors are ingestion plugins

Every connector is a plugin like any other: a bundle (`manifest.json` and `service/`) installed, configured, switched
and removed in the app (Plugins). Its manifest says `"contributes": ["ingestion", "service"]`, the kinds of data it
`provides` (shown as "Contribui com") and its `settings` (environment variables of its service: keys, interval,
options). What makes it an ingestion plugin:

| | Ingestion plugin | Other plugin with a service |
| --- | --- | --- |
| Purpose | Bring external data in | Extra features and analysis for the private app |
| Image | `FROM ${BASE}`: the ingestion worker's image (this contract and its runner, `app/connector_runner.py`) | Its own |
| Runs in | Its own container, `adomnia-ingestion-<id>`, on the `connectors` network | Its own container on the internal `plugin` network |
| Reaches | The internet (its source) and the ingest gateway of the worker; no database, Kafka, core or other plugin | The plugin broker only |
| Hands its data to | The ingest gateway (`app/gateway.py`), with a token of its own id: checked again, then the plugin broker, then Kafka | The plugin broker, on request |
| Settings and keys | Set in the app; keys stored encrypted (`PLUGIN_SECRETS_KEY`), given to its service through the broker | None |

```
plugin container ──HTTP──▶ ingest gateway (worker) ──▶ plugin broker check ──▶ Kafka ──▶ Real Time DB / broker memory
  (connector_runner)          manifest, batches,          (as every batch)        (ephemeral feeds never reach a DB)
                              status, its settings
```

- **Installed** from the app: uploaded, or from "Disponíveis para instalar" (the bundles in `ingestion/` of the plugins repo,
  mounted read only in the Core API as `PLUGIN_SEED_DIR`). The broker builds the image with `BASE` set to
  `INGESTION_BASE_IMAGE` and runs it with `CONNECTOR_ID`, `CONNECTOR_TOKEN` (HMAC-SHA256 of `PLUGIN_CONNECTOR_TOKEN`
  and the id) and `GATEWAY_URL`.
- **Configured** in Plugins → Configurar. The Core API checks each value against the manifest, keeps keys sealed with
  AES-256-GCM (`app/business/domain/secret_box.py`) and never sends them back to the browser (only "set"). The broker
  keeps the plugin's environment in memory (resent every minute); the runner reads it through the gateway and starts
  the connector again with it, without restarting the container.
- **Switched** on and off like before (`/api/ingestion-plugins`): the gateway tells the container.
- **Removed** from the app: container and image go; the data it stored stays.
- **Untrusted.** The gateway checks the manifest, accepts only declared jobs and tables, validates every record again
  (`validation.screen_rows`) and writes the status only for the plugin's own sources, with its manifest's attribution.
  The container runs with a read-only file system, every Linux capability dropped, `no-new-privileges`, 256 MB of
  memory, half a CPU and 128 processes (`plugin_gateway/app/services/runtime.py`). A crash, an out-of-memory or a
  segfault stops only its container, which Docker restarts up to 3 times.

The worker can still run connectors in its own process (`INGEST_PLUGINS`, empty by default) for development and tests
(`mock_connector:MockConnector`).

### Map layers and tracks

The core and the app know no plugin: an ingestion plugin that wants its data on the COP map says so in its manifest,
and says how each row looks in the row itself.

- **`layers`**: each one a plugin service's layer (`id`, `name`, `geometry`, `icon`, `legend`), plus `from`, where the
  core reads its features: `{"observations": "<type>", "maxAgeMinutes": n}` (the latest stored observation of that
  type for each `ref`; add `"display": "<name>"` to draw the one of that name in the row's `displays`, when one row
  feeds several layers, such as one per weather measure) or `{"snapshot": "<table>"}` (an ephemeral table, from the broker's memory). Optional: `focus` (what the operator
  can keep only, such as "Só emergências"), `group` (false: never group points), `heading` (arrows), `track`,
  `palette` (`severity` or `risk`), `startsOn` (false by default: off until the operator turns it on) and
  `refreshSeconds`. The core lists these plugins with the plugin services (`GET /api/plugin-services`) and serves each
  layer at `GET /api/plugin-services/<id>/layers/<layer>`, so the app draws them like any plugin layer.
- **`views`** (optional, 2 to 4) in a layer: ways to draw the same layer that the operator picks between (Campo /
  Estações), each `{"id", "name", "geometry", "from"}` with optional `kind`, `heading` and `scale`. The app asks for one
  with `?view=<id>` (the first when omitted). `kind: "field"` (points only, with a `scale`) says the points sample
  something continuous over the territory: the app draws a smooth surface in the scale's colours with labelled
  isolines, or flowing particles when the view has a `heading`. `scale` is `{"unit", "stops": [[value, "#rrggbb"], ...]}`
  (2 to 9 stops, ascending): features are coloured by their `value` instead of their tone, and the legend shows it.
- **`display`** in each row to draw (in an observation's `content`, or as a field of an ephemeral row), made with
  `app/display.py`: `tone`, `title`, `state` (its type or why it stands out), `label`, and optionally `ref` (the key of
  its track), `heading`, `focus` and `value` (a number, for layers coloured by a `scale`). Texts are in Portuguese, like every manifest. Rows without a valid `display` are
  not drawn. A row drawn by several layers carries `displays` instead: `{"<name>": display, ...}`.
- **`tracks`**: `{"id", "table", "key"}`, one of the plugin's own time series and the field that names what moves. A
  layer with `track` draws the path of a clicked feature (`GET /api/plugins/<id>/tracks/<track>/<ref>?hours=1..24`),
  from what is already stored: drawing a path never asks the source again.

### Assignments

A connector that brings a fleet can also hear where the operators send it. It declares `"receives": ["assignments"]` in
both manifests and implements `Plugin.assigned(assignments, ctx)`:

```
assign / release (Core API) ─▶ plugin broker (memory) ─▶ ingest gateway (GET state) ─▶ runner ─▶ Plugin.assigned ─▶ fleet
```

- **The whole list, every time.** `assignments` is every active assignment of the assets this plugin brought (never
  another plugin's), each `{id, asset, incident, type, severity, lat, lon, issued_at}`, with `asset` the natural key the
  plugin gave it. `lat` and `lon` are where it has to go: the point the operator chose, or the incident. `incident`, `type`
  and `severity` are null for an asset only positioned, which waits there and stays available. It is the
  intended state, not a queue: the plugin compares it with what its fleet was last told and sends only the difference. An asset no longer in the list was released.
- **When.** The core sends it on every assignment, release or change of the incident, and again every minute. The runner
  calls `assigned` each time it asks for its state (5 s) while the plugin is on, so a call that fails is repeated.
- **Unknown is not empty.** Until the core sends a list (a broker that restarted), `assigned` is not called.
- **Base.** `AssetRow.base_lat` and `base_lon` say where the asset is kept (the fire station). With them, operators can send
  it back there: an assignment like any other, with the base as its destination.
- **Progress.** Once an operator assigns an asset, a source only changes its status if the row says which assignment it
  is about (`AssetRow.assignment`): `en_route` or `on_scene` for the active one. After a release, `available` or
  `unavailable` without an assignment. A status an operator set by hand still wins.

`ingestion/fiware` of the plugins repo is the example.

## Data flow

```
 plugin container (connector_runner)
   external API ─▶ Plugin.fetch ─▶ Plugin.normalize ─▶ Host (validate, de-duplicate)
                                                         │
                                                     RemoteSink ──HTTP──▶ POST /connectors/<id>/batches
 ─────────────────────────────────────────────────────── │ ─────────────────────────────────────────────
 ingestion worker                                        ▼
                                          gateway (gateway.py): declared job and tables? every record again
                                                         │
                                                     GatedSink ──▶ plugin broker: POST /connectors/<id>/batches
                                                         │          (on? job and source declared? each record checked)
                                                         │ only the records the broker accepted
                                                     KafkaSink ──▶ answer to the container ──▶ Plugin.committed
                                                         ▼
                                            Kafka topic `ingestion.raw`
                                                         ▼
                          consumer (apply_message) ─▶ Real Time DB  (rt_state / rt_series)
 ─────────────────────────────────────────────────────── │ ─────────────────────────────────────────────
 core API                                                ▼
                                         Promoter (every ~2 s)
                                                         ▼
                          Global DB ─▶ /api/incidents, /api/assets, /api/observations, SSE events
```

The gateway answers a batch only after Kafka confirmed it, so `committed` still runs in the container only after the
data was delivered. Each container reports the status of its sources to the gateway (`POST /connectors/<id>/report`)
every 10 s; the gateway adds the manifest's attribution and writes it to `rt_source_status` (`/api/sources` reads it).
A connector run inside the worker (`INGEST_PLUGINS`) skips the container and the `RemoteSink`, and goes straight to the
`GatedSink`; the worker writes its status itself.

### What reaches the Global DB and the API

| Row table | Mode | Real Time DB | Global DB | API |
| --- | --- | --- | --- | --- |
| `plugin`, `source` | upsert | `rt_state` | `plugin`, `source` | `/api/sources` (status from `rt_source_status`) |
| `incident`, `incident_source` | upsert | `rt_state` | `incident`, `incident_source` | `/api/incidents`, SSE `incident.created` / `incident.updated` |
| `asset` | upsert | `rt_state` | `asset` | `/api/assets`, SSE `asset.created` / `asset.updated` |
| `observation` | upsert or append | `rt_state` or `rt_series` | `observation` | `/api/observations` |
| Any other table | upsert or append | `rt_state` or `rt_series` | not promoted | Rows with an `incident_key` are joined to `/api/incidents/{id}` under `extensions`; tables named in the manifest's `tracks` are served as paths (`/api/plugins/<id>/tracks/...`) |
| Any table of an ephemeral feed | ephemeral | never | never | Only the plugin's map layers, from the broker's memory (see [Ephemeral feeds](#ephemeral-feeds)) |

Plugin-owned tables (for example `fogos_incident_detail`, `fogos_burn_area`, `ipma_*`, `adsb_track_point`) stay in the Real Time DB. This follows the data-model rule: **plugins may reference the core, the core never references a plugin.**

## The contract

A plugin is a subclass of `Plugin` with a `manifest` and two methods for each feed:

```python
Plugin.fetch(feed, ctx)      -> RawPayload   # get data from the external source
Plugin.normalize(feed, raw)  -> Iterable[Row]  # translate to the common model
```

Optional:

| Method | Use |
| --- | --- |
| `data_timestamp(feed, raw)` | The date the feed says its data has (for example IPMA's `dataUpdate`). Separates "the request failed" from "the file is old". |
| `committed(feed, raw)` | Called by the host after the Sink accepted the rows of `normalize(feed, raw)`. The only place where a plugin should update state it keeps between runs (see [State between runs](#state-between-runs)). |
| `run(task, ctx, params)` | Processing over app data (simulations, analysis) instead of fetching. Declared as `Task`s in the manifest. |
| `assigned(assignments, ctx)` | The active assignments of the plugin's own assets, for a plugin that `receives` them (see [Assignments](#assignments)). |
| `close()` | Release resources. |
| `disabled_reason()` | A reason for the host to register the plugin as `disabled`, as it does when a required secret is missing: the plugin makes no request and the reason is shown in the source status (`disabled_reason` in each feed of `GET /api/sources`). Use it when the plugin's own configuration is missing or invalid, such as an empty or unreadable OpenSky aircraft list. Called once, at registration; if it raises, the plugin is disabled too. |

## Responsibilities

| Plugin | Host |
| --- | --- |
| `fetch(feed, ctx)` returns the raw response | Schedules each feed, with jitter |
| `normalize(feed, raw)` returns typed rows | Retries with exponential backoff; slows down on HTTP 429 |
| `data_timestamp(feed, raw)` (optional) returns the date the feed declares | Computes the source status; a crashing plugin cannot report its own |
| `committed(feed, raw)` (optional) advances the plugin's own state | Validates rows, deduplicates, hands batches to the Sink, then calls `committed` |
| `run(task, ctx, params)` processes app data (simulations, analyses) | Isolates failures per feed and per task |

A plugin never writes to a database. It returns rows and the host delivers them. The contract gives it `ctx.reader` to read app data, limited to the tables declared in `Manifest.reads`, but no host has a `CoreReader` configured yet (a container cannot reach a database at all), so no connector declares `reads` today and a query raises.

### Manifest

| Field | Meaning |
| --- | --- |
| `id`, `name`, `version` | Identity. `id` is the unique plugin name in the Global DB. |
| `license` | Terms of use, attribution (`attribution` text in Portuguese, `attribution_url`, `attribution_logo`), `commercial_use` and `public_display` (`None` = still to confirm). Shown by the COP and the public app. See [source attributions](./source-attributions.md) and [data source licenses](../ms3-construction/data-source-licenses.md). |
| `sources` | `SourceRow`s: name, type, `trust_level`, `staleness_threshold_s`. One per origin of data. |
| `feeds` | One `Feed` per periodic request. |
| `tasks` | `Task`s for on-demand or scheduled processing. |
| `reads` | Core tables the plugin may read through `ctx.reader`. |
| `secrets_required` | Environment variables. Without them the plugin is registered but `disabled` and makes no request. |
| `secrets_optional` | Environment variables the plugin can use if present. |
| `receives` | What the core sends to the plugin: `assignments` (see [Assignments](#assignments)). |

This is the Python `Manifest` of the connector. The bundle's `manifest.json` declares the same plugin to the app and the
broker, and adds what only they use: `contributes`, `provides`, `settings`, `layers` and `tracks` (see
[Connectors are ingestion plugins](#connectors-are-ingestion-plugins)). `tests/test_bundles.py` of the ingestion plugins
checks that both agree.

The host checks the manifest when the plugin is registered and refuses it if a source name is repeated, a feed points to an undeclared source, `interval_s <= 0`, a feed has no `emits`, or a synthetic task writes to a live table.

### Feed

| Field | Meaning |
| --- | --- |
| `key` | Unique inside the plugin. |
| `source` | Name of one of the manifest's sources. |
| `interval_s` | Seconds between runs. |
| `emits` | Tables the feed may write, each with a mode (below). |
| `staleness_s` | No success for longer than this means `outdated`. Default: the source's threshold, else 3 × `interval_s`. Connectors should set it with `fresh_after(interval_s)` (see [Source status](#source-status)). |
| `max_data_age_s` | If the feed declares its own date and it is older than this, `outdated`. |
| `params` | Anything the connector needs (path, region, kind). |

### Emit modes

| Mode | Behaviour | Lands in | Use for |
| --- | --- | --- | --- |
| `upsert` | Insert or update by natural key (`Row.key()`) | `rt_state` | Current state: incidents, assets, warnings, readings the source may revise |
| `append` | Insert only if the key (and time) is new | `rt_series` | Time series: track points, station readings |
| `ephemeral` | The whole run is one snapshot that replaces the previous one; **never stored** | Plugin broker memory only | Data whose source forbids storing it (TomTom traffic), or a snapshot only the map needs (IPMA's interpolated weather field, `ipma_field_point`) |

A table has one mode per feed. The same core table can be fed in different modes by different feeds (IPMA writes seismic events as `upsert` and station readings as `append`, both as `observation`).

### Ephemeral feeds

Some sources forbid storing their data (TomTom's terms limit caching and forbid building a database from it). Their
feeds declare every table as `Mode.EPHEMERAL`, and then:

```
Plugin.fetch -> Host (in the plugin's container) -> RemoteSink -> worker gateway (checked again)
   -> GatedSink (broker checks the batch) -> KafkaSink -> topic `ingestion.ephemeral`
   -> worker relay (kafka_io.relay_forever) -> plugin broker POST /connectors/<id>/snapshots (checked again, memory)
   -> Core API GET /connectors/snapshots/<table> -> the plugin's map layer (GET /api/plugin-services/<id>/layers/<layer>)
```

**Hard rules (do not relax without reading the source's terms again):**

- Ephemeral rows are never written to the Real Time DB, the Global DB, a file or a log line. `realtime_db.apply_message`
  refuses an ephemeral message even if one reaches `ingestion.raw`.
- The raw payload is never sent (`Batch.raw_payload` is `None`), so `rt_raw_payload` never holds it either.
- `ingestion.ephemeral` keeps messages 15 minutes (`retention.ms`), segments roll every 5 (`EPHEMERAL_TOPIC_CONFIG`).
- The broker keeps only the latest complete snapshot of each job, drops it when it expires (`staleness_s`, or three
  intervals) and hides it at once when an operator switches the connector off. A restart of the broker forgets it.
- The Core API reads it on each request and answers with `Cache-Control: no-store`.
- A feed cannot mix ephemeral and stored tables, and a task cannot be ephemeral (`check_manifest`).
- Every run is delivered even when the payload is unchanged or empty, so the snapshot never expires while the
  source works and an empty answer clears the old one.
- A secret passed in the query string (TomTom's `key`) must never reach an error message: errors become the source
  status shown in the COP. `tomtom_plugin.TomTomError` describes failures without the URL.

### Rows

Rows are immutable dataclasses in `models.py`. Each has a `table` and a `key()` (the natural key). Core rows (`IncidentRow`, `IncidentSourceRow`, `AssetRow`, `ObservationRow`, `SourceRow`, `PluginRow`) map to core entities. A connector with its own structure defines its own `Row` subclass, referencing the core by natural key.

### Conventions for the core rows

The Promoter relies on these rules. They are what lets a new connector reach the API without changing the core.

**Natural keys are shared between connectors.** The Real Time DB keys a row by its table and natural key, not by the plugin that wrote it. Two connectors that can report the same real-world thing with the same id overwrite each other's row on every run. Prefix the key with the connector when another connector may use the same id (the Fogos.pt aircraft are `fogos:4ca123`, while OpenSky uses the bare `4ca123`). In `append` tables the key also includes the time, so a point repeated by two connectors at the same instant is stored once.

**Incident.** `natural_key` is the id in the source prefixed with the source (`fogos:2026012345`). `lat` and `lon` are required to be promoted (a row without them is skipped and counted). The operator owns `severity`: a source that does not send one never overwrites the operator's.

**Asset.** `natural_key` is the id in the source (the `icao24` of an aircraft). `lat` and `lon` are required.

- With an `agency_ref`, the asset belongs to that agency and keeps the source's `callsign` (the Fogos.pt aircraft carry their operator, for example `HELIBRAVO`, and their call sign, for example `HOTEL01`).
- Without it (OpenSky), the asset belongs to the agency *ADS-B (sem agência atribuída)* and its `callsign` in the core is the `natural_key` in upper case. The flight callsign is kept in `source_specific_attributes`, because it repeats between aircraft and would break `UNIQUE (owned_by, callsign)`.
- The operator owns `status` and, for assets without `agency_ref`, the owning agency. A source that does not send them never overwrites them.
- `position_of` set to another source's asset key (`fogos:<icao24>`) makes the row only a position for that asset: the Promoter moves it when the position is newer and passes the quality checks, and never creates an asset from such a row nor changes its callsign, type, agency or status. OpenSky uses it for the Fogos.pt fleet, which flies with a transponder but whose Asset comes from Fogos.pt.
- `/api/assets` returns only assets seen in the last 15 minutes by default (`max_age_s=0` returns all), so aircraft that stopped transmitting, or commercial traffic, do not fill the map.

**Observation.** `natural_key` is unique per reading (include the station and the time). `observed_time` and `content` (JSON) carry the data; `lat` and `lon` may be `None`. A repeated reading does not duplicate. A revised one (a corrected earthquake) updates the content. For the latest state of something that moves (`aircraft_position`, `vessel_position`), use one key per thing (the ICAO24, the MMSI) in an `upsert` feed: a newer reading moves the observation's `observed_time` too, and an older one never undoes it.

**Extension of an incident.** A plugin row with an `incident_key` equal to the `natural_key` of an incident is shown in `GET /api/incidents/{id}` under `extensions[<table>]`, without a list in the core. It is a one-to-one specialisation (data-model: *Fogos.pt Incident Detail*). Do not reuse the name of a core table.

- One incident can have several extensions, one per table (the Fogos.pt plugin writes four). Each table holds one row per incident: a second row with the same `incident_key` replaces the first, so history goes to `observation` or to an `append` table instead.
- A row must fit the validator limits (2 000 values and 64 KB, see `validation.py`). Geometries are therefore simplified before they are emitted, and the row says so (`vertices_original`, `simplified`).
- Extensions are part of the private API only. Fields that may hold personal details (street addresses, names) must not be copied to the public payload.

**Catalogs.** Types, statuses and severities are created in the Global DB the first time a connector sends a new value (logged at INFO). They are not defined by the team yet, so mark every assumption in the module docstring (`ASSUNÇÃO`).

## What the host guarantees

| Guarantee | How |
| --- | --- |
| Rows are valid | A row with bad **data** is rejected alone, counted and logged; the other rows are delivered (see [Rejected records](#rejected-records)). A **plugin bug** (a value that is not a `Row`, a table not in `emits`) fails the whole run and nothing is delivered. |
| No duplicates in a batch | Same table and key: the last one wins. Rows with an empty key are never merged. |
| Unchanged data is skipped | If the payload's SHA-256 equals the last successful one, `normalize` is not run and nothing is sent. |
| Synthetic data never reaches live tables | A `Task` marked `synthetic=True` cannot emit `incident`, `asset`, `observation`, `assignment`, `order`, `alert`, `recommendation`, `prediction` and the other live tables (FR-PRD-2). |
| Sources are known before data | At registration the host publishes the `Plugin` and `Source` rows. |
| Delivery is acknowledged | `KafkaSink.write` returns only after the broker confirms; if it fails, the feed counts a failure and runs again later. |
| Plugin state follows delivery | `committed` runs only after the Sink accepted the batch. A failed delivery leaves the plugin state as it was, so the retry sees the same situation. |
| Writes are idempotent | The consumer commits the Kafka offset after the database transaction, so a message may arrive twice and changes nothing the second time. The Promoter only writes and emits an event when something changed. |
| The worker can only insert | The worker connects to the Real Time DB as `ingest_writer`, which has `INSERT` on the input tables (`rt_state_log`, `rt_source_status_log`, `rt_series`, `rt_raw_payload`) and nothing else: no `SELECT`, `UPDATE`, `DELETE` or DDL. The current state (`rt_state`, `rt_source_status`) is kept by `SECURITY DEFINER` triggers owned by the database owner, and the schema is applied by the `realtime_migrate` step, never by the worker. The CoreAPI reads as `core_reader`, which only has `SELECT`. |

### Rejected records

The host separates bad data from plugin bugs. Bad data is never allowed to stop the good records of the same feed.

| Problem | Example | Effect |
| --- | --- | --- |
| Plugin bug | A row for a table not in `emits`; something that is not a `Row` | The run fails (`ContractViolation`), nothing is delivered |
| Bad data | Missing field, bad format, NUL, NaN, text too long, naive datetime, latitude 95 | That record is rejected; the rest is delivered; the run is `ok` |

Two places reject records, and a plugin author uses the first:

1. **In `normalize`, one `try/except` per source record.** `validation.collect(records, build, table=..., rejected=...)` calls `build` for each record. A data error (`KeyError`, `TypeError`, `ValueError`, ...) rejects that whole record, however many rows it would have produced. Anything else (a bug) is not swallowed. Return the `Rejected` markers together with the rows: `return [*rows, *rejected]`. Failures of the **structure** of the payload (a missing `data` key) should still raise: the whole feed is bad, not a record.
2. **In the host, on every row** (`validation.validate_record`):

| Rule | Applies to |
| --- | --- |
| No NUL character (Postgres refuses it in JSONB), text encodable as UTF-8, text up to 8192 characters | Every string of every table, also inside nested values and dictionary keys |
| Numbers finite (no `NaN`/`Infinity`), integers fit a BIGINT, only plain types (no `bytes`, no objects) | Every field |
| Datetimes with time zone; `lat` in [-90, 90], `lon` in [-180, 180] | Every field of that name |
| At most 8 levels of nesting, 2000 values and 64 KiB per row | Every row |
| `natural_key` / `incident_key`: letters, digits and `: _ . -`, up to 128 characters | Every table that has them |
| `type`, `status`, `severity`: lower case, digits and `_`, up to 64 characters | Core tables only (`incident`, `asset`, `observation`, `source`) |
| `description` up to 2000 characters; `content` / `extra` up to 4 levels and 16 KiB | `incident`, `observation` |
| `lat` and `lon` required | `asset` |

If an `incident` row is rejected, every row of the same run whose `incident_key` equals its `natural_key` (`incident_source`, `fogos_incident_detail`, ...) is rejected with it, so nothing is left orphaned.

Rejections are visible in three places: `Outcome.rejected`; the log (one summary line plus at most 5 detailed lines per run, with control characters removed so a record cannot forge log lines); and `last_rejected` / `rejected_total` in each feed of the source status (`GET /api/sources`). Rejections are counted per output row, so one unreadable station reading counts twice when it should have produced a `ipma_station_reading` and an `observation`.

### State between runs

Some plugins need to remember something between runs. The Fogos.pt plugin remembers which incidents were open, to close the ones that disappear from the list. Such state must not change in `normalize`: if the delivery then fails, the retry would not see what the first run saw, and the information (here, a closure) would be lost. The pattern is to compute the new state in `normalize`, keep it as pending, and apply it in `committed`:

```python
def normalize(self, feed, raw):
    ...
    self._pending = new_state  # not applied yet
    return rows


def committed(self, feed, raw):
    self._open, self._pending = self._pending, None
```

If `committed` raises, the host logs it and carries on (the delivery already happened).

### Source status

The host computes the status of each feed; a connector cannot report its own. A source shows the worst status of its feeds.

| Status | Meaning |
| --- | --- |
| `pending` | Never ran. |
| `ok` | Last run succeeded and the data is fresh. |
| `degraded` | Last run failed, but still inside the staleness limit. |
| `outdated` | No success for longer than the limit, or the feed's own date is too old. |
| `unavailable` | 5 failures in a row (`failure_limit`). |
| `disabled` | Switched off by an operator (`desligado por um operador`), or required secrets are missing. |

`last_success_at` (last time we got data) and `data_updated_at` (the date the feed declares) are kept apart. The status is in `rt_source_status` and in `GET /api/sources`; if a source's reports stop for 60 s (its container, or the worker, is down), the API shows it `outdated`.

**Timing (NFR-AVL-1).** A source that stops responding must be flagged within 30 s. With polling, detection cannot be faster than "the reading that was due did not arrive", so the 30 s are counted from that moment:

| Step | Time |
| --- | --- |
| Margin for a late reading (`FRESHNESS_MARGIN_S`) | 15 s |
| Status report (the container's runner, or the worker's loop for in-process connectors, `STATUS_INTERVAL_SECONDS`) | up to 10 s |
| Promoter (Global DB status and SSE event) | up to 2 s |

A connector gets this by setting `staleness_s` (or the source's `staleness_threshold_s`) to `fresh_after(interval_s)`, which is the interval plus the margin. `outdated` is therefore reached `interval + 15 s` after the last success; `unavailable` needs 5 failed attempts, which with the back-off is about 29 minutes for a feed that runs every 120 s.

### Behind the plugin broker

Connectors are held to their manifest by the plugin broker, like uploaded plugins. Only the worker talks to it, with its
own token (`CONNECTOR_BROKER_URL`, `PLUGIN_CONNECTOR_TOKEN`); it never sees the Core API's `PLUGIN_BROKER_TOKEN`. A
connector container never reaches the broker: it reaches the worker's gateway, which does it on its behalf.

- **Registered.** `PUT /connectors/<id>`: the version, the sources, each feed and task with its source and the
  tables it writes (`emits`), and `reads`. A container's connector is registered when its runner sends its manifest to
  the gateway (`PUT /connectors/<id>/manifest`): the gateway checks it (`check_manifest`, and that the id is the one of
  its token), registers it with the broker and publishes its plugin and sources. The runner retries every 5 s until
  that succeeds. A connector run inside the worker is registered at start, retried every 5 s until the broker answers.
  Until then nothing of it goes to Kafka.
- **Every batch checked before Kafka.** `POST /connectors/<id>/batches` with the rows of one run. The broker refuses the
  batch (`403`) when the job or its source is not declared, and checks each record on its own (a declared table, a
  key of up to 10 strings or integers, data of at most 64 KiB, finite numbers): it answers which ones may go on and why
  the others may not, logged on both sides. Only the accepted rows reach Kafka. A broker that does not answer stops the
  batch, which counts as a failure of the feed and runs again later: data is never published unchecked.
- **Who produced each record.** The broker answers the connector and its registered version with every batch; in the
  Real Time DB each row keeps `plugin_id`, `fetched_at` and `payload_sha256`, whose raw payload holds the version.

### Switched off by an operator

Plugins in the app lists every connector (`GET /api/ingestion-plugins`). Switching one off or on (`PATCH /api/ingestion-plugins/<id>`, for every station, without a restart) goes:

```
Core API ──PUT /connectors/<id>/state──▶ plugin broker ◀──GET state (every 5 s)── worker gateway ◀── container runner: Host.switch
                                                       ◀──GET /connectors/states (every 5 s)── worker: Host.switch (in-process connectors)
```

The same answer carries the plugin's configuration: when it changes, the runner rebuilds the connector with it, without
restarting the container.

- The Core API tells the broker first and records the switch (`plugin.enabled`, `toggled_by`, `toggled_at` in the Global DB) after; if either fails, the broker is told the previous state again (`503` to the operator).
- The broker keeps nothing: the Core API sends it every connector's state every minute, so after a broker restart it knows them again within a minute (until then, connectors run).
- The broker also refuses (`409`) a batch of a connector switched off, so nothing of it reaches Kafka even before the worker hears it.
- A plugin switched off makes no request, and the consumer drops its batches still queued in `ingestion.raw`. Its sources show `disabled`.
- Switching one back on never lifts another reason it is disabled (missing secrets, `disabled_reason()`).
- `plugin.enabled` belongs to the operator: the Promoter updates a plugin's version and name when the plugin reports them again, never `enabled`.

### Failure isolation

- Every feed runs in its own thread, so a slow or failing feed does not delay the others.
- Exceptions, including `SystemExit`, are caught per run and counted as a failure of that feed only.
- After a failure the next run waits `interval × 2^(failures − 1)`, capped at 900 s. On HTTP 429 the host waits what the source asks for (up to 6 h).
- The last known data stays in the databases. A failing source is flagged, never erased.
- Every installed connector runs in its own container (see [Connectors are ingestion plugins](#connectors-are-ingestion-plugins)),
  so a segfault, an out-of-memory or a hung process stops only that plugin. Its sources go `outdated` when their
  reports stop (see *Source status*), and the others keep running.

Inside one container the isolation is per thread: one feed that exhausts the container's memory stops the other feeds
of the same plugin. Connectors run inside the worker (`INGEST_PLUGINS`, development and tests) share the worker's
process, as before.

## Writing a new connector

1. **Check the terms of use** of the source and add it to [data source licenses](../ms3-construction/data-source-licenses.md), including the attribution text, then declare it as described in [source attributions](./source-attributions.md).
2. **Write the plugin** in `ingestion/<name>/service/<name>_plugin.py` of the plugins repo (the bundle folder):

```python
from common import RawPayload, http_get, utc
from connector import Context, Emit, Feed, License, Manifest, Plugin, fresh_after
from models import IncidentRow, IncidentSourceRow, SourceRow

SOURCE = "Example feed"
INTERVAL_S = 120


class ExamplePlugin(Plugin):
    manifest = Manifest(
        id="example",
        name="Example",
        version="0.1.0",
        license=License(
            name="Example terms",
            url="https://example.org/terms",
            attribution="Fonte: Example",
            attribution_url="https://example.org",
            commercial_use=None,
            public_display=None,
        ),
        sources=(SourceRow(SOURCE, "api", staleness_threshold_s=int(fresh_after(INTERVAL_S))),),
        feeds=(Feed("incidents", SOURCE, INTERVAL_S, (Emit("incident"), Emit("incident_source"))),),
        secrets_optional=("EXAMPLE_API_KEY",),
    )

    def fetch(self, feed: Feed, ctx: Context) -> RawPayload:
        return http_get(ctx.client, "https://example.org/api/incidents", feed_key=feed.key)

    def normalize(self, feed, raw):
        import json

        for rec in json.loads(raw.content)["data"]:
            key = f"example:{rec['id']}"
            yield IncidentRow(
                natural_key=key,
                source=SOURCE,
                type="other",
                status="active",
                description=rec["title"],
                lat=rec["lat"],
                lon=rec["lon"],
                started_at=utc(rec["start"]),
                last_update=utc(rec["updated"]),
            )
            yield IncidentSourceRow(
                incident_key=key, source=SOURCE, first_seen=utc(rec["start"]), last_seen=utc(rec["updated"])
            )
```

3. **Make it a bundle**: `ingestion/<name>/manifest.json` (copy one: `"contributes": ["ingestion", "service"]`,
   `provides`, and one entry in `settings` per environment variable it reads, keys as `"type": "secret"`) and
   `ingestion/<name>/service/Dockerfile` (`FROM ${BASE}`, `COPY` its modules to `/srv/connector/`, `CONNECTOR_SPEC`,
   `CMD ["python", "-m", "app.connector_runner"]`). Add `<name>/service` to `pythonpath` in `ingestion/pytest.ini`.
   `ingestion/tests/test_bundles.py` checks that manifest, image and code agree, and its attribution.
   If its data goes on the map, declare `layers` (and `tracks`) in `manifest.json` and add a `display` to each row
   (see [Map layers and tracks](#map-layers-and-tracks)).
4. **Install it** in the app (Plugins → Disponíveis para instalar) and set its keys in Configurar. Nothing in the core
   or the worker changes.
5. **Test it** in `ingestion/<name>/tests/` of the plugins repo, next to its code, without network, with
   `httpx.MockTransport` and `Host` (see `ingestion/testing.py` and `ingestion/fogos/tests/test_fogos.py`). The tests
   import the contract from the `backend-private` checkout next to the plugins repo. Cover at least: the mapping of one record, a failing source, an unchanged payload and a record the contract must reject.
6. **Prove it reaches the API** if it adds a table or a kind of data, with a test like `test_new_connector_shows_up_in_the_api_without_touching_the_core` in `core_api/tests/test_pipeline_end_to_end.py`.
7. **Add a probe** (`<name>_probe.py`) if the API is new to the team. It stores samples in `./samples/<name>` so you do not hit the API on every iteration.

### Rules of thumb

- Keep `normalize` a pure function of the payload. Anything that needs the network belongs in `fetch`. State that must survive between runs is applied in `committed`.
- Respect the source's rate limits: choose `interval_s` from them and let `http_get` handle 429 and 5xx.
- Set the staleness threshold with `fresh_after(interval_s)`, unless the source is slower than its interval on purpose.
- Map to structured, non-identifying fields. Drop names, phone numbers and free text with personal details at this point ([GDPR analysis](../ms3-construction/gdpr-compliance.md)).
- Do not trust the source's coordinates blindly. If it flags them as unreliable, send `lat`/`lon` as `None`.
- Warn on schema drift (see `common.drift`) instead of failing.
- Note every assumption in the module docstring (`ASSUNÇÃO`), such as a type or status mapping the team has not defined yet.

## Testing a connector with the mock

`MockConnector` is deterministic and can simulate each failure the host has to survive:

```python
plugin = MockConnector(flags=MockFlags(fail=True))  # the source goes down
plugin.flags.fail = False  # and recovers
```

| Flag | Simulates |
| --- | --- |
| `fail` | Network error in `fetch` |
| `crash` | `SystemExit` in `normalize` |
| `slow_s` | A slow source (must not delay the others) |
| `stale` | A connection that works but a feed file that is days old |
| `invalid` | A row that violates the contract (datetime without time zone) |
| `undeclared` | A row for a table not in `emits` |
| `rate_limited_s` | HTTP 429 with a long wait |
| `static` | The same payload on every call (tests de-duplication) |

Load it by name, the same way the worker does: `INGEST_PLUGINS=mock_connector:MockConnector`.

Test layers:

| Layer | File | What it proves |
| --- | --- | --- |
| Contract and host | `ingestion_worker/tests/test_connector.py`, `test_validation.py`, `test_rejections.py` | Isolation, status, validation, back-off, the `committed` hook |
| Container, gateway and broker | `ingestion_worker/tests/test_connector_runner.py`, `test_gateway.py`, `test_broker_gate.py`, `test_ephemeral.py` | The runner and its configuration, the gateway's checks and tokens, the broker check before Kafka, ephemeral data never stored |
| Each real connector | `ingestion/<id>/tests/` of the plugins repo (`test_fogos.py`, `test_ipma.py`, `test_opensky.py`, ...) and `ingestion/tests/test_bundles.py` | Mapping, failure handling and NFR-AVL-1 timing against simulated HTTP; each bundle's manifest, image and code agree |
| Promoter | `core_api/tests/business/services/test_promoter*.py` | Real Time DB → Global DB for incidents, assets and observations, idempotence, operator-owned fields, positions of another source's assets, quality checks |
| API | `core_api/tests/presentation/routers/` (`test_incidents.py`, `test_assets.py`, `test_observations.py`, `test_sources.py`, `test_stream.py`, ...) | GeoJSON endpoints, filters, extensions, source status, SSE |
| Whole pipeline | `core_api/tests/test_pipeline_end_to_end.py` | A connector reaches the API through Kafka's message format, a failing one does not affect the others, a new connector needs no change in the core |

The worker tests need no database. The core API tests need a PostGIS and a Postgres database (`TEST_GLOBAL_DB_URL`, `TEST_REALTIME_DB_URL`); in CI (`.github/workflows/tests.yml`) they run against a PostGIS service container and fail, instead of being skipped, if the variables are missing.

## Connectors today

| Plugin | Feeds | Writes | Reaches the API as | Status |
| --- | --- | --- | --- | --- |
| `fogos` | Active occurrences of every type; aircraft fleet positions and tracks; satellite fire perimeters and detections without an incident; PyroCast spread simulations; burned areas (inline KML and ICNF figures, plus large closed fires once a day) | `incident`, `incident_source`, `fogos_incident_detail`, `fogos_perimeter`, `fogos_burn_area`, `fogos_simulation`, `asset`, `observation` (`incident_resources`, `satellite_hotspot`), `adsb_track_point` | `/api/incidents` and its `extensions`, `/api/assets`, `/api/observations` | Needs `FOGOS_API_KEY`; disabled without it. Seven feeds on four sources share one request budget (150 per 60 s, half of the API limit). Satellite and simulation data are not official and carry the source disclaimer |
| `ipma` | Warnings, fire risk, seismic, stations and their readings, forecasts, climate; the weather field interpolated from the stations | `observation`, `ipma_*`, `ipma_field_point` (**ephemeral**) | `/api/observations` (the `ipma_*` tables stay in the Real Time DB); map layers of air temperature, wind, pressure, humidity and precipitation, each with the views *Campo* (the interpolated field) and *Estações* (the latest reading of each station) | Free use without profit-making purposes, citing the source with the IPMA logo and link |
| `openmeteo` | Daily weather of a 0.25 degree grid: the latest 10 days once a day (ERA5 archive); the last 3 days, today and the next 3 from the forecast API every 3 h; and an optional history backfill | `observation` (`weather_daily`, `weather_forecast_daily`, kept apart so the AI training dataset only learns from the archive) | `/api/observations` | Open data, non-commercial free tier (10 000 calls a day); uses about 220 for the archive and about 1 700 for the forecast, plus 5 000 while `OPENMETEO_BACKFILL_FROM` is set |
| `opensky` | States of every aircraft in its boxes, airports, flights | `observation` (`aircraft_position`, the latest position of each aircraft with its `emergency` class), `asset`, `adsb_track_point`, `adsb_airport_event`, `adsb_airport`, `adsb_flight` | `/api/observations`, `/api/assets` (the `adsb_*` tables stay in the Real Time DB) | Anonymous or OAuth2. Stores all traffic since 2026-11-30; Assets and takeoffs/landings only for the aircraft in `config/opensky_aircraft.json`. Emergency class: squawk 7500/7600/7700, the aircraft list, or a callsign prefix of `config/emergency_callsigns.json` (`emergency_aircraft.py`). Configured in Plugins → Configurar (`OPENSKY_*` settings); disabled, with the reason, when its daily credits would exceed the limit |
| `aisstream` | Vessels around mainland Portugal, Madeira and the Azores, from a WebSocket kept open in a thread | `observation` (`vessel_position`, the latest position, name, type and `emergency` class of each vessel), `ais_position` | `/api/observations` (`ais_position` stays in the Real Time DB) | Needs `AISSTREAM_API_KEY`; disabled without it. No published license, no SLA. Emergency class: distress beacons (MMSI 970/972/974, nav status 14) and SAR, law enforcement and medical ship types (a warship is military, not an emergency). Never in the public application |
| `tomtom` | Road incidents and jams of mainland Portugal, in 24 cells under TomTom's 10 000 km² limit | `traffic_incident` (**ephemeral**) | map layer `roads` (from the broker's memory) | Needs `TOMTOM_API_KEY`; disabled without it, or when `86400 / TOMTOM_INTERVAL_S * 24` exceeds `TOMTOM_DAILY_REQUESTS`. Never stored (see *Ephemeral feeds*) |
| `mock` | Synthetic incidents and assets | `incident`, `incident_source`, `asset` | `/api/incidents`, `/api/assets` | Development and tests |

## Known limits

- **Plugin state is in memory.** The Fogos plugin remembers which incidents were open. A failed delivery no longer loses a closure, but after a restart of its container (or a change of its configuration, which rebuilds the connector), closures that happened in between are lost. Rebuilding the state from the Global DB needs a `CoreReader`, which no host has. The Open-Meteo history cursor is in memory too: a restart starts the backfill again (rows are not duplicated, calls are spent), so remove `OPENMETEO_BACKFILL_FROM` when it finishes.
- **Aircraft are mapped to agencies through the OpenSky aircraft list.** The Fogos.pt fleet carries its operator as the agency. OpenSky stores every aircraft in its boxes, but makes an Asset only for those of `config/opensky_aircraft.json` marked `asset: true`, with the agency, type and call sign from the list. An aircraft marked `asset: false` (the Fogos.pt fleet) produces a `position_of` row that moves the Fogos.pt Asset, so an aircraft seen by both sources appears once. The track points of both sources share the bare `icao24`. The list is part of the plugin's image (it is not a setting): changing it means installing a new version of the plugin.
- **A Fogos.pt aircraft without an operator shows its key as the callsign** (`FOGOS:4CA123`), because the Promoter uses the upper-case `natural_key` when there is no `agency_ref`.
- **Burned areas of small closed fires are not ingested.** The ICNF figures arrive after a fire ends, when it has left the active list. Only fires over 1 000 ha are read again (once a day).
- **Fogos.pt simulation is one incident at a time.** `/v2/fire/simulation` returns the latest simulation only; with many active fires, some of them may be missed between two polls.
- **No retention.** Assets, observations and the Real Time DB are not pruned. The OpenSky traffic stored before the aircraft list filter is removed once with the scripts in `tools/opensky_cleanup/`.
- **No conditional requests.** `etag` and `last-modified` are read but not sent back, so the host skips unchanged data but the request is still made.
- **One container per plugin, not per feed**, as described in *Failure isolation*.
- **Track points and plugin tables are not queryable through the API** (except the incident extensions). They are in the Real Time DB by design.
- **Large geometries are simplified.** Perimeters, burned areas and simulations are reduced to fit one row (see *Extension of an incident*). The original vertex count is kept in the row.
- **OpenSky takeoffs and landings are detected from two readings in a row.** With 300 s between readings a quick turnaround is missed, low-flying helicopters often have no ADS-B coverage near the ground, and the last state of each aircraft is in memory, so the first readings after a restart produce no events.
