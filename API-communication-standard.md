# **Endpoints**

## GET /sites
Returns all the available site codes.

## Example URL: 
const response = await fetch('http://127.0.0.1:5000/sites');
const sites = await response.json();
console.log(sites); // ["site_upstream", "site_downstream", "site_reservoir"]

### Parameters: 
None

### Response: 
["site_upstream", "site_downstream", "site_reservoir"]

## GET /latest
Returns the latest sensor reading for a site.

## Example URL Fetch: 
const response = await fetch('http://127.0.0.1:5000/latest?site_code=site_upstream');
const data = await response.json();
console.log(data.status);        // "normal"
console.log(data.ph);            // 7.2
console.log(data.alert_triggered); // false

### Parameters: 
site_code

### Response: JSON
{ 
     "site_code": "site_upstream",
     "recorded_at": "2023-12-31T23:45:00",
     "ph": 7.2,
     "turbidity_ntu": 3.1,
     "conductivity_us_cm": 450.0,
     "water_temperature_c": 18.5,
     "water_level_cm": 142.3,
     "light_lux": 0.0,
     "status": "normal",
     "alert_triggered": false,
     "alert_ph": false,
     "alert_turbidity": false,
     "alert_turbidity_crit": false,
     "alert_conductivity": false,
     "wx_temp_c": 21.3,
     "wx_rh_pct": 64.0,
     "wx_rain_mm_hr": 0.0,
     "sensor_fault": false,
     "fault_reason": null
 }

## GET /summary
Returns only the key water quality metrics from the latest reading - gives a simpler response than GET /latest.

## Example Fetch: 
const response = await fetch('http://127.0.0.1:5000/summary?site_code=site_downstream');
const data = await response.json();

if (data.status === 'normal') {
    showSafeStatus();
} else {
    showActionRequired(data.status); // "warning" or "critical"
}

### Parameters: 
site_code

### Response: JSON
{
    "site_code": "site_upstream",
    "recorded_at": "2023-12-31T23:45:00",
    "ph": 7.2,
    "turbidity_ntu": 3.1,
    "conductivity_us_cm": 450.0,
    "water_temperature_c": 18.5,
    "status": "normal",
    "alert_triggered": false
}

## GET /timeseries
Returns the aggregated readings over time for a given site and metric.

## Fetch: 
### URLs:
* Daily pH for one site - full dataset: http://127.0.0.1:5000/timeseries?site_code=site_upstream&metric=ph&freq=D
* Hourly turbidity with data range: http://127.0.0.1:5000/timeseries?site_code=site_downstream&metric=turbidity_ntu&freq=h&start=2023-01-01&end=2023-03-31
* Daily conductivity for reservoir: http://127.0.0.1:5000/timeseriessite_code=site_reservoir&metric=conductivity_us_cm&freq=D&start=2023-06-01&end=2023-12-31

### Example Fetch:
const params = new URLSearchParams({
    site_code: 'site_upstream',
    metric: 'turbidity_ntu',
    freq: 'D',
    start: '2023-01-01',
    end: '2023-06-30'
});

const response = await fetch(`http://127.0.0.1:5000/timeseries?${params}`);
const data = await response.json();

// data is an array — plug directly into a chart library
data.forEach(point => {
    console.log(point.recorded_at); // "2023-01-01"
    console.log(point.avg);         // 4.2
    console.log(point.min);         // 2.1
    console.log(point.max);         // 8.7
});

### Parameters: (All are string types)
* * site_code (required) - e.g. "site_upstream"
* * metric (optional - default metric is ph) - Valid Metrics: [ph, turbidity_ntu, conductivity_us_cm, water_temperature_c, water_level_cm, light_lux]
* * freq (optional - default is D) - Valid Frequencies: [D, h]
* * start (optional) - e.g. "2023-01-01"
* * end (optional) - e.g. "2023-06-30"

### Response: JSON
[
    {
        "recorded_at": "2023-01-01",
        "avg": 7.2,
        "min": 6.8,
        "max": 7.6
    },
    {
        "recorded_at": "2023-01-02",
        "avg": 7.1,
        "min": 6.9,
        "max": 7.4
    }
]

