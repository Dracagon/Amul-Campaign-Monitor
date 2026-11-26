# System Architecture

## Current Architectural Shape

The project is now a hybrid of two layers:

1. Frontend application
   - [AmulAdsDashboard.html](/Users/polsa/Documents/Dashhhh/AmulAdsDashboard.html)
   - title: **Amul Campaign Monitor** (renamed from "Amul Ads Intelligence Dashboard" in commit `f8ec4e7`)
   - still the main application
   - single-file React-in-Babel browser app (~9,070 lines)
   - parses Excel uploads, computes metrics, renders charts/popups/tables

2. Thin deployment server
   - [server.js](/Users/polsa/Documents/Dashhhh/server.js)
   - added to make the project Railway-ready
   - serves the HTML and assets
   - exposes `/health`
   - exposes `/api/calendar-events`
   - keeps `GOOGLE_CALENDAR_API_KEY` on the server

This is not yet a fully normalized backend architecture. It is a pragmatic bridge from:

- static prototype
to
- secure hosted app

## Core Frontend Stack

- HTML + CSS + JS in one file
- React via browser globals
- Babel transpilation in browser
- Chart.js for charts
- SheetJS for Excel parsing
- localStorage for browser-side persistence

This frontend remains monolithic by file, but internally it is organized into a number of functional sections.

## Major Frontend Responsibilities

### 1. File ingestion

Main flows:

- `readWorkbook(...)`
- `processDatasets(...)`
- `restoreFromStorage(...)`
- `saveFilesToStorage(...)`

Behavior:

- accept up to 3 Excel files
- read `Raw Data Report` sheet only
- validate required columns
- detect reporting month from `Reporting starts` / `Reporting ends`, fallback to filename
- convert rows into normalized campaign objects

### 2. Campaign parsing

Key function:

- `parseCampaign(name, metaPlatform)` at [AmulAdsDashboard.html](/Users/polsa/Documents/Dashhhh/AmulAdsDashboard.html:3329)

It determines:

- platform
- type / campaign theme
- format
- parsed date
- platform fallback behavior

This parser is one of the highest-leverage parts of the system because many downstream dashboards depend on these classifications.

### 3. Global dashboard aggregation

Key function:

- `buildDashboardData(rawDatasets, benchmarks, activeDateFilter = dateFilter)` at [AmulAdsDashboard.html](/Users/polsa/Documents/Dashhhh/AmulAdsDashboard.html:5382)

This is the main aggregation engine. It takes parsed dataset objects and produces the monthly data model consumed by tabs and popups.

It is responsible for:

- overview card data
- platforms data
- pages data
- formats data
- campaigns data
- drill-down data
- inactive ads data
- activity chart data
- popup payloads
- side-panel lookup items

### 4. Rendering layers

High-value render components:

- `ChartCanvas(...)` at [AmulAdsDashboard.html](/Users/polsa/Documents/Dashhhh/AmulAdsDashboard.html:5661)
- `OverviewTab(...)` at [AmulAdsDashboard.html](/Users/polsa/Documents/Dashhhh/AmulAdsDashboard.html:5884)
- `BenchmarksTab(...)` at [AmulAdsDashboard.html](/Users/polsa/Documents/Dashhhh/AmulAdsDashboard.html:7365)
- `DateModal(...)` at [AmulAdsDashboard.html](/Users/polsa/Documents/Dashhhh/AmulAdsDashboard.html:8129)
- `SidePanel(...)` at [AmulAdsDashboard.html](/Users/polsa/Documents/Dashhhh/AmulAdsDashboard.html:8439)

### 5. Application orchestration

Main React state container:

- `App()` near the bottom of the file

It coordinates:

- uploaded datasets
- selected month
- active tab
- popups
- side panel
- date filter
- benchmark state
- calendar event state
- restored-session state

## Calendar/Festival Architecture

### Frontend contract

The frontend no longer expects a browser-held Google API key.

