# Jersey road works

A full-screen map of road closures, delays and one-way systems in Jersey, Channel Islands. Tap a road for its dates, working hours, traffic impact, who is running the job and the permit reference.

Everything is in `index.html`. There is no build step and no server.

## Status

Prototype. Tested with a copy of real data from 24 December 2026 and a stand-in map.

Still to do:

- [ ] Check it loads the live government feed in a normal browser
- [ ] Check the street map draws properly on a phone
- [ ] Check diversion routes and the location button
- [ ] Get permission from the Government of Jersey to reuse the data (roadworks@gov.je) before sharing widely

## Where the data comes from

| What | Source |
| --- | --- |
| Road works | [RoadWorks layer](https://roadworks.gov.je/arcgis/rest/services/JSW/MapServer/3) behind the Government of Jersey road information map |
| Street map | [OpenFreeMap](https://openfreemap.org), using OpenStreetMap data |
| Map engine | [MapLibre GL JS](https://maplibre.org) 5.24.0 |

The feed is publicly readable, but no reuse terms have been found yet.

## How it works

- Loads jobs active now or starting in the next 30 days, and refreshes every 5 minutes while the page is open.
- Hides jobs that are finished, pending, planned but not reserved, cancelled or refused. The list is `HIDE` in `index.html`. A status not on that list is shown.
- Groups records by permit, road and type, so one job with several phases appears once.
- If the feed can't be reached, it shows the last saved data with its time.
- Minor works (signs only, or no traffic control) are off by default. Turn them on in Filters.

The app lists more closures than the [official summary report](https://roadworks.gov.je/trafficreport/), because it includes small ones such as scaffolding.

## Running it

Open `index.html` in a browser, or host it on any static host such as GitHub Pages.
