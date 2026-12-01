# Uganda Airlines — December 2026

Flight log in [AeroRoutes](https://www.aeroroutes.com/) notation, rebuilt from the
month's Flightradar24 track exports (`archive/2026-12/tracks/`, 20 files).

| field | value |
|---|---|
| operator | Uganda Airlines (UR / UGD) |
| period | 01DEC26 – 01DEC26 (part month, 1 days) |
| flights | 17 |
| airborne | 34 h 07 min |
| distance flown | 17,957 km (complete tracks only) |
| track coverage | 15 of 17 flights end to end |
| city pairs | 14 directional / 9 undirected |
| rotations | 6 |
| airframes | 5X-EQU, 5X-KDP, 5X-KOB, 5X-NIL, ET-APL |
| types | A338, B738, CRJ9 |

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

**Bujumbura – Entebbe**  
*eff 01DEC26* 1 weekly CRJ900  
UR361 BJM1713 – 1904EBB CRJ9 2

**Entebbe – Bujumbura**  
*eff 01DEC26* 1 weekly CRJ900  
UR360 EBB1632 – 1616BJM CRJ9 2

**Entebbe – Dar es Salaam**  
*eff 01DEC26* 1 weekly CRJ900  
UR322 EBB2030 – 2230DAR CRJ9 2

**Entebbe – Juba**  
*eff 01DEC26* 1 weekly CRJ900  
UR122 EBB1415 – 1408JUB CRJ9 2

**Entebbe – Kigali**  
*eff 01DEC26* 1 weekly CRJ900  
UR380 EBB0457 – 0428KGL CRJ9 2

**Entebbe – Lagos**  
*eff 01DEC26* 1 weekly 737-800  
UR900 EBB1253 – 1507LOS B738 2

**Entebbe – London Gatwick**  
*eff 01DEC26* 1 weekly A330-800  
UR110 EBB1030 – 1710LGW A338 2

**Entebbe – Mogadishu**  
*eff 01DEC26* 1 weekly CRJ900  
UR520 EBB0511 – 0702MGQ CRJ9 2

**Entebbe – Nairobi**  
*eff 01DEC26* 1 weekly CRJ900  
UR200 EBB0815 – 0902NBO CRJ9 2
UR202 EBB1244 – 1330NBO CRJ9 2

**Johannesburg – Entebbe**  
*eff 01DEC26* 1 weekly A330-800 / CRJ900  
5XNIL JNB0727 – 1159EBB A338 2
UR713 JNB0219 – 0651EBB CRJ9 2

**Juba – Entebbe**  
*eff 01DEC26* 1 weekly CRJ900  
UR123 JUB1535 – 1722EBB CRJ9 2

**Kigali – Entebbe**  
*eff 01DEC26* 1 weekly CRJ900  
UR381 KGL0530 – 0704EBB CRJ9 2

**Mogadishu – Entebbe**  
*eff 01DEC26* 1 weekly CRJ900  
UR521 MGQ0859 – 1050EBB CRJ9 2

**Nairobi – Entebbe**  
*eff 01DEC26* 1 weekly CRJ900  
UR201 NBO1019 – 1105EBB CRJ9 2
UR203 NBO1442 – 1529EBB CRJ9 2

## Route summary

| route | flights | weekly | equipment | great-circle km | median air min |
|---|---|---|---|---|---|
| JNB-EBB | 2 | 1 | A330-800 / CRJ900 | 2946 | 212 |
| EBB-NBO | 2 | 1 | CRJ900 | 521 | 46 |
| NBO-EBB | 2 | 1 | CRJ900 | 521 | 46 |
| EBB-KGL | 1 | 1 | CRJ900 | 340 | 31 |
| EBB-MGQ | 1 | 1 | CRJ900 | 1447 | 111 |
| KGL-EBB | 1 | 1 | CRJ900 | 340 | 34 |
| MGQ-EBB | 1 | 1 | CRJ900 | 1447 | 111 |
| EBB-LGW | 1 | 1 | A330-800 | 6457 | 580 |
| EBB-LOS | 1 | 1 | 737-800 | 3312 | 255 |
| EBB-JUB | 1 | 1 | CRJ900 | 545 | 53 |
| EBB-BJM | 1 | 1 | CRJ900 | 511 | 44 |
| JUB-EBB | 1 | 1 | CRJ900 | 545 | 47 |
| BJM-EBB | 1 | 1 | CRJ900 | 511 | 51 |
| EBB-DAR | 1 | 1 | CRJ900 | 1074 | 120 |

## Track coverage

2 of the 17 flights have a track that covers only part of
the flight: the export starts after take-off, stops in the cruise, or both.
They are still logged — the flight happened and its days are not in doubt.
The route comes from the flight record; the times come from the board's scheduled times (2 flights).

| flight | date | logged as | times from | what the track covers |
|---|---|---|---|---|
| UR110 | 2026-12-01 | EBB-LGW | board, scheduled | track stops 1102 km short |
| UR322 | 2026-12-01 | EBB-DAR | board, scheduled | track stops 721 km short |
