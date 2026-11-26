# Business Context

## What This Dashboard Is

This project is an internal ad intelligence dashboard for Amul's digital ads reporting workflow. It was originally built as a portable, no-install, browser-only monthly reporting dashboard that ingests exported Meta Ads Excel files and converts them into a more decision-friendly, management-readable view.

The original operating assumption was:

- the ad team exports 1 to 3 monthly Excel files from Meta Ads Manager
- uploads them into the dashboard
- gets instant month-over-month analysis
- reviews pages, platforms, formats, campaigns, drill-downs, creative signals, and video performance without needing BI tools

The dashboard is not just a data display surface. It is meant to answer practical creative and media questions such as:

- Which pages are spending efficiently?
- Which campaign themes are active this month?
- Which formats are overperforming or underperforming?
- Which creatives have strong signals but low delivery?
- Which videos lose viewers immediately?
- Which ads were posted on which dates?
- How do budget, reach, and spend move month over month?

## Who The Dashboard Is For

Primary users:

- internal performance marketing / paid media team
- creative strategy / social media leads
- senior stakeholders reviewing monthly media performance

Secondary users:

- future engineers or operators maintaining the dashboard
- analysts who may eventually centralize the data pipeline

The product is deliberately tailored to non-technical users:

- strong visual hierarchy
- popup-driven drill-downs
- context-rich labels and descriptors
- copyable ad names
- explicit benchmark explanations
- creative-analysis sections framed in business language, not only metric language

## Why So Much Logic Lives In The Frontend

The earliest phase of the product optimized for speed of adoption:

- no install
- no backend
- no login
- no database
- no infrastructure required

This made the dashboard extremely portable and easy to circulate internally. One HTML file was enough to get the ad team using it.

That decision explains many current characteristics:

- a very large single-file HTML app
- heavy client-side processing
- lots of derived metrics calculated on upload
- localStorage-backed persistence
- a broad amount of domain logic embedded in UI code

This was the right decision for prototype velocity.

## Why The Architecture Is Now Evolving

The product requirements outgrew a purely static dashboard.

Two major changes pushed it into full-stack territory:

1. Centralized file storage
   The user explicitly wanted uploaded files to live centrally rather than per-browser-session. That means:
   - shared source of truth
   - potentially shared reporting between users
   - server-side upload handling
   - metadata persistence

2. Festival/event overlays using Google Calendar
   The user wanted Ad Activity to show Indian holidays and user-managed event calendars. Doing that securely means:
   - the Google API key cannot live in browser code
   - the browser should call a backend endpoint
   - the backend should proxy and cache Google Calendar results

These changes are why a Railway-ready server wrapper was added.

## Why Specific Features Were Added

### Ad Activity Rerouting By Parsed Date

Business reason:

- the upload month of a workbook is not always the same as the actual posting month of every ad inside it
- stakeholders want to understand when ads were posted, not just which report file they came from

So Ad Activity was separated from the rest of the dashboard and rerouted using the parsed posting date from campaign names.

Important product nuance:

- only Ad Activity reroutes by posting date
- the rest of the dashboard still uses dataset/month reporting logic

That split was deliberate to avoid breaking existing spend/reach/summary logic.

### Untagged Review

Business reason:

- campaign naming inconsistency causes reporting blind spots
- the ad team needs visibility into where naming standards are failing

That led to a broader “untagged” system that now tracks:

- naming convention parse failures
- format parse failures
- platform inferred from Meta fallback rather than name token
- missing parsed posting date

This is not just an engineering warning. It is a governance tool for naming discipline.

### Creative Analysis And Video Diagnostics

Business reason:

- management does not only care about top-line spend and reach
- creative diagnostics must reveal why ads are failing or succeeding

That is why the dashboard includes:

- hook rate
- hold rate
- VTR
- non-click engagement rate
- completion logic
- flagged creative lists
- video drop-off inspection

These features were iterated heavily because the business wanted interpretable insight, not generic analytics.

### Festival Overlay

Business reason:

- ad posting patterns often correlate with seasonal, cultural, or promotional moments
- leadership wants to interpret spikes and drops against real-world calendars

The current design supports:

- Indian public holiday calendar by default
- optional additional public Google Calendars
- user-added manual events

This helps move Ad Activity from “traffic line chart” to “calendar-aware planning and interpretation tool.”

## Why The Dashboard Uses So Much Specific Language

Many labels, notes, and descriptions were tuned to business reading patterns:

- “Missed Opportunity”
- “Creative Opportunity”
- “Emotionally Resonant, Low Completion”
- “Pages on This Date”
- “Campaigns This Month”
- “Budget Utilisation”

This is intentional. The dashboard is meant to translate raw media exports into action-oriented reporting language.

## Current Product Position

The dashboard sits between:

- a lightweight internal prototype
- and a future shared reporting application

It is already sophisticated enough to be genuinely useful, but not yet fully industrialized.

That means the current business goal should be viewed as:

- preserve the high-value analytics and UX already built
- stabilize deployment
- centralize storage and calendar integration safely
- reduce operational fragility before scaling usage