Instead it calls:

- `fetchCalendarEventsFromBackend(calendarIds, years)` at [AmulAdsDashboard.html](/Users/polsa/Documents/Dashhhh/AmulAdsDashboard.html:3643)

which requests:

- `/api/calendar-events?calendarId=...&year=...`

### Backend contract

The server endpoint:

- receives `calendarId`
- receives `year`
- uses `GOOGLE_CALENDAR_API_KEY`
- calls Google Calendar API
- returns normalized event objects

Key constants:

- `DEFAULT_INDIAN_HOLIDAY_CALENDAR_ID` at [AmulAdsDashboard.html](/Users/polsa/Documents/Dashhhh/AmulAdsDashboard.html:3029)
- `CALENDAR_EVENTS_API_ENDPOINT` at [AmulAdsDashboard.html](/Users/polsa/Documents/Dashhhh/AmulAdsDashboard.html:3030)

### Caching

Frontend still keeps a lightweight local cache keyed by:

- `gcal_cache_{calendarId}_{year}`

This is browser-side convenience caching, not authoritative server caching.

Server-side caching currently exists only in process memory in [server.js](/Users/polsa/Documents/Dashhhh/server.js). That is acceptable for a thin first pass but not durable across cold starts or multi-instance scaling.

## Date Filter Architecture

Global date filter state:

- browser inputs are kept in App state
- normalized values are propagated into the global `dateFilter`
- `buildDashboardData(...)` receives the normalized filter

Business rule:

- ads with `c.date = null` are always included

This was intentional so unknown dates do not silently disappear from reporting.

## Ad Activity Architecture

Ad Activity is special.

Unlike most tabs, it does not strictly rely on upload-month buckets.

It instead uses rerouted posting-date logic for the trend analysis:

- rows are associated with dates parsed from campaign names
- months can be overlaid together
- clicking a point opens `DateModal`

The date popup now includes:

- page charts
- collapsible ad lists

Festival overlays are layered on top of this chart through a Chart.js custom plugin.

## Side Panel Architecture

The right-side panel is a shared detailed-ad surface.

Key behaviors:

- opens from drill-downs and popup rows
- preserves parent popup scroll position
- shows detailed metrics
- shows video metrics if applicable
- shows viewership drop-off if sharp drops are detected
- now no longer shows ad-level MoM, because that was judged low-value

## Deployment Architecture

### Files added for hosted mode

- [package.json](/Users/polsa/Documents/Dashhhh/package.json)
- [server.js](/Users/polsa/Documents/Dashhhh/server.js)
- [railway.json](/Users/polsa/Documents/Dashhhh/railway.json)
- [.env.example](/Users/polsa/Documents/Dashhhh/.env.example)
- [README.md](/Users/polsa/Documents/Dashhhh/context/README.md)
- [.gitattributes](/Users/polsa/Documents/Dashhhh/.gitattributes) — enforces LF line endings across all text files; added for Windows developer compatibility

### Railway model

The intended hosted shape is:

- Railway web service
- Node server from `server.js`
- static dashboard served from same service
- server-side Google Calendar API usage

This is not yet the final “central file storage” architecture, but it is the current deployable stepping stone.

## Key Architectural Tensions

### 1. Single-file frontend vs maintainability

Pros:

- easy to ship
- easy to reason about at small scale
- portable

Cons:

- difficult to refactor safely
- hard to test in isolation
- too much domain logic is packed into one file

### 2. Browser analytics vs shared backend future

The system still computes most business logic client-side, but product requirements are trending toward:

- shared storage
- secure secrets
- shared events
- persistent processed data

This means the architecture is midway through a transition.

### 3. Prototype speed vs production rigor

The dashboard has advanced business logic, but limited hardening around:

- tests
- structured modules
- server persistence
- environment-aware error reporting

That does not make it unusable. It means future work should focus more on resilience than on adding entirely new analytics surfaces.
