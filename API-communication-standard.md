# **Endpoints**

## GET /sites
* Returns all the available site codes
* Parameters: None
* Response: ["site_upstream", "site_downstream", "site_reservoir"]

## GET /latest
* Returns the latest sensor reading for a site
* Parameters: site_id
* Response: {
*     "site_id": "site_upstream",
*     "recorded_at": "2023-12-31T23:45:00",
*     "ph": 7.2,
*     "turbidity_ntu": 3.1,
*     "conductivity_us_cm": 450.0,
*     "water_temperature_c": 18.5,
*     "water_level_cm": 142.3,
*     "light_lux": 0.0,
*     "status": "normal",
*     "alert_triggered": false,
*     "alert_ph": false,
*     "alert_turbidity": false,
*     "alert_turbidity_crit": false,
*     "alert_conductivity": false,
*     "wx_temp_c": 21.3,
*     "wx_rh_pct": 64.0,
*     "wx_rain_mm_hr": 0.0,
*     "sensor_fault": false,
*     "fault_reason": null
* }

## GET /summary
Returns the 
