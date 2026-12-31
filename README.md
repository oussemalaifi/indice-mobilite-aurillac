# Mobility score, Aurillac

A score out of 100 that sums up travel conditions in Aurillac, France, computed in the browser from open APIs. The interface is in French.

> Student project, not affiliated with the City of Aurillac.

## How the score is built

| Component | Points | Source |
|---|---|---|
| Weather | 30 | Open-Meteo |
| Air quality | 25 | Open-Meteo Air Quality |
| Public transport | 20 | Bus stops, OpenStreetMap (Overpass) |
| Cycling | 15 | Cycling infrastructure, OpenStreetMap |
| Traffic | 10 | Estimated from the time of day |

## Limits

- Traffic is an assumption based on the time of day, not a measurement
- If the air quality API or Overpass does not respond, default values take over
- The weights are a design choice and have not been validated

## Run it

Open `indice.html` in a browser with an internet connection.

**Stack**: JavaScript, REST APIs, HTML/CSS
