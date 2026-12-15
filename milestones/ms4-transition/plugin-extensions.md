---
date: 2026-12-06
order: 5
description: Entities that connector plugins add to the data model, outside the core
---

# Plugin extensions

The data model catalog (project documentation) describes the core entities. This page lists the entities that connector plugins add outside the core, and is kept up to date with the code. How a plugin writes them is in the [connector contract](./connector-contract.md).

Each entity follows the data model rule: **plugins may reference the core, but the core never references a plugin.**

Plugins extend the core in four forms, all of them in the Real Time DB and never promoted to the Global DB:

- a **specialization** adds data to one core entity (one-to-one), referenced by its natural key;
- a **time series** stores high-volume readings that refer to a core entity, or to something the core does not model;
- **reference data** is a catalog a plugin needs (stations, places, airports), refreshed from its source;
- an **ephemeral** table is never stored: only the latest snapshot lives in the plugin broker's memory, for the plugin's map layers (see the connector contract, *Ephemeral feeds*).

| Plugin | Specializations | Time series | Reference data | Ephemeral |
| --- | --- | --- | --- | --- |
| Fogos.pt | Incident Detail, Satellite Perimeter, Burned Area, Spread Simulation | ADS-B Track Point (its fleet) | | |
| OpenSky | | ADS-B Track Point, ADS-B Airport Event, ADS-B Flight | ADS-B Airport | |
| AISstream | | AIS Position | | |
| IPMA | | IPMA Station Reading, IPMA Climate Daily | IPMA Location, IPMA Station | IPMA Field Point |
| IPMA (current state, upsert) | | IPMA Warning, IPMA Fire Risk Forecast, IPMA Forecast Daily | | |
| TomTom | | | | Traffic Incident |
| Open-Meteo | | | | |

Open-Meteo writes only core Observations (`weather_daily`, `weather_forecast_daily`).

## Fogos.pt Incident Detail (specialization)

**Description:** Data specific to an occurrence reported by Fogos.pt that does not make sense for other sources.<br>
**Key attributes:** Ground, aerial and water assets and personnel deployed, aircraft fighting and coordinating, administrative location (district, municipality, parish, region), ICNF data (alert source, altitude), weather at the nearest station and its active weather warnings. The nature of the occurrence and the ANEPC status are kept in the Incident itself (type and source-specific attributes).<br>
**Relationships:** Specializes an Incident (one-to-one).<br>
**Ownership:** Fogos.pt plugin.<br>
**Rationale:** The operator sees the officially reported resources for each wildfire, without the core needing to know the Fogos.pt format. The detailed location text may contain a street address, so it stays in the private application and is never published. Each change of the reported resources is also kept as an Observation of type `incident_resources`, so the analyst and the AI can see how the response evolved (US-6, US-10).

## Fogos.pt Satellite Perimeter (specialization)

**Description:** Latest area where a satellite (MTG, pixels of 2 to 4 km) sees fire for an incident.<br>
**Key attributes:** Geometry, polygon area, bounding box, satellite properties (fire radiative power, detections), when the source last updated it, whether it is stale, disclaimer.<br>
**Relationships:** Specializes an Incident (one-to-one).<br>
**Ownership:** Fogos.pt plugin.<br>
**Rationale:** Gives the operator an early picture of the fire's extent. It is not an official perimeter nor a measured burned area, so it is always marked as not official and shown with the source disclaimer. Satellite detections with no incident yet are kept as Observations of type `satellite_hotspot`, never as Incidents.

## Fogos.pt Burned Area (specialization)

**Description:** Burned area of an incident as published by Fogos.pt.<br>
**Key attributes:** Geometry from the ICNF or VOST KML, which KML it came from and how it was drawn, area declared in the KML, polygon area, ICNF burned area by land cover (total, forest, agricultural, scrub).<br>
**Relationships:** Specializes an Incident (one-to-one).<br>
**Ownership:** Fogos.pt plugin.<br>
**Rationale:** Provides the outcome of each fire, the ground truth needed to train and evaluate the predictive AI (US-6). The ICNF figures are the measured burned area; the VOST KML is a satellite-based area of interest and can be several times larger, so it is never presented as burned area.

