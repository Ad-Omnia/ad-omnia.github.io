---
title: Incident severity
date: 2026-12-08
order: 8
description: How an incident's severity is assigned when its source gives none, and where severity is used
---

# Incident severity

<p class="ad-lede">An incident's severity is <code>low</code>, <code>moderate</code>, <code>high</code> or <code>critical</code>. The source's severity, or the one an operator sets, always wins. When the source gives none, as with Fogos.pt, the platform assesses it from what is known about the incident, not only from the number of units sent.</p>

## How it is assessed

The severity is the highest level any criterion reaches.

| Criterion | Moderate | High | Critical |
| --- | --- | --- | --- |
| Burnt area (ICNF total, or the area on the official map) | 10 ha | 100 ha | 500 ha |
| Seen by satellite (Fogos.pt perimeter) | yes | | |
| Time active, while still open (fires) | 3 h | 12 h | |
| Resources committed | 30 people | 100 people or 3 aircraft | |

- **Critical** needs 500 ha, or two different criteria at high. One sign alone is not enough.
- **Dry and windy** weather at the nearest station (humidity at most 25%, wind at least 25 km/h) makes a fire one level more severe, up to high.
- **Not fires:** they have no area and almost no history, so the people committed are ranked within their own kind (the ANEPC *natureza*): above the usual 75% of that kind is moderate, above 95% high. Until a kind has 200 incidents, the fixed thresholds apply. A **flood** also reads the IPMA precipitation warning of its district: orange makes it at least moderate, red high.
- Anything else reported is **low**, and so is any support operation. With nothing known, the severity stays **unknown**.

The thresholds come from the real history (2013–2022, 42,990 rural fires): 10, 100 and 500 ha are the top 3%, 0.4% and 0.1%, and 44% of the fires active for 12 hours became large fires (100 ha or more), against 0.14% of the rest. Sending an aircraft is not a criterion: it barely predicts a large fire. The satellite perimeter is made of 2 to 4 km pixels, so it says a fire is visible, not how large it is.

The level is checked again every minute. The operator sees the reasons in one line under the severity, for example "180 ha burnt · active for 14 h · 6 people".

## Where it is used

- **Map and lists:** marker colours, filters and sorting.
- **Alerts:** a change of severity raises a `severity_change` alert.
- **Public application:** only `low` to `critical` can be published (see [Public incident fields](public-incident-fields.md)).
- **Dispatch recommendations:** each incident type and severity has a demand profile (see [Dispatch recommendations](dispatch-recommendations.md)).
- **Simulations:** the incidents of a scenario carry a severity.
- **AI:** an assessed severity is read as `unknown` by the forecasts and the training data, because it describes what the incident became, not what it was when it started.
