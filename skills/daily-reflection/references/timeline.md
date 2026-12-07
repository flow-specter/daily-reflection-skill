# An honest daily timeline

Use a timeline when the user requests one or when the sequence of activity materially explains the review. A compact text list is the default; use an available visual surface when useful. The skill does not bundle a renderer or require a dashboard.

## What a timeline entry means

Each entry should state its time or time uncertainty, activity/outcome, evidence type and verification state. Keep source references in the working ledger, and include safe links when useful.

- **Recorded event:** a dated human request, observed action or verified outcome. A request time and a result time can differ; label which one is shown.
- **Record window:** first and last relevant messages, with possible other activity between them. Mark it as a window of records, not uninterrupted human work. Windows can overlap.
- **Confirmed activity interval:** actual start/end or duration supported by time tracking or the user's explicit confirmation. A calendar appointment alone is scheduled, not confirmed attendance.
- **Approximate or daypart-only self-report:** preserve “afternoon” or “around an hour” at that precision. If the AI asked about 14:00–16:00 and the user only replied “I was in a meeting,” the meeting's exact boundaries and duration remain unconfirmed.
- **Background milestone:** an agent or machine result. Display it separately or tag it as background, without assigning its runtime to the user.

A previous report can supply an archived observation when its original source is unavailable. Label that evidence level. Do not silently promote it to a fresh source check.

## Select and order

1. Filter by audience and date before constructing rows, labels, totals or exports.
2. Use event-time evidence and the user's timezone; cross-day turns need item-level inspection. Treat chat update times and uncalibrated clocks as uncertain.
3. Select material events. Typically 4–8 concise entries suffice; more can be appropriate for a requested detailed reconstruction. Combine related nearby messages only as a labeled record window, preserving separate outcomes and boundaries.
4. Order known timestamps. Keep parallel windows visible without implying double human effort. Place daypart-only items with an uncertainty label; do not create a precise order that the evidence cannot establish.
5. Leave unrecorded periods unclassified. An event list need not cover all 24 hours. Never fill blanks as idle time, sleep or another guessed activity, and do not repeatedly ask about a period already explained.

## Display and arithmetic

Use point markers for events and bars only for supported intervals. If an event-list layout has equal vertical spacing, explicitly say spacing represents sequence rather than elapsed time. On a proportional time axis, preserve unknown endpoints and overlaps rather than drawing made-up start/end boundaries.

Do not add record-window lengths, reply latency or background runtime into human hours. Do not derive an effort percentage from the visual width of a timeline entry. When an approximate interval is relevant, keep it out of confirmed-duration totals until the user confirms it.

For retrospective reviews, use evidence available for the reviewed date. A later correction can be labeled as such; later project completion is not a past-day outcome. If goals were only confirmed later, describe alignment as a present-day retrospective, not an assessment made at the time.

Example: “10:10 — requested result summary (message time); 10:30 — draft available, unaccepted (outcome); afternoon — meeting about the tool, user-reported, exact duration unknown.” This supports a sequence and known outcomes, not hours spent writing or attending.
