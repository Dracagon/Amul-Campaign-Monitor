# Deployment And Operations

## Current Deployment Target

The project is currently prepared for Railway.

This is because Railway solves the immediate needs of the current architecture:

- serve the static dashboard
- run a small Node backend
- keep `GOOGLE_CALENDAR_API_KEY` private
- provide a simple environment-variable interface

## Files That Matter For Deployment

- [AmulAdsDashboard.html](/Users/polsa/Documents/Dashhhh/AmulAdsDashboard.html)
- [server.js](/Users/polsa/Documents/Dashhhh/server.js)
- [package.json](/Users/polsa/Documents/Dashhhh/package.json)
- [railway.json](/Users/polsa/Documents/Dashhhh/railway.json)
- [.env.example](/Users/polsa/Documents/Dashhhh/.env.example)
- [README.md](/Users/polsa/Documents/Dashhhh/context/README.md)
- [.gitattributes](/Users/polsa/Documents/Dashhhh/.gitattributes)

## Environment Variables

Required today:

- `GOOGLE_CALENDAR_API_KEY` — Google Calendar API key for festival overlay backend proxy

Optional / platform-provided:

- `PORT` — provided automatically by Railway; defaults to 3000 locally

## Windows Compatibility

The codebase is Windows-friendly:

- `server.js` uses only cross-platform Node.js APIs (`path.join`, `path.normalize`, `path.extname`, `__dirname`)
- `npm start` script has no Unix-only syntax
- Frontend is pure browser code with no OS dependencies
- `.gitattributes` was added (commit `3ef86d0`) to enforce LF line endings and prevent CRLF contamination from Windows developer checkouts
- Railway deployments always run on Linux (NIXPACKS builder) regardless of developer OS

## Runtime Responsibilities

### Frontend

- file upload
- workbook parsing
- all main metric calculations
- chart rendering
- local session persistence
- user-managed events and calendar settings

### Backend

- serve HTML and assets
- expose `/health`
- expose `/api/calendar-events`
- keep Google Calendar API key server-side

## Operational Expectations

### What happens on upload

- browser reads the Excel file
- browser parses the workbook
- browser computes the full dashboard model
- browser renders all tabs and charts

This means upload-time performance still depends on:

- workbook size
- client browser performance
- chart count

### What happens after upload

- festival data fetch may occur asynchronously
- Ad Activity chart rerenders after event data returns
- this previously caused a blank-screen bug due to destroyed-chart reuse
- that bug was fixed in pushed commit `595218c`

## Known Useful Endpoints

- `/`
  - dashboard
- `/health`
  - simple service health response
- `/api/calendar-events?calendarId=...&year=...`
  - backend calendar proxy

## Logging / Debugging Guidance

### If the dashboard blanks after upload

Likely areas to inspect:

- Chart.js lifecycle around `ChartCanvas(...)`
- async rerenders triggered by festival event fetch
- browser console for runtime errors

This exact class of issue already occurred once and was fixed by nulling the chart ref after destroy.

### If festival markers do not appear

Check:

- `GOOGLE_CALENDAR_API_KEY` is set in Railway
- `/api/calendar-events` returns data
- the selected month actually has event dates in the fetched calendars
- the user has not hidden the specific API events
- the festival toggle is enabled

### If expected events are missing

Check:

- whether the default Indian holidays calendar actually includes the event
- whether the event exists in an added public calendar
- whether the event was manually added in Benchmarks tab

Important:

- the product currently does not hardcode festivals
- therefore missing events are often a calendar-source issue, not a rendering bug

## Why The Google Key Was Moved Server-Side

The browser-based key model was acceptable only for a local prototype.

For hosted use it was rejected because:

- users could inspect it in DevTools
- it could be copied
- it was not truly secret

The backend proxy model is the correct hosted posture.

## What This Deployment Does Not Yet Solve

Railway hosting currently secures only the calendar fetch.

It does **not** yet centralize:

- uploaded workbooks
- parsed dataset storage
- shared reporting history
- user accounts

That means the current deployed app is still:

- centrally hosted
- but mostly browser-compute driven

This is an acceptable intermediate step, not the final platform architecture.

## Recommended Next Operational Step

After validating the hosted dashboard behavior:

1. add central file storage
2. add server-side workbook ingestion
3. persist normalized month data
4. serve precomputed JSON to the frontend

That will reduce client lag and make the hosted version much more robust.
