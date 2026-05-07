# Testing - GET/sites
* Date: 04/05/26
* Branch: backend-feature-6-implement-GET/sites
* Tester: Leon

## Manual Test
* Test: Valid Request
* Input: GET /sites
* Expected: ["site_downstream", "site_reservoir", "site_upstream"]
* Actual: ["site_downstream", "site_reservoir", "site_upstream"]
* Pass/Fail: Pass

<img width="902" height="221" alt="Screenshot 2026-05-04 at 04 38 06" src="https://github.com/user-attachments/assets/e3f0ccd5-3161-4b12-8199-727f7a290278" />

Notes: I tested this manually via Codespaces port forwarding on live Flask server with 499 row sample dataset imported. The response is correctly sorted alphabetically.

## Unit Tests:
* tests/test_sites.py
* Ran command: pytest tests/test_sites.py -v
* Result: 4/4 passed

* test_get_sites_returns_200 - Endpoint returns HTTP 200 - Pass
* test_get_sites_returns_list - Response is a JSON array - Pass
* test_get_sites_returns_correct_codes - Correct site codes present in response - Pass
* test_get_sites_returns_sorted - Site codes returned in alphabetical order - Pass
<img width="556" height="221" alt="Screenshot 2026-05-04 at 04 47 09" src="https://github.com/user-attachments/assets/35626ef6-3a6e-4f24-8508-de517227d28e" />

## Link to persona

The /sites endpoint mainly supported Jack Wilshere’s need to compare readings across multiple monitoring locations, linking to US01. The tests checked that all monitoring sites were returned correctly and in a consistent alphabetical order so they could be displayed properly on the dashboard. This was important because the frontend depends on the site list to allow researchers to move between locations easily when comparing and analysing environmental patterns


***

# Testing - GET/export Endpoint
* Date: 4/5/26
* Branch: backend-feature-issue-16-export-csv
* Tester: Jay

## Manual Tests

## Test 1 - Full Site Export

**Description:**  
Test that exporting all data for a valid site downloads a CSV file correctly

**Request:**  `.../export?site_code=site_upstream`

**Expected Result:**  
- CSV file downloads in browser  
- Filename: `water_quality_site_upstream.csv`  
- Contains all records for the selected site  

**Actual Result:**
- CSV downloaded successfully

<img width="940" height="188" alt="image" src="https://github.com/user-attachments/assets/8f8fe8ac-2998-48a0-92f1-35bf21b7bcd9" />

- 70078 rows of data was exported for site_upstream which matches the water_quality.csv data 

<img width="300" height="150" alt="image" src="https://github.com/user-attachments/assets/4dc73660-e021-4dbe-981f-2296353231b5" />

<img width="300" height="150" alt="image" src="https://github.com/user-attachments/assets/34e2ae55-11ec-48e7-a953-090a0bac069d" />


- Formatting was perfect

<img width="940" height="174" alt="image" src="https://github.com/user-attachments/assets/452b1e95-2679-427c-9a58-d969290e0f2d" />

## Test 2 - Date Range Export

**Description:**  
Test that filtering by start and end dates returns only data within that range

**Request:**  
`/export?site_code=site_upstream&start=2023-01-01&end=2023-06-30`

**Expected Result:**  
CSV file downloads with only records between the selected dates

**Actual Result:**  

- CSV downloaded successfully 

<img width="940" height="122" alt="image" src="https://github.com/user-attachments/assets/5ebfa0ae-95a0-4f70-8bba-0d3c5af93820" />

- Data was filtered correctly

<img width="940" height="124" alt="image" src="https://github.com/user-attachments/assets/35597a56-e2f1-437d-a2c0-b232d2cfe38b" />


## Test 3 - Missing site_code

**Description:**  
Test that the endpoint returns an error when site_code is not provided

**Request:**  
`/export`

**Expected Result:**  
400 error with message "site_code is required"

