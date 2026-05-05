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


***

# alert_events Daatabase Table Validation Tests

## Overview

To validate the behaviour of the alert generation system, a custom CSV dataset was created containing a range of controlled test cases

Each row was designed to trigger a specific condition (normal readings, warning thresholds, critical thresholds, invalid values, and edge cases). This allowed verification that:

- Water readings are validated correctly during import
- Sensor faults are detected and recorded
- Status values are recalculated when incorrect
- Alert events are generated only when appropriate
- Invalid rows are handled correctly (skipped or flagged)

## Test Dataset Design

The validation CSV was designed to include a range of controlled scenarios, each targeting a specific validation rule or edge case:

- Row 1: Valid normal reading  
  -> Expected: stored with `status = normal`, no alert created  

- Row 2: pH within warning range  
  -> Expected: `status = warning`, pH alert created  

- Row 3: pH within critical range  
  -> Expected: `status = critical`, critical alert created  

- Row 4: Turbidity above warning threshold  
  -> Expected: `status = warning`, turbidity alert created  

- Row 5: Turbidity above critical threshold  
  -> Expected: `status = critical`, critical turbidity alert created  

- Row 6: Conductivity above warning threshold  
  -> Expected: `status = warning`, conductivity alert created  

- Row 7: Conductivity above critical threshold  
  -> Expected: `status = critical`, critical conductivity alert created  

- Row 8: Missing sensor value (e.g. pH)  
  -> Expected: stored as `NULL`, handled without crashing  

- Row 9: Impossible pH value (e.g. >14)  
  -> Expected: `sensor_fault = True`, fault reason recorded  

- Row 10: Impossible turbidity value (e.g. negative)  
  -> Expected: `sensor_fault = True`, fault reason recorded  

- Row 11: Invalid status value  
  -> Expected: status recalculated and fault flagged  

- Row 12: Incorrect status value (does not match thresholds)  
  -> Expected: status corrected to calculated value  

- Row 13: Invalid alert flag (not 0 or 1)  
  -> Expected: `sensor_fault = True`, fault reason added  

- Row 14: Invalid site_code  
  -> Expected: row skipped (not inserted into database)  

- Rows 15–16: Duplicate readings (same site and timestamp)  
  -> Expected: duplicate row skipped during import  

[alert_events_validation.csv](https://github.com/user-attachments/files/27380025/alert_events_validation.csv)

## Test Execution

The validation CSV was imported using the existing `import_water.py` script and the CSV Path in config.py was changed to alert_events_validation.csv for the purpose of the tests with this

During import:
- Duplicate rows were skipped
- Invalid site codes were ignored
- Faulty rows were flagged with `sensor_fault = True`
- Alert events were created for valid alert conditions and faults

Rather than testing each row individually, test cases were grouped by behaviour to demonstrate that all validation rules and the generation logic work correctly

## Results

## 1. Alert Events Created

**Description:**  
Verify that alert rows are created when readings trigger warnings, critical alerts, or sensor faults

**Query Used:**  
SELECT * FROM alert_events;

**Expected Result:**  
Alert events should be created for:
- pH warning
- pH critical
- Turbidity warning
- Turbidity critical
- Conductivity warning
- Conductivity critical
- Sensor fault rows

**Actual Result:**  
11 alert events were created in the `alert_events` table, covering pH, turbidity, conductivity, and sensor fault cases

Note: In addition to threshold based alerts, sensor_fault alerts are also generated when invalid or unrealistic data is detected. This is important for the dashboard, as it allows users to distinguish between genuine water quality issues and faulty or unreliable sensor readings

By surfacing sensor faults as alerts, the system ensures that incorrect data does not mislead users, while still making these issues visible for debugging or further investigation (e.g. by a researcher like Jack Wilshere)

<img width="550" height="300" alt="image" src="https://github.com/user-attachments/assets/10d4d2ff-69c4-4da5-992f-ee50d95d8639" />


## 2. Alert Type and Severity

**Description:**  
Verify that alert types and severities are stored correctly

**Query Used:**  
SELECT alert_type, severity, COUNT(*) FROM alert_events GROUP BY alert_type, severity;

**Expected Result:**  
The table should only contain valid alert types:
- ph
- turbidity
- conductivity
- sensor_fault

Severity should only be:
- warning
- critical

**Actual Result:**  
The alert events used the expected alert types and severity values

<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/17f1afb2-5b9a-4984-b5b2-9398680b708c" />


## 3. Sensor Fault Alerts

**Description:**  
Verify that invalid imported readings create `sensor_fault` alerts

**Query Used:**  
SELECT alert_type, severity, message, source_reading_id FROM alert_events WHERE alert_type = 'sensor_fault';

**Expected Result:**  
Sensor fault alerts should be created for invalid rows, with simple messages explaining the issue 

Expected examples include:
- pH outside possible range
- turbidity outside expected range
- invalid status value
- status does not match threshold rules
- invalid alert flag

**Actual Result:**  
Sensor fault alerts were created with clear messages and linked source readings

<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/21db083c-95da-4a82-b5a8-ac695daa021f" />


## 4. Threshold Alerts

**Description:**  
Verify that threshold based alerts are generated for valid warning and critical readings

**Query Used:**  
SELECT alert_type, severity, message, started_at FROM alert_events WHERE alert_type != 'sensor_fault';

**Expected Result:**  
Threshold alerts should be created for:
- pH warning and critical
- turbidity warning and critical
- conductivity warning and critical

**Actual Result:**  
Threshold alerts were created with the correct alert type, severity, message, and timestamp

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/1852bf2d-6b1b-4df3-81e3-b3cf98d057c2" />


## 5. Alert Linking Integrity

**Description:**  
Verify that every alert event links back to a valid water reading

**Query Used:**  
SELECT * FROM alert_events WHERE source_reading_id IS NULL;

**Expected Result:**  
No rows should be returned

**Actual Result:**  
No unlinked alert events were found

<img width="500" height="100" alt="image" src="https://github.com/user-attachments/assets/8883d2c7-4282-4cf5-9d9a-81799cb95f07" />


## Conclusion

The alert_events validation confirms that alerts are generated correctly from imported readings. The table includes the expected alert types, warning and critical severities, readable messages, and valid links back to source readings 


