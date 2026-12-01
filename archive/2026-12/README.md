# December 2026

Uganda Airlines' December 2026 operation, as rebuilt from Flightradar24 tracks:
**17 flights**, **34 h 07 min** airborne, **17,957 km**
flown.

| | |
|---|---|
| operator | Uganda Airlines (UR / UGD) |
| window | 01DEC26 – 01DEC26 (part month, to the 1st) |
| flights logged | 17 |
| airborne | 34 h 07 min |
| distance flown | 17,957 km (summed from the track positions, complete tracks only) |
| city pairs | 9 directional |
| rotations | 6 (0 with a sector still missing) |
| airframes | 5X-EQU, 5X-KDP, 5X-KOB, 5X-NIL, ET-APL |
| types | A338, B738, CRJ9 |

## What is in this folder

| file | what it is |
|---|---|
| `tracks/` | the raw Flightradar24 exports, one CSV per flight, unedited |
| `tracks/manifest.csv` | one row per track file: flight id, number, route, registration, aircraft, times, point count, checksum, and whether it came out of the enumeration or the API |
| `flights_2026-12.csv` | one row per flight leg, with off/on times in UTC and local, airborne minutes, distance flown and the track behind it |
| `rotations_2026-12.csv` | one row per airframe rotation: the airport chain, and any sector the record is missing |
| `aeroroutes_2026-12.md` | the month's log in AeroRoutes notation, with a route summary and the track-coverage notes |
| `sources.json` | the exact files that were read, their sizes and checksums |

Regenerate the four derived files with:

```bash
python3 work/fr24_tracks.py --month 2026-12
```

## What the month looks like

*Drafted automatically when the month first appeared. Add the month's story here;
this section is not regenerated.*