**Actual Result:**  
Correct error returned 

<img width="940" height="223" alt="image" src="https://github.com/user-attachments/assets/5f38083d-9642-4ab9-b640-7d938ee63f74" />



## Test 4 - Invalid start date format

**Description:**  
Test that an invalid start date format is rejected

**Request:**  
`/export?site_code=site_upstream&start=01-01-2023`

**Expected Result:**  
400 error with message "start must be YYYY-MM-DD"

**Actual Result:**  
Correct error returned 

<img width="940" height="179" alt="image" src="https://github.com/user-attachments/assets/aacc958d-4196-4695-aead-d3498162a42b" />



## Test 5 - Invalid end date format

**Description:**  
Test that an invalid end date format is rejected

**Request:**  
`/export?site_code=site_upstream&end=30-06-2023`

**Expected Result:**  
400 error with message "end must be YYYY-MM-DD"

**Actual Result:**  
Correct error returned 

<img width="940" height="177" alt="image" src="https://github.com/user-attachments/assets/9feb2985-ae5e-4c3b-9f5d-87c046eb2715" />



## Test 6 - Non existent site

**Description:**  
Test that requesting a site that does not exist returns no data

**Request:**  
`/export?site_code=invalid_site`

**Expected Result:**  
404 error with message "no data found for selected filters"

**Actual Result:**  
Correct error returned with status 404

**Evidence:**  

<img width="940" height="169" alt="image" src="https://github.com/user-attachments/assets/3339ceb6-51bc-4ba6-abed-e621d0221552" />



## Test 7 - No data in selected date range

**Description:**  
Test that a valid site with no data in the selected date range returns no results

**Request:**  
`/export?site_code=site_upstream&start=2099-01-01&end=2099-12-31`

**Expected Result:**  
404 error with message "no data found for selected filters"

**Actual Result:**  
Correct error returned 

<img width="940" height="195" alt="image" src="https://github.com/user-attachments/assets/9bbacd9c-402b-46a6-bcd5-9042db3d980c" />

## Unit Tests

- file: tests/test_export.py
- branch: backend-issue-55-add-pytests-for-get-export
- Ran command: pytest tests/test_export.py -v

Results:
* test_export_returns_200 - Endpoint returns HTTP 200 for valid export request - Pass
* test_export_returns_csv_content_type - Response is returned as CSV content - Pass
* test_export_returns_attachment_filename - Response includes downloadable CSV filename - Pass
* test_export_returns_csv_header - CSV header matches expected export columns - Pass
* test_export_returns_csv_rows - CSV contains expected reading rows - Pass
* test_export_orders_rows_by_timestamp_ascending - Readings returned oldest first - Pass
* test_export_filters_by_start_date - start date filter excludes older readings - Pass
* test_export_filters_by_end_date - end date filter excludes newer readings - Pass
* test_export_filename_includes_date_filters - Filename includes selected date filters - Pass
* test_export_missing_site_code_returns_400 - Missing site_code returns HTTP 400 - Pass
* test_export_invalid_start_date_returns_400 - Invalid start date returns HTTP 400 - Pass
* test_export_invalid_end_date_returns_400 - Invalid end date returns HTTP 400 - Pass
* test_export_no_data_returns_404 - No matching data returns HTTP 404 - Pass
* 13/13 tests passed

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/da646c59-5907-44fe-b08a-aec3d41e7722" />

## Link to Persona

The /export endpoint linked directly to US 04, where Jack Wilshere needed to export the water quality monitoring datasets for use in external research tools. Most of the testing focused on whether the CSV output was actually usable in practice. I checked that the correct readings were exported when filters were applied and that the downloaded files still contained the timestamps and measurement values needed for analysis. We also tested bad inputs like invalid dates and missing site codes so the endpoint failed cleanly instead of returning misleading data. The acceptance criteria's for US 04 all successfully were met which helps researchers like Jack


***