## GET /alerts
Returns alert events generated from water quality readings. Each alert represents a specific issue (e.g. turbidity, pH) and includes severity, a readable message, and relevant context for the user.

### URLs:
* Alerts for a site: http://127.0.0.1:5000/alerts?site_code=site_downstream
* Critical alerts only: http://127.0.0.1:5000/alerts?site_code=site_downstream&severity=critical
* Warning alerts in a date range: http://127.0.0.1:5000/alerts?site_code=site_upstream&severity=warning&start=2023-01-01&end=2023-06-30

### Example Fetch:
const params = new URLSearchParams({
    site_code: 'site_downstream',
    severity: 'critical'
});

const response = await fetch(`http://127.0.0.1:5000/alerts?${params}`);

const alerts = await response.json();

if (alerts.length === 0) {
    showNoAlertsMessage(); // "No active alerts"
    return;
}

// Show alert banner for Lebo
alerts.forEach(alert => {
    console.log(alert.timestamp);   // "2023-06-15T08:30:00"
    console.log(alert.severity);    // "critical"
    console.log(alert.message);     // "Water is unsafe due to very high turbidity..."
});

### Parameters: All are of type string
* * site_code (optional) - e.g. "site_upstream". If omitted, alerts for all sites are returned.
* * severity (optional - default is 'all') - Valid severity values: [warning (returns only warning status rows), critical (returns only critical status rows)]
* * start (optional) - e.g. "2023-01-01" (Dates must use ISO format, e.g. `YYYY-MM-DD` or `YYYY-MM-DDTHH:MM:SS`)
* * end (optional) - e.g. "2023-06-30" (Dates must use ISO format, e.g. `YYYY-MM-DD` or `YYYY-MM-DDTHH:MM:SS`)

###  Response: JSON
[
    {
        "site_code": "site_downstream",
        "site_name": "Downstream Site",
        "timestamp": "2023-06-15T08:30:00",
        "alert_type": "turbidity",
        "severity": "critical",
        "message": "Water is unsafe due to very high turbidity, which may prevent safe drinking or cleaning.",
        "value": 12.4,
        "unit": "NTU",
        "source_reading_id": 123
    }
]

## GET /export
Returns filtered data as a downloadable CSV file.

### URLs:
* Full site export: http://127.0.0.1:5000/export?site_code=site_upstream
* Filtered date range export: http://127.0.0.1:5000/export?site_code=site_upstream&start=2023-01-01&end=2023-06-30
* HTML link that triggers download directly: <a href="http://127.0.0.1:5000/export?site_code=site_upstream&start=2023-01-01&end=2023-06-30"> Download CSV </a>

### Example Fetch:
const params = new URLSearchParams({
    site_code: 'site_upstream',
    start: '2023-01-01',
    end: '2023-06-30'
});

const response = await fetch(`http://127.0.0.1:5000/export?${params}`);
const blob = await response.blob();
const url = window.URL.createObjectURL(blob);
const a = document.createElement('a');
a.href = url;
a.download = 'water_quality_site_upstream.csv';
a.click();

### Parameters: 
* * site_code (required) - e.g. "site_upstream"
* * start (optional) - e.g. "2023-01-01"
* * end (optional) - e.g. "2023-06-30"

### Response: CSV file download

<a href="/export?site_code=site_upstream&start=2023-01-01&end=2023-06-30">
*     Download CSV
</a>

* CSV columns: 
* * recorded_at, site_code, ph, turbidity_ntu, conductivity_us_cm, water_temperature_c, water_level_cm, light_lux, status, alert_triggered, alert_ph, alert_turbidity, alert_turbidity_crit, alert_conductivity, wx_temp_c, wx_rh_pct, wx_rain_mm_hr, sensor_fault, fault_reason

## Error Responses:
* 400 - Missing/Invalid Parameter - e.g. {"error": "site_code is required"}
* 404 - Valid request but no data found - e.g. {"error": "no data found for selected filters"}
* 500 - Server error

