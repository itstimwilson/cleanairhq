# Track outlines from OpenStreetMap

Clean Air's Track Map ships with an outline for these iRacing layouts, derived from OpenStreetMap:

| File | Layout |
|---|---|
| `portland-full.json` | Portland International Raceway, full course |
| `portland-nochicane.json` | Portland International Raceway, no chicane |
| `thruxton.json` | Thruxton Circuit |

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

These outlines are a derived database of OpenStreetMap data and are made available under the
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Any rights in individual contents
of the database are licensed under the [Database Contents License](https://opendatacommons.org/licenses/dbcl/1-0/).

## How they were made

1. The circuit's `highway=raceway` ways were read from OpenStreetMap through the Overpass API (`out geom`).
2. The ways were joined end to end into one lap, using these way ids in order:
   - Portland full: 5529392, 1315957510, 1315957509
   - Portland no chicane: 5529392, 1184207349, 1315957509
   - Thruxton: 892471199, 892471200, 892471201, 892471202, 892471203, 892471204, 892471198, 892471206, 892471205,
     892471207, 892471208, 892471209, 7736906, 892471210
3. Latitude and longitude were projected to metres around the circuit's centre: x east, z south.
4. The start line and direction of travel were placed using the named corners in Crew Chief's track landmarks (MIT).
5. The lap was sampled at 720 even steps (`SumX`, `SumZ`, one sample each in `Count`). The original way points are kept
   as `LineX`, `LineZ` and `LinePct` (lap fraction from the start line).