# Testing - GET /alerts
* Date: 4/5/26
* Branch: backend-feature-issue-13-alerts
* Tester: Jay

## Manual Tests

## Test 1 - Get All Alerts

**Description:**  
Test that the endpoint returns all alert events from the database

**Request:**  
`.../alerts`

**Expected Result:**  
Returns a 200 response with a JSON list of alert objects

Each alert should include fields such as `site_code`, `site_name`, `timestamp`, `alert_type`, `severity`, `message`, `value`, `unit`, and `source_reading_id`

**Actual Result:**  

- All alerts are correctly returned (note \u00b5S/cm does equal microSiemens per centimeter in unicode)

<img width="940" height="525" alt="image" src="https://github.com/user-attachments/assets/aae9d8ae-04e3-49b8-9fcd-8086aa6cbae1" />

## Test 2 - Filter Alerts by Site

**Description:**  
Test that alerts can be filtered by a valid monitoring site

**Request:**  
`/alerts?site_code=site_upstream`

**Expected Result:**  
Returns a 200 response containing only alerts for site_upstream

**Actual Result:**  

- Only upstream sites are returned successfully

<img width="2377" height="600" alt="image" src="https://github.com/user-attachments/assets/bea7e6e8-f19a-4175-9007-a0d09c4ebc90" />


## Test 3 - Filter Alerts by Severity

**Description:**  
Test that alerts can be filtered by severity

**Request:**  
`/alerts?severity=critical`

**Expected Result:**  
Returns a 200 response containing only alerts where severity is critical

**Actual Result:**  

- Only critical alerts are responded with successfully

<img width="2079" height="600" alt="image" src="https://github.com/user-attachments/assets/fd79019d-be65-4e8d-855a-e4a32a1c50bb" />


## Test 4 - Filter Alerts by Site and Severity

**Description:**  
Test that multiple filters can be applied together

**Request:**  
`/alerts?site_code=site_upstream&severity=warning`

**Expected Result:**  
Returns a 200 response containing only warning alerts for site_upstream

**Actual Result:**  
- Only warning alerts for the upstream site are returned with no criticals

<img width="2314" height="600" alt="image" src="https://github.com/user-attachments/assets/0bcd2e03-5f3a-479a-985d-36032fe8aa06" />


## Test 5 - Filter Alerts by Date Range

**Description:**  
Test that alerts can be filtered by start and end dates

**Request:**  
`/alerts?start=2023-01-01&end=2023-06-30`

**Expected Result:**  
Returns a 200 response containing only alerts where the alert timestamp is within the selected date range

**Actual Result:**  

- Only alerts within the selected date range are correctly returned

<img width="1200" height="500" alt="image" src="https://github.com/user-attachments/assets/a081dc05-5c7f-4f06-a7ed-4ad2d3c44986" />


## Test 6 - Invalid Site Code

**Description:**  
Test that the endpoint rejects a site code that does not exist

**Request:**  
`/alerts?site_code=invalid_site`

**Expected Result:**  
Returns a 400 response with the error message "Invalid site_code"

**Actual Result:**  

- An error message rightfully says invalid site_code

<img width="600" height="150" alt="image" src="https://github.com/user-attachments/assets/9873f808-4c6f-433b-b942-f8913a1ef927" />


## Test 7 - Invalid Severity

**Description:**  
Test that the endpoint rejects an unsupported severity value

**Request:**  
`/alerts?severity=normal`

**Expected Result:**  
Returns a 400 response with the error message "Invalid severity"

**Actual Result:**  

- An 400 response is correctly returned with invalid severity

<img width="600" height="150" alt="image" src="https://github.com/user-attachments/assets/66c3fe5e-7638-4446-86e2-8b4e6d4af06d" />

## Test 8 - Invalid Start Date

**Description:**  
Test that the endpoint rejects an invalid start date

**Request:**  
`/alerts?start=not-a-date`

