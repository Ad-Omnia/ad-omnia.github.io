---
title: Writing a Plugin
nav_title: Writing a Plugin
description: How to add a data source or module to Ad Omnia as a plugin, without changing the core platform
group: Platform
order: 1
date: 2026-11-29
hide:
  - navigation
---

# Writing a Plugin

<p class="ad-lede">A plugin adds a data source or a module to Ad Omnia without any change to the CoreAPI or the frontend. The plugin only exposes data: the operational picture (COP) draws it with its own components, in the operator's colours. Everything a plugin may read, send and how often is declared in its manifest and enforced by the plugin broker.</p>

<div class="ad-meta" markdown="1">
<span>**Example:** `plugins/service/active-incidents` (plugins repo)</span>
<span>**Contract:** plugin API version 1</span>
<span>**Last reviewed:** 29/11/2026</span>
</div>

## How a plugin reaches the platform

```
COP ──▶ CoreAPI ──(PLUGIN_BROKER_TOKEN)──▶ plugin broker ──▶ plugin service (sandbox, plugin network only)
```

- The CoreAPI talks to plugins only through the broker, authenticated with `PLUGIN_BROKER_TOKEN`.
- The plugin service runs in its own container: no internet, read-only file system, no capabilities, 256 MB, half a CPU, and only its own database.
- The broker keeps no state of its own: what a plugin declared is a label on its image, written when it was installed.

## 1. The manifest

A plugin is a `.zip` with a `manifest.json` at its root and its service under `service/`.

```json
{
  "id": "active-incidents",
  "version": "1.0.0",
  "apiVersion": 1,
  "name": "Ocorrências ativas",
  "description": "Mostra no mapa as ocorrências ativas, com a cor da gravidade.",
  "author": "Ad Omnia",
  "contributes": ["service"],
  "permissions": [],
  "reads": ["incidents"],
  "feeds": [{ "type": "layer", "id": "active" }],
  "limits": { "requestsPerMinute": 120, "timeoutSeconds": 5 }
}
```

| Key | What it declares |
| --- | --- |
| `id`, `name`, `version` | Who the plugin is. `id` is lowercase letters, digits and dashes; `version` is semantic. A new version replaces the old one. |
| `reads` | The core data the plugin needs: any of `incidents`, `assets`, `observations` and `sources`. It gets nothing else. |
| `feeds` | The map layers and datasets it is allowed to send. Anything else is refused. |
| `limits` | Requests per minute (1 to 600) and how long the broker waits for an answer (1 to 30 s). |

## 2. The service

The service is an HTTP server on port 8000 (the example uses FastAPI) with these routes:

| Route | Purpose |
| --- | --- |
| `GET /manifest` | Its layers and datasets, with names, geometry, icon and legend. Only those in `feeds` are kept. |
| `PUT /core/<scope>` | The core data it `reads`, a JSON list, about once a minute while the plugin is on. |
| `GET /layers/<id>` | A GeoJSON FeatureCollection. Each feature has `tone` (`good`, `fair`, `poor`, `neutral`), `title` and `label`. |
| `GET /datasets/<id>` | Pages of flat rows (`{items, next}`), for history. |

A plugin never chooses colours or images: the COP draws its features with the operator's palette and picks icons by name from its own set.

## 3. What the broker enforces

- **Only declared data, both ways.** Core data reaches the plugin only for its `reads`. A layer or dataset not in its `feeds` is refused and logged.
- **Every record checked on its own.** Each feature and row is validated against the common data model: types, maximum lengths and allowed formats. A record that does not match is rejected and logged; the others still pass.
- **Every record traceable.** Each record that passes carries `plugin`, `pluginVersion` (the version installed, not what the plugin claims) and `receivedAt`. The COP shows them on the feature card.
- **One slow plugin never blocks another.** Each plugin has its own rate limit and deadline. Past them it answers `429` or `503` alone, and it is left out of the list without delaying the others.
- **Switched off at once.** An operator can turn a plugin off in Plugins, for every station and without a restart. From that moment the CoreAPI neither sends it data nor asks it for any.

## 4. Package, upload, see it

```bash
cd plugins/service/active-incidents
python -m pytest            # tests/: the service and the bundle
python package.py           # dist/active-incidents-1.0.0.zip
```

In the app, open **Plugins → Carregar plugin** and choose the `.zip`. The broker validates it, builds and starts the service, and its layer appears in **Camadas** within a minute or two. The CoreAPI and the frontend do not change.

Every install and removal is recorded with its version and the station that made it (`GET /api/plugins/<id>/history`).

## Checklist

- [ ] `manifest.json` declares `reads`, `feeds` and, if needed, `limits`.
- [ ] `GET /manifest` lists the same layers and datasets as `feeds`, at the same `version` (the example has a test for this).
- [ ] The service keeps the three layers and the `.importlinter` contracts from the template.
- [ ] The tests pass and `python package.py` writes the bundle.
