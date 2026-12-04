# Uganda Airlines — December 2026

Flight log in [AeroRoutes](https://www.aeroroutes.com/) notation, rebuilt from the
month's Flightradar24 track exports (`archive/2026-12/tracks/`, 77 files).

| field | value |
|---|---|
| operator | Uganda Airlines (UR / UGD) |
| period | 01DEC26 – 04DEC26 (part month, 4 days) |
| flights | 67 |
| airborne | 121 h 00 min |
| distance flown | 77,653 km (complete tracks only) |
| track coverage | 63 of 67 flights end to end |
| city pairs | 28 directional / 17 undirected |
| rotations | 17 (2 with an untracked hop) |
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
*eff 01DEC26* 3 weekly CRJ900  
UR361 BJM1713 – 1904EBB CRJ9 234

**Dar es Salaam – Entebbe**  
*eff 01DEC26* 3 weekly CRJ900  
UR321 DAR0829 – 0957EBB CRJ9 3
UR323 DAR2300 – 0029(+1)EBB CRJ9 24

**Entebbe – Bujumbura**  
*eff 01DEC26* 3 weekly CRJ900  
UR360 EBB1632 – 1616BJM CRJ9 234

**Entebbe – Dar es Salaam**  
*eff 01DEC26* 3 weekly CRJ900  
UR320 EBB0556 – 0722DAR CRJ9 3
UR322 EBB2030 – 2230DAR CRJ9 24

**Entebbe – Harare**  
*eff 03DEC26* 1 weekly 737-800  
UR722 EBB1553 – 1736HRE B738 4

**Entebbe – Johannesburg**  
*eff 01DEC26* 3 weekly 737-800 / CRJ900  
UR710 EBB0951 – 1258JNB B738 3
UR712 EBB2158 – 0046(+1)JNB CRJ9 24

**Entebbe – Juba**  
*eff 01DEC26* 3 weekly CRJ900  
UR122 EBB1415 – 1408JUB CRJ9 234

**Entebbe – Kigali**  
*eff 01DEC26* 4 weekly CRJ900  
UR380 EBB0457 – 0428KGL CRJ9 235
UR382 EBB0759 – 0731KGL CRJ9 4

**Entebbe – Lagos**  
*eff 01DEC26* 1 weekly 737-800  
UR900 EBB1253 – 1507LOS B738 2

**Entebbe – London Gatwick**  
*eff 01DEC26* 1 weekly A330-800  
UR110 EBB1030 – 1710LGW A338 2

**Entebbe – Mogadishu**  
*eff 01DEC26* 2 weekly CRJ900  
UR520 EBB0511 – 0702MGQ CRJ9 24

**Entebbe – Mombasa**  
*eff 02DEC26* 1 weekly CRJ900  
UR342 EBB0641 – 0754MBA CRJ9 3

**Entebbe – Mumbai**  
*eff 02DEC26* 1 weekly A330-800  
UR430 EBB2025 – 0605(+1)BOM A338 3

**Entebbe – Nairobi**  
*eff 01DEC26* 3 weekly CRJ900  
UR200 EBB0815 – 0902NBO CRJ9 234
UR202 EBB1244 – 1330NBO CRJ9 24
UR204 EBB2216 – 2303NBO CRJ9 234

**Entebbe – Zanzibar**  
*eff 02DEC26* 1 weekly CRJ900  
UR334 EBB1205 – 1326ZNZ CRJ9 3

**Harare – Lusaka**  
*eff 03DEC26* 1 weekly 737-800  
UR722 HRE1854 – 1934LUN B738 4

**Johannesburg – Entebbe**  
*eff 01DEC26* 2 weekly CRJ900 / A330-800 / 737-800  
5XNIL JNB0727 – 1159EBB A338 2
UR711 JNB1440 – 1921EBB B738 3
UR713 JNB0219 – 0651EBB CRJ9 23

**Juba – Entebbe**  
*eff 01DEC26* 3 weekly CRJ900  
UR123 JUB1535 – 1722EBB CRJ9 234

**Kigali – Entebbe**  
*eff 01DEC26* 3 weekly CRJ900  
UR381 KGL0530 – 0704EBB CRJ9 23
UR383 KGL0856 – 1031EBB CRJ9 4

**Kilimanjaro – Entebbe**  
*eff 02DEC26* 1 weekly CRJ900  
UR334 JRO1617 – 1713EBB CRJ9 3

**Lagos – Entebbe**  
*eff 01DEC26* 1 weekly 737-800  
UR901 LOS2223 – 0433(+1)EBB B738 2

**London Gatwick – Entebbe**  
*eff 01DEC26* 1 weekly A330-800  
UR111 LGW2159 – 0844(+1)EBB A338 2

**Lusaka – Entebbe**  
*eff 03DEC26* 1 weekly 737-800  
UR722 LUN2044 – 0004(+1)EBB B738 4

**Mogadishu – Entebbe**  
*eff 01DEC26* 2 weekly CRJ900  
UR521 MGQ0859 – 1050EBB CRJ9 24

**Mombasa – Entebbe**  
*eff 02DEC26* 1 weekly CRJ900  
UR343 MBA0915 – 1029EBB CRJ9 3

**Mumbai – Entebbe**  
*eff 03DEC26* 1 weekly A330-800  
UR431 BOM1049 – 1414EBB A338 4

**Nairobi – Entebbe**  
*eff 01DEC26* 3 weekly CRJ900  
UR201 NBO1019 – 1105EBB CRJ9 234
UR203 NBO1442 – 1529EBB CRJ9 24
UR205 NBO0010 – 0056EBB CRJ9 34

**Zanzibar – Kilimanjaro**  
*eff 02DEC26* 1 weekly CRJ900  
UR334 ZNZ1429 – 1507JRO CRJ9 3

## Route summary

| route | flights | weekly | equipment | great-circle km | median air min |
|---|---|---|---|---|---|
| EBB-NBO | 8 | 3 | CRJ900 | 521 | 46 |
| NBO-EBB | 8 | 3 | CRJ900 | 521 | 46 |
| JNB-EBB | 4 | 2 | CRJ900 / A330-800 / 737-800 | 2946 | 216 |
| EBB-KGL | 4 | 4 | CRJ900 | 340 | 32 |
| EBB-BJM | 4 | 3 | CRJ900 | 511 | 44 |
| KGL-EBB | 3 | 3 | CRJ900 | 340 | 35 |
| EBB-JUB | 3 | 3 | CRJ900 | 545 | 53 |
| JUB-EBB | 3 | 3 | CRJ900 | 545 | 47 |
| BJM-EBB | 3 | 3 | CRJ900 | 511 | 50 |
| EBB-DAR | 3 | 3 | CRJ900 | 1074 | 87 |
| EBB-JNB | 3 | 3 | 737-800 / CRJ900 | 2946 | 247 |
| DAR-EBB | 3 | 3 | CRJ900 | 1074 | 87 |
| EBB-MGQ | 2 | 2 | CRJ900 | 1447 | 112 |
| MGQ-EBB | 2 | 2 | CRJ900 | 1447 | 116 |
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
| BOM-EBB | 1 | 1 | A330-800 | 4890 | 356 |
| EBB-HRE | 1 | 1 | 737-800 | 2004 | 164 |
| HRE-LUN | 1 | 1 | 737-800 | 403 | 41 |
| LUN-EBB | 1 | 1 | 737-800 | 1765 | 140 |

## Rotations

A rotation is one airframe's day of flying, its legs chained in order: 17 this
month, 15 with every sector of the chain in the record. In the 2 below, the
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

A hop carrying a question mark is where the record contradicts itself — the
next leg is already under way while this aircraft should still be on the
ground — so the airport is shown and the sector is not claimed.

| rotation | aircraft | chain | legs | first off – last on (EBB) |
|---|---|---|---|---|
| 5X-EQU-20261202 | 5X-EQU CRJ9 | EBB–NBO–EBB–KGL–EBB–BJM–[EBB]–BJM–EBB | 7 | 02DEC26 08:09 – 22:06 |
| ET-APL-20261203 | ET-APL B738 | EBB–HRE–[EBB?]–JNB–[HRE?]–LUN–EBB | 4 | 03DEC26 15:53 – 04DEC 00:04 |

## Track coverage

4 of the 67 flights have a track that covers only part of
the flight: the export starts after take-off, stops in the cruise, or both.
They are still logged — the flight happened and its days are not in doubt.
The route comes from the flight record; the times come from the board's scheduled times (4 flights).

| flight | date | logged as | times from | what the track covers |
|---|---|---|---|---|
| UR110 | 2026-12-01 | EBB-LGW | board, scheduled | track stops 1102 km short |
| UR322 | 2026-12-01 | EBB-DAR | board, scheduled | track stops 721 km short |
| UR430 | 2026-12-02 | EBB-BOM | board, scheduled | track stops 2942 km short |
| UR712 | 2026-12-03 | EBB-JNB | board, scheduled | track stops 154 km short |
