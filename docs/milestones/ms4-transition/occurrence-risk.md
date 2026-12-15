---
title: Occurrence risk forecast
date: 2026-11-25
order: 13
description: The risk level of every municipality for today and the next days, the factors behind it, and how it reaches the COP
---

# Occurrence risk forecast

<p class="ad-lede">The control room needs to prepare before incidents happen. This page explains how the platform forecasts, for every municipality and for today and the next three days, the chance of at least one incident of each type, the risk level the COP draws, the factors behind it, and what happens when the AI service does not answer.</p>

## Summary

- **One forecast a day.** The CoreAPI issues it each day for every municipality and stores it whole. The COP shows the stored forecast for the day.
- **A level and its reasons.** Each municipality and day gets:
    - a chance from 0 to 1;
    - one of five levels, from reduced to maximum, the same classes as the IPMA fire danger;
    - the usual chance for that municipality and month, to read the forecast against;
    - the factors that raise or lower it;
    - the weather it used.
- **Every forecast says where it comes from:** when it was generated, which model and dataset produced it, and the moment of the data it started from.
- **A failure stays in the risk layer.** If the AI service does not answer, the COP shows the last forecast, marked as out of date. If there is none, the risk layer says the forecast is unavailable. The map, incidents and alerts do not depend on it.
- **It is monitored like the incident forecasts.** Each municipality and day is compared with the incidents the sources reported there (see [AI monitoring](ai-monitoring.md)).

## How it is computed

The model is the occurrence risk model of the [training dataset](training-dataset.md): the chance of at least one incident of the type by municipality and day. On its test days (February 2024 to November 2026, days it never saw), the forest fire model ranks the days well (AUC 0.858 against 0.803 for the historical rate, and 0.811 inside the same month, so not only because of the season), and its probabilities mean what they say once calibrated: on average it forecasts 1.03 times what happens, and its Brier score is 11.2% better than the historical rate of the municipality and month, in every season (winter 15.9%, spring 12.3%, summer 10.4%, autumn 12.1%). Figures from snapshot 20261201T130345Z (1 December 2026).

**Its probabilities are calibrated.** The raw model said about 25% too much (days forecast at 24% had a fire 19% of the time), which AUC does not show. The training fits a Platt calibration on the validation days (two numbers, monotone, so the order of the days does not change) and the AI service applies it before answering. On the test days it brings forecast over observed from 1.24 to 1.03, and the calibration error from 0.012 to 0.002. The calibrated model answers as `occurrence-risk-lgbm-v2`; the raw one was `v1`, and the AI monitoring judges only the version in production, keeping the older one as history. A new promotion issues the day's forecast again at once.

