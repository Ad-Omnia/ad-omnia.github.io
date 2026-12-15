---
title: Simulation
date: 2026-12-01
order: 16
description: How a station tests a period, a set of municipalities and its fleet against generated incidents, and where the fleet and demand figures come from
---

# Simulation

<p class="ad-lede">A control room wants to know, before a summer or a big event, whether its units would cope. This page explains how the simulation plugin generates the incidents of a period, dispatches them against a fleet, and finds the demand at which that fleet stops coping, and which official figures it rests on.</p>

## Summary

- **Computed on the server, not in the browser.** The plugin sends the period (up to 31 days), the municipalities, the incident types, a normal or extreme scenario and, optionally, the station's own fleet. The CoreAPI does the rest and stores every run with its result.
- **Incidents from the history.** The AI service's generator draws them from the history of each type: real incidents where they exist (rural and urban fires), otherwise the mock grounded in official statistics (road accidents, medical emergencies, floods; see [Training dataset](training-dataset.md#the-mock-layer)). Each run says which, per type.
- **A fleet based on official figures.** Where the global database holds only mock units, ambulances come from INEM's network and fire engines from the fire brigades' minimum fleet. Police cars have no open figures and stay mock. The page always says which fleet was used. A station can type its own numbers.
- **On time means within 15 minutes.** An incident is met on time when the units it needs are free within INEM's 15-minute urban target. One that would wait more than an hour is counted as answered from outside the area.
- **Limit mode** runs the same period at rising demand, from a quarter of the usual to sixteen times it, and reports the demand at which more than 5% of incidents are no longer met on time.

## How a run works

1. The CoreAPI finds the municipalities and the fleet: the station's numbers, or the units of the global database inside those municipalities, or, where those are all mock, the fleet below.
2. It asks the AI service's generator for the incidents of the period: a number per municipality and day from the historical rate of that municipality and month, and the details (severity, hour, duration, units needed, place) copied from historical incidents of the same type. An extreme scenario takes the busiest days and the worst incidents of the history (the top 10%).
3. The history records the hour only, so each incident's start is spread over its hour, the same way every run, instead of all arriving at the same instant.
4. Incidents are dispatched in the order they start. Each takes the units that free up first and keeps them for its duration plus 45 minutes to get there and back, at most a day.

| Incident type | Units it needs |
| --- | --- |
| Forest fire, agricultural fire, flood | Fire engines (as many as the incident needs) |
| Urban fire | Fire engines and an ambulance |
| Road accident | Ambulances and a police car |
| Medical emergency | Ambulances |

The result gives the incidents by day, type, severity and municipality, the peak of units of each type busy at once against the fleet, the share met on time, the average delay of the late ones, and the incidents on the map.

## Where the figures come from

### Fleet

| Unit | Figure | Source |
| --- | --- | --- |
| Ambulances at emergency posts (PEM) | 379: North 127, Centre 92, South 160. One in every municipality of the mainland, the rest by the region's emergency demand | [INEM, emergency units report 2022][inem2022]{ .ad-cite }; Despacho 10109/2014 |
| Reserve posts (PR) | 113: North 47, Centre 38, South 28. By demand within the region | [INEM 2022][inem2022]{ .ad-cite } |
| INEM emergency ambulances (AEM) | 56: North 18, Centre 12, South 26. By demand within the region | [INEM 2022][inem2022]{ .ad-cite } |
| Immediate life support ambulances (SIV) | 43, by demand over the country | [INEM 2022][inem2022]{ .ad-cite } |
| Fire engines | 442 fire brigades on the mainland, at least one per municipality, each with the three engines of the legal minimum fleet (urban, light and forest) | [Study of the fire brigades' operational network][rede]{ .ad-cite }; Portaria 974/2009 |
| Police cars | No open figures by municipality: mock, and labelled as such | |

That gives 600 ambulances and 1,326 fire engines on the mainland. A municipality's emergency demand is its share of hospital emergency visits, which follows its population. Each municipality is placed in its INEM region by its district, taken from INE's municipality code. The fire engines are a legal minimum, so the real fleet is at least this.

### Demand

Medical emergencies are sized to INEM's 1,303,618 ambulance activations of 2022 (ambulances sent, not calls), so a simulation sends as many ambulances as INEM did. Road accidents follow the accidents with casualties of each municipality and year (ANSR, published by INE). Fires follow their real history.

## A check against reality

Aveiro, Ílhavo and Ovar, 14 days of August, fires, road accidents, medical emergencies and floods, with the grounded fleet (7 ambulances, 18 fire engines):

| Measure | Result |
| --- | --- |
| Incidents per ambulance per day | About 5.6, against about 6 for INEM in 2022 (1.3 million activations over 600 ambulances) |
| Met on time (units free within 15 minutes) | 66% to 72%, depending on the run's random draw |
| INEM, urban responses under 15 minutes, 2021 to 2024 | Between 63% and 77% ([INEM, report 2024][inem2024]{ .ad-cite }) |
| Breaking point | About half again the usual demand |

The two on-time figures are not the same measure: INEM counts from dispatch to arrival, the simulation only whether a unit is free, without the travel. The agreement shows the fleet and demand are of the right order, not that the simulation predicts response times.

## Limits

- **No travel.** A unit free anywhere in the chosen municipalities counts as available. Travel times and positions are not simulated yet.
- **Units are pooled by type.** An SIV and a fire brigade's ambulance count the same, and no unit is borrowed from outside the chosen municipalities except as "help from outside the area".
- **Police cars are mock.** Road accidents also need a police car, so their results depend on mock units.
- **A regional split, not the real posts.** The INEM reports give each region's totals; the posts of each municipality beyond the first are estimated from demand. A station's own numbers always replace them.

## Where it lives

| Part | Code (private repositories) |
| --- | --- |
| Endpoint, stored runs | `POST` and `GET /api/simulations`, `core_api/app/presentation/routers/simulations.py`, `core_api/app/persistence/repositories/simulations.py` |
| Dispatch and summary | `core_api/app/business/domain/simulation.py`, `core_api/app/business/services/simulations.py` |
| Incidents | `POST /synthetic/incidents`, `ai_service/app/synthetic.py`, `ai_service/dataset/generator.py` |
| Grounded fleet | `GET /synthetic/fleet`, `ai_service/dataset/fleet_grounding.py` |
| Official statistics | `tools/grounding.py`, sent with each training snapshot |
| Plugin | `frontend-private/src/plugins/simulation/` |

[inem2022]: https://www.inem.pt/wp-content/uploads/2023/07/Relatorio-Meios-de-Emergencia-Medica-2022_VFF_17072023.pdf
[inem2024]: https://www.inem.pt/wp-content/uploads/2025/12/Relatorio-CODU-e-Meios-2024_-VF_Assinado.pdf
[rede]: https://comum.rcaap.pt/server/api/core/bitstreams/27aa09b6-4167-43c1-ab77-dc59a6fdc601/content
