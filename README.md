# RoadAI — transfer operations platform with AI voucher extraction

An airport↔hotel transfer dispatch system: drivers run trips from a mobile app (photo of a paper voucher → AI-extracted passenger info → route → delivery record), operators manage the fleet from a web dashboard, and company vehicles are tracked around the clock.

> **Source code is private (commercial product).** This page describes the system, my role and verified results. It contains no code, client names, or real data.

## Problem → solution

Transfer companies on the Turkish coast move passengers between airports and hotels. Day to day, three things hurt:

- **Paper vouchers.** Passenger name, hotel and phone arrive as printed or handwritten vouchers; drivers retype them on the road.
- **No delivery proof.** "Delivered" is a phone call, not a record.
- **Untracked vehicles.** The company can't tell whether a vehicle was used outside working hours.

RoadAI answers each of these:

- The driver photographs the voucher; a vision model pre-fills the trip form, and the driver reviews and corrects it.
- Each trip follows a server-enforced lifecycle. Closing a stop stores the driver's GPS fix and its distance from the destination as a **control record**; a suspicious distance raises an incident but is never blocked.
- The vehicle phone reports its position continuously, and any tampering (GPS off, permission revoked, reboot, restart gap) becomes a visible incident.

## Architecture

```mermaid
flowchart LR
  subgraph Phone["Driver app (Flutter, Android)"]
    UI["Trip UI<br/>photo → review → deliver"]
    SVC["Background tracking service<br/>foreground service + watchdog<br/>+ persistent offline queue"]
  end
  subgraph Server["Backend (FastAPI)"]
    API["REST API<br/>JWT + rotating refresh tokens<br/>RBAC, per-company isolation"]
    OCR["Extraction module"]
    GEO["Geocode + route module"]
    WS["WebSocket hub<br/>(operators only)"]
  end
  DB[("PostgreSQL<br/>PostGIS image")]
  OP["Operator dashboard<br/>React 19 + TypeScript"]
  CL["Claude vision<br/>structured output"]
  EXT["Nominatim / OSRM"]

  UI -- "voucher image" --> API --> OCR --> CL
  UI -- "create / start / deliver" --> API --> GEO --> EXT
  SVC -- "pings, heartbeats, incidents" --> API
  API <--> DB
  API --> WS -. "live updates" .-> OP
  OP -- "trips, cancel (REST, httpOnly cookie auth)" --> API
```

Notes on what is and isn't wired up today:

