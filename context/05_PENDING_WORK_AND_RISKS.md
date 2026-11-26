# Pending Work And Risks

## Immediate Pending Work

### 1. Push the .gitattributes commit

Status:

- committed locally as `3ef86d0`
- not yet pushed — blocked by a transient network error at time of writing

What it does:

- enforces LF line endings for all text files in the repo
- prevents CRLF contamination if Windows developers clone and commit

Action:

- run `git push` when network is available; no code changes needed

### 2. Validate hosted calendar behavior end-to-end

Specific checks:

- `/api/calendar-events` returns events on Railway
- Ad Activity tooltips show fetched names
- added public calendars merge correctly
- hidden Google events persist correctly
- user-added events persist correctly

### 3. Verify festival coverage expectations with stakeholders

Important product question:

- is the default Indian public holiday calendar enough?

Reason:

- users already asked about dates like Valentine’s Day
- those are not guaranteed to exist in the public-holiday calendar

Likely next step:

- curate one or more additional public calendars
- or predefine an internal “brand-relevant cultural dates” calendar source

## Structural Technical Debt

### Single giant frontend file

Risk:

- hard to maintain
- hard to test
- hard to safely refactor

Recommendation:

- eventually split into modules
- at minimum separate:
  - parsing
  - aggregation
  - charts
  - popups
  - festival/calendar logic
  - side panel

### Browser-heavy computation

Risk:

- large uploads may feel slow
- hosted performance is still tied to client device/browser

Recommendation:

- move parsing and aggregation server-side once central storage begins

### Thin backend only

Current backend is intentionally minimal.

Risk:

- no persistent server-side cache
- no database
- no uploaded file storage
- no auth

Recommendation:

- add storage/database only after calendar validation and dashboard behavior stabilize

## Product Risks

### 1. Naming parser fragility

Many features depend on campaign-name parsing.

Risk:

- inconsistent naming standards can distort:
  - platform
  - type
  - format
  - posting date

Mitigation already present:

- untagged review panel
- platform fallback tracking
- date parse null tracking

Still needed:

- continued naming-governance discipline from business users

### 2. Calendar source mismatch vs user expectations

Risk:

- stakeholders may assume “all notable dates” will appear
- Google public holiday calendars do not guarantee that

Mitigation:

- additional calendars
- manual event editor

Still needed:

- align expectations around “public holidays” vs “brand-relevant events”

### 3. Mixed prototype/production architecture

Risk:

- some features are now production-aware
- others are still prototype-style

Example:

- Google key is server-side
- workbook processing is still browser-side

This is workable, but it creates conceptual inconsistency until the rest of the ingestion stack is centralized.

## Recommended Roadmap

### Phase 1 — Stabilize hosted version

- commit/push current local UI tweaks
- validate online upload behavior
- validate calendar overlay behavior
- clean up any remaining deploy-only regressions

### Phase 2 — Centralize data pipeline

- upload workbooks to central storage
- process workbooks server-side
- persist normalized monthly payloads
- serve JSON to frontend

### Phase 3 — Improve maintainability

- split frontend into modules
- add tests for parsing and aggregation
- add controlled feature flags for risky analytics changes

### Phase 4 — Enrich event intelligence

- define curated marketing-event calendars
- differentiate:
  - official holidays
  - cultural moments
  - sports/IPL moments
  - brand campaign events

## Suggested First Tasks For The Next Engineer

1. Push `3ef86d0` (`.gitattributes`) — just run `git push`.
2. Redeploy Railway and verify hosted upload flow end-to-end.
3. Test `/api/calendar-events` directly with a known year and calendar ID to confirm the hosted backend is working.
4. Validate whether business wants only public holidays or also cultural/marketing dates like Valentine’s Day — current default calendar (Indian public holidays) does not include commercial dates.
5. Decide whether central file storage is the next priority or whether the current hosted-browser-compute model is acceptable short-term.