**Expected Result:**  
Returns a 400 response with the error message "Invalid start date"

**Actual Result:**  

- Error returned with correct invalid start date message

<img width="600" height="150" alt="image" src="https://github.com/user-attachments/assets/d0cb5489-4ae3-4f77-af9e-37797f75573e" />



## Test 9 - Invalid End Date

**Description:**  
Test that the endpoint rejects an invalid end date

**Request:**  
`/alerts?end=not-a-date`

**Expected Result:**  
Returns a 400 response with the error message "Invalid end date"

**Actual Result:**  

- Returned with error message correctly saying invalid end date

<img width="600" height="150" alt="image" src="https://github.com/user-attachments/assets/08597d5c-01f2-4793-a6b2-8e4c14f71505" />


## Test 10 - No Matching Alerts (Empty List)

**Description:**  
Test that when no alerts match the given filters, the endpoint returns an empty list instead of an error

**Request:**  
`/alerts?site_code=site_upstream&severity=critical&start=2099-01-01&end=2099-12-31`

**Expected Result:**  
Returns a 200 response with an empty list 

**Actual Result:**

- An empty list is correctly returned

<img width="750" height="100" alt="image" src="https://github.com/user-attachments/assets/cb5a6542-9de6-46c0-934b-a36f2e01eac2" />


## Unit Tests

- file : tests/test_alerts.py
- branch: backend-issue-53-testing-add-pytests-for-get-alerts
- Ran command: pytest tests/test_alerts.py -v

Results:
* test_alerts_returns_200 - Endpoint returns HTTP 200 - Pass
* test_alerts_returns_list - Response is a JSON list - Pass
* test_alerts_returns_required_fields - All expected alert fields present in response - Pass
* test_alerts_returns_alerts_newest_first - Alerts returned in descending timestamp order - Pass
* test_alerts_filters_by_site_code - site_code filter returns only matching site alerts - Pass
* test_alerts_invalid_site_code_returns_400 - Invalid site_code returns HTTP 400 - Pass
* test_alerts_filters_by_warning_severity - severity=warning returns only warning alerts - Pass
* test_alerts_filters_by_critical_severity - severity=critical returns only critical alerts - Pass
* test_alerts_invalid_severity_returns_400 - Invalid severity returns HTTP 400 - Pass
* test_alerts_filters_by_start_date - start date filter excludes older alerts - Pass
* test_alerts_filters_by_end_date - end date filter excludes newer alerts - Pass
* test_alerts_invalid_start_date_returns_400 - Invalid start date returns HTTP 400 - Pass
* test_alerts_invalid_end_date_returns_400 - Invalid end date returns HTTP 400 - Pass
* test_alerts_returns_value_and_unit - Sensor value and unit returned correctly for alert type - Pass
* 14/14 tests passed


<img width="550" height="250" alt="image" src="https://github.com/user-attachments/assets/5af070de-e823-4804-bd39-92d3949b9c1d" />


## Link to persona

The /alerts endpoint linked mainly to US08, US09, and US11 because both Lebo Xhosa and George Weah depended on clear contamination warnings. A lot of the testing was based around filtering alerts properly and making sure invalid parameters returned proper errors. This was important because George needed to prioritise critical risks quickly, while Lebo needed simple warning information without having to interpret raw sensor readings




***

# Testing - /GET Latest
* Date: 5/5/26
* Branch: backend-feature-issue-7-get-latest
* Tester: Jay

## Manual Tests

## Test 1 - Get Latest Reading (A Valid Site)

**Description:**  
Test that the endpoint returns the most recent water quality reading for a valid site

**Request:**  
`/latest?site_code=site_upstream`

**Expected Result:**  
Returns a 200 response with a JSON object containing the latest reading

Latest site_upstream response in the water_quality.csv file:

31/12/2023 23:00 | site_upstream | 7.39 | 8.63 | 86.6 | 14.94 | 800 | 452 | warning | 1 | 0 | 1 | 0 | 0 | 17.79 | 97.1 | 11.28
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --

Each response should include fields such as:
`site_code`, `name`, `description`, `recorded_at`, `ph`, `turbidity_ntu`, `conductivity_uS_cm`, `water_temperature_c`, `water_level_cm`, `status`, `alert_triggered`, `sensor_fault`, `fault_reason`

**Actual Result:**  

- Latest reading was returned successfully  
- Values returned match the ones of the latest sites reading in the CSV file

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/7c304606-8fc5-4960-909e-760cce41686e" />

## Test 2 - Missing site_code Parameter

**Description:**  
Test that the endpoint returns an error when no site_code is provided

**Request:**  
`/latest`

**Expected Result:**  
Returns a 400 response with an error message


**Actual Result:**  

- Correct error message returned telling that a site_code is required

<img width="650" height="200" alt="image" src="https://github.com/user-attachments/assets/8d273a5d-032d-4f84-800c-bba67d17ddda" />


## Test 3 - Invalid site_code

**Description:**  
Test that the endpoint handles an invalid site code

**Request:**  
`/latest?site_code=invalid_site`

**Expected Result:**  
Returns a 400 response with an error message


**Actual Result:**  

- Correct error message returned that the site is invalid

<img width="650" height="200" alt="image" src="https://github.com/user-attachments/assets/e868f7ca-241f-49a1-ad51-8c57ab3c58ff" />



## Test 4 - No Readings for Valid Site

**Description:**  
Test that the endpoint handles a valid site with no readings in the database

For the purposes of this test, because there are only 3 valid sites, I got rid of all the `site_reservoir` readings so could test a valid site that has no readings

**Request:**  
`/latest?site_code=site_reservoir`

**Expected Result:**  
An error is returned saying the chosen site has no readings available


**Actual Result:**  

- Correct error message returned that there are no readings available for the valid site of site_reservoir

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/08c7df8e-52f9-4846-8599-9272b8cdae0a" />

## Unit Tests

- branch: issue-51-add-pytests-for-get-latest
- file: tests/test_latest.py
- Ran command: pytest tests/test_latest.py -v

Results:
* test_latest_returns_200 - Endpoint returns HTTP 200 for valid site - Pass
* test_latest_returns_required_fields - Response contains all expected fields - Pass
* test_latest_returns_correct_site_code - Correct site_code returned in response - Pass
* test_latest_returns_most_recent_reading - Returns newest reading not older reading - Pass
* test_latest_missing_site_code_returns_400 - Missing site_code returns HTTP 400 - Pass
* test_latest_invalid_site_code_returns_400 - Invalid site_code returns HTTP 400 - Pass
* test_latest_valid_site_with_no_readings_returns_404 - Valid site with no readings returns HTTP 404 - Pass
* 7/7 tests passed

<img width="600" height="150" alt="image" src="https://github.com/user-attachments/assets/80a76fea-aacf-4f4a-8170-0fde6e9cdff8" />


## Link to persona

The /latest endpoint was mainly designed around Lebo’s need for simple and immediate information while working outdoors. The tests checked that the newest reading was always returned correctly and that invalid or missing site codes produced clear errors instead of crashing the system

***

# Testing - GET/summary Endpoint
# Testing - Summary Endpoint
* Date: 6/5/26
* Branch: backend-feature-issue-8-GET/summary
* Tester: Leon

## Manual Tests

### Test 1 - Get Summary for Valid Site
* Description: Test that the endpoint returns the latest core water quality metrics for a valid site in a simplified low bandwidth response
* Request: /summary?site_code=site_upstream
* Expected: 200 response with JSON object containing only core fields: site_code, recorded_at, ph, turbidity_ntu, conductivity_uS_cm, water_temperature_c, status, alert_triggered. Weather columns, fault columns and individual alert flags should NOT be present.
* Actual:
<img width="410" height="220" alt="Screenshot 2026-05-06 at 06 21 06" src="https://github.com/user-attachments/assets/022a6fad-744d-4eb7-a030-d67e662f0aa7" />

