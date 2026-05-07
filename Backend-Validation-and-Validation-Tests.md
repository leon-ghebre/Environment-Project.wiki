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

## SANS 241:2015 Standards

According to the above SANS standards, also set out in `alert_rules.md`, these are what the status's should be set to for pH, turbidity and conductivity

| Column | Warning | Critical | Standard |
|--------|---------|----------|----------|
| `ph` | < 6.5 or > 8.5 | < 6.0 or > 9.0 | SANS 241:2015 |
| `turbidity_ntu` | > 5 NTU | > 10 NTU | SANS 241:2015 |
| `conductivity_uS_cm` | > 500 µS/cm | > 1500 µS/cm | SANS 241:2015 |

**Status logic:** critical if ANY critical rule fires; warning if ANY warning
rule fires and no critical; normal otherwise.



***

### Sensor Fault Status Handling

When a measurement is outside the defined valid range, it is treated as a sensor fault rather than a real environmental condition

In these cases:
- The row is marked with sensor_fault = True
- A fault reason is recorded
- The status is set to warning instead of being calculated from thresholds

This prevents unrealistic values (e.g. pH = 99) from incorrectly generating critical alerts

If the system trusted these values, it could falsely indicate dangerous water conditions when the data is actually invalid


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

# import_water CSV Validation Tests

## Overview

To validate the behaviour of the CSV import and validation system, a custom CSV dataset was created containing a wide range of controlled test cases

Each row was designed to trigger a specific validation rule or edge case and this allowed verification that:

- Water readings are correctly validated and stored  
- Missing values are handled without crashing  
- Impossible values are detected and flagged as sensor faults  
- Status values are recalculated when invalid or incorrect  
- Alert flags are validated correctly  
- Duplicate rows are ignored  
- Invalid site IDs are skipped  
- Invalid timestamps are removed before processing  

## Test Dataset Design

The validation CSV was designed to include a range of cscenarios, with each row targeting a specific validation rule or edge case linked to the above definitions

- Row 1: Valid normal reading  
  -> Expected: stored with `status = normal`, no faults  

- Rows 2–9: Status mismatch (values require warning/critical, but CSV says normal)  
  -> Expected: status recalculated correctly (`warning` or `critical`), `sensor_fault = True`  

- Rows 10–11: Valid warning and critical readings (correct status already provided)  
  -> Expected: stored as is, no fault  

- Rows 12–20: Missing measurement values (pH, turbidity, conductivity, etc.)  
  -> Expected: stored as `NULL`, no sensor fault  

- Rows 21–36: Impossible or ou tof range measurement values (all sensor types tested)  
  -> Expected: `sensor_fault = True`, fault reason recorded  

- Rows 37–38: Boundary values (minimum and maximum valid limits)  
  -> Expected: accepted as valid, no fault  

- Row 39: Missing status value  
  -> Expected: status recalculated, `sensor_fault = True`  

- Row 40: Invalid status value  
  -> Expected: status recalculated, `sensor_fault = True`  

- Rows 41–42: Incorrect status (does not match calculated thresholds)  
  -> Expected: status corrected to calculated value, `sensor_fault = True`  

- Rows 43–47: Invalid alert flag values (not 0 or 1)  
  -> Expected: `sensor_fault = True`, fault reason added  

- Row 48: Invalid site_id  
  -> Expected: row skipped during import  

- Row 49: Invalid timestamp  
  -> Expected: row dropped before processing  

- Rows 50–51: Duplicate readings (same site and timestamp)  
  -> Expected: duplicate row skipped during import  

