# import_water.py Validation

This file handles validation when importing the CSV dataset into the database. The goal is to prevent impossible or unrealistic values while still allowing missing data, as sensor gaps are expected

## General Validation Rules

- Missing (blank) measurement values are allowed and treated as 'no data'
- Impossible or unrealistic values are marked as `sensor_fault = True`
- Invalid or missing status values are marked as `sensor_fault = True`
- Duplicate rows (same timestamp and site) are ignored
- Invalid site names are ignored

## Sensor Fault Handling

If any validation rule fails:

- The row is marked as a sensor fault  
- The reason is stored for debugging  
- The row is still saved in the database  
- The row can be ignored in normal dashboard calculations  

This ensures bad data does not affect users but is still traceable (e.g. for a researcher like Jack Wilshere)


***


## Measurement Validation Choices

### pH
- Valid range: **0 to 14**
- Reason: pH is a fixed scientific scale and cannot go beyond these values  
- Prevents impossible values such as pH = 99  


### Turbidity (NTU)
- Valid range: **0 to 4000 NTU**
- Reason: While turbidity can theoretically be higher, values above this are extremely rare and not useful for this system  


### Conductivity (µS/cm)
- Valid range: **0 to 55,000 µS/cm**
- Reason: This is approximately the conductivity of seawater, so anything above this is unrealistic  


### Water Temperature (°C)
- Valid range: **0 to 38°C**
- Reason: Based on extreme recorded water temperatures, with some allowance for variation  


### Water Level (cm)
- Valid range: **0 to 1000 cm**
- Reason: The dataset reaches around 800 cm, so 1000 cm provides a safe upper bound  


### Light (Lux)
- Valid range: **0 to 150,000 lux**
- Reason: Bright sunlight is typically up to ~125,000 lux, so extra range is allowed  


### Weather Temperature (°C)
- Valid range: **-24°C to 55°C**
- Reason: Based on recorded temperature extremes in Africa  


### Relative Humidity (%)
- Valid range: **0 to 100**
- Reason: Humidity is a percentage and cannot exceed these limits  

### Rainfall (mm/hr)
- Valid range: **0 to 401 mm/hr**
- Reason: Based on the highest recorded rainfall intensity  

## Status Validation

- Status must be one of: `normal`, `warning`, or `critical`
- If the status is:
  - Missing -> marked as sensor fault  
  - Invalid -> marked as sensor fault  
  - Does not match the calculated thresholds -> marked as sensor fault  

In these cases, the correct status is recalculated and used instead.

***

## Data Interpretation Rules

- Blank measurement -> valid (no data)
- Impossible measurement -> sensor fault
- Blank status -> sensor fault
- Invalid status -> sensor fault
- Status is always stored as a valid value (`normal`, `warning`, or `critical`)

---

## Summary

This validation approach ensures that:

- Realistic missing data is preserved  
- Impossible values are detected and flagged  
- Faulty data does not affect dashboard results  
- Status values remain consistent with alert rules  
- The dataset remains reliable and usable for further processing  


***

# alert_events Validation (alert_service.py)

The alert_events table doesn't perform direct validation on raw sensor values, as it's derived from already validated `water_readings` data.

Instead the validation is enforced through controlled alert generation and database constraints.

## Alert Generation Validation

- Alerts are only created when a valid alert condition is triggered (`alert_triggered = True`) or a sensor fault is detected  
- Alert severity is restricted to predefined values: `warning` or `critical`  
- Alert types are restricted to known categories: `ph`, `turbidity`, `conductivity`, `sensor_fault`  
- Each alert includes a non-null message to ensure user readability  

## Database Integrity

- `site_id` must reference a valid site  
- `source_reading_id` must reference a valid water reading  
- `started_at` must be a valid timestamp  

This makes sure all alert records are linked to valid and traceable data.


***


# /alerts Endpoint Validation (alerts.py)

The /GET alerts endpoint performs validation on incoming query parameters:

- Invalid `site_code` returns a 400 error  
- Invalid `severity` values return a 400 error  
- Invalid date formats return a 400 error  
- If no alerts match the filters, an empty list (`[]`) is returned  

This ensures the system is robust

---
