# Frontend Code Testing

This page documents the automated frontend tests used to verify key JavaScript logic in the water quality monitoring dashboard. The frontend is served through Flask templates and static files, so the automated tests focus on reusable JavaScript helper functions, filtering logic, query parameter generation, summary calculations, and export filename behaviour.

These tests complement the backend pytest suite and the manual frontend integration and UX testing documented separately.

## Purpose of Frontend Testing

The purpose of the frontend tests was to check that the browser-side logic behaved correctly before being connected to live backend data. This was important because many frontend features rely on filtering, formatting, and transforming API responses before displaying them to users.

The frontend tests focused on:

* alert filtering by site, severity, sensor, and date range
* combined alert filters
* alert summary statistics
* export filename generation
* export query parameter generation
* latest-value extraction for dashboard cards
* no-data detection

These areas were chosen because they directly affect the main dashboard, alert log, advanced graph controls, and CSV export workflow.

## Test Tool

The frontend tests were run using a JavaScript test runner from the terminal.

Command used:

```bash
npm test


<img width="547" height="734" alt="Screenshot 2026-05-07 at 21 55 11" src="https://github.com/user-attachments/assets/32ca0625-5a41-49ff-97bc-d14f5540a91a" />