## Fogos.pt Spread Simulation (specialization)

**Description:** Latest PyroCast fire spread scenario for an incident, as isochrones from 1 to 6 hours ahead.<br>
**Key attributes:** Isochrones (hour, geometry, area), when the source ran it, disclaimer.<br>
**Relationships:** Specializes an Incident (one-to-one).<br>
**Ownership:** Fogos.pt plugin.<br>
**Rationale:** An external baseline to compare with the platform's own Predictions. It is a scenario ("if nothing stops the fire"), not an operational forecast, so it is not stored as a Prediction and is unrelated to the analyst's Simulations.

## ADS-B Track Point (time series)

**Description:** Aircraft's position at a given moment, received via ADS-B.<br>
**Key attributes:** ICAO identifier, position, altitude, speed, observed time, whether the aircraft is a known firefighting asset.<br>
**Relationships:** Refers to an Asset of type aircraft.<br>
**Ownership:** ADS-B plugins (OpenSky for all traffic, Fogos.pt for the firefighting fleet). Both use the ICAO identifier, so the two tracks of one aircraft can be joined.<br>
**Rationale:** The operator tracks aerial assets in real time; the high volume justifies a dedicated entity rather than generic Observations.

## ADS-B Airport Event (time series)

**Description:** Takeoff or landing of a listed aircraft, detected when its `on_ground` changes between two OpenSky readings.<br>
**Key attributes:** ICAO identifier, event (takeoff or landing), time and position on the ground, nearest OurAirports airport or heliport within 3 km (ident, name, type, distance), whether the airport catalog was loaded.<br>
**Relationships:** Refers to an Asset of type aircraft by its ICAO identifier, like the ADS-B Track Point.<br>
**Ownership:** OpenSky plugin.<br>
**Rationale:** Matches flights to airports with OurAirports without spending OpenSky credits. Each transition is stored on its own because a flight spans many readings and often only one of its ends is seen.

## ADS-B Flight (time series)

**Description:** A flight of an aircraft as OpenSky reconstructs it, for the airports set in the plugin's settings (`OPENSKY_FLIGHT_AIRPORTS`).<br>
**Key attributes:** ICAO identifier, first and last seen, flight callsign, estimated departure and arrival airport, whether each is in the airport catalog, horizontal distance to each.<br>
**Relationships:** Refers to an Asset of type aircraft by its ICAO identifier; to ADS-B Airports by their identifier.<br>
**Ownership:** OpenSky plugin.<br>
**Rationale:** Gives the previous day's arrivals and departures at the airports that matter to the operation. The airports are only OpenSky's estimate and may be missing. Each request costs 30 credits, so there is no flight feed unless airports are configured.

## ADS-B Airport (reference data)

**Description:** An airport, heliport or seaplane base in Portugal, from the OurAirports catalog (public domain), outside OpenSky.<br>
**Key attributes:** Identifier (the ICAO code when there is one), IATA code, name, type, position, elevation, region, municipality, scheduled service. Closed airports are dropped.<br>
**Relationships:** Referred to by ADS-B Airport Events and ADS-B Flights.<br>
**Ownership:** OpenSky plugin.<br>
**Rationale:** Matches takeoffs and landings to the nearest airport or heliport without spending OpenSky credits. Heliports are kept because emergency aircraft use them.

## AIS Position (time series)

**Description:** A vessel's AIS position at a given moment, received from AISstream.<br>
**Key attributes:** MMSI, observed time, position, speed and course over ground, heading, navigational status.<br>
**Relationships:** None in the core: vessels are not Assets. The latest position of each vessel, with its name, type and emergency class, is a core Observation of type `vessel_position`, keyed by the same MMSI.<br>
**Ownership:** AISstream plugin.<br>
**Rationale:** Draws the path of a vessel the operator clicks on the maritime traffic layer, from what is stored. Never published to the public application.

## IPMA Location (reference data)

**Description:** A place IPMA forecasts for (district capitals and islands).<br>
**Key attributes:** IPMA's `globalIdLocal`, name, DICO (district and municipality code), district, warning area, region, position.<br>
**Relationships:** Referred to by IPMA Forecast Daily.<br>
**Ownership:** IPMA plugin.<br>
**Rationale:** IPMA's forecasts and warnings use its own place and area codes; this table translates them to names, positions and DICO.