* Pass/Fail: Pass

### Test 2 - Missing site_code Parameter
* Description: Test that the endpoint returns an error when no site_code is provided
* Request: /summary
* Expected: 400 response with error message "site_code is required"
* Actual: 
<img width="521" height="110" alt="Screenshot 2026-05-06 at 06 27 04" src="https://github.com/user-attachments/assets/1bd896aa-af1e-4713-bd42-a16ed00a686f" />

* Pass/Fail: Pass

### Test 3 - Invalid site_code
* Description: Test that the endpoint handles an invalid site code that does not exist in the database
* Request: /summary?site_code=fake_site
* Expected: 400 response with error message "invalid site_code: fake_site"
* Actual: 
<img width="520" height="158" alt="Screenshot 2026-05-06 at 06 27 31" src="https://github.com/user-attachments/assets/8717e697-ef1a-4496-8974-2f2efdc9ec49" />

* Pass/Fail: Pass

### Test 4 - Verify Low Bandwidth Response
* Description: Test that the summary endpoint returns significantly fewer fields than /latest, confirming it is suitable for low bandwidth use. This directly addresses Lebo Xhosa's connectivity constraint — he needs the minimum data necessary to make an irrigation decision
* Request 1: /summary?site_code=site_upstream
* Expected: /summary returns 8 fields. 
* Actual: 
<img width="683" height="279" alt="Screenshot 2026-05-06 at 06 28 06" src="https://github.com/user-attachments/assets/fb7daab0-24c3-4813-8cd7-5c748f579602" />

* Pass/Fail: Pass

### Test 5 - Verify Returns Most Recent Reading
* Description: Test that /summary returns the most recent reading for the site and not an older one
* Request: /summary?site_code=site_upstream
* Expected: recorded_at should match the latest timestamp for site_upstream in the dataset
* Actual: Returned the latest reading correctly
<img width="739" height="322" alt="Screenshot 2026-05-06 at 06 29 52" src="https://github.com/user-attachments/assets/5ff31537-ed69-476b-9138-4d8334a212eb" />

* Pass/Fail: Pass

## Unit Tests

* File: tests/test_summary.py
* Ran command: pytest tests/test_summary.py -v
* Result: 8/8 passed
* test_summary_returns_200 - Endpoint returns HTTP 200 - Pass
* test_summary_returns_correct_site_code - site_code correct in response - Pass
* test_summary_returns_latest_reading - Returns most recent reading not an older one - Pass
* test_summary_returns_required_fields - All 8 required fields present in response - Pass
* test_summary_excludes_weather_and_fault_fields - Weather and fault fields excluded for low bandwidth - Pass
* test_summary_missing_site_code_returns_400 - Missing param returns 400 - Pass
* test_summary_invalid_site_code_returns_400 - Invalid param returns 400 - Pass
* test_summary_invalid_site_code_returns_error_message - Error response shape correct - Pass

<img width="1266" height="268" alt="Screenshot 2026-05-06 at 06 39 44" src="https://github.com/user-attachments/assets/db6d69cf-608a-4bec-919c-2e7f4bceafbf" />


## Link to persona

The /summary endpoint was strongly influenced by US07, where Lebo Xhosa needed a simple dashboard showing whether water was safe or unsafe without needing to interpret large amounts of technical data. The tests checked that only essential fields were returned and that unnecessary weather and fault data were excluded, helping keep the response simple for a low bandwidth use




# Testing - GET /timeseries

* Date: 06/05/26
* Branch: backend-feature-issue-11-get-timeseries
* Tester: Leon


## Unit Tests

* File: tests/test_timeseries.py
* Ran command: pytest tests/test_timeseries.py -v
* Result: 14/14 passed

