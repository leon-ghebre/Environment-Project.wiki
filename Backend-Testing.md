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


***

# Testing - Export Endpoint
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



***


# Testing - /GET Alerts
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



