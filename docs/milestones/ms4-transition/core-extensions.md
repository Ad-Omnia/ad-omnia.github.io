---
date: 2026-12-06
order: 4
description: Entities that the core adds to the Global DB after the data model milestone
---

# Core extensions

The data model catalog (project documentation) describes the core entities as agreed at that milestone, and is kept unchanged as the record of it. This page lists the entities, and the attributes of existing entities, that the core added to the Global DB afterwards, and is kept up to date with the code. How the ingestion entries are filled is in the [Promoter design notes](./promoter.md).

Each entry uses the same fields as the data model catalog. Everything here is created by the `schema_*.sql` files of `core_api/app/persistence`, applied on every start by the `global_migrate` step (idempotent); the file of each entry is named under it.

| Area | Entries |
| --- | --- |
| [Ingestion and data quality](#ingestion-and-data-quality) | Data Quality Flag, Ingest Cursor, source identity of incidents, assets and observations, source update time |
| [Plugins](#plugins) | Plugin Bundle, Plugin Bundle File, Plugin Install Log, Plugin Settings, Plugin: label and switching |
| [Alerts](#alerts) | Alert: changes and source, Alert Mute |
| [Resources](#resources) | Asset: status set by a station, Assignment: released by |
| [Recommendations](#recommendations) | Recommendation: requested by, engine details and superseded status, Recommendation Item: justification and details |
| [Publication to the public application](#publication-to-the-public-application) | Publication Outbox, Incident: publication, Public Warning: public fields |
| [Audit](#audit) | Audit Log: hash chain |
| [Stations and access](#stations-and-access) | Station licence, User Session, Licence Event, Login Attempt |
| [AI](#ai) | Prediction: zone, AI Call Log: not ready |

## Ingestion and data quality

File: `schema_ingest.sql`.

### Data Quality Flag

**Description:** Incoming record that failed a plausibility check and was held back instead of being applied to the operational picture.<br>
**Key attributes:** Id, rule (outside territory, impossible movement, older than current, possible duplicate), reason, table, source, external id, held record and when the Real Time DB received it, details of the check (e.g. distance, implied speed, the current timestamp), first seen, last seen, occurrences, status (open, applied, merged, dismissed, superseded), resolved at.<br>
**Relationships:** Raised for a Source; refers to the Incident or Asset the record would change, when it already exists; a possible duplicate refers to the Incident it may duplicate; resolved by a User.<br>
**Ownership:** Core.<br>
**Rationale:** Threat model PT6 asks that implausible data be flagged instead of applied silently, so that a false position or a stale update never reaches the operator's map unnoticed (issue #86, US-1). Holding the record, rather than applying it with a warning, keeps the map trustworthy and still lets the operator apply it when it is right (an aircraft that really crossed into Spain). One open flag per record and rule, with a count of occurrences, keeps a source that repeats the same bad record from filling the list. Flags are operational data: they are never published to the public application.

### Ingest Cursor

**Description:** How far the Promoter has copied each table of the Real Time DB.<br>
**Key attributes:** Name (`rt_state`, `rt_series`, `rt_source_status`), watermark, updated at.<br>
**Relationships:** None: it refers to tables of the Real Time DB, which the Global DB cannot reference.<br>
**Ownership:** Core (Promoter).<br>
**Rationale:** Promotion survives a restart without reading the whole Real Time DB again. The cursors are saved in the same transaction as the data they cover, so either both advance or neither does.

### Incident Source, Asset and Observation: external id (new attributes)

**Description:** The identity of the record in its source, such as `fogos:20261560861` for an incident or the ICAO24 of an aircraft.<br>
**Key attributes:** `incident_source.external_id`, unique per source; `asset.external_id`, unique per originating source, with `asset.source_specific_attributes` (JSON, as the incident already has); `observation.external_id`, unique per source, with `payload_sha256` and `fetched_at` (the fetch and raw payload it came from, which locate the raw data in the Real Time DB).<br>
**Relationships:** Unchanged.<br>
**Ownership:** Core.<br>
**Rationale:** The Promoter matches every row by `(source, external_id)`, so a source's next update changes the same record instead of creating a duplicate. It is nullable on the incident link on purpose: incidents created by hand have no source link. Should move to the base schema when the team closes the data model.

### Incident Source: source update time (new attribute)

**Description:** The last update time that this source sent for the incident, in the source's own clock.<br>
**Key attributes:** Source update time, added to the Incident Source link (`source_updated_at`).<br>
**Relationships:** Unchanged: it belongs to the link between an Incident and a Source.<br>
**Ownership:** Core.<br>
**Rationale:** The data quality checks must recognise an update older than the last one a source sent (issue #86). The incident's own last update cannot be used for that: it also moves when an operator edits the incident, and an incident can be reported by several sources, each with its own clock.

## Plugins

Files: `schema_plugins.sql` (web plugins and settings) and `schema_ingest.sql` (the `plugin` columns).

### Plugin Bundle

**Description:** A plugin installed from the app (uploaded, or from the bundles available to install): web plugins and ingestion plugins alike.<br>
**Key attributes:** Id (the manifest's), version, manifest (JSON), uploaded at, enabled and toggled at (web and service plugins; an ingestion plugin is switched in the `plugin` table, below).<br>
**Relationships:** Uploaded by a User (station); switched by a User; has Plugin Bundle Files and, for ingestion plugins, one Plugin Settings.<br>
**Ownership:** Core.<br>
**Rationale:** Plugins are installed, switched and removed at run time, without a deployment. Installing another version of the same id replaces the previous one. Ingestion plugins also have their row in the base `plugin` table, which their sources refer to.

### Plugin Bundle File

**Description:** One file of a bundle, already validated by the plugin broker.<br>
**Key attributes:** Bundle, path, content type, SHA-256, content.<br>
**Relationships:** Belongs to a Plugin Bundle (removed with it).<br>
**Ownership:** Core.<br>
**Rationale:** The core serves a web plugin's files only from the plugin's own origin, from what the broker accepted, never from what was uploaded.

### Plugin Install Log

**Description:** Who installed or removed which plugin, and when.<br>
**Key attributes:** Plugin, version, action (install, remove), at.<br>
**Relationships:** Done by a User (station).<br>
**Ownership:** Core.<br>
**Rationale:** Installing a plugin runs third-party code in the platform, so every install and removal is traceable to a station.

### Plugin Settings

**Description:** The configuration of an ingestion plugin, as its manifest declares it (`settings`), set in Plugins → Configurar.<br>
**Key attributes:** Plugin, settings (JSON, the plain values), secrets (sealed with AES-256-GCM, never in clear), updated at.<br>
**Relationships:** Belongs to a Plugin Bundle (removed with it); updated by a User.<br>
**Ownership:** Core.<br>
**Rationale:** Keys and options of a source (an API key, an interval, the regions of OpenSky) are changed in the app instead of in `.env`, and reach only that plugin's container, through the plugin broker. The API never sends a secret back to the browser, only whether it is set.

### Plugin: label and switching (new attributes)

**Description:** The display name of an ingestion plugin and who last switched it on or off.<br>
**Key attributes:** `label` (the manifest's name; the plugin's `name` is its id), `toggled_by`, `toggled_at`. `enabled` already existed.<br>
**Relationships:** Toggled by a User.<br>
**Ownership:** Core. `enabled`, `toggled_by` and `toggled_at` belong to the operator: the Promoter updates the version and label when the plugin reports again, never these.<br>
**Rationale:** Switching a source off is an operational decision that affects every station, so it records who and when.

## Alerts

File: `schema_alerts.sql`. The `alert` and `alert_type` tables come from the base schema.

### Alert: changes and source (new attributes)

**Description:** What an alert made from an incident change says changed, and where it came from (issues #76, #77).<br>
**Key attributes:** `changes` (`{field: [previous, new]}`, previous null for a new incident), `source`, `source_updated_at` (the source's own time, null when it sends none). New alert types: `new_incident`, `severity_change`, `status_change`, `publication_refused`.<br>
**Relationships:** Refers to the Source that sent the change.<br>
**Ownership:** Core.<br>
**Rationale:** The operator sees what changed and when the source says it did, not only that something changed.

### Alert Mute

**Description:** An alert type that a station chose not to receive.<br>
**Key attributes:** Station, alert type.<br>
**Relationships:** Belongs to a User (station); refers to an Alert Type.<br>
**Ownership:** Core.<br>
**Rationale:** A station with no rows receives every type, so the default never hides an alert.

## Resources

File: `schema_assets.sql` (issue #72).

### Asset: status set by a station (new attributes)

**Description:** The station that last set an asset's status, and when.<br>
**Key attributes:** `status_set_by`, `status_set_at`.<br>
**Relationships:** Set by a User (station).<br>
**Ownership:** Core.<br>
**Rationale:** While it is set, the Promoter keeps updating the asset's position from its source but no longer its status: the operator's status wins. When `status_set_at` is the start or the end of one of its assignments, the status came from that, and the source may report its progress (see [promoter](./promoter.md)).
`assignment.destination` is where the asset was sent when it is not the incident itself. An assignment without an `incident` only positions the asset: it waits there, still `available`, until an incident takes it.
`asset.base` is where the asset is kept when it is not in service, as its source says. Sending it back is a positioning there.
`orders.assignment` links each order to the assignment it gives; `response` and `response_note` are the answer. `acknowledged_by` is null when the asset's own source confirmed it.

### Assignment: released by (new attribute)

**Description:** The station that released an assignment (its `end_date` is when).<br>
**Key attributes:** `released_by`.<br>
**Relationships:** Released by a User (station).<br>
**Ownership:** Core.<br>
**Rationale:** Assignments are never deleted, an asset has at most one active assignment, and a released assignment cannot change: releasing it once, with when and by whom, is the only update the database accepts.

## Recommendations

File: `schema_recommendations.sql` (issues #100 and #101).

### Recommendation: requested by, engine details and superseded status (new attributes and status value)

**Description:** Who asked for a dispatch recommendation and how the engine answered.<br>
**Key attributes:** `requested_by`, `details` (JSON: engine version, solver or fallback and why, demand profile, slots left unfilled, scale of the problem). New status value `superseded`, next to `proposed`, `accepted`, `adjusted` and `rejected`. `decided_at`, `decided_by` and `decision_reason` already existed and are now filled by the operator's decision, and so is `recommendation_item` of the assignments it makes (empty for a unit the operator added).<br>
**Relationships:** Requested by a User (station).<br>
**Ownership:** Core.<br>
**Rationale:** A recommendation is only a proposal: nothing is assigned until a station accepts or adjusts it (FR-REC-3), and it can be decided only once (the guard of `init.sql`). A new recommendation for an incident sets the one still `proposed` to `superseded`, so only the latest can be decided and no proposal is left hanging. Generating, superseding and deciding each write an audit entry (`recommendation.generated`, `recommendation.superseded`, `recommendation.decided`, with the reason and the units suggested and sent), and the incident's history (`GET /api/incidents/{id}/history`) lists them with the incident's own entries.

### Recommendation Item: justification and details (new attributes)

**Description:** Why a unit was suggested, for the operator.<br>
**Key attributes:** `justification` (distance, type, estimated arrival, as text), `details` (JSON: distance, travel time, target, lateness, age of the position).<br>
**Relationships:** Unchanged.<br>
**Ownership:** Core.<br>
**Rationale:** The operator sees why each unit was suggested before deciding. Items stay immutable, like the rest of the recommendation's history.

## Publication to the public application

File: `schema_publish.sql` (issue #85).

### Publication Outbox

**Description:** The queue of messages for the public application: one per change of a published incident or public warning.<br>
**Key attributes:** Kind (incident, warning), public ref, version, action (create, update, end), data (the public payload, empty for end), queued at, attempts, next attempt at, last status.<br>
**Relationships:** Refers to an Incident or to a Public Warning (exactly one).<br>
**Ownership:** Core.<br>
**Rationale:** Database triggers queue the message in the same transaction as the change, whoever makes it (the API, the Promoter, a quality decision), so a change that rolls back queues nothing and none is forgotten. The publisher in the CoreAPI (`app/business/services/publisher.py`) signs and sends the queue and removes what the public side answered; the private application never waits for the public side. The payload is only an allow-list of fields (type, severity, status, start time and a point rounded to about 100 m for incidents).

### Incident: publication (new attributes)

**Description:** When and by whom an incident was made public, and how the public side knows it.<br>
**Key attributes:** `published_at`, `published_by`, `public_ref` (UUID v4, made the first time the incident is published, and again when it is reopened with publication), `public_version` (increases with every message). `is_public` already existed.<br>
**Relationships:** Published by a User (station).<br>
**Ownership:** Core.<br>
**Rationale:** The public side never receives the incident's id: it knows it only by its ref. Only an operator's decision makes an incident public.

### Public Warning: public fields (new attributes)

**Description:** What a warning to the population needs to be published.<br>
**Key attributes:** Category (evacuation, shelter, road closure, smoke, water, general), headline (up to 90 characters), area label (the municipalities' names, never published), `public_ref`, `public_version`.<br>
**Relationships:** Unchanged; may refer to a published Incident, which the public side receives as its ref.<br>
**Ownership:** Core.<br>
**Rationale:** Warnings are issued, changed and ended by a station and published through the same outbox. The area is simplified to about 50 m before it is sent, so a few municipalities stay under the public side's body limit.

## Audit

File: `schema_audit.sql` (issue #73).

### Audit Log: hash chain (new attributes)

**Description:** Each audit entry's place in a chain of hashes.<br>
**Key attributes:** `chain_seq`, `prev_hash` (the previous entry's hash, 64 zeros for the first), `entry_hash` (SHA-256 of the entry's fields and `prev_hash`).<br>
**Relationships:** Unchanged.<br>
**Ownership:** Core. Filled by a database trigger on insert, whatever the caller sends.<br>
**Rationale:** Changing, removing or reordering an entry outside the API breaks the chain from that entry on, and `GET /api/audit/verify` reports it. Updates and deletes are already refused, and the CoreAPI's role can only insert and read.

## Stations and access

Files: `schema_auth.sql`, and `schema_ingest.sql` for the login attempts.

### Station licence (new attributes of User)

**Description:** The licence a station logs in with.<br>
**Key attributes:** `license_selector` (unique), `license_expires_at`, `revoked_at`. The licence secret is stored only as an Argon2id hash.<br>
**Relationships:** Unchanged.<br>
**Ownership:** Core.<br>
**Rationale:** A station without a selector can never log in; an expired or revoked licence stops working without deleting the station.

### User Session

**Description:** A logged-in session of a station.<br>
**Key attributes:** Token hash (SHA-256 of the cookie's token; the token itself is never stored), CSRF token, created at, last seen at, idle expiry, absolute expiry.<br>
**Relationships:** Belongs to a User (station), removed with it.<br>
**Ownership:** Core.<br>
**Rationale:** Sessions end after a time without use and, in any case, after a fixed time.

### Licence Event

**Description:** Who issued, renewed or revoked each licence (F14-R1).<br>
**Key attributes:** Action (issued, renewed, revoked), actor (the team member who ran the CLI, never an operator), happened at, new expiry (empty when revoked).<br>
**Relationships:** Refers to a User (station).<br>
**Ownership:** Core.<br>
**Rationale:** Append-only: changing or deleting an event is refused by the database.

### Login Attempt

**Description:** One login attempt, by IP address.<br>
**Key attributes:** IP, outcome (succeeded, failed, blocked), happened at. Never the licence.<br>
**Relationships:** None.<br>
**Ownership:** Core.<br>
**Rationale:** Blocks an address after consecutive failures.

## AI

Files: `schema_ingest.sql` (prediction) and `schema_ai.sql`.

### Prediction: zone (new attribute)

**Description:** The zone of an occurrence risk forecast (issue #80).<br>
**Key attributes:** `zone`.<br>
**Relationships:** Refers to a Zone.<br>
**Ownership:** Core.<br>
**Rationale:** Risk forecasts are risk areas, one per zone, incident type and day, not tied to an incident.

### AI Call Log: not ready (new attribute)

**Description:** The AI service answered that it has nothing to answer from yet (no dataset built, or no incidents of the type asked).<br>
**Key attributes:** `not_ready`.<br>
**Relationships:** Unchanged.<br>
**Ownership:** Core.<br>
**Rationale:** The service is up and replied, so such a call counts neither as an error nor as a response time in the AI monitoring.