- The WebSocket pipeline (ping → geofence check → broadcast to the company's operators) is implemented and tested on the backend. The **live map in the dashboard is not built yet**; the dashboard currently has login, layout and a read-only trips table.
- The database runs on a PostGIS image, but the current geofence math is plain haversine on lat/lng columns. PostGIS-native queries are a possible later optimisation, not something I use today.

## AI pipeline: voucher photo → trip

1. **Capture.** The driver takes a photo or picks an image/PDF (JPEG, PNG, WebP, GIF, PDF; 10 MB cap, checked while streaming so an oversized upload is cut off early).
2. **Extraction.** The backend sends the file to a small Claude vision model (Haiku 4.5) using the SDK's structured-output helper, so the response is a validated object rather than free text.
3. **Schema.** Exactly three nullable fields: `passenger_name`, `hotel_name`, `passenger_phone`.
4. **Prompt discipline.** The system prompt says to extract only text that is explicitly visible, never infer or autocomplete (for example a chain's full hotel name from a partial one), return `null` when a field is absent, and ignore everything else on the page (flights, dates, prices, references).
5. **Human review.** Nothing is saved at this point. A review screen shows the three values, marks which ones the AI found and which it left empty, and lets the driver edit before confirming. The endpoint never creates a trip itself.
6. **Geocoding and routing.** On trip creation, the server geocodes the hotel name and requests a driving route from the airport. Both are best-effort: if either fails, the trip is still created, just without map data.

**Failure handling that exists:**

- Unsupported type, empty or oversized file → 400.
- Provider overload → 503, timeout → 504, any other API error → 502 with a generic message.
- Missing key → 503.
- Rate limit of 5 requests/minute per IP, which also caps cost.
- The driver can always fall back to manual entry.

**Accuracy: not measured.** There is no labelled evaluation set. I have only verified the pipeline on synthetic vouchers I generated (a printed-style voucher with a flight number that had to be ignored): all three fields came out right, and the distractor was ignored. One observation from that run: the model returned a Turkish dotless "ı" where the voucher had an ASCII "i", a small deviation from the "exactly as written" rule, which the review screen is there to catch. Handwriting accuracy is untested. A proper evaluation set is the next thing I would build.

## Engineering challenges

### 1. A phone that "tracked" all night and recorded almost nothing

**Symptom.** On the first real-device test (a Redmi phone on HyperOS, China ROM, Android 16; debug build; overnight), the app stayed alive for 5.5 hours and stored only **8 location pings**.

**Investigation.** I exported the phone's own evidence (battery statistics, GNSS/location logs, process-exit records, logcat) and compared it with the database. The raw export stays private; the figures below come from my verified test note:

- The app was never killed and the CPU never suspended; the service's wake lock was held the whole night.
- The heartbeat code tried about every 83 s: **160 attempts, 154 got no fix within 20 s**. The 6 that succeeded were exactly the 6 stored pings.
- The OS-level GNSS power optimisation had switched the satellite receiver off at 03:19 and left it off until the process restarted at 09:13 — **5 h 55 min "requested", 62 s actually running** — while the app's location request stayed registered, so battery stats still counted GPS as on.
- My code skipped a heartbeat silently whenever no fresh fix arrived.

The same night exposed two more bugs: capture waited for a *successful* server call before starting (so a restart with no connectivity captured nothing), and a black-holed server blocked a tick for ~63 s because no HTTP timeout existed.

**Fix.**

- A heartbeat is now always sent. Position comes from a fresh fix, else the platform's last known position, else the app's own last fix; each ping carries the **age of its position**, its accuracy and its source.
- Pings now have two timestamps: when the app produced them (liveness) and when the position was fixed (used for geofences, delivery checks and trip tagging).
- Capture starts immediately from the remembered vehicle; the server check runs in the background.
- Every ping goes into a persistent queue before it is sent. HTTP calls are bounded (10 s connect, 20 s request).
- A new `device_rebooted` incident makes reboot gaps visible. An accuracy filter stops indoor jitter from counting as movement.

**Verification.** Emulator runs against a real backend and DB: black-holed server, watchdog restart, app update with queued items, reboot with and without connectivity, and 63 minutes of forced deep Doze (13 heartbeats, each 5:00 apart to within 0.13 s). **The real-phone re-test of these fixes (including HyperOS-specific behaviour, which an emulator can't reproduce) is still pending.**

### 2. Background GPS that survives being killed

Swiping an app away, rebooting, or an OEM cleaner killing the process each need a different answer. What I built and tested on an Android 14 emulator:

- A location foreground service that keeps running after the app is swiped away.
- Restart after reboot without opening the app (this needs the "all the time" location permission; I verified by experiment that "while in use" is not enough on Android 14).
- A native, chained, inexact-alarm watchdog that restarts a hard-killed service. Measured on the emulator: back within roughly 9 minutes, and only on phones exempt from battery optimisation.
- Documented limit: a user or OEM "force stop" cancels all of the app's alarms. Android cannot recover from a user force-stop; server-side gap detection is planned.

### 3. Trips that can't be rewritten after the fact

A code review of my early API (done with an AI reviewer, findings tracked by me) flagged a free-form status endpoint that allowed "completed → pending". I replaced it with explicit action endpoints and a state machine enforced twice: in the API (409 with a stable error code) and in the database (CHECK constraints plus triggers making closed records write-once). I re-ran the reversal sequences against both layers, including raw SQL.

## Testing & quality

I re-ran every suite on 2026-10-11 against a local Postgres:

| Suite | Result |
|---|---|
| Backend integration checks (16 scripts, run against a real Postgres) | **469 checks, all passing** |
| Flutter driver app (`flutter test`) | **145 tests, all passing**; `flutter analyze` clean |
| Operator dashboard (Vitest) | **32 tests, all passing**; lint clean |

What the suites cover:

- **Backend:** auth and refresh-token rotation (including reuse detection and a concurrency grace window, with real threaded races), company isolation, the trip state machine (every legal and illegal transition, raw-SQL reversal attempts, a concurrent double-deliver), delivery-distance boundaries (299/300/301 m), ping validation, tracking incidents, work sessions, WebSocket auth, and rate-limit boundaries. External AI/geocoding calls are mocked in these scripts.
- **Driver app:** the tracking engine (heartbeat fallback, offline start, backoff, accuracy filter, reboot detection), token refresh across concurrent requests, and the trip and review screens.
- **Dashboard:** auth client (single-flight refresh), route guard, trips table.

The backend checks are plain scripts, not pytest; I have not set up CI. Beyond automated tests I ran full flows on an Android emulator against the real backend (login → trip → delivery → DB row verified by hand) and one overnight test on a real phone, which is where the biggest bug above came from.

## Privacy & security

**Implemented today**

- **Authentication.** 60-minute access tokens plus opaque refresh tokens stored only as hashes, rotated on every use, with theft detection (a replayed token revokes the whole family). The dashboard keeps its refresh token in an httpOnly, SameSite=Strict cookie with a CSRF header and keeps the access token in memory only.
- **Authorisation.** Roles (admin / operator / driver); account creation is admin-only; drivers see only their own trips; every query is company-scoped; cross-company access returns 404 rather than 403 to avoid ID enumeration. Deactivating a user takes effect on the next request and closes their sockets.
- **Location data access.** Positions are broadcast only to authenticated operators/admins of the same company, re-checked against the database every 30 s. There is currently no REST endpoint that returns location history.
- **Driver transparency.** Before any permission prompt the app shows a full-screen disclosure (what, when, why, who sees it); tracking shows a persistent notification, and tamper events are recorded as incidents drivers can't delete.
- **Abuse limits and hygiene.** Rate limits on login, refresh, register and the AI endpoint; a bounded upload reader; tokens redacted from server logs; server-side API keys only.
- **Data sent to the AI provider.** The voucher image/PDF the driver chooses to upload. The prompt asks for three fields only and the file is not written to disk by the backend; the extracted values go back to the driver for review.

**Before the pilot:** KVKK documentation and consent records, a data-retention policy, production hosting and a security hardening pass are planned.

## My role

I owned the product definition, architecture, specifications, code review, security review and on-device testing. **Most implementation code was written by AI coding agents (Claude Code) from my written specs and under my review.** My contribution is the decisions: tracking policy, state machine, auth design, review findings, test plans and the real-device investigation; and the verification I ran myself, such as the tests above and the phone-evidence analysis.

## Status & limitations

- **MVP built over about three weeks** (first commit 2026-09-15; 96 commits and 26 merge requests through 2026-10-06 in the private repo; roughly 12k lines of application code, tests excluded).
- A pilot with a transfer company in Turkey is **in preparation**. There are **no production users**.
- Not yet built: live map, gap detection (`signal_lost`), geofence-zone management UI, admin panel, operator correction workflow.
- Not yet verified: the post-fix real-phone re-test, battery cost on a release build, handwriting accuracy, behaviour on the drivers' real phone model.

## Tech stack

- **Backend:** Python, FastAPI, SQLAlchemy, Alembic, PostgreSQL (PostGIS image), JWT, WebSocket, slowapi rate limiting, httpx
- **AI:** Anthropic Claude (Haiku 4.5, vision + structured output)
- **Maps:** OpenStreetMap Nominatim (geocoding), OSRM (routing), `flutter_map` with OpenStreetMap tiles
- **Driver app:** Flutter / Dart, Android foreground service, geolocator, secure token storage, Turkish-first i18n
- **Operator dashboard:** React 19, TypeScript (strict), Vite, TanStack Query, Tailwind v4 + shadcn/ui, react-i18next, Vitest
- **Infra / tooling:** Docker Compose, GitLab (branch-per-task, merge-request review), Claude Code
