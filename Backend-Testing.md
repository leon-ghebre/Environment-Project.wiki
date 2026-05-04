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