* test_timeseries_returns_200 - Endpoint returns HTTP 200 with valid params - Pass
* test_timeseries_returns_list - Response is a JSON array - Pass
* test_timeseries_returns_correct_fields - Each object contains recorded_at, avg, min, max - Pass
* test_timeseries_daily_aggregation - freq=D returns one row per day - Pass
* test_timeseries_hourly_aggregation - freq=h returns one row per hour with no empty NaN buckets - Pass
* test_timeseries_excludes_sensor_fault_rows - Faulty readings are excluded from aggregation - Pass
* test_timeseries_default_metric_is_ph - Defaults to ph when no metric provided - Pass
* test_timeseries_default_freq_is_daily - Defaults to daily when no freq provided - Pass
* test_timeseries_date_range_filter - Only returns data within the selected date range - Pass
* test_timeseries_missing_site_code_returns_400 - Missing site_code returns 400 - Pass
* test_timeseries_invalid_site_code_returns_400 - Invalid site_code returns 400 - Pass
* test_timeseries_invalid_metric_returns_400 - Invalid metric returns 400 - Pass
* test_timeseries_invalid_freq_returns_400 - Invalid frequency returns 400 - Pass
* test_timeseries_no_data_in_range_returns_404 - Date range with no data returns 404 - Pass
<img width="1255" height="234" alt="Screenshot 2026-05-06 at 07 30 01" src="https://github.com/user-attachments/assets/85ae4f28-742e-4dad-93c6-62e1ba72e9bd" />


## Link to persona

The /timeseries endpoint linked mainly to US03 and US10, where both Jack Wilshere and George Weah needed to investigate historical water quality trends over time. Testing covered aggregation, filtering, invalid parameters, and missing data handling to make sure the frontend trend charts were based on accurate backend calculations   





***

# Testing - Streaming Simulation (simulate_stream.py)

* Date: 06/05/26
* Branch: backend-feature-issue-47-simulate-streaming
* Tester: Leon

## Manual Tests

### Test 1 - Script Runs and Imports Batches
* Description: Test that the script starts correctly, creates database tables if needed, and imports rows in batches with a delay between each one
* Command: python -m scripts.simulate_stream
* Expected: Script prints batch progress every 5 seconds showing 100 rows imported per batch
* Actual: Correct output shown:
<img width="1139" height="258" alt="Screenshot from 2026-05-06 17-57-31" src="https://github.com/user-attachments/assets/d4491401-370b-4032-bef4-82b56e7ac5ec" />

* Pass/Fail: Pass




***


## Continuous Integration in Github Actions

Github Actions was added during the later stages of backend development to automatically run the pytest tests whenever changes were pushed or pull requests were opened. Earlier backend work was tested manually while the main routes and validation logic were still being built, but once more automated tests had been added it made sense to integrate them into a CI workflow as well.

This was useful because a lot of the backend routes depended on similar filtering and validation logic, so changing one area could sometimes affect something else without immediately noticing. Running the tests automatically helped catch issues earlier and made it easier to check that existing functionality still worked after new changes were merged.

The workflow was mainly used alongside the automated tests for:

- /latest
- /alerts
- /export

These checks were good proof in our pull requests that the tests were successful

Also, the Github Actions checks could be viewed directly on pull requests and in the repository Actions tab, making it easier to confirm whether backend changes had passed the automated tests before merging 

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/6d8db853-8454-43e6-afba-a1312f9b9666" />

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/bb166b41-1a50-40d7-994c-c33c342a602a" />









***


## Overall link to personas


Overall, the backend tests were designed around the actual user needs identified during the early project stages. Lebo’s requirements influenced testing around summaries, latest readings, and alerts, while Jack’s requirements influenced exports, filtering, and historical analysis. George’s stories mainly influenced alert severity handling and contamination monitoring. Because of this, the testing was not just about checking whether the endpoints worked, but also whether the system was actually useful for the different users and the decisions they needed to make