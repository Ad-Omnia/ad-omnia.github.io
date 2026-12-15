---
title: Dispatch recommendations
date: 2026-12-06
order: 15
description: The minimal version of the tactical recommendation engine, which suggests the units to send to an incident, and its limits
---

# Dispatch recommendations

<p class="ad-lede">When an incident needs a response, the operator can ask the platform which available units to send. This page describes the first, minimal version of the fast loop defined in <a href="../resource-allocation/">Resource allocation and routing</a>: what it computes, how it is exposed, what was measured, and what it does not do yet.</p>

## Summary

- **One request, one answer.** For an open incident, the platform suggests the available units to send. Each unit comes with a short justification and an estimated arrival time. Slots it cannot fill are listed with the reason.
- **Incidents compete for units.** The engine solves the incident together with the other active incidents that want the same units. A unit can be kept for a more severe incident nearby, and the justification names that incident.
- **The solver and its fallback.** CP-SAT from Google OR-Tools solves the assignment within 2 seconds. If it does not answer in time or fails, a greedy fallback with the same costs answers instead, and the recommendation says so.
- **Nothing is applied until the operator decides.** The recommendation is stored as proposed. The operator accepts it, adjusts it (removes or adds units) or rejects it, and only then are units assigned (FR-REC-3).
- **Everything is recorded.** Every recommendation, and the operator's decision on it, is stored with its units and written to the audit log, with the station and the time. Both appear in the incident's history.
- **A failure stays in the recommendation.** If the engine does not answer, the operator is told to assign units by hand. Incidents, resources and assignments keep working (NFR-AVL-2).
- **Straight lines for now.** Travel times are straight-line distance divided by a speed for each type of unit. Road routing comes later.

## What it computes

### Demand

Each incident type and severity has a **demand profile**: the units it needs, one slot per unit, and a target arrival time. Later groups of a profile may arrive 5 minutes after the first. Units already assigned to the incident fill its slots first, so the engine only suggests what is still missing.

| Type | Low | Moderate | High | Critical |
| --- | --- | --- | --- | --- |
| Urban fire | 1 fire engine, 12 min | 2 fire engines, 1 ambulance, 10 min | 4 fire engines, 2 ambulances, 1 patrol, 8 min | 6 fire engines, 3 ambulances, 2 patrols, 1 command vehicle, 8 min |
| Forest fire | 1 fire engine, 20 min | 3 fire engines, 1 aircraft, 15 min | 6 fire engines, 2 aircraft, 1 patrol, 12 min | 10 fire engines, 3 aircraft, 2 patrols, 1 command vehicle, 12 min |
| Other fire (`fire`) | 1 fire engine, 15 min | 2 fire engines, 12 min | 3 fire engines, 1 ambulance, 10 min | 4 fire engines, 1 ambulance, 1 patrol, 10 min |
| Flood | 1 fire engine, 30 min | 2 fire engines, 20 min | 4 fire engines, 1 ambulance, 1 patrol, 15 min | 6 fire engines, 2 ambulances, 2 patrols, 1 command vehicle, 15 min |
| Road accident | 1 patrol, 15 min | 1 ambulance, 1 patrol, 12 min | 2 ambulances, 1 fire engine, 1 patrol, 10 min | 3 ambulances, 2 fire engines, 2 patrols, 10 min |
| Medical emergency | 1 ambulance, 15 min | 1 ambulance, 12 min | 2 ambulances, 8 min | 3 ambulances, 8 min |
| Hazardous materials | 1 fire engine, 15 min | 2 fire engines, 1 ambulance, 12 min | 3 fire engines, 1 ambulance, 1 patrol, 10 min | 4 fire engines, 2 ambulances, 2 patrols, 1 command vehicle, 10 min |
| Search and rescue | 1 fire engine, 20 min | 2 fire engines, 1 ambulance, 15 min | 2 fire engines, 1 ambulance, 1 aircraft, 12 min | 3 fire engines, 2 ambulances, 1 aircraft, 1 command vehicle, 12 min |

"Fire engine" covers fire engines and tankers, "aircraft" covers helicopters and planes, and "patrol" covers patrol cars.

The low, moderate and high profiles of urban fires, forest fires, floods, road accidents and medical emergencies are the practitioner estimates already used by the [training dataset](training-dataset.md). The critical profiles and the hazardous materials, search and rescue and other fire profiles are **assumptions** until an agency reviews them. Each recommendation says which basis it used.

