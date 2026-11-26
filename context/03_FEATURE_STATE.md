# Feature State

This document inventories what exists today and where it lives.

## Working Core Areas

### File upload and restoration

Implemented:

- strict workbook reading
- `Raw Data Report` sheet enforcement
- required column validation
- up to 3 months upload
- restore previous session from localStorage

Important files/functions:

- `readWorkbook(...)`
- `processDatasets(...)`
- `saveFilesToStorage(...)`
- `restoreFromStorage(...)`

### Month handling

Implemented:

- month pill selection
- current vs historical month model
- month labels from parsed workbook period
- month pill selection resets date filter

### Overview tab

Implemented:

- total spend card
- campaigns card
- total reach
- total impressions
- creative opportunity
- missed opportunity
- Ad Activity line chart
- Ads by Month summary chart
- activity footnote for undated ads

### Platforms tab

Implemented:

- platform cards
- detailed platform popup
- blended metric presentation
- spend vs budget patterns in popups

### Pages tab

Implemented:

- page cards
- page popups
- charts and budget utilization overlays

### Formats tab

Implemented:

- dynamic format detection
- cards per active format bucket
- format popups
- objective/platform/page charts
- video-specific creative analysis
- non-video objective-split creative analysis

### Campaigns tab

Implemented:

- campaign overview strip
- campaign cards in a flat responsive grid
- campaign popups
- objective badges
- mixed-objective campaign support

### Drill-down

Implemented:

- searchable/filterable row table
- right-side detail panel
- copy icons in drill-down rows
- header labels renamed to match business use

### Inactive Ads

Implemented:

- inactive classification based on budget utilization threshold
- separate inactive reporting surface

### Benchmarks & Formulas

Implemented:

- editable benchmarks
- formula reference
- campaign-specific benchmark notes
- calendar and festival settings
- user event editor
- additional calendar IDs editor

## Video Diagnostics State

### Currently implemented

- Hook Rate
- Hold Rate
- VTR
- viewership drop-off warnings in side panel
- video retention tiles
- short-video / standard-video tagging logic in side panel and creative analysis contexts where applicable

### Current formulas in use

As of the latest confirmed changes:

- Hook Rate = `3-second video plays / impressions × 100`
- Hold Rate = `50% video plays / 3-second video plays × 100`, capped at `100%`
- VTR = `100% video plays / impressions × 100`
- Carousel:
  - Hook Rate = `—`
  - Hold Rate = `—`
  - VTR still shown

## Ad Activity State

### Implemented

- rerouted by parsed posting date
- multi-month overlay
- month focus pills
- date popup
- page-level charts inside date popup
- unknown-date note and popup
- festival toggle
- festival marker plugin
- month-scoped festival filtering

### Recent fixes

- the date popup was reordered so page charts appear before ad lists
- page table was removed after charts were added
- the month legend for Ad Activity was restored
- festival markers now only reflect the selected month context
- festival marker color now follows the selected month's line color — committed and pushed in `28812cd`

## Untagged Review State

Implemented categories:

- Naming Convention
- Format
- Platform
- Date

Header count:

- deduped unique ad count across categories

Popup behavior:

- collapsible sections
- copy icons on rows
- descriptions explaining each category

## Date Filter State

Implemented:

- compact `FROM` / `TO` fields in header row 2
- clear/reset behavior
- invalid end-date protection
- explanatory error messages
- applied through all data tabs
- null-date ads always included

## Festival/Event Overlay State

Implemented:

- default Indian holidays calendar ID
- optional additional public calendar IDs
- user-created manual events
- hidden Google events
- localStorage persistence for user-managed event state
- backend fetch model for Google Calendar
- chart markers
- tooltip event names

Current limitation:

- default holiday calendar does not include every culturally relevant date
- for example, Valentine’s Day is likely absent because the default Indian public holiday calendar does not treat it as a holiday event

## Security / Hosting Transition State

Done:

- browser-held Google API key flow removed
- backend endpoint introduced
- Railway wrapper added

Not yet done:

- central upload storage
- server-side workbook ingestion pipeline
- shared database
- real auth

## Git / Repo State

GitHub repo:

- [Dracagon/AHHHHHH](https://github.com/Dracagon/AHHHHHH)

Pushed commits (newest first):

- `f8ec4e7` — Rename dashboard to Amul Campaign Monitor
- `28812cd` — Match festival marker color to selected month
- `595218c` — Fix chart lifecycle after upload rerender
- `0b57e51` — Prepare Railway deployment for AHHHHHH

Local-only commit (safe to push, blocked only by transient network error):

- `3ef86d0` — Add .gitattributes to enforce LF line endings

Current working tree:

- Clean. No uncommitted modifications.

