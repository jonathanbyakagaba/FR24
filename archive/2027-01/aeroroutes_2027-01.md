# Uganda Airlines — January 2027

Flight log in [AeroRoutes](https://www.aeroroutes.com/) notation, rebuilt from the
month's Flightradar24 track exports (`archive/2027-01/tracks/`, 28 files).

| field | value |
|---|---|
| operator | Uganda Airlines (UR / UGD) |
| period | 01JAN27 – 02JAN27 (part month, 2 days) |
| flights | 25 |
| airborne | 57 h 33 min |
| distance flown | 34,718 km (complete tracks only) |
| track coverage | 20 of 25 flights end to end |
| city pairs | 22 directional / 14 undirected |
| rotations | 10 |
| airframes | 5X-EQU, 5X-KDP, 5X-KOB, 5X-NIL, ET-AOU, ET-APL |
| types | A338, B738, B788, CRJ9 |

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

**Addis Ababa – Dubai**  
*eff 01JAN27* 1 weekly B788  
ET600 ADD2205 – 0226(+1)DXB B788 5

**Dubai – Addis Ababa**  
*eff 02JAN27* 1 weekly B788  
ET601 DXB0753 – 1103ADD B788 6

**Entebbe – Johannesburg**  
*eff 01JAN27* 1 weekly 737-800  
UR710 EBB0830 – 1145JNB B738 5

**Entebbe – Juba**  
*eff 01JAN27* 1 weekly CRJ900  
UR122 EBB1513 – 1502JUB CRJ9 5

**Entebbe – Kigali**  
*eff 02JAN27* 1 weekly CRJ900  
UR382 EBB0827 – 0802KGL CRJ9 6

**Entebbe – London Gatwick**  
*eff 01JAN27* 1 weekly A330-800  
UR110 EBB1205 – 1734LGW A338 5

**Entebbe – Lusaka**  
*eff 01JAN27* 1 weekly 737-800  
UR720 EBB2224 – 2340LUN B738 5

**Entebbe – Mogadishu**  
*eff 02JAN27* 1 weekly CRJ900  
UR520 EBB0504 – 0705MGQ CRJ9 6

**Entebbe – Mombasa**  
*eff 01JAN27* 1 weekly CRJ900  
UR342 EBB0848 – 1004MBA CRJ9 5

**Entebbe – Nairobi**  
*eff 01JAN27* 2 weekly CRJ900  
UR200 EBB0812 – 0900NBO CRJ9 6
UR204 EBB2154 – 2238NBO CRJ9 5

**Entebbe – Zanzibar**  
*eff 01JAN27* 1 weekly CRJ900  
UR334 EBB1215 – 1341ZNZ CRJ9 5

**Harare – Entebbe**  
*eff 02JAN27* 1 weekly 737-800  
UR720 HRE0241 – 0618EBB B738 6

**Johannesburg – Entebbe**  
*eff 01JAN27* 1 weekly 737-800  
UR711 JNB1544 – 2042EBB B738 5
UR713 JNB0434 – 0928EBB B738 5

**Juba – Entebbe**  
*eff 01JAN27* 1 weekly CRJ900  
UR123 JUB1606 – 1753EBB CRJ9 5

**Kigali – Entebbe**  
*eff 02JAN27* 1 weekly CRJ900  
UR383 KGL0900 – 1100EBB CRJ9 6

**Kilimanjaro – Entebbe**  
*eff 01JAN27* 1 weekly CRJ900  
UR334 JRO1625 – 1724EBB CRJ9 5

**London Gatwick – Entebbe**  
*eff 01JAN27* 1 weekly A330-800  
UR111 LGW2048 – 0721(+1)EBB A338 5

**Lusaka – Harare**  
*eff 02JAN27* 1 weekly 737-800  
UR720 LUN0038 – 0117HRE B738 6

**Mogadishu – Entebbe**  
*eff 02JAN27* 1 weekly CRJ900  
UR521 MGQ0832 – 1023EBB CRJ9 6

**Mombasa – Entebbe**  
*eff 01JAN27* 1 weekly CRJ900  
UR343 MBA1235 – 1425EBB CRJ9 5

**Nairobi – Entebbe**  
*eff 01JAN27* 2 weekly CRJ900  
UR201 NBO1012 – 1059EBB CRJ9 6
UR205 NBO2340 – 0027(+1)EBB CRJ9 5

**Zanzibar – Kilimanjaro**  
*eff 01JAN27* 1 weekly CRJ900  
UR334 ZNZ1445 – 1525JRO CRJ9 5

## Route summary

| route | flights | weekly | equipment | great-circle km | median air min |
|---|---|---|---|---|---|
| JNB-EBB | 2 | 1 | 737-800 | 2946 | 236 |
| EBB-NBO | 2 | 2 | CRJ900 | 521 | 46 |
| NBO-EBB | 2 | 2 | CRJ900 | 521 | 46 |
| EBB-JNB | 1 | 1 | 737-800 | 2946 | 255 |
| EBB-MBA | 1 | 1 | CRJ900 | 915 | 75 |
| EBB-LGW | 1 | 1 | A330-800 | 6457 | 510 |
| EBB-ZNZ | 1 | 1 | CRJ900 | 1025 | 86 |
| MBA-EBB | 1 | 1 | CRJ900 | 915 | 110 |
| ZNZ-JRO | 1 | 1 | CRJ900 | 391 | 40 |
| EBB-JUB | 1 | 1 | CRJ900 | 545 | 49 |
| JRO-EBB | 1 | 1 | CRJ900 | 643 | 58 |
| JUB-EBB | 1 | 1 | CRJ900 | 545 | 46 |
| ADD-DXB | 1 | 1 | B788 | 2519 | 202 |
| EBB-LUN | 1 | 1 | 737-800 | 1765 | 137 |
| LGW-EBB | 1 | 1 | A330-800 | 6457 | 453 |
| LUN-HRE | 1 | 1 | 737-800 | 403 | 39 |
| HRE-EBB | 1 | 1 | 737-800 | 2004 | 157 |
| EBB-MGQ | 1 | 1 | CRJ900 | 1447 | 120 |
| DXB-ADD | 1 | 1 | B788 | 2519 | 251 |
| EBB-KGL | 1 | 1 | CRJ900 | 340 | 35 |
| MGQ-EBB | 1 | 1 | CRJ900 | 1447 | 111 |
| KGL-EBB | 1 | 1 | CRJ900 | 340 | 60 |

## Track coverage

5 of the 25 flights have a track that covers only part of
the flight: the export starts after take-off, stops in the cruise, or both.
They are still logged — the flight happened and its days are not in doubt.
The route comes from the flight record; the times come from the movement board's actual times (2 flights) and the board's scheduled times (3 flights).

| flight | date | logged as | times from | what the track covers |
|---|---|---|---|---|
| UR710 | 2027-01-01 | EBB-JNB | board, scheduled | track stops 2458 km short |
| UR343 | 2027-01-01 | MBA-EBB | board, scheduled | track stops 673 km short |
| ET600 | 2027-01-01 | ADD-DXB | board, actual | track picks the flight up 307 km out |
| ET601 | 2027-01-02 | DXB-ADD | board, actual | track incomplete |
| UR383 | 2027-01-02 | KGL-EBB | board, scheduled | track stops 47 km short |
