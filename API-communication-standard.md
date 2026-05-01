# **Endpoints**

## GET /sites
Returns all the available site codes.

### Parameters: 
None

### Response: 
["site_upstream", "site_downstream", "site_reservoir"]

## GET /latest
Returns the latest sensor reading for a site.

### Parameters: 
site_id

### Response: JSON
{ 
     "site_id": "site_upstream",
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

### Parameters: 
site_id

### Response: JSON
{
    "site_id": "site_upstream",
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

### Parameters: (All are string types)
* * site_id (required) - e.g. "site_upstream"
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
Returns the alert events for a site by only returning rows where alert_triggered is true.

### Parameters: All are of type string
* * site_id (required) - e.g. "site_upstream"
* * severity (optional - default is 'all') - Valid severity values: [warning (returns only warning status rows), critical (returns only critical status rows)]
* * start (optional) - e.g. "2023-01-01"
* * end (optional) - e.g. "2023-06-30"

###  Response: JSON
[
    {
        "site_id": "site_upstream",
        "recorded_at": "2023-06-15T08:30:00",
        "status": "critical",
        "alert_triggered": true,
        "alert_ph": false,
        "alert_turbidity": false,
        "alert_turbidity_crit": true,
        "alert_conductivity": false,
        "alert_message": "Turbidity critically high — unsafe for irrigation",
        "ph": 7.1,
        "turbidity_ntu": 12.4,
        "conductivity_us_cm": 480.0,
        "sensor_fault": false,
        "fault_reason": null
    }
]

## GET /export
Returns filtered data as a downloadable CSV file.

### Parameters: 
* * site_id (required) - e.g. "site_upstream"
* * start (optional) - e.g. "2023-01-01"
* * end (optional) - e.g. "2023-06-30"

### Response: CSV file download

* <a href="/export?site_id=site_upstream&start=2023-01-01&end=2023-06-30">
*     Download CSV
* </a>

* CSV columns: 
* * recorded_at, site_id, ph, turbidity_ntu, conductivity_us_cm, water_temperature_c, water_level_cm, light_lux, status, alert_triggered, alert_ph, alert_turbidity, alert_turbidity_crit, alert_conductivity, wx_temp_c, wx_rh_pct, wx_rain_mm_hr, sensor_fault, fault_reason
