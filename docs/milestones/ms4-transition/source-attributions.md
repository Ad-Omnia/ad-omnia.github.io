---
date: 2026-12-06
order: 13
description: The attribution each data source requires, how it travels from the plugin manifest to the COP and the public application, and how to add one
---

# Source attributions

Every external source asks for credit wherever its data is shown (issue #95). The attribution is declared once, in the `License` of the plugin manifest, and travels with the status of each source. The COP and the public application read it from there, so a new source with an attribution in its manifest needs no frontend change. The terms behind each attribution are in [data source licenses](../ms3-construction/data-source-licenses.md) and [data source updates](./data-source-updates.md).

## Fields

| `License` field | Meaning |
| --- | --- |
| `attribution` | Text to show, in Portuguese, starting with "Fonte:". Required when either of the next two is set. |
| `attribution_url` | Link of that text. Must start with `https://`. |
| `attribution_logo` | File name of a logo (`.svg`, `.png` or `.webp`, lowercase, no path) for sources whose terms require one. The frontends serve it from `/attributions/<file>`: logos are self-hosted, because the public application's CSP blocks external images and the COP must work offline. This is the only case where a new source needs a file in the frontends. |
| `commercial_use`, `public_display` | Unchanged: `True`, `False` or `None` (still to confirm). |

`check_manifest` refuses, when the plugin registers, a link that is not https, a logo that is not a plain image file name, and a link or logo without text. These values reach the browser, so a manifest must not be able to inject a `javascript:` link or point at another host.

## Path to the screens

```
plugin container: Host.report() -> POST /connectors/<id>/report -> worker gateway (adds the manifest's License)
   -> rt_source_status_log -> trigger -> rt_source_status -> GET /api/sources
```

The gateway takes the attribution from the manifest the plugin registered, not from the report, and writes the status
only for the plugin's own sources, so a plugin cannot report another source or change its credit. A connector run
inside the worker (`INGEST_PLUGINS`, the mock) reports through the worker's own status loop, with the same fields.

`GET /api/sources` returns `attribution`, `attribution_url`, `attribution_logo` and `public_display` for each source. All sources of a plugin share its attribution (for example the six IPMA sources, or OpenSky and OurAirports).

## Current attributions

| Plugin | Text | Link | Logo | `public_display` |
| --- | --- | --- | --- | --- |
| `ipma` | Fonte: IPMA | https://www.ipma.pt | `ipma.svg` | `None` |
| `fogos` | Fonte: Fogos.pt | https://fogos.pt | | `None` |
| `opensky` | Fonte: The OpenSky Network | https://opensky-network.org | | `False` (never in the public application, issue #93) |
| `openmeteo` | Fonte: Open-Meteo.com (CC BY 4.0) | https://open-meteo.com | | `None` |
| `mock` | Fonte: dados sintéticos do Ad Omnia | https://github.com/Ad-Omnia | | `True` |
| `aisstream` | Fonte: AISstream.io | https://aisstream.io | | `False` |
| `tomtom` | Fonte: TomTom | https://www.tomtom.com | | `False` (never stored, never published) |
| `atcll` (service plugin) | Fonte: Aveiro Tech City Living Lab, Instituto de Telecomunicações | | | not published |

The texts are in Portuguese, like the rest of the interface. Open-Meteo's own wording is "Weather data by Open-Meteo.com"; CC BY 4.0 asks for credit and the name of the license, not for that sentence, so the Portuguese text keeps both.

Service plugins (`plugins`, such as ATCLL) declare `attribution` in their own manifest (`GET /manifest`), which the plugin gateway passes to the COP. They have no link or logo yet.

## Where they are shown

Only next to data from that source, and only while it is on screen.

| Application | Place | Attributions shown |
| --- | --- | --- |
| COP | Layers, Filters tab, "Fontes no mapa" (moved out of the map on 2026-11-30) | Map credits, then the sources of the incidents and resources on the map (after the filters), IPMA and Open-Meteo while the risk forecast layer is on, Open-Meteo while the progression forecast layer is on and an incident has one, the plugins with a layer on the map, and OpenSky, AISstream and TomTom while their traffic layers are on |
| COP | Card of an aircraft, vessel or road incident | That layer's source |
| COP | Incidents, Resources and map list panels | Footer with the sources of the items listed |
| COP | Incident detail | The incident's source; Open-Meteo next to the progression forecast |
| COP | Risk forecast | IPMA and Open-Meteo |
| COP | Layers, Sources tab | Each source's attribution under its status |
| Public app | Map footer (a "Fontes" button on small screens) | Map credits, then the attributions of the incidents on the map |
| Public app | Incident detail, each warning | The attributions the item was published with |

Screens built on a plugin's data rather than on items with a `source` (the risk forecast, the progression forecast) name their plugins in `frontend-private/src/domain/attributions.ts` (`riskPlugins`, `forecastPlugins`).

The map credits do not come from a plugin: they belong to the basemap and stay in the frontends. COP: Protomaps, OpenStreetMap, Mapterhorn, Esri imagery, EuroGeographics, OSRM, geoBoundaries. Public app: the same without OSRM and geoBoundaries, which it does not use.

## Public application

The public database never receives the source of an item (the public schema rejects `source` as a private field). Instead, each published incident or warning is meant to carry the attributions of the sources of its data, and the public application shows exactly those. The publisher does not send them yet (see *What the publisher sends*), so for now the public application shows only the map credits. Rule decided on 27 November 2026 for publishing:

| `public_display` | Data from that source in the public application |
| --- | --- |
| `True` | Published, with its attribution. |
| `None` (still to confirm) | Published, with its attribution. Every incident is validated by an operator before it is published, and the licenses document already decides to use IPMA, Fogos.pt and Open-Meteo with attribution. Revisit when each source answers. |
| `False` | Never published. |

This replaces the earlier note in [data source updates](./data-source-updates.md) (issue #93) that only sources with `public_display=True` could be published.

### What the publisher sends

Publishing is implemented since 2026-11-30 (issue #85): the CoreAPI queues each change in `publication_outbox` and its publisher (`core_api/app/business/services/publisher.py`) sends it. What is sent is built by the database, in `public_incident_data()` and `public_warning_data()` (`core_api/app/persistence/schema_publish.sql`), and **does not include `attributions` yet**. The public side already accepts this field (`backend-public`, README, "Publish endpoint", "Message"), so it is what remains to be filled in:

```json
"attributions": [
  { "text": "Fonte: Fogos.pt", "url": "https://fogos.pt", "logo": null },
  { "text": "Fonte: Open-Meteo.com (CC BY 4.0)", "url": "https://open-meteo.com", "logo": null }
]
```

- Optional, inside `data` of incidents and warnings. At most 5 entries.
- `text` (required, up to 200 characters), `url` (https, optional), `logo` (file name of an `.svg`, `.png` or `.webp` served by the public app from `/attributions/`, optional). Unknown fields are rejected.
- Copy each entry from the source's `attribution`, `attribution_url` and `attribution_logo` in `GET /api/sources`.
- One entry per source of the published data: the source of the incident (for a Fogos.pt incident, Fogos.pt), plus Open-Meteo when `forecast_area` is sent. A warning built from an IPMA warning carries IPMA.
- Items created by an operator carry none (omit the field or send `[]`).
- Never publish data from a source with `public_display: false` (OpenSky).
- A new logo must also be added to `frontend-public/public/attributions/`.
- `public_incident_data()` and `app/business/domain/publication.py` must be kept in step: both build the published incident.

## Adding a source

1. Read the terms of the source and record the required attribution in [data source updates](./data-source-updates.md).
2. Set `attribution` (in Portuguese, "Fonte: ..."), `attribution_url` and, only if the terms require a logo, `attribution_logo` in the `License` of the manifest.
3. If there is a logo, add the file to `public/attributions/` of both frontends.
4. Add the plugin to `ATTRIBUTIONS` in `ingestion/tests/test_bundles.py` of the plugins repo. (`ingestion_worker/tests/test_attributions.py` keeps only the mock, which still lives in the worker.)
5. If a COP screen is built on the plugin's data without items that carry a `source`, add the plugin to the right list in `frontend-private/src/domain/attributions.ts`.