[import_water_validation.csv](https://github.com/user-attachments/files/27382588/import_water_validation.csv)

**Note: This custom CSV validation data was created with the help of Copilot to save time**


## Test

The validation CSV was imported using the existing `import_water.py` script. For the purpose of testing, the CSV path in `config.py` was changed to point to the custom validation CSV

During import:

- Valid rows were inserted into the `water_readings` table
- Missing measurement values were stored as `NULL`
- Invalid or unrealistic measurement values were flagged with `sensor_fault = True`
- Invalid, missing, or mismatched status values were recalculated and flagged
- Invalid alert flag values were flagged
- Invalid site IDs were ignored
- Invalid timestamps were removed before processing
- Duplicate readings with the same site and timestamp were skipped

Rather than testing each row individually, test cases were grouped by behaviour to demonstrate that all validation rules worked correctly


## Results

## 1. Valid Rows Imported

**Description:**  
Verify that valid readings are imported into the database without being marked as faults

**Rows Tested:**  

- `2022-01-01 00:00:00` - valid normal reading  
- `2022-01-01 02:15:00` - valid warning reading  
- `2022-01-01 02:30:00` - valid critical reading
- `2022-01-01 09:30:00` - lower boundary values  
- `2022-01-01 09:45:00` - upper boundary values


**Query Used:**  

SELECT recorded_at, ph, turbidity_ntu, conductivity_uS_cm, wx_temp_c, wx_rain_mm_hr, status, sensor_fault 
FROM water_readings 
WHERE recorded_at 
LIKE '2022-01-01 00:00:00%' OR recorded_at LIKE '2022-01-01 02:15:00%' OR recorded_at LIKE '2022-01-01 02:30:00%' OR recorded_at LIKE '2022-01-01 09:30:00%' OR recorded_at LIKE '2022-01-01 09:45:00%';


**Expected Result:**  
Valid readings should be inserted successfully with `sensor_fault = False`

This includes:
- A normal reading  
- A valid warning reading  
- A valid critical reading  
- Boundary readings

**Actual Result:**  
The valid rows were imported successfully and were not marked as sensor faults (0 which means False)

<img width="600" height="150" alt="image" src="https://github.com/user-attachments/assets/504994f9-816c-4f6f-8cbf-f246ab1385a3" />

## 2. Status Recalculation

**Description:**  
Verify that incorrect status values are recalculated based on sensor thresholds

**Rows Tested:**  

- `2022-01-01 00:15:00`  
- `2022-01-01 00:30:00`  
- `2022-01-01 00:45:00`  
- `2022-01-01 01:00:00`  
- `2022-01-01 01:15:00`  
- `2022-01-01 01:30:00`  
- `2022-01-01 01:45:00`  
- `2022-01-01 02:00:00`  

**Query Used:**  
SELECT recorded_at, ph, turbidity_ntu, conductivity_uS_cm, status, sensor_fault, fault_reason 
FROM water_readings WHERE recorded_at >= '2022-01-01 00:15:00' AND recorded_at <= '2022-01-01 02:00:00.999999';

**Expected Result:**  
Statuses should be corrected and `sensor_fault = True` due to mismatch with threshold rules

**Actual Result:**  
Status's were changed and sensor fault and fault reason were updated accordingly

<img width="600" height="250" alt="image" src="https://github.com/user-attachments/assets/06b80df4-4fe8-4b4b-9636-1c71626da9aa" />


## 3. Missing Measurement Values

**Description:**  
Verify that missing values are stored as `NULL` and not treated as sensor faults

**Rows Tested:**  

- `2022-01-01 02:45:00`  
- `2022-01-01 03:00:00`  
- `2022-01-01 03:15:00`  
- `2022-01-01 03:30:00`  
- `2022-01-01 03:45:00`  
- `2022-01-01 04:00:00`  
- `2022-01-01 04:15:00`  
- `2022-01-01 04:30:00`  
- `2022-01-01 04:45:00`  

**Query Used:**  
SELECT recorded_at, ph, turbidity_ntu, conductivity_uS_cm, water_temperature_c, water_level_cm, light_lux, wx_temp_c, wx_rh_pct, wx_rain_mm_hr, sensor_fault 
FROM water_readings 
WHERE recorded_at >= '2022-01-01 02:45:00' AND recorded_at <= '2022-01-01 04:45:00.999999';

**Expected Result:**  
Values should appear as `NULL` and `sensor_fault = False`

**Actual Result:**
Sensor_fault was indeed 0 / False, however I wasn't seeing NULL appear. I double checked on another database viewer and it confirmed it was being stored as NULL

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/28562169-9950-4bda-817f-7d40e116f3b6" />

<img width="300" height="100" alt="image" src="https://github.com/user-attachments/assets/0f2aaaf1-1484-41a4-8ad8-8daa37b7bebd" />


## 4. Impossible Measurement Values

**Description:**  
Verify that out of range values are flagged as sensor faults

**Rows Tested:**  

- `2022-01-01 05:00:00`  
- ...
- `2022-01-01 09:15:00` 

**Query Used:**  
SELECT recorded_at, ph, turbidity_ntu, conductivity_uS_cm, water_temperature_c, water_level_cm, light_lux, wx_temp_c, wx_rh_pct, wx_rain_mm_hr, sensor_fault, fault_reason 
FROM water_readings 
WHERE recorded_at >= '2022-01-01 05:00:00' AND recorded_at <= '2022-01-01 09:15:00.999999';

**Expected Result:**  
All rows should have `sensor_fault = True`.

**Actual Result:**  
All rows had sensor_fault = 1 (equal to True) as well as their fault_reason

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/b763e4b3-e02f-423b-973c-94f01d19179a" />


## 5. Status Validation

**Description:**  
Verify handling of missing, invalid, and mismatched status values

**Rows Tested:**  

- `2022-01-01 10:00:00`  
- `2022-01-01 10:15:00`  
- `2022-01-01 10:30:00`  
- `2022-01-01 10:45:00`  

**Query Used:**  
SELECT recorded_at, turbidity_ntu, status, sensor_fault, fault_reason 
FROM water_readings 
WHERE recorded_at >= '2022-01-01 10:00:00' AND recorded_at <= '2022-01-01 10:45:00.999999';

**Expected Result:**  
Statuses should be corrected and `sensor_fault = True`

**Actual Result:**  
Statuses were indeed corrected and sensor fault was flagged 

<img width="600" height="150" alt="image" src="https://github.com/user-attachments/assets/a3aff4dc-ad0c-43b6-964e-386237e47092" />

## 6. Alert Flag Validation

**Description:**  
Verify that alert flags must be 0 or 1

**Rows Tested:**  

- `2022-01-01 11:00:00`  
- `2022-01-01 11:15:00`  
- `2022-01-01 11:30:00`  
- `2022-01-01 11:45:00`  
- `2022-01-01 12:00:00`  

**Query Used:**  
SELECT recorded_at, alert_triggered, alert_ph, alert_turbidity, alert_turbidity_crit, alert_conductivity, sensor_fault, fault_reason 
FROM water_readings 
WHERE recorded_at >= '2022-01-01 11:00:00' AND recorded_at <= '2022-01-01 12:00:00.999999';

**Expected Result:**  
Rows should have `sensor_fault = True` due to invalid alert flags

**Actual Result:**  
Sesnor fault was correctly flagged as True and the fault reasons were all correct to the issue, with the dodgy alert being changed to 0

<img width="600" height="150" alt="image" src="https://github.com/user-attachments/assets/d1362fab-57fb-4f67-894e-676cc7a1f949" />

## 7. Invalid Site IDs

**Description:**  
Verify that rows with invalid site IDs are skipped

**Rows Tested:**  

- `2022-01-01 12:15:00`  

**Query Used:**  
SELECT * FROM water_readings WHERE recorded_at LIKE '2022-01-01 12:15:00%';

**Expected Result:**  
No rows returned

**Actual Result:**  
No rows were returned

<img width="300" height="100" alt="image" src="https://github.com/user-attachments/assets/771c547e-2a09-421a-bcdf-e5f6ad38959e" />

## 8. Invalid Timestamps

**Description:**  
Verify that invalid timestamps are removed before import

**Query Used:**  
SELECT * FROM water_readings WHERE recorded_at IS NULL;

**Expected Result:**  
No rows returned.

**Actual Result:**  
No rows were returned

<img width="300" height="110" alt="image" src="https://github.com/user-attachments/assets/63ece759-a916-47d0-8b39-2aa3afff7ca5" />


## 9. Duplicate Readings

**Description:**  
Verify that duplicate readings are ignored

**Rows Tested:**  

- `2022-01-01 12:30:00`  

**Query Used:**  
SELECT recorded_at, COUNT(*) FROM water_readings WHERE recorded_at LIKE '2022-01-01 12:30:00%' GROUP BY recorded_at;

**Expected Result:**  
Count should be 1

**Actual Result:**  
Only 1 reading was stored correctly

<img width="600" height="100" alt="image" src="https://github.com/user-attachments/assets/28b5064e-38b2-46e2-82b0-a830548b1d8b" />


## Conclusion

All the tests behaved as expected, confirming that the validation logic correctly enforces data rules while safely handling invalid and missing inputs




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


**Note: This custom CSV validation data was created with the help of Copilot to save time, under the amber assignment rating for AI use**

## Test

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


# Conclusion of Section

This section shows how validation was considered across the backend rather than only in one part of the system. Validation was added during CSV import, alert generation and database storage to make sure incorrect or unrealistic data did not affect the dashboard or produce misleading alerts.

A large part of the testing focused on edge cases and bad inputs, especially since environmental sensor data is often incomplete or can sometimes be  unreliable in real systems. We tested things like impossible readings, duplicate rows, invalid timestamps, and broken status values to make sure the backend handled them safely instead of crashing or storing bad data.


Although the project did not include accounts or authentication, there was still consideration of security through careful validation and safe handling of invalid data. Imported readings were checked before being stored and database relationships were enforced so faulty or inconsistent data could not silently affect the dashboard. This helped keep the system reliable and reduced the chance of misleading readings appearing in alerts or historical trends

