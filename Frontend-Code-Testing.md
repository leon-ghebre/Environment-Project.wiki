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


<img width="547" height="734" alt="Screenshot 2026-05-07 at 21 55 11" src="https://github.com/user-attachments/assets/32ca0625-5a41-49ff-97bc-d14f5540a91a" />

## Detailed Test Coverage

### 1. `filterAlerts` — Site Filter

These tests verify that alert data can be filtered by monitoring site before being displayed in the Alert Log.

**Tests covered:**

* Returns only alerts for the specified site.
* Returns all alerts when no site is selected.
* Returns an empty array when the selected site has no matching alerts.

**Why this matters:**

This supports users who need to focus on one water source at a time rather than reviewing every alert in the system. For Lebo Xhosa, this helps him check the specific water source he may be using for irrigation. For George Weah, it helps narrow public health investigation to a particular monitoring location.

**Linked user stories:**

* US-01: View multiple monitoring sites
* US-07: Simple safe/unsafe dashboard
* US-09: Detect abnormal water readings

---

### 2. `filterAlerts` - Severity Filter

These tests verify that warning and critical alerts are separated correctly.

**Tests covered:**

* Returns only critical/high severity alerts.
* Returns only warning/medium severity alerts.

**Why this matters:**

Severity filtering is important because users under time pressure should be able to prioritise the most serious risks first. George Weah, as a public health officer, needs to identify critical contamination risks quickly without scanning through lower priority warnings.

**Linked user stories:**

* US-09: Detect abnormal water readings
* US-11: Prioritise critical alerts

---

### 3. `filterAlerts` - Date Range Filter

These tests verify that alerts outside the selected date range are removed.

**Tests covered:**

* Filters out alerts before the selected start date.
* Filters out alerts after the selected end date.
* Applies both start and end date filters correctly.

**Why this matters:**

Date filtering allows users to investigate whether abnormal readings are recent, isolated, or part of a longer-term pattern. This is important for Jack Wilshere when analysing historical environmental data and for George Weah when assessing whether contamination risk is developing over time.

**Linked user stories:**

* US-02: Filter data by location and date range
* US-10: Compare current and historical trends

---

### 4. `filterAlerts` — Sensor Filter

These tests verify that alerts can be filtered by selected sensor or measurement type.

**Tests covered:**

* Filters to only selected sensors.
* Does not filter when all sensors are active.

**Why this matters:**

Sensor filtering allows users to focus on specific causes of risk, such as turbidity, pH, conductivity, water level, or sensor faults. This supports George when investigating possible contamination indicators and Jack when analysing one measurement type in detail.

**Linked user stories:**

* US-09: Detect abnormal water readings
* US-10: Compare current and historical trends

---

### 5. `filterAlerts` — Combined Filters

These tests verify that multiple alert filters work together rather than only working independently.

**Tests covered:**

* Applies site and severity filters together.

**Why this matters:**

In real use, users are unlikely to apply just one filter. For example, George may need to view only critical alerts for one monitoring site during a possible public health incident. Testing combined filters helps prove that the interface behaves correctly under realistic usage.

**Linked user stories:**

* US-02: Filter data by location and date range
* US-09: Detect abnormal water readings
* US-11: Prioritise critical alerts

---

### 6. `getSummaryStats`

These tests verify that frontend summary counts are calculated correctly from alert data.

**Tests covered:**

* Returns the correct total alert count.
* Returns the correct critical/high severity count.
* Returns the correct warning/medium severity count.
* Returns zero values for an empty alert array.

**Why this matters:**

The Alert Log includes summary statistics so users can quickly understand the scale of current issues. This is useful for George when prioritising public health risks and for Lebo when deciding whether there are active warning signs affecting water use.

**Linked user stories:**

* US-08: Proactive visual alerts
* US-09: Detect abnormal water readings
* US-11: Prioritise critical alerts

---

### 7. `buildExportFilename`

These tests verify that CSV export filenames are created clearly and consistently.

**Tests covered:**

* Generates a filename with a selected day range.
* Generates a filename with a custom date range.
* Uses an all-sites tag when no site is selected.
* Supports ISO date format.

**Why this matters:**

Jack Wilshere needs exported datasets for external analysis. Clear filenames make it easier to identify exported files later, especially when working with multiple sites and time periods.

**Linked user stories:**

* US-04: Export monitoring datasets

---

### 8. `buildQueryParams`

These tests verify that frontend query parameters are built correctly before API requests are sent.

**Tests covered:**

* Builds parameters with a selected day range.
* Builds parameters with a custom date range.
* URL encodes site names with spaces.
* Handles an empty site value safely.

**Why this matters:**

If query parameters are built incorrectly, the backend may return the wrong dataset or reject the request. This is especially important for export and filtering workflows where users expect the data returned to match their selected filters.

**Linked user stories:**

* US-02: Filter data by location and date range
* US-04: Export monitoring datasets

---

### 9. `extractLatestValues`

These tests verify that the dashboard extracts the newest values from API response data.

**Tests covered:**

* Returns the most recent pH value.
* Returns the most recent turbidity value.
* Returns the most recent `recorded_at` timestamp.
* Returns the most recent water level value.
* Returns the most recent water temperature value.

**Why this matters:**

The dashboard is designed to show current water conditions clearly. Lebo Xhosa depends on the latest reading to make fast decisions about whether water can be used safely for irrigation or livestock.

**Linked user stories:**

* US-07: Simple safe/unsafe dashboard
* US-08: Proactive visual alerts

---

### 10. `hasAnyData`

These tests verify that the frontend can detect when API responses contain no useful data.

**Tests covered:**

* Returns true when at least one sensor has data.
* Returns false when all sensors return empty data.
* Returns false for an empty results array.
* Returns true when all sensors have data.

**Why this matters:**

No-data handling prevents the interface from appearing broken when filters return no results. Instead of crashing or displaying misleading values, the frontend can show a controlled empty state.

**Linked user stories:**

* US-02: Filter data by location and date range
* US-09: Detect abnormal water readings
* US-10: Compare current and historical trends

---