A support operation (Fogos.pt road cleaning and assistance) is not an emergency, so the engine suggests nothing for it. A type with no profile gets one unit of any ground response class (fire engine, ambulance or patrol), within 15 minutes. An unknown severity uses the moderate profile, except for forest fires, where it uses the profile the dataset estimated for fires of unknown severity.

### Travel times

The travel time of a unit is its straight-line distance to the incident divided by a speed for its type. This is the fallback the design gives for resources that do not use roads. The speeds are the ones the COP already uses to show arrival times, so the map and the engine agree.

| Unit | Speed in a straight line |
| --- | --- |
| Fire engine, tanker | 55 km/h |
| Helicopter, plane | 220 km/h |
| Ambulance | 70 km/h |
| Patrol car | 80 km/h |
| Command vehicle | 65 km/h |

These speeds are assumptions. They will be replaced by road routing and calibrated from observed journeys.

### Which units can be suggested

A unit can be suggested only if all of these hold. The CoreAPI and the engine both check them.

- Its status is `available` and it has no active assignment. Unavailable, en route and on scene units are never suggested.
- It belongs to an agency. Aircraft seen by ADS-B with no agency behind them are shown on the map but never suggested.
- Its last position is known.
- Its type is one the slot accepts. OpenSky's drones, gliders and airport vehicles are never suggested.
- It is among the 20 nearest eligible units for that slot.

A position older than 30 minutes costs the equivalent of 10 extra minutes of travel, and the justification warns that the unit may have moved.

### The model

