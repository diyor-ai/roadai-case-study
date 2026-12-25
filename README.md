# RoadAI — transfer operations platform with AI voucher extraction

An airport↔hotel transfer dispatch system. Drivers run trips from a mobile app: photo of a paper voucher → AI-extracted passenger details → route → delivery record. Operators follow the fleet on a web dashboard.

> **Source code is private.** This page describes the system, my role and verified results. It contains no code, client names or real data. The screenshots show a made-up company; the interface is in Turkish.

## Screenshots

| Driver app (Android) | Operator dashboard (web) |
|:---:|:---:|
| <img src="docs/screens/app-todays-trips.jpg" width="220" alt="Driver home screen with tracking status and open trips"><br>Tracking status, work session and open trips | <img src="docs/screens/dashboard-live-map.jpg" width="520" alt="Live map with four vehicles and an open popup"><br>Live map: last signal, position age and active trip |
| <img src="docs/screens/app-voucher-review.jpg" width="220" alt="Review screen with three fields filled from a voucher"><br>Voucher read by AI; the driver checks it before saving | <img src="docs/screens/dashboard-trips-today.jpg" width="520" alt="Trips list with a summary of today's counts"><br>Today's counts and the trips list |
| <img src="docs/screens/app-two-stop-trip.jpg" width="220" alt="Trip with two passengers, one already delivered"><br>A two-stop trip, first passenger delivered | <img src="docs/screens/dashboard-trip-detail.jpg" width="520" alt="Trip detail with timeline and planned route"><br>Trip detail: timeline, delivery record, planned route |
| <img src="docs/screens/app-trip-delivered.jpg" width="220" alt="Completed trip with distance to destination"><br>Delivered, with the distance to the destination | Demo video: see below. |

### Demo video
[![RoadAI demo: voucher photo to live map](docs/demo/roadai-demo-preview.gif)](docs/demo/roadai-demo-2026-12.mp4)

2.5 minutes, Turkish captions, made-up data. Click the preview to open the full video (MP4, about 1.8 MB).

Map data © OpenStreetMap contributors.

## Problem

Transfer companies on the Turkish coast move passengers between airports and hotels. Three things hurt every day:

- **Paper vouchers.** Drivers retype the passenger name, hotel and phone on the road.
- **No delivery proof.** "Delivered" is a phone call, not a record.
- **Untracked vehicles.** The company cannot tell where a vehicle was outside working hours.

## What was built

- **Driver app** (Flutter, Android): voucher photo, trips, navigation, delivery and no-show, background tracking with an offline queue.
- **Operator dashboard** (React 19, Vite): live map (Leaflet), trips, vehicles and drivers. Live updates come over a WebSocket opened with a one-time ticket.
- **Backend** (FastAPI, SQLAlchemy, Alembic) on PostgreSQL, using the PostGIS image.

```mermaid
flowchart LR
  APP["Driver app"] -- "trips, vouchers, positions" --> API["FastAPI backend"]
  API <--> DB[("PostgreSQL")]
  API -- "voucher image" --> AI["Claude Haiku 4.5"]
  API --> MAPS["Geocoding and routing"]
  API -. "WebSocket" .-> OP["Operator dashboard"]
```

Decisions that matter:

- **AI suggests, the driver decides.** The model returns three fields or `null`. It is told never to guess, and no trip is created until the driver confirms.
- **Closed trips stay closed.** The API allows only legal trip steps, and database triggers block changes to closed records.
- **Location never blocks a delivery.** The server stores the distance to the destination. A suspicious distance is flagged for the operator.
- **Companies are isolated.** Another company's records answer "not found".
- **White-label.** Brand comes from config files, with one codebase.

## The hard part: GPS that survives the night

The first overnight test on a real Xiaomi/Redmi phone (HyperOS, Android 16) looked fine: the app stayed alive. But it had recorded almost nothing.

The phone's own logs showed why. The power manager had switched GPS off for about 6 hours while the phone lay still. My app asked for a position, got none, and skipped its heartbeat silently.

<img src="docs/screens/app-battery-warning.jpg" width="220" align="right" alt="Red warning in the app that battery optimization can stop tracking">

The fix:

- A heartbeat no longer needs a fresh GPS fix. It can carry the last known position, **with its age**.
- Every ping goes into a queue on the phone before it is sent.
- Tracking starts at once, even when the server is unreachable.

The app also warns the driver when battery optimization can stop tracking (right).

Results on the real phone, over two test nights and the days around them:

| Check | Result |
|---|---|
| Heartbeat | about every 5 minutes; longest gap 5 min 41 s on the second night |
| After an OS kill | back in 5 s |
| After a reboot | back in about 95 s, without opening the app |
| Server unreachable | 85 offline pings delivered later with their original times |

One limit remains: if someone force-stops the app, Android will not restart it. The server needs to notice the silence, and that alert is not built yet.

## How it was built

I built RoadAI alone between 15 September and 25 December 2026, about 14 weeks, by directing AI coding agents (Claude Code). The agents wrote most of the code. I wrote the specs and acceptance checks, made the design decisions, ran the phone tests, and verified every change against evidence: test output, database rows, phone logs.

## Numbers

| What | Result |
|---|---|
| Backend checks (22 scripts, real PostgreSQL) | 679 passing |
| Driver app tests | 190 passing |
| Dashboard tests | 76 passing |
| **Total** | **945** |

Voucher reading with Claude Haiku 4.5, on 40 synthetic vouchers (case and accents ignored):

| Passenger name | Hotel | Phone | Median time |
|---|---|---|---|
| 39/40 | 40/40 | 40/40 | 2.3 s |

I made these vouchers myself, so treat the result as an upper bound. Real vouchers are not tested yet.

## Status and what's next

RoadAI is demo-ready, not pilot-ready. It has not run in a real fleet yet, and I am looking for the first transfer company to pilot it.

Before a pilot it needs:

- a real-phone test of the latest tracking changes
- an alert when a phone stops reporting
- the paperwork for KVKK, the Turkish data protection law
- a release signing key
- production hosting

## Lessons

- **Talk to more customers before building.** Code was the fast part.
- **Test on the target phone from week one.** The emulator never showed the GPS problem.

## Contact

Demo on request: [github.com/diyor-ai](https://github.com/diyor-ai)
<!-- contact: add email -->