**A type is answered by its model only when the model is worth it.** Calibrated, it must beat the historical rate of the municipality and month by at least 2% in Brier score on its test days, and in at least 3 of the 4 seasons, with at least 50 days with an occurrence to judge it. A type with no real event-level history (floods, road accidents) is judged the same way on its mock grounded in official statistics (see [Training dataset](training-dataset.md#the-mock-layer)), and when it passes, the COP says the model was trained on simulated data. Otherwise the platform answers with the historical rate, and says so. Medical emergencies are not forecast: their mock is a sample of INEM's activity, so its daily rate is not the real one. Today that gives:

| Type | Answered by | Skill over the historical rate (calibrated) | Forecast ÷ observed |
| --- | --- | --- | --- |
| Forest fire | The model, calibrated | +11.2%, 4 of 4 seasons | 1.03 |
| Agricultural fire (`fire`) | The model, calibrated | +2.5%, 4 of 4 seasons | 0.91 |
| Urban fire | The historical rate | +0.3% (the model adds nothing) | 1.08 |
| Flood | The model, calibrated, trained on simulated data | +26.7% on mock test days, 4 of 4 seasons | 0.98 |
| Road accident | The historical rate, from simulated data | +1.1% (short of 2%) | 0.95 |

The levels and the scores of every type are in the **Probabilities** table of the training's `evaluation.md`, and in the AI monitoring page (Models in production).

**What a new stack serves.** A new stack starts from the AI seed (see [Training dataset](training-dataset.md)), snapshot 20261207T220104Z, trained on the Global DB seed rather than on the development database above, so its figures differ. In it, forest fires are served by their calibrated model (+4.9% over the historical rate on its test days, 4 of 4 seasons), urban fires by the historical rate, and agricultural fires, road accidents and floods have no model: the AI service answers it is not ready for them.

For each municipality, the CoreAPI sends the AI service:

- **The daily weather** of the municipality, from two points looked for on their own: the past from the nearest point of the archive that has at least 150 days of weather (the fire weather indices need them: the drought code has a long memory), and the coming days from the nearest point of the Open-Meteo forecast, which covers today and the next three days. The two feeds need not share a grid. The archive is preferred where both have a day, and a day the archive has not filled yet (every value empty) never hides the forecast's. It covers the 200 days before the forecast and the forecast days.
- **The rural fires reported by the sources in the 30 days before**, per day. Incidents created by operators are left out, as in the training data.

The AI service turns the weather into the same inputs as the training dataset (dry days, fire weather indices) and answers for every municipality and day.

**Without the weather it needs, a municipality and day gets the historical rate, never a guess.** The model never saw a day without weather in training, and left to guess it reads the unknown fire weather as danger: on the test days, removing the weather doubles its autumn forecast and multiplies its winter one by four. If any of the inputs it needs is missing (temperature, humidity, wind, precipitation, dry days or a fire weather index), that municipality and day is answered with its historical rate, marked `basis: historical_rate`, with the missing inputs in `weather_missing`, and the COP says so on the municipality. This is what happened to Penafiel on 1 December 2026, before this rule: a forecast with no weather said 26% where the history says about 5% and IPMA said *reduzido*; with its weather the model says 0.6 to 1.9%.

| Output | Meaning |
| --- | --- |
| `risk_score` | Chance of at least one rural fire in the municipality that day |
| `level` | Reduced, moderate, high, very high or maximum |
| `baseline_rate` | The usual chance for the municipality and month, from the history |
| `basis` | `model`, or `historical_rate` when the type's model is not served or the weather of that day was missing |
| `weather_missing` | The weather inputs that were missing for that municipality and day |
| `confidence_level` | How much history of the municipality and month supports it, `n / (n + 30)` |
| `factors` | The effect of each group of inputs on this forecast, largest first |
| `weather`, `weather_day` | The weather inputs used, and the day they come from |

**Levels.** A level needs two things, and the lower of the two counts:

- **an unusual day for the municipality**: the chance against the usual rate of that municipality and month. Under 0.8 times is reduced, up to 1.25 times moderate (as usual), then high, very high from twice and maximum from four times;
- **a high chance**: where the chance falls among the forecasts of all municipality-days of the type (the 50th, 80th, 95th and 99th percentiles of the validation forecasts). For forest fires a chance under 1.8% is reduced, under 6.6% moderate, under 21.5% high, under 48.7% very high, and maximum above.

So a maximum means an incident is likely, and more likely than is usual there. A type answered with its usual rate has no level: the usual rate says nothing about the day.

Each rule alone gives levels that do not mean what they say:

- **The chance alone** (until 1 December 2026) painted the largest municipalities at the top every day, for every type: Sintra has an 87% chance of at least one road accident on any day, and a 55% chance of an urban fire, simply because it is large. The level measured the size of the municipality, not the danger of the day.
- **The usual rate alone** (1 to 6 December 2026) put a municipality with a negligible usual rate at the top with a chance of a few percent: on 6 December, Lourinhã was at maximum for forest fires with 2.8% against a usual 0.5%. On the test days a maximum was followed by an occurrence less often than a very high (forest fires 13.8% against 16.1%; road accidents 0.4%).

With both, the share of municipality-days with an occurrence grows with every level, for every type (test days of snapshot 20261206T143645Z):

| Level | Forest fire: happened | Forecast | Usual | Agricultural fire: happened | Forecast | Usual |
| --- | --- | --- | --- | --- | --- | --- |
| Reduced | 2.7% | 2.6% | 6.5% | 1.3% | 1.1% | 2.4% |
| Moderate | 8.2% | 8.9% | 8.6% | 3.6% | 3.4% | 3.3% |
| High | 19.8% | 21.1% | 13.0% | 7.1% | 6.4% | 4.0% |
| Very high | 41.4% | 42.3% | 16.1% | 14.8% | 11.9% | 4.5% |
| Maximum | 66.9% | 62.6% | 11.0% | 27.7% | 19.6% | 3.2% |

Maximum is rare: 151 of the 281,336 forest fire municipality-days of the test (0.05%), and 47 for agricultural fires. Road accidents and medical emergencies never pass high: a busy day for them is never twice the usual.

**Factors.** The contribution of each input to the forecast (SHAP values from LightGBM, on the log-odds scale), grouped as:

- temperature;
- humidity;
- wind;
- precipitation (with dry days);
- the fire weather indices;
- recent incidents;
- the municipality;
- the time of year.

A positive value raises the risk against the average forecast; a negative one lowers it.

**Without a model in production** the answer is the usual chance of each municipality and month (`baseline-monthly-rate-v1`), with no level and no factors, and the COP says so. As for the incident forecasts, a trained model answers only once it is promoted (see [AI monitoring](ai-monitoring.md#how-to-retrain)).

## How the COP gets it

`GET /api/risk/occurrence?incident_type=forest_fire` returns the stored forecast of the day, grouped by municipality, with the days in order. If none has been issued yet, the CoreAPI issues it on the spot.

A background task issues it each day for the types in `RISK_FORECAST_TYPES` (default `forest_fire,fire,structure_fire,road_accident,flood`), for `RISK_FORECAST_DAYS` days (default 4). Each issue is stored in `prediction`: one row per municipality and day, with the municipality in `zone`.

- **A type the AI service has no model for is skipped**, for that day and that promotion; the other types are still issued, and the COP says there is no forecast for it.
- **A failed cycle is tried again after a minute**, up to five times in a row, then at the next tick (10 minutes). The first cycle of a new stack fails while the AI service is still starting.
- **The day is issued again when the weather it lacked arrives.** A new stack issues today's forecast before its weather plugins have fetched anything, so every municipality gets the historical rate. While the day's issue lacks weather, the CoreAPI checks every minute and issues again when more weather has arrived, up to 24 times a day per type.
- **A new promotion issues the day again at once**, so a new model does not wait for tomorrow.

| Situation | Answer |
| --- | --- |
| Today's forecast exists | That forecast |
| None yet today, AI service answers | A new forecast, stored |
| None yet today, AI service down | The last forecast, with `stale: true` and the reason |
| Never issued, AI service down | 503, and the risk layer says the forecast is unavailable |
| A type not in `RISK_FORECAST_TYPES` | 422 |
| A type the AI service has no model for | 503, and the COP says there is no forecast for that type |

The COP colours each municipality by its level for the selected day. Choosing a municipality shows its level, its chance next to the usual one, the weather used and the factors.

## Limits

- **The days ahead use today's history.** The recent-incident inputs are those of the day the forecast is issued: tomorrow's history does not exist yet.
- **The weather points are the nearest to the municipality's centre.** Training used the point nearest to the municipality's incidents, so in large municipalities the two can differ.
- **Few types have a model.** Only types whose model beats the historical rate are served by it; the others get the rate, or no forecast when there is no model at all (see [What a new stack serves](#how-it-is-computed)). A model trained on simulated data is served only when it passes the same test, and the COP says it was trained on simulated data. Medical emergencies are never forecast.
- **A level is not the expected number of incidents.** A "moderate" day in Sintra, as usual there, can still be more likely than a "high" day in a small inland municipality. The chance itself is always shown next to the level. The levels are not the IPMA's official fire danger thresholds, and the COP says so.
- **The level bounds (0.8, 1.25, 2 and 4 times the usual, and the percentiles of the chance) are the team's proposal**, still to be agreed with the advisors.

## Where it lives

| Part | Code (private repositories) |
| --- | --- |
| Model, levels and factors | `POST /predictions/occurrence-risk`, `ai_service/app/occurrence.py`; cut-offs at training in `ai_service/dataset/model.py` |
| Calibration, probability scores, model or historical rate | `ai_service/dataset/calibration.py`; existing snapshots brought up to date with `python -m dataset.recalibrate` |
| Inputs per municipality | `core_api/app/persistence/repositories/zone_risk.py` |
| Daily issue, stale answer, background task | `core_api/app/business/services/zone_risk.py` |
| Storage | `ZoneRiskStore` in `core_api/app/persistence/repositories/prediction.py` |
| Endpoint | `GET /api/risk/occurrence`, `core_api/app/presentation/routers/risk.py` |
| Monitor | `OccurrenceMonitor` in `core_api/app/business/services/monitors.py` |
| Risk layer and section | `frontend-private/src/data/riskApi.ts`, `src/stores/risk.ts`, `src/sections/risk/RiskSection.tsx` |