The engine solves the assignment model of the fast loop (H1 to H3 of [the formal model](resource-allocation.md#fast-loop-dispatch)):

- each slot is filled by one unit or reported as unfilled;
- each unit goes to one slot at most;
- only eligible units can fill a slot.

The cost of sending a unit to a slot is its travel time plus twice the minutes it arrives past the slot's target, multiplied by the incident's severity weight (low 1, moderate 2, high 4, critical 8), plus the cost of an old position. An unfilled slot costs far more than any journey, so an eligible unit is never held back while a slot stays empty.

**Only the incidents that compete enter the model.** The engine starts from the incident's slots, adds every slot that shares a candidate unit with them, and repeats once more. A fire 200 km away does not compete for the same units. Leaving it out keeps the model small enough for the solver to prove its answer.

**Solver.** CP-SAT runs for at most 2 seconds, with one worker and a fixed seed, so the same input gives the same answer. It starts from the greedy answer. If it proves its answer, the recommendation says `optimal`. If it reaches its time limit with a solution, that solution is used and marked as not proven optimal.

**Fallback.** The greedy method serves slots from the most to the least severe, and each takes its cheapest free unit. It uses the same costs. It answers when the solver does not answer in time or fails, and the recommendation gives the reason.

### The justification

Each suggested unit gets a few short sentences for the operator, shown next to its callsign and type. For example:

> Chega em 5 min, a 4.2 km em linha reta. Dentro do objetivo de 12 min. VFCI-02, mais perto (1.9 km), fica para a ocorrência 1532 (gravidade elevada).

In reading order, it gives the estimated arrival and the distance, whether that is within the target (or how many minutes over it), the age of the position if it is old, and a closer unit kept for another incident. An unfilled slot says why, for example that the nearest units of that type are kept for other incidents.

## How it is exposed

| Request | What it does |
| --- | --- |
| `POST /api/incidents/{id}/recommendations` | Computes a recommendation for the incident, stores it as proposed and writes the audit entry. Answers 201 with the units, the unfilled slots, the method and the basis. |
| `GET /api/incidents/{id}/recommendations` | The recommendations already made for the incident, newest first, with their units and the decision. |
| `POST /api/incidents/{id}/recommendations/{recommendation_id}/decision` | The operator's decision: `accepted` assigns every unit suggested, `adjusted` assigns the units in `asset_ids`, `rejected` assigns nothing. The reason is optional. |

The request is a `POST` because each recommendation is stored and audited: asking twice gives two recordings.

A closed incident answers 409, and an unknown incident answers 404. If the engine does not answer, the request answers 503 with the message "O motor de recomendação não está disponível. Atribua os meios manualmente". Nothing else is affected.

The CoreAPI gathers the snapshot from the Global DB. This includes the incident, the active and in-resolution incidents nearest to it (up to 2,000) with the types of the units already assigned to them, and the available units nearest to it (up to 10,000). It sends the snapshot to the AI service at `POST /recommendations/dispatch`, as it does for forecasts. The AI service reads no database.

**Deciding.** Only the incident's latest recommendation can be decided, and only once. Asking for a new recommendation marks the one still proposed as `superseded`, so no proposal is left hanging. The assignments follow the rules of the assignment endpoints and are made with the decision, all or nothing: if one unit can no longer go (it was assigned elsewhere meanwhile), the answer is 409 naming that unit, and the recommendation stays proposed so the operator can adjust it. A decision does not need the engine: everything it uses is already stored.

**Storage.** A recommendation is stored in `recommendation`, with the station that asked for it in `requested_by` and the engine's details in `details`. Its units are stored in `recommendation_item` with their arrival time, justification and figures. The decision fills `decided_at`, `decided_by` and `decision_reason`, and each assignment it makes points to its `recommendation_item`. The audit entries are `recommendation.generated` (the incident, the units and the method), `recommendation.superseded` and `recommendation.decided` (the reason, the units suggested and the units sent). Items cannot be changed, and recommendations cannot be deleted. The [AI monitoring](ai-monitoring.md) reports how the engine answered and how the stations decided.

## What was measured

All of these figures were measured on a development machine.

| Check | Result |
| --- | --- |
| Engine alone: 500 random incidents and 2,500 random units on the mainland, nothing assigned | 0.25 to 0.9 s per recommendation, CP-SAT proves the answer optimal, 66 to 143 competing incidents |
| Through the CoreAPI, AI service limited to 2 CPUs: a copy of the local database, filled with random incidents and units up to 500 open incidents and 2,500 available units, 20 recommendations for random incidents | Median 1.1 s, 95th percentile 2.8 s, slowest 2.8 s. Some reach the 2 s limit and are marked as not proven optimal |
| The same database with its own 32 open incidents and 1,095 mock units | 0.3 to 0.6 s, all proven optimal |
| AI service stopped | 503 with the message above; incidents, resources and the list of recommendations still answer |
| Audit log | One `recommendation.generated` entry per recommendation, with the station and the time |

Before the cut to competing incidents, CP-SAT could not improve on the greedy answer within 5 seconds at this scale. The cut is what lets it prove its answers.

## Incident and unit names

The base catalogs (issue #97) call incidents `urban_fire` and `medical`, with severities from `low` to `critical`. Older data uses other names. The mock layer and Fogos.pt say `structure_fire`, the mock layer says `medical_emergency` and `medium`, and the mock fleet says `police_car`.

The AI service compares names through one table of equivalents. It renames nothing that is stored or trained.

- The engine reads `structure_fire` as `urban_fire`, `medical_emergency` as `medical`, `medium` as `moderate`, `police_car` as `patrol_car`, and `airplane` or `aircraft` as `plane`.
- Incident forecasts read the history under the same names. An operator's moderate urban fire is forecast from the medium structure fires of the history. The resources model and the occurrence risk models are found under the name they were trained with.

## Limits of this version

- **No roads.** Arrival times are straight-line estimates, and every justification says so. Road routing with Valhalla and route checks come later.
- **No future value.** The slow loop is not built: no value table from forecasts, no repositioning, no anticipated slots and no release recommendations. A unit is kept back only for a confirmed incident.
- **No reassignment.** Units already working are never moved to a more severe incident.
- **One shared model.** The engine has no per-agency rules, agency minimums, delay limit or shared events yet. It suggests units of every agency on the platform.
- **Assumed profiles and speeds.** The profiles and speeds above are estimates and assumptions, not agency rules.
- **The engine does not learn from decisions.** Accepting, adjusting and rejecting are recorded, but the engine does not read them: a unit the operator removed or rejected can be suggested again in the next recommendation.
- **The shortlist.** The solver proves optimality only within the 20 nearest units per slot and among the competing incidents. A unit that is closer by road but farther in a straight line can be missed.
- **Mock units.** The units in the database are the mock fleet and the aircraft that plugins report. The results describe the engine's behaviour, not real operational performance.
