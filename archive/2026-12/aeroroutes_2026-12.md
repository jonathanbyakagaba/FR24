# Uganda Airlines — December 2026

Flight log in [AeroRoutes](https://www.aeroroutes.com/) notation, rebuilt from the
month's Flightradar24 track exports (`archive/2026-12/tracks/`, 52 files).

| field | value |
|---|---|
| operator | Uganda Airlines (UR / UGD) |
| period | 01DEC26 – 02DEC26 (part month, 2 days) |
| flights | 45 |
| airborne | 88 h 45 min |
| distance flown | 55,886 km (complete tracks only) |
| track coverage | 42 of 45 flights end to end |
| city pairs | 24 directional / 14 undirected |
| rotations | 11 (1 with an untracked hop) |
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
*eff 01DEC26* 2 weekly CRJ900  
UR361 BJM1713 – 1904EBB CRJ9 23

**Dar es Salaam – Entebbe**  
*eff 01DEC26* 2 weekly CRJ900  
UR321 DAR0829 – 0957EBB CRJ9 3
UR323 DAR2300 – 0029(+1)EBB CRJ9 2

**Entebbe – Bujumbura**  
*eff 01DEC26* 2 weekly CRJ900  
UR360 EBB1632 – 1616BJM CRJ9 23

**Entebbe – Dar es Salaam**  
*eff 01DEC26* 2 weekly CRJ900  
UR320 EBB0556 – 0722DAR CRJ9 3
UR322 EBB2030 – 2230DAR CRJ9 2

**Entebbe – Johannesburg**  
*eff 01DEC26* 2 weekly 737-800 / CRJ900  
UR710 EBB0951 – 1258JNB B738 3
UR712 EBB2158 – 0046(+1)JNB CRJ9 2

**Entebbe – Juba**  
*eff 01DEC26* 2 weekly CRJ900  
UR122 EBB1415 – 1408JUB CRJ9 23

**Entebbe – Kigali**  
*eff 01DEC26* 2 weekly CRJ900  
UR380 EBB0457 – 0428KGL CRJ9 23

**Entebbe – Lagos**  
*eff 01DEC26* 1 weekly 737-800  
UR900 EBB1253 – 1507LOS B738 2

**Entebbe – London Gatwick**  
*eff 01DEC26* 1 weekly A330-800  
UR110 EBB1030 – 1710LGW A338 2

**Entebbe – Mogadishu**  
*eff 01DEC26* 1 weekly CRJ900  
UR520 EBB0511 – 0702MGQ CRJ9 2

**Entebbe – Mombasa**  
*eff 02DEC26* 1 weekly CRJ900  
UR342 EBB0641 – 0754MBA CRJ9 3

**Entebbe – Mumbai**  
*eff 02DEC26* 1 weekly A330-800  
UR430 EBB2025 – 0605(+1)BOM A338 3

**Entebbe – Nairobi**  
*eff 01DEC26* 2 weekly CRJ900  
UR200 EBB0815 – 0902NBO CRJ9 23
UR202 EBB1244 – 1330NBO CRJ9 2
UR204 EBB2216 – 2303NBO CRJ9 23

**Entebbe – Zanzibar**  
*eff 02DEC26* 1 weekly CRJ900  
UR334 EBB1205 – 1326ZNZ CRJ9 3

**Johannesburg – Entebbe**  
*eff 01DEC26* 2 weekly CRJ900 / A330-800 / 737-800  
5XNIL JNB0727 – 1159EBB A338 2
UR711 JNB1440 – 1921EBB B738 3
UR713 JNB0219 – 0651EBB CRJ9 23

**Juba – Entebbe**  
*eff 01DEC26* 2 weekly CRJ900  
UR123 JUB1535 – 1722EBB CRJ9 23

**Kigali – Entebbe**  
*eff 01DEC26* 2 weekly CRJ900  
UR381 KGL0530 – 0704EBB CRJ9 23

**Kilimanjaro – Entebbe**  
*eff 02DEC26* 1 weekly CRJ900  
UR334 JRO1617 – 1713EBB CRJ9 3

**Lagos – Entebbe**  
*eff 01DEC26* 1 weekly 737-800  
UR901 LOS2223 – 0433(+1)EBB B738 2

**London Gatwick – Entebbe**  
*eff 01DEC26* 1 weekly A330-800  
UR111 LGW2159 – 0844(+1)EBB A338 2

**Mogadishu – Entebbe**  
*eff 01DEC26* 1 weekly CRJ900  
UR521 MGQ0859 – 1050EBB CRJ9 2

**Mombasa – Entebbe**  
*eff 02DEC26* 1 weekly CRJ900  
UR343 MBA0915 – 1029EBB CRJ9 3

**Nairobi – Entebbe**  
*eff 01DEC26* 2 weekly CRJ900  
UR201 NBO1019 – 1105EBB CRJ9 23
UR203 NBO1442 – 1529EBB CRJ9 2
UR205 NBO0010 – 0056EBB CRJ9 3

**Zanzibar – Kilimanjaro**  
*eff 02DEC26* 1 weekly CRJ900  
UR334 ZNZ1429 – 1507JRO CRJ9 3

## Route summary

| route | flights | weekly | equipment | great-circle km | median air min |
|---|---|---|---|---|---|
| EBB-NBO | 5 | 2 | CRJ900 | 521 | 46 |
| NBO-EBB | 5 | 2 | CRJ900 | 521 | 46 |
| JNB-EBB | 4 | 2 | CRJ900 / A330-800 / 737-800 | 2946 | 216 |
| EBB-BJM | 3 | 2 | CRJ900 | 511 | 45 |
| EBB-KGL | 2 | 2 | CRJ900 | 340 | 32 |
| KGL-EBB | 2 | 2 | CRJ900 | 340 | 36 |
| EBB-JUB | 2 | 2 | CRJ900 | 545 | 52 |
| JUB-EBB | 2 | 2 | CRJ900 | 545 | 47 |
| BJM-EBB | 2 | 2 | CRJ900 | 511 | 50 |
| EBB-DAR | 2 | 2 | CRJ900 | 1074 | 104 |
| EBB-JNB | 2 | 2 | 737-800 / CRJ900 | 2946 | 238 |
| DAR-EBB | 2 | 2 | CRJ900 | 1074 | 88 |
| EBB-MGQ | 1 | 1 | CRJ900 | 1447 | 111 |
| MGQ-EBB | 1 | 1 | CRJ900 | 1447 | 111 |
| EBB-LGW | 1 | 1 | A330-800 | 6457 | 580 |
| EBB-LOS | 1 | 1 | 737-800 | 3312 | 255 |
| LOS-EBB | 1 | 1 | 737-800 | 3312 | 250 |
| LGW-EBB | 1 | 1 | A330-800 | 6457 | 465 |
| EBB-MBA | 1 | 1 | CRJ900 | 915 | 73 |
| MBA-EBB | 1 | 1 | CRJ900 | 915 | 74 |
| EBB-ZNZ | 1 | 1 | CRJ900 | 1025 | 81 |
| ZNZ-JRO | 1 | 1 | CRJ900 | 391 | 37 |
| JRO-EBB | 1 | 1 | CRJ900 | 643 | 56 |
| EBB-BOM | 1 | 1 | A330-800 | 4890 | 430 |

## Rotations

A rotation is one airframe's day of flying, its legs chained in order: 11 this
month, 10 with every sector of the chain in the record. In the 1 below, the
aircraft puts down at one airport and is next heard from at another, so it
must have flown a sector the movement board does not hold — 1 such hops. They
are kept in place rather than dropped, so a rotation reads from its first
departure to its last arrival instead of breaking into orphan sectors. The
airport that is only reachable through a hop is bracketed in the chain, and
work/fetch_fr24_tracks.py goes and fetches the sector itself where
Flightradar24 credentials allow, after which the brackets come off on the next
rebuild.

```
EBB–HRE  UR720  →  HRE–[LUN]  →  LUN–EBB  UR721      one rotation
```

| rotation | aircraft | chain | legs | first off – last on (EBB) |
|---|---|---|---|---|
| 5X-EQU-20261202 | 5X-EQU CRJ9 | EBB–NBO–EBB–KGL–EBB–BJM–[EBB]–BJM–EBB | 7 | 02DEC26 08:09 – 22:06 |

## Track coverage

3 of the 45 flights have a track that covers only part of
the flight: the export starts after take-off, stops in the cruise, or both.
They are still logged — the flight happened and its days are not in doubt.
The route comes from the flight record; the times come from the board's scheduled times (3 flights).

| flight | date | logged as | times from | what the track covers |
|---|---|---|---|---|
| UR110 | 2026-12-01 | EBB-LGW | board, scheduled | track stops 1102 km short |
| UR322 | 2026-12-01 | EBB-DAR | board, scheduled | track stops 721 km short |
| UR430 | 2026-12-02 | EBB-BOM | board, scheduled | track stops 2942 km short |
