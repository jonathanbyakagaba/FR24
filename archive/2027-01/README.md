# January 2027

Uganda Airlines' January 2027 operation, as rebuilt from Flightradar24 tracks:
**4 flights**, **11 h 15 min** airborne, **4,170 km**
flown.

| | |
|---|---|
| operator | Uganda Airlines (UR / UGD) |
| window | 01JAN27 – 01JAN27 (part month, to the 1st) |
| flights logged | 4 |
| airborne | 11 h 15 min |
| distance flown | 4,170 km (summed from the track positions, complete tracks only) |
| city pairs | 2 directional |
| rotations | 2 (0 with a sector still missing) |
| airframes | 5X-EQU, ET-APL |
| types | B738, CRJ9 |

## What is in this folder

| file | what it is |
|---|---|
| `tracks/` | the raw Flightradar24 exports, one CSV per flight, unedited |
| `tracks/manifest.csv` | one row per track file: flight id, number, route, registration, aircraft, times, point count, checksum, and whether it came out of the enumeration or the API |
| `flights_2027-01.csv` | one row per flight leg, with off/on times in UTC and local, airborne minutes, distance flown and the track behind it |
| `rotations_2027-01.csv` | one row per airframe rotation: the airport chain, and any sector the record is missing |
| `aeroroutes_2027-01.md` | the month's log in AeroRoutes notation, with a route summary and the track-coverage notes |
| `sources.json` | the exact files that were read, their sizes and checksums |

Regenerate the four derived files with:

```bash
python3 work/fr24_tracks.py --month 2027-01
```

## What the month looks like

*Drafted automatically when the month first appeared. Add the month's story here;
this section is not regenerated.*
