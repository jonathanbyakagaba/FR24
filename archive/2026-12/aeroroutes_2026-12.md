# Uganda Airlines — December 2026

Flight log in [AeroRoutes](https://www.aeroroutes.com/) notation, rebuilt from the
month's Flightradar24 track exports (`archive/2026-12/tracks/`, 774 files).

| field | value |
|---|---|
| operator | Uganda Airlines (UR / UGD) |
| period | 01DEC26 – 31DEC26 |
| flights | 691 |
| airborne | 1,201 h 26 min |
| distance flown | 762,374 km (complete tracks only) |
| track coverage | 625 of 691 flights end to end |
| city pairs | 44 directional / 24 undirected |
| rotations | 160 (4 with an untracked hop) |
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

**Addis Ababa – Bujumbura**  
*eff 26DEC26* 1 weekly B788  
ET811 ADD1156 – 1253BJM B788 6

**Addis Ababa – Dubai**  
*eff 11DEC26* 2 weekly B788  
ET612 ADD0003 – 0435DXB B788 57

**Addis Ababa – Juba**  
*eff 14DEC26* 1 weekly B788  
ET8998 ADD1205 – 1202JUB B788 1

**Addis Ababa – Kinshasa**  
*eff 04DEC26* 1 weekly B788  
ET841 ADD1028 – 1217FIH B788 5

**Addis Ababa – Nairobi**  
*eff 17DEC26* 1 weekly B788  
ET308 ADD2345 – 0218(+1)NBO B788 4

**Addis Ababa – Windhoek**  
*eff 12DEC26* 1 weekly B788  
ET835 ADD0916 – 1329WDH B788 6

**Bujumbura – Addis Ababa**  
*eff 26DEC26* 1 weekly B788  
ET810 BJM1545 – 1935ADD B788 6

**Bujumbura – Entebbe**  
*eff 01DEC26* 1 daily CRJ900  
UR361 BJM1713 – 1904EBB CRJ9 1234567

**Dar es Salaam – Entebbe**  
*eff 01DEC26* 1 daily CRJ900  
UR321 DAR1451 – 1617EBB CRJ9 136
UR323 DAR2323 – 0047(+1)EBB CRJ9 2457

**Dar es Salaam – Kilimanjaro**  
*eff 16DEC26* 1 weekly CRJ900  
UR321 DAR2124 – 2206JRO CRJ9 3

**Dubai – Addis Ababa**  
*eff 11DEC26* 2 weekly B788  
ET613 DXB0540 – 0850ADD B788 15

**Entebbe – Bujumbura**  
*eff 01DEC26* 1 daily CRJ900  
UR360 EBB1632 – 1616BJM CRJ9 1234567

**Entebbe – Dar es Salaam**  
*eff 01DEC26* 1 daily CRJ900  
UR320 EBB0556 – 0722DAR CRJ9 136
UR322 EBB2034 – 2200DAR CRJ9 2457

**Entebbe – Harare**  
*eff 03DEC26* 5 weekly 737-800  
UR722 EBB1553 – 1736HRE B738 234
UR724 EBB1039 – 1226HRE B738 16

**Entebbe – Johannesburg**  
*eff 01DEC26* 1 daily 737-800 / CRJ900  
UR710 EBB0830 – 1145JNB B738 1356
UR712 EBB2158 – 0046(+1)JNB B738 12457

**Entebbe – Juba**  
*eff 01DEC26* 1 daily CRJ900 / 737-800  
UR120 EBB0656 – 0643JUB CRJ9 345
UR122 EBB1415 – 1408JUB CRJ9 1234567

**Entebbe – Kigali**  
*eff 01DEC26* 1 daily CRJ900  
UR380 EBB0457 – 0428KGL CRJ9 2357
UR382 EBB0759 – 0731KGL CRJ9 1346

**Entebbe – Kilimanjaro**  
*eff 07DEC26* 1 weekly CRJ900  
UGD334X EBB0150 – 0251JRO CRJ9 1

**Entebbe – Lagos**  
*eff 01DEC26* 1 weekly 737-800  
UR900 EBB1253 – 1507LOS B738 2

**Entebbe – London Gatwick**  
*eff 01DEC26* 3 weekly A330-800  
UR110 EBB1030 – 1710LGW A338 257

**Entebbe – Lusaka**  
*eff 04DEC26* 4 weekly 737-800  
UR720 EBB2357 – 0124(+1)LUN B738 3567

**Entebbe – Mogadishu**  
*eff 01DEC26* 4 weekly CRJ900  
UR520 EBB0530 – 0800MGQ CRJ9 2467

**Entebbe – Mombasa**  
*eff 02DEC26* 3 weekly CRJ900  
UR342 EBB1000 – 1150MBA CRJ9 357

**Entebbe – Mumbai**  
*eff 02DEC26* 2 weekly A330-800  
UR430 EBB2025 – 0605(+1)BOM A338 36

**Entebbe – Nairobi**  
*eff 01DEC26* 1 daily CRJ900  
UR200 EBB0759 – 0846NBO CRJ9 1234567
UR202 EBB1244 – 1330NBO CRJ9 1247
UR204 EBB2216 – 2303NBO CRJ9 1234567

**Entebbe – Zanzibar**  
*eff 02DEC26* 3 weekly CRJ900  
UR334 EBB1205 – 1326ZNZ CRJ9 357

**Harare – Entebbe**  
*eff 05DEC26* 5 weekly 737-800  
UDG720 HRE0522 – 0857EBB B738 6
UR720 HRE1402 – 1734EBB B738 3467
UR725 HRE0405 – 0746EBB B738 27

**Harare – Lusaka**  
*eff 03DEC26* 4 weekly 737-800  
UR722 HRE1854 – 1934LUN B738 24
UR724 HRE1346 – 1429LUN B738 16

**Johannesburg – Entebbe**  
*eff 01DEC26* 5 weekly 737-800 / CRJ900 / A330-800  
5XNIL JNB0727 – 1159EBB A338 2
UR711 JNB1440 – 1921EBB B738 1356
UR713 JNB0219 – 0651EBB B738 1235

**Juba – Entebbe**  
*eff 01DEC26* 1 daily CRJ900 / 737-800  
UR121 JUB0903 – 1053EBB CRJ9 345
UR123 JUB1535 – 1722EBB CRJ9 1234567

**Kigali – Entebbe**  
*eff 01DEC26* 1 daily CRJ900  
UR381 KGL0530 – 0704EBB CRJ9 2357
UR383 KGL0900 – 1100EBB CRJ9 1346

**Kilimanjaro – Entebbe**  
*eff 02DEC26* 4 weekly CRJ900  
UGD334D JRO0825 – 0919EBB CRJ9 1
UR321 JRO2310 – 0008(+1)EBB CRJ9 3
UR334 JRO1617 – 1713EBB CRJ9 1357

**Kinshasa – Addis Ababa**  
*eff 04DEC26* 1 weekly B788  
ET840 FIH1325 – 1955ADD B788 5

**Lagos – Entebbe**  
*eff 01DEC26* 1 weekly 737-800  
UR901 LOS2223 – 0433(+1)EBB B738 2

**London Gatwick – Entebbe**  
*eff 01DEC26* 3 weekly A330-800  
UR111 LGW2159 – 0844(+1)EBB A338 257

**Lusaka – Entebbe**  
*eff 03DEC26* 3 weekly 737-800  
UR722 LUN2044 – 0004(+1)EBB B738 234

**Lusaka – Harare**  
*eff 05DEC26* 5 weekly 737-800  
UR720 LUN1133 – 1211HRE B738 3567
UR725 LUN0228 – 0308HRE B738 27

**Mogadishu – Entebbe**  
*eff 01DEC26* 4 weekly CRJ900  
UR521 MGQ0845 – 1115EBB CRJ9 2467

**Mombasa – Entebbe**  
*eff 02DEC26* 3 weekly CRJ900  
UR343 MBA0915 – 1029EBB CRJ9 357

**Mumbai – Entebbe**  
*eff 03DEC26* 2 weekly A330-800  
UR431 BOM0800 – 1240EBB A338 47

**Nairobi – Addis Ababa**  
*eff 18DEC26* 1 weekly B788  
ET309 NBO0315 – 0530ADD B788 5

**Nairobi – Entebbe**  
*eff 01DEC26* 1 daily CRJ900  
UR201 NBO1015 – 1130EBB CRJ9 1234567
UR203 NBO1442 – 1529EBB CRJ9 1247
UR205 NBO2330 – 0016EBB CRJ9 1234567

**Windhoek – Addis Ababa**  
*eff 12DEC26* 1 weekly B788  
ET834 WDH1430 – 2120ADD B788 6

**Zanzibar – Kilimanjaro**  
*eff 02DEC26* 3 weekly CRJ900  
UR334 ZNZ1429 – 1507JRO CRJ9 357

## Route summary

| route | flights | weekly | equipment | great-circle km | median air min |
|---|---|---|---|---|---|
| EBB-NBO | 77 | 7 | CRJ900 | 521 | 47 |
| NBO-EBB | 77 | 7 | CRJ900 | 521 | 46 |
| EBB-JUB | 34 | 7 | CRJ900 / 737-800 | 545 | 50 |
| JUB-EBB | 34 | 7 | CRJ900 / 737-800 | 545 | 46 |
| KGL-EBB | 31 | 7 | CRJ900 | 340 | 35 |
| EBB-BJM | 31 | 7 | CRJ900 | 511 | 44 |
| EBB-KGL | 30 | 7 | CRJ900 | 340 | 31 |
| BJM-EBB | 30 | 7 | CRJ900 | 511 | 50 |
| EBB-DAR | 29 | 7 | CRJ900 | 1074 | 86 |
| DAR-EBB | 28 | 7 | CRJ900 | 1074 | 87 |
| JNB-EBB | 23 | 5 | 737-800 / CRJ900 / A330-800 | 2946 | 223 |
| EBB-JNB | 22 | 7 | 737-800 / CRJ900 | 2946 | 239 |
| EBB-MGQ | 17 | 4 | CRJ900 | 1447 | 124 |
| MGQ-EBB | 17 | 4 | CRJ900 | 1447 | 117 |
| LUN-HRE | 17 | 5 | 737-800 | 403 | 40 |
| HRE-EBB | 17 | 5 | 737-800 | 2004 | 159 |
| JRO-EBB | 15 | 4 | CRJ900 | 643 | 56 |
| HRE-LUN | 15 | 4 | 737-800 | 403 | 44 |
| EBB-HRE | 14 | 5 | 737-800 | 2004 | 163 |
| EBB-LGW | 13 | 3 | A330-800 | 6457 | 520 |
| EBB-MBA | 13 | 3 | CRJ900 | 915 | 76 |
| MBA-EBB | 13 | 3 | CRJ900 | 915 | 74 |
| EBB-ZNZ | 13 | 3 | CRJ900 | 1025 | 83 |
| ZNZ-JRO | 13 | 3 | CRJ900 | 391 | 37 |
| LGW-EBB | 12 | 3 | A330-800 | 6457 | 474 |
| EBB-LUN | 11 | 4 | 737-800 | 1765 | 142 |
| LUN-EBB | 10 | 3 | 737-800 | 1765 | 140 |
| EBB-BOM | 9 | 2 | A330-800 | 4890 | 363 |
| BOM-EBB | 9 | 2 | A330-800 | 4890 | 363 |
| ADD-DXB | 2 | 2 | B788 | 2519 | 212 |
| DXB-ADD | 2 | 2 | B788 | 2519 | 252 |
| EBB-LOS | 1 | 1 | 737-800 | 3312 | 255 |
| LOS-EBB | 1 | 1 | 737-800 | 3312 | 250 |
| ADD-FIH | 1 | 1 | B788 | 2985 | 229 |
| FIH-ADD | 1 | 1 | B788 | 2985 | 270 |
| EBB-JRO | 1 | 1 | CRJ900 | 643 | 61 |
| ADD-WDH | 1 | 1 | B788 | 4199 | 313 |
| WDH-ADD | 1 | 1 | B788 | 4199 | 350 |
| ADD-JUB | 1 | 1 | B788 | 916 | 57 |
| DAR-JRO | 1 | 1 | CRJ900 | 450 | 42 |
| ADD-NBO | 1 | 1 | B788 | 1164 | 154 |
| NBO-ADD | 1 | 1 | B788 | 1164 | 135 |
| ADD-BJM | 1 | 1 | B788 | 1725 | 117 |
| BJM-ADD | 1 | 1 | B788 | 1725 | 170 |

## Rotations

A rotation is one airframe's day of flying, its legs chained in order: 160
this month, 156 with every sector of the chain in the record. In the 4 below,
the aircraft puts down at one airport and is next heard from at another, so it
must have flown a sector the movement board does not hold — 3 such hops. They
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
| ET-APL-20261209 | ET-APL B738 | EBB–HRE–[LUN]–EBB | 2 | 09DEC26 12:22 – 21:09 |
| 5X-KDP-20261216 | 5X-KDP CRJ9 | EBB–NBO–EBB–KGL–EBB–[KGL]–EBB–NBO–EBB | 7 | 16DEC26 08:07 – 17DEC 00:16 |

## Track coverage

66 of the 691 flights have a track that covers only part of
the flight: the export starts after take-off, stops in the cruise, or both.
They are still logged — the flight happened and its days are not in doubt.
The route comes from the flight record; the times come from the movement board's actual times (10 flights) and the board's scheduled times (54 flights) and the partial track itself (2 flights).

| flight | date | logged as | times from | what the track covers |
|---|---|---|---|---|
| UR110 | 2026-12-01 | EBB-LGW | board, scheduled | track stops 1102 km short |
| UR322 | 2026-12-01 | EBB-DAR | board, scheduled | track stops 721 km short |
| UR430 | 2026-12-02 | EBB-BOM | board, scheduled | track stops 2942 km short |
| UR712 | 2026-12-03 | EBB-JNB | board, scheduled | track stops 154 km short |
| ET841 | 2026-12-04 | ADD-FIH | board, actual | track picks the flight up 261 km out |
| ET840 | 2026-12-04 | FIH-ADD | board, scheduled | track stops 85 km short |
| UR710 | 2026-12-05 | EBB-JNB | board, scheduled | track stops 1763 km short |
| UR320 | 2026-12-05 | EBB-DAR | board, scheduled | track stops 817 km short |
| UR110 | 2026-12-06 | EBB-LGW | board, scheduled | track stops 5373 km short |
| UR710 | 2026-12-07 | EBB-JNB | board, scheduled | track stops 363 km short |
| UR520 | 2026-12-08 | EBB-MGQ | board, scheduled | track incomplete |
| UR110 | 2026-12-08 | EBB-LGW | board, scheduled | track stops 3121 km short |
| UR203 | 2026-12-08 | NBO-EBB | board, scheduled | track stops 136 km short |
| UR520 | 2026-12-10 | EBB-MGQ | board, scheduled | track stops 32 km short |
| UR383 | 2026-12-10 | KGL-EBB | board, actual | track incomplete |
| ET612 | 2026-12-11 | ADD-DXB | board, actual | track picks the flight up 35 km out |
| ET613 | 2026-12-11 | DXB-ADD | board, scheduled | track stops 36 km short |
| UR110 | 2026-12-11 | EBB-LGW | board, scheduled | track stops 334 km short |
| UR711 | 2026-12-11 | JNB-EBB | board, scheduled | track stops 2144 km short |
| UR521 | 2026-12-12 | MGQ-EBB | board, actual | track picks the flight up 109 km out |
| ET835 | 2026-12-12 | ADD-WDH | board, actual | track picks the flight up 287 km out |
| UR430 | 2026-12-12 | EBB-BOM | board, scheduled | track stops 833 km short |
| ET834 | 2026-12-12 | WDH-ADD | board, scheduled | track stops 1685 km short |
| UR361 | 2026-12-12 | BJM-EBB | board, scheduled | track stops 99 km short |
| UR521 | 2026-12-13 | MGQ-EBB | board, actual | track picks the flight up 110 km out |
| UR110 | 2026-12-13 | EBB-LGW | board, scheduled | track stops 500 km short |
| UR361 | 2026-12-14 | BJM-EBB | board, scheduled | track stops 26 km short |
| UR520 | 2026-12-15 | EBB-MGQ | board, scheduled | track stops 53 km short |
| UR712 | 2026-12-15 | EBB-JNB | board, scheduled | track stops 1676 km short |
| UR111 | 2026-12-15 | LGW-EBB | board, scheduled | track stops 5571 km short |
| UR323 | 2026-12-15 | DAR-EBB | board, scheduled | track stops 657 km short |
| UR720 | 2026-12-16 | HRE-EBB | the track | track stops 1174 km short |
| UR431 | 2026-12-17 | BOM-EBB | board, scheduled | track stops 1537 km short |
| UR520 | 2026-12-17 | EBB-MGQ | board, scheduled | track stops 203 km short |
| UR383 | 2026-12-17 | KGL-EBB | board, scheduled | track stops 52 km short |
| UR201 | 2026-12-17 | NBO-EBB | board, scheduled | track stops 219 km short |
| ET308 | 2026-12-17 | ADD-NBO | board, actual | track picks the flight up 199 km out |
| ET309 | 2026-12-18 | NBO-ADD | board, scheduled | track stops 69 km short |
| UR121 | 2026-12-18 | JUB-EBB | board, scheduled | track stops 68 km short |
| UR342 | 2026-12-18 | EBB-MBA | board, scheduled | track stops 484 km short |
| UR521 | 2026-12-19 | MGQ-EBB | board, scheduled | track stops 718 km short |
| UR431 | 2026-12-20 | BOM-EBB | the track | track has a 99 minute hole en route |
| UR520 | 2026-12-20 | EBB-MGQ | board, actual | track incomplete |
| UR521 | 2026-12-20 | MGQ-EBB | board, scheduled | track stops 436 km short |
| UR342 | 2026-12-20 | EBB-MBA | board, scheduled | track stops 648 km short |
| ET612 | 2026-12-20 | ADD-DXB | board, actual | track picks the flight up 263 km out |
| ET613 | 2026-12-21 | DXB-ADD | board, scheduled | track stops 186 km short |
| UR520 | 2026-12-22 | EBB-MGQ | board, scheduled | track stops 57 km short |
| UR521 | 2026-12-22 | MGQ-EBB | board, scheduled | track stops 183 km short |
| UR201 | 2026-12-22 | NBO-EBB | board, scheduled | track stops 100 km short |
| UR321 | 2026-12-23 | DAR-EBB | board, scheduled | track incomplete |
| UR431 | 2026-12-24 | BOM-EBB | board, scheduled | track stops 1822 km short |
| UR520 | 2026-12-24 | EBB-MGQ | board, scheduled | track stops 365 km short |
| UR383 | 2026-12-24 | KGL-EBB | board, scheduled | track incomplete |
| UR201 | 2026-12-24 | NBO-EBB | board, scheduled | track stops 33 km short |
| UR123 | 2026-12-24 | JUB-EBB | board, actual | track picks the flight up 97 km out |
| ET810 | 2026-12-26 | BJM-ADD | board, scheduled | track stops 86 km short |
| UR520 | 2026-12-27 | EBB-MGQ | board, scheduled | track stops 35 km short |
| UR521 | 2026-12-27 | MGQ-EBB | board, scheduled | track stops 61 km short |
| UR342 | 2026-12-27 | EBB-MBA | board, scheduled | track stops 38 km short |
| UR201 | 2026-12-27 | NBO-EBB | board, scheduled | track stops 101 km short |
| UR383 | 2026-12-28 | KGL-EBB | board, scheduled | track stops 62 km short |
| UR110 | 2026-12-29 | EBB-LGW | board, scheduled | track stops 6051 km short |
| UR334 | 2026-12-30 | EBB-ZNZ | board, scheduled | track stops 88 km short |
| UR431 | 2026-12-31 | BOM-EBB | board, scheduled | track stops 1079 km short |
| UR520 | 2026-12-31 | EBB-MGQ | board, scheduled | track incomplete |