## IPMA Station (reference data)

**Description:** A weather station of IPMA's network.<br>
**Key attributes:** Station id, name, position.<br>
**Relationships:** Referred to by IPMA Station Reading.<br>
**Ownership:** IPMA plugin.<br>
**Rationale:** Places each reading on the map and in the interpolated weather field.

## IPMA Station Reading (time series)

**Description:** One hourly reading of a weather station.<br>
**Key attributes:** Station, observed time, whether the station is known, air temperature, relative humidity, pressure, wind speed and direction, precipitation, radiation.<br>
**Relationships:** Refers to an IPMA Station. The same reading is also a core Observation (`weather_observation`), which the COP's weather layers draw in their *Estações* view.<br>
**Ownership:** IPMA plugin.<br>
**Rationale:** Keeps IPMA's own format next to the harmonised Observation, so nothing of the source is lost.

## IPMA Warning (current state)

**Description:** An active weather warning of IPMA, yellow or above, for one warning area.<br>
**Key attributes:** Natural key (without the level, so a change of level updates the warning), area code, type, level, text, start and end.<br>
**Relationships:** Refers to an IPMA warning area (see IPMA Location).<br>
**Ownership:** IPMA plugin.<br>
**Rationale:** Operators see the weather warnings that affect an incident. Green warnings, which the feed sends for every area, are dropped.

## IPMA Fire Risk Forecast (current state)

**Description:** IPMA's fire risk class (RCM) for a municipality and day, for today and the next two days.<br>
**Key attributes:** DICO, forecast date, model run date, file date, RCM class, position.<br>
**Relationships:** Refers to a municipality by DICO.<br>
**Ownership:** IPMA plugin.<br>
**Rationale:** The official fire risk of each municipality, kept for comparison with the platform's own risk forecast. Neither the core nor the AI service reads it yet.

## IPMA Forecast Daily (current state)

**Description:** IPMA's daily weather forecast for a place, for today and the next two days.<br>
**Key attributes:** Place, forecast date, when IPMA updated it, minimum and maximum temperature, probability of precipitation, wind class and direction, weather type, precipitation class.<br>
**Relationships:** Refers to an IPMA Location.<br>
**Ownership:** IPMA plugin.<br>
**Rationale:** The weather expected where the operation is, from the national service.

## IPMA Climate Daily (time series)

**Description:** A daily climate figure of a municipality: reference evapotranspiration, precipitation or temperature.<br>
**Key attributes:** Metric (`et0`, `precip`, `temp`), DICO, municipality name, date, statistics of the day.<br>
**Relationships:** Refers to a municipality by DICO.<br>
**Ownership:** IPMA plugin.<br>
**Rationale:** Dryness and heat over the previous days help explain fire risk. Kept for analysis: neither the core nor the AI service reads it yet.

## IPMA Field Point (ephemeral)

**Description:** A point of a regular grid over the mainland with each weather measure interpolated from the latest station readings (inverse distance weighting), and how to draw it.<br>
**Key attributes:** Point, geometry, one `display` per measure (temperature, wind with its direction, pressure, humidity, precipitation).<br>
**Relationships:** None: it is derived from IPMA Station Readings.<br>
**Ownership:** IPMA plugin.<br>
**Rationale:** Feeds the *Campo* view of the COP's weather layers, a smooth surface with isolines, or flowing particles for the wind. It is recomputed every 15 minutes from data that is stored anyway, so it is not stored itself.

## Traffic Incident (ephemeral)

**Description:** A road incident or jam reported by TomTom on mainland Portugal.<br>
**Key attributes:** Id, category, tone, geometry (the affected stretch), description, from and to, roads, delay, length, start and end.<br>
**Relationships:** None.<br>
**Ownership:** TomTom plugin.<br>
**Rationale:** Shows road conditions on the COP. TomTom's terms forbid building a database from its content, so the table is never written to any database, file or log: only the latest snapshot is kept in the plugin broker's memory, and dropped when it expires or the plugin is switched off.
