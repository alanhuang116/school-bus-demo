# School bus terminal

It tells a school district which buses will be late, and why, before the bell rings.

### [Open the terminal](https://alanhuang116.github.io/school-bus-demo/) &nbsp;·&nbsp; [Watch the film](https://alanhuang116.github.io/school-bus-film/)

[![The terminal at 7:18 in the morning: 74% expected on time, 41 trips likely late, the list of buses and the map](terminal.jpg)](https://alanhuang116.github.io/school-bus-demo/)

The terminal opens in the browser, with nothing to install. It is made for a large screen, so please use a computer. The film takes two minutes and also plays on a phone.

**The buses, their routes, riders, delays and GPS signals are simulated.** The roads, buildings, traffic counts and weather are real, from Flagler County, Florida. Nothing here is a record of Flagler Schools, and it is not a service of theirs.

## What to try

| Do this | See this |
|---|---|
| Click the red number | the trips that are likely to be late, and the main reason for each |
| Click a bus in the list | its street, its GPS signal, its seats, and where it lost time |
| Pull *If it left earlier* beside it | on how many of the last 20 days it would have been on time |
| Press `Esc`, then click the yellow number | how the last 20 days went, and which trips should leave earlier |
| Pull the yellow clock at the foot | the whole morning moves with it |
| Press `M` | several buses side by side |
| Press `S` | a second window, for another screen |

[![Bus 35 waits at a red light, with its chance of being late, its GPS signal and what has slowed it down](street.jpg)](https://alanhuang116.github.io/school-bus-demo/)

## How it works

1. **It reads the GPS signal.** Every stop gets its reason: boarding, a red light, a stop sign, a railroad crossing, a line of cars.
2. **It knows what is usual.** The last 20 school days show how slow each road is, minute by minute, and which buses leave late.
3. **It drives every trip forward 256 times,** through every light and every stop. The share that misses the bell is the chance of being late.

On 10,000 simulated mornings, 20 minutes before the bell, it had already found 94 of every 100 late trips. How well it does with a real fleet is still to be tested.

## What is real

| Real | Simulated |
|---|---|
| Roads, buildings, traffic lights, stop signs, railroad crossings | Buses, routes, stops and timetable |
| Hourly traffic counts and the weather of 21 school days | Students, how many ride, how long boarding takes |
| Aerial photographs | Delays and GPS signals |

The number of buses, 64, and of riders, 6,395, follows published figures. A GPS log that you open in the terminal is read in your browser and is not sent anywhere.

## The film

[![A yellow school bus crosses a bridge at sunrise](film.jpg)](https://alanhuang116.github.io/school-bus-film/)

## Sources

- Roads, buildings and land use: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), December 2026. The map data inside the page is available under the [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/).
- Traffic counts: Florida Department of Transportation
- Weather: Flagler Executive Airport, from the archive of Iowa State University
- Aerial photographs: US Geological Survey and US Department of Agriculture
- Population: US Census Bureau
- Software: [MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js) (BSD-3-Clause), [three.js](https://github.com/mrdoob/three.js) (MIT), the font [Overpass](https://overpassfont.org) (OFL 1.1)

Made by [Entanglix Tech](https://entanglix.tech/).
