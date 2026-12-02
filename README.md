# Klang Valley Rail — true-scale transit map

**Live:** [hfzdnnzl.github.io/klang-valley-rail](https://hfzdnnzl.github.io/klang-valley-rail/)


A single-file web map of the Klang Valley rail network and the intercity routes that leave it, drawn on their real track alignment rather than as a schematic.

## Open it

Double-click **index.html** — it opens in any modern browser. No build step, no server, no API key.
Only the basemap tiles need an internet connection; the lines and station data are embedded in the file.

## What's on the map

12 lines · 226 stations · 36 interchanges

- **Rapid KL** — Kelana Jaya, Ampang, Sri Petaling, Kajang, Putrajaya, Shah Alam (LRT3), KL Monorail
- **KTM Komuter** — Port Klang and Seremban lines, to their full published extent
- **KLIA rail** — KLIA Ekspres / Transit
- **National & future** — KTM ETS (Padang Besar – Gemas) and the East Coast Rail Link (ECRL, under construction)

## Use

- Toggle a line with its switch; click its name to zoom to that line.
- Click any station to see every line serving it.
- **Fit valley** resets the view. **Full network** zooms out to the whole peninsula.
- On mobile the panel collapses; tap the header or the map to expand/collapse it.

## Data

- LRT / MRT / Monorail geometry: official [Prasarana GTFS](https://developer.data.gov.my/realtime-api/gtfs-static) feed (retrieved 2 Dec 2026).
- KTM Komuter, KTM ETS, KLIA rail and ECRL geometry: OpenStreetMap route relations.
- Basemap: Esri Light Gray Canvas — Esri, HERE, Garmin, © OpenStreetMap contributors.
- Map library: Leaflet 1.9.4, inlined (BSD-2-Clause).

## Notes

- KTM ETS shares the KTM corridor into KL Sentral and is drawn beneath the commuter line there.
- The ECRL is under construction; its mapped alignment is dashed and may change.
- On the shared city trunk, the Ampang and Sri Petaling lines run side by side so both services stay visible.
- BRT Sunway is a bus service, so it is not shown.
- The Shah Alam Line (LRT3) is included as published in the current GTFS feed.
- Independent project, not affiliated with Prasarana, Rapid KL, KTMB, MRL or ERL.
