# Uganda Airlines — January 2027

Flight log in [AeroRoutes](https://www.aeroroutes.com/) notation, rebuilt from the
month's Flightradar24 track exports (`archive/2027-01/tracks/`, 5 files).

| field | value |
|---|---|
| operator | Uganda Airlines (UR / UGD) |
| period | 01JAN27 – 01JAN27 (part month, 1 days) |
| flights | 4 |
| airborne | 11 h 15 min |
| distance flown | 4,170 km (complete tracks only) |
| track coverage | 2 of 4 flights end to end |
| city pairs | 4 directional / 2 undirected |
| rotations | 2 |
| airframes | 5X-EQU, ET-APL |
| types | B738, CRJ9 |

**How to read a line.** Route heading in bold, then the effective date, weekly
frequency and equipment, then one line per flight number:

```
UR713 EBB0900 – 1125JNB A338 135
  |    |         |      |   |   +-- days of week flown (1 = Monday ... 7 = Sunday)
  |    |         |      |   +------ ICAO type designator
  |    |         |      +---------- arrival airport (IATA)
  |    |         +----------------- arrival time, local, HHMM
  |    +--------------------------- departure time, local, HHMM
  +-------------------------------- flight number
```

Times are the actual off/on times recorded in the track data, converted to
local time at each end; `(+1)` marks an arrival on the following day. A flight
is logged under the date it departed, local time.

## Log

**Entebbe – Johannesburg**  
*eff 01JAN27* 1 weekly 737-800  
UR710 EBB0830 – 1145JNB B738 5

**Entebbe – Mombasa**  
*eff 01JAN27* 1 weekly CRJ900  
UR342 EBB0848 – 1004MBA CRJ9 5

**Johannesburg – Entebbe**  
*eff 01JAN27* 1 weekly 737-800  
UR713 JNB0434 – 0928EBB B738 5

**Mombasa – Entebbe**  
*eff 01JAN27* 1 weekly CRJ900  
UR343 MBA1235 – 1425EBB CRJ9 5

## Route summary

| route | flights | weekly | equipment | great-circle km | median air min |
|---|---|---|---|---|---|
| JNB-EBB | 1 | 1 | 737-800 | 2946 | 235 |
| EBB-JNB | 1 | 1 | 737-800 | 2946 | 255 |
| EBB-MBA | 1 | 1 | CRJ900 | 915 | 75 |
| MBA-EBB | 1 | 1 | CRJ900 | 915 | 110 |

## Track coverage

2 of the 4 flights have a track that covers only part of
the flight: the export starts after take-off, stops in the cruise, or both.
They are still logged — the flight happened and its days are not in doubt.
The route comes from the flight record; the times come from the board's scheduled times (2 flights).

| flight | date | logged as | times from | what the track covers |
|---|---|---|---|---|
| UR710 | 2027-01-01 | EBB-JNB | board, scheduled | track stops 2458 km short |
| UR343 | 2027-01-01 | MBA-EBB | board, scheduled | track stops 673 km short |
