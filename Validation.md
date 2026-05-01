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