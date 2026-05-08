# Integration Testing

These tests were used to check that the different parts of the system worked together properly, including the frontend, backend routes, database queries, alerts system, graphs, filtering, and CSV export features

The tests were also linked back to the personas and user stories so the testing stayed focused on actual user needs rather than only technical behaviour

***

## Test 1 - Dashboard Site Selection

**Description:**  
Checks that changing the selected monitoring site updates the whole of the main dashboard, including the latest readings and trend graph

**Persona / User Story Link:**  
Supports a farmer like Lebo, who needs to compare different water sources quickly, and a researcher like Jack, who needs to view readings from multiple monitoring sites. Links to US01 and US07 

**Expected Result:**  
When a different site is selected, the latest sample time, pH, turbidity, water level, water temperature, and trend graph should update to match that site

**Success Criteria:**  
Pass if all displayed values and the graph update correctly for the selected site, with no old site data left visible

**Actual Result:**  
Changing the selected site updated the dashboard readings and trend graph corretcly

**Pass/Fail:** Pass


<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/ff0cbe20-d570-45f3-b378-154824415980" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/ccd3eae3-7b8d-4a84-aaea-e8837c917ce1" />

---

## Test 2 - Dashboard Hourly and Daily Trend View

**Description: **  
Checks that the main dashboard graph changes correctly when switching between the hourly and daily trend views

**Persona / User Story Link:**  
Supports a researcher like Jack and a public health officer like George, as both need to understand whether changes are short term fluctuations or longer term trends. Links to US03 and US10 

**Expected Result:**  
The graph should reload using the selected time grouping while keeping the selected site the same

**Success Criteria:**  
Pass if the chart updates correctly and does not crash or show broken data 

**Actual Result:**  
Switching between hourly and daily view updated the graph correctly while keeping the selected site the same

**Pass/Fail:** Pass

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/effcd8e8-d145-4503-b69e-754e44a07a44" />

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/b8c43077-b125-4565-b917-0bf8213b4def" />



---

## Test 3 - Navigation Between Main Pages

**Description: **  
Checks that the user can move between Dashboard, Alert Log, Advanced Graphs, and Export using the page seletcor easily

**Persona / User Story Link:**  
Supports all main users because each persona mainly uses different parts of the system. Lebo mainly needs the dashboard and alerts, George needs the alert log, and Jack needs advanced graphs and export 

**Expected Result:**  
Each selected page should load the correct interface and keep consistent styling and navigation

**Success Criteria:**  
Pass if every page opens correctly with no broken layout or navigation issue

**Actual Result:**  
The page selector successfully opened all pages without any issues

**Pass/Fail:** Pass

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/b5b1acb9-b824-4d87-9b52-145c207fbd8d" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/bd1562aa-8294-4a66-ac1a-9fa751e322a5" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/1fd3a893-b402-41e1-a20c-e6f411297fc5" />
<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/bb7e407b-8546-47b9-91ec-80d5c86ccace" />


---

## Test 4 - Alert Log Loads Stored Alerts

**Description: **  
Checks that alert events generated from water quality readings are displayed correctly in the Alert Log page

**Persona / User Story Link:**  
Supports a public health officer like George, who needs to quickly identify warning and critical contamination risks, and a farmer like Lebo, who needs obvious alerts before using unsafe water. Links to US08 and US09

**Expected Result:**  
The Alert Log should show total alerts, critical count, warning count, date period, and alert rows containing site, sensor, time, and severity

**Success Criteria:**  
Pass if alert totals and table rows load correctly from stored alert data

**Actual Result:**  
Was all loaded correctly

**Pass/Fail:** Pass

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/d9dac342-a594-49a5-a16f-2abbebe874d9" />


---

## Test 5 - Alert Site Filter

**Description:**  
Checks that filtering alerts by site updates the alert table and alert summary counts

**Persona / User Story Link:**  
Supports George, who may need to assess risk in a particular location, and Jack, who may need to investigate specific monitoring sites. Links to US02 and US09

**Expected Result:**  
Selecting Upstream, Downstream, or Reservoir should only show alerts from that site

**Success Criteria:**  
Pass if every visible alert row matches the chosen site and the total alert count updates correctly

**Actual Result:**  
Selecting a site updated the table and summary counts correctly and only displayed alerts from the chosen location

**Pass/Fail:** Pass


<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/1ac7d2fa-0fb7-4dba-bbf2-71ace204d2be" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/551db3ba-d00c-48a0-ba66-15d4c30d67e5" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/d8f46638-4505-470e-a848-6a3f9e08b84d" />


---

## Test 6 - Alert Severity Filter

**Description: **  
Checks that the severity filter correctly separates warning and critical alerts

**Persona / User Story Link:**  
Supports George, who needs to prioritise urgent contamination risks under time pressure. Links to US11

**Expected Result:**  
Selecting Warning should only show warning alerts. Selecting Critical should only show critical alerts

**Success Criteria:**  
Pass if the table only contains alerts with the selected severity and the high + medium severity counts update correctly

**Actual Result:**  
The severity filter updated correctly and only displayed alerts matching the selected severity

**Pass/Fail:** Pass

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/b58c796f-86a3-4b3f-8a7d-c7ab670d430f" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/8910c7e2-8304-4e0f-bee3-5685cbf4fee0" />


---

## Test 7 - Alert Sensor Filter

**Description: **  
Checks that sensor buttons filter the alert table by measurement type

**Persona / User Story Link:**  
Supports George and Jack, as both may need to investigate a specific contamination indicator such as turbidity or conductivity. Links to US09 and US10

**Expected Result:**  
Selecting only Conductivity should hide pH, turbidity, and water level alerts, and only show conductivity alerts
Vice versa for the rest and all other possible combinations
If no filters are selected then no data should be returned

**Success Criteria:**  
Pass if every visible row matches the selected sensor and the totals update to reflect the filtered result

**Actual Result:**  
Selecting a sensor filter updated the table correctly and only displayed matching alerts

**Pass/Fail:** Pass

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/7bb33e66-ce07-4028-9475-2c11ea85e9b3" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/02b8b868-7ee9-493d-8e30-f9382235d910" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/84f85b71-d046-40e9-b557-e6bc47b4f20d" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/76b25061-1ea9-4eb9-969b-2649fbcbac85" />

 
Note: While testing, one wording issue was noticed where the filter label of 'Water Level' and displayed result wording did not fully match, as 'Sensor Fault' was displayed.  The filtering still worked correctly, but the wording could potentially confuse users slightly

---

## Test 8 - Alert Date Range Filter

**Description: **  
Checks that alert results update when the user changes the date range.

**Persona / User Story Link:**  
Supports Jack and George because both need to investigate whether abnormal readings are isolated events or part of a developing trend. Links to US02 and US10 

**Expected Result:**  
Changing the From and To dates should update the alert table and the period shown at the top

**Success Criteria:**  
Pass if all visible alerts fall within the selected date range and no out of range alerts are show

**Actual Result:**  
Changing the date range updated the table and summary period correctly. Invalid or empty date ranges displayed no matching alerts rather than crashing the page

**Pass/Fail:** Pass

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/8d8df76b-e927-47f3-a8ac-e746a70cd104" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/345f3cc7-86e9-4c75-8e30-306900a86901" />

Note: When a from date is later than an end date, an error dosent occur and instead data is just displayed up until the end date 

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/9bd67484-f368-4804-9f06-64e6856d6cbb" />

Note: The date inputs prevent invalid dates from being typed manually, and also include a clickable calendar selector to make choosing dates easier

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/822bd44f-dedb-408f-ab8d-a3fe73376af4" />








---

## Test 9 - Advanced Graph Site and Sensor Selection

**Description: **  
Checks that the advanced graph uses the selected site, date range, and sensor choices together.

**Persona / User Story Link:**  
Supports a researcher like Jack, who needs to compare measurements and investigate patterns across different sites and sensor types. Links to US02 and US03.

**Expected Result:**  
Changing the site or selected sensors should update the graph to only show the chosen data
If no filters or valid filters are added then no data should be presented

**Success Criteria:**  
Pass if the graph legend and plotted data match the selected site and selected sensors

**Actual Result:**  
Changing the selected site and sensors updated the graph correctly and the legend matched the displayed data, with nothing being presented when no filters or valid filters were chosen

**Pass/Fail:** Pass

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/1a487753-bb74-4823-ad42-afcf3f70c09a" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/29aa8ea5-34f0-448c-9018-06ede1a73ffc" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/bd47cb7e-51a6-4ba2-b1fb-905a1bf1b72e" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/1b270ba7-e16f-40de-ab07-06210d64d538" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/fb2ffbdb-a1d2-4e56-8340-91426a4858bb" />







---

## Test 10 - Advanced Graph Type

**Description:**  
Checks that the same filtered data can be displayed using different chart types (line, bar and scatter)

**Persona / User Story Link:**  
Supports Jack, as different graph types can make environmental patterns easier to interpret. Links to US003

**Expected Result:**  
Switching between line, bar, and scatter should redraw the chart using the selected graph type while keeping the same filters and same data

**Success Criteria:**  
Pass if each graph type renders correctly and remains readable

**Actual Result:**  
All graph types rendered correctly and kept the same selected filters and data. The graph zoom feature also helped improve readability when multiple measurements were displayed together , especially with bar charts (on 3rd screenshot)

**Pass/Fail:** Pass


<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/e01083f0-4881-4c6d-ac35-596c898ac182" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/70a5d4cc-a715-4772-a92c-77d2062c6091" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/78517aee-dd11-42f3-8cf0-11f221e2d3fa" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/137284f4-c74a-446d-bcab-c079f35839cf" />






---

## Test 11 - CSV Export With Site and Date Filters

**Description:**  
Checks that the export page downloads a filtered CSV file based on the selected site and period

**Persona / User Story Link:**  
Supports a researcher like Jack, who needs to export filtered datasets for external analysis tools. Links to US04

**Expected Result:**  
Selecting a site and date range, then clicking Download CSV, should download a CSV containing the matching data only

**Success Criteria:**  
Pass if the CSV downloads successfully, includes timestamps, site IDs and measurement values, and only contains rows for the selected site and period

**Actual Result:**  
The CSV downloaded correctly and contained the expected filtered data and measurement values from the date period

**Pass/Fail:** Pass

<img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/316b1067-a6bd-4add-a9f9-450b8e4b5747" />
<img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/91412194-c195-470d-9ff6-6e62b58cb9cd" />


**Notes:**  
The exported filename did not include the selected site name, although the exported data itself was correctly filtered 

---

## Test 12 - Empty or No Data State

**Description:**  
Checks that the system handles filters that return no matching readings

**Persona / User Story Link:**  
Supports Jack and George because both rely heavily on filtering data, and the system should clearly explain when no data exists instead of appearing broken. Links to US02 and US09 

**Expected Result:**  
Selecting a date range or filter combination with no data should show a clear no data message

**Success Criteria:**  
Pass if the page remains usable, no crash occurs, and the user is clearly told there is no data available 

**Actual Result:**  
When no matching data existed, the page stayed usable and displayed an empty/no data state correctly 

**Pass/Fail:** Pass





<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/68b9aed8-b273-49e1-bb37-11c8db28e860" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/66e9b8db-ff64-4460-97de-290e34a0c3e8" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/f5ba51e5-b021-4bbd-adac-5543d74f4e20" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/ccdf46b4-b741-4c96-84eb-086cb02f3910" />


---

## Test 13 - Mobile / Responsive Layout

**Description:**  
Checks that the pages still work on a mobile or different layout to a PC, using Chrome Dev Tools to simulate this

**Persona / User Story Link:**  
Supports a farmer like Lebo, who may need to check water quality while away from a desktop. Links to US05 and US07

**Expected Result:**  
Dashboard cards, dropdowns, alert filters, graphs, and export controls should stack or resize properly

**Success Criteria:**  
Pass if the user can still navigate, filter, read key values, view alerts, and export data without the layout breaking

**Actual Result:**  
An iPad Mini and iPhone SE layout were used to simulate tablet and mobile devices accessing the system. On an iPad sized screen, the dashboard remained fully usable, with cards, filters, alerts, and navigation resizing correctly. Smaller devices such as the iPhone were still functional, although some features such as graphs became more cramped and harder to read due to the reduced screen space.

Offline behaviour was also tested using the browser device tools. While live graphs stopped updating without a connection, the latest dashboard readings and alert information still remained visible, helping support low connectivity use cases for users such as Lebo.

Although some responsive layout improvements could still be made, the main workflows of the system remained accessible and functional across different screen sizes.

**Pass/Fail:** Pass



<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/bb3d0ef7-21a9-4f25-8f0a-6fb22cb03eed" />
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/ef262b83-f9e1-4134-bd49-422258979e45" />
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/adbdc98e-d383-4e35-aeb3-45419433a897" />
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/2e44a49e-fc3c-4ddc-8852-0ae1369153ff" />
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/90f5a216-4180-486c-9705-e2e38b5281ac" />





---

## Overall Result


Overall, the integration testing showed that the main workflows of the system worked correctly across the frontend, backend, database, alerts system, graph rendering, filtering, and CSV export functionality.

The testing also helped identify a few smaller usability issues, mainly around wording consistency, mobile graph readability, and export filename formatting. These did not affect the core functionality of the system, but were recorded as possible future improvements.

By linking the tests back to personas and user stories, the testing stayed focused on real user workflows rather than only the technicalities


# UX Testing

As well as integration testing, some UX testing was also carried out to see how real users interacted with the system and whether the pages were actually easy to use. The aim of these tests was not just to check if features worked, but also to see how users naturally navigated the site, understood the data, used filters, and reacted to different layouts and workflows, as well as their thoughts and feelings.

The UX tests were based around realistic tasks linked to the project personas and user stories, such as analysing trends and filtering alerts. Notes were recorded during testing based on navigation behaviour, comments made by the participant, any confusion or mistakes noticed, and overall feedback about the interface.

The tests below focus more on the overall usability and user experience of the system


***


# UX Test 1 - Technical User / Researcher Style User (P1)

This UX test was carried out using a more technical style user, similar to the Jack Wilshere researcher persona. The participant was comfortable using dashboards, graphs, filters, and exported datasets, so the main focus was on workflow, readability, graph usability, and how easy the system was to analyse data with.

---

## Task 1 - Investigating Water Quality Trends

### Task

The participant was asked to investigate trends and compare measurements using the Advanced Graphs page, including changing sensors, graph types, and interacting with the graph itself

### Observations and Notes

- The participant immediately navigated to the Advanced Graphs page without needing instructions and found it within a few seconds
- They said the colour coding worked really well between the filters and graph lines, making the graph easier to understand

> "Its very easy to filter things by the sensors, the colour coding is really good and translates well to the graph with the lines"

- When lots of measurements were shown together, they noticed that some values such as light level could dominate the graph visually
- They liked that measurements could easily be turned on and off to reduce clutter and make smaller readings easier to analyse
- Different graph types were also tested, and they mentioned that bar charts sometimes made comparisons easier to understand
- The graph zoom feature was discovered naturally and was viewed very positively

> "Theres a lot of data so things can be hard to see in some cases, so its really good you can zoom in on the graph itself"

- They also liked that the graph automatically reset after zooming instead of needing a manual refresh
- Hover tooltips were used naturally to inspect more precise values
- The PNG export feature was also discovered without prompting and was viewed positively as it exported the graph and legend properly instead of needing screenshots (as shown below)

<img width="1126" height="380" alt="newplot" src="https://github.com/user-attachments/assets/01f1c2b3-9016-4bcd-ae0d-abbe60b635dd" />


### Feedback / Improvements

- The participant suggested that plotting multiple monitoring sites together could improve comparison workflows for researchers
- Overall the participant found the page clean, easy to use, and useful for analysing larger datasets


## Task 2 - Investigating Alert Data

### Task

The participant was asked to use the Alert Log page to investigate contamination risks using the different filters

### Observations and Notes

- The participant again found the page quickly without needing instructions
- They commented positively on the coloured filter buttons and said the colour scheme made the filters easier to understand
- Different filter combinations were tested naturally without any real confusion
- They particularly liked that the severity dropdown colour coded warning and critical alerts
- The participant also noticed the alert summary section at the top of the page and mentioned that it was useful for quickly understanding how many issues were present 
- While testing the sensor filters, they noticed that the "Water Level" filter displayed "Sensor Fault" within the results table
- Although the filtering itself worked correctly, they mentioned that this wording was slightly confusing regarding what the alert actually referred to

### Feedback / Improvements

- The participant suggested that the coloured severity styling used in the dropdown could also be applied within the alert results themselves, to stand out a bit more
- The wording inconsistency between "Water Level" and "Sensor Fault" was noted down as a possible future UX improvement

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/608f2871-e85c-4c78-b24b-be51e8de07b9" />

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/01ee4211-ca8b-40ea-bec2-d813dba40f0c" />




## Task 3 - Exporting Data

### Task

The participant was asked to export filtered water quality data using the Export page

### Observations and Notes

- The participant commented positively on the overall colour scheme and layout consistency of the system
- They successfully navigated to the Export page without assistance
- One thing they pointed out was that the export controls felt slightly small and positioned heavily to one side rather than more centrally on the page.
- The export settings themselves were easy to understand and use
- They first attempted to export the last 90 days of upstream data and were impressed that the CSV correctly contained only upstream site data
- However they then realised that the preset date range filter had not updated the exported data correctly
- The participant suggested that this should either be fixed or explained more clearly if preset ranges were only intended to export full site data 
- Custom date filtering was then tested and worked correctly, which the participant responded very positively to 
- The exported filename was also praised because it included the selected date period, making exported datasets easier to identify afterwards 

### Feedback / Improvements

- The preset quick range export filters were identified as an area needing refinement or clarification 
- The participant also suggested slightly improving the positioning and sizing of the export controls to make the layout feel more balanced 


<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/cfc14509-b5b3-42cb-bd8b-4fb310785244" />



---

# Overall UX Findings For P1

Overall, the participant found the system easy to navigate and straightforward to use, especially when working with larger datasets and graphs. Features such as the colour coded filters, graph interactions, hover tooltips, and export functionality were all viewed positively and suited the needs of a more technical user similar to the Jack Wilshere researcher persona.

This testing also helped identify a few smaller usability issues and possible future improvements. These included wording inconsistencies within the alerts page, readability when lots of measurements are displayed together, and improvements to the preset export date range filters. Although these issues did not stop the system from functioning correctly, documenting them helped highlight realistic refinements that could improve the user experience further in future versions of the project.



 
***


## UX Test 2 – Less Technical User (Similar to Lebo Xhosa) (P2)

This UX test was done with a less technical user to see how easy the system was to understand without much explanation beforehand. The testing mainly focused on the dashboard, alerts, mobile layout, and whether important information could be found quickly.

The participant was given tasks similar to how someone like Lebo might realistically use the system day to day, especially when checking whether water is safe to use or if there are any important alerts.

---

## Task 1 – Check Current Water Quality

### Task
The participant was asked to
- open the dashboard
- change monitoring sites
- check the latest readings
- use the graph to understand trends

### Notes and Observations
- Took a few seconds to find the monitoring site dropdown, but found it without help
- Said the layout was simple to read and the colours worked well throughout the dashboard
- Quickly understood the graph and noticed the hover feature almost immediately so they could inspect measurements more closely
- Liked being able to switch between hourly and daily graph views
- Mentioned that the dashboard felt clean and not overloaded with information
- Was not fully sure what measurements such as pH or turbidity actually meant in terms of water safety
- Asked what would count as a 'good' reading for each measurement, before noticing the threshold information underneath
- Suggested that stronger colour coding around the readings themselves could help users instantly understand if values are safe or unsafe without needing any technical knowledge

### Feedback and Improvements
The participant was able to understand and use the dashboard fairly quickly without needing instructions. The layout and graph interactions worked well, although clearer visual indicators around safe and unsafe readings could help less technical users understand the measurements faster without needing to know technical terms such as pH or turbidity


***


## Task 2 – Find Important Alerts

### Task
The participant was asked to:
- move to the Alert Log page
- filter alerts by severity and site
- investigate alerts from different sensors
- use the date filters

### Notes and Observations
- Moved to the Alert Log page fairly quickly
- Mentioned the menu selector could maybe be slightly bigger, although they also said their eyesight was not the best
- Understood the severity dropdown immediately and liked the colour coding
- Used the site and sensor filters without help
- Liked the clickable calendar selector because it meant dates did not need to be typed manually
- Mentioned, similar to the first participant, that it would be good if severity colours also appeared more clearly within the results table itself
- Said the alert table became slightly crowded when lots of alerts were shown
- Mentioned that the page felt slightly slow with larger amounts of data visible. Asked whether pages might help solve this issue and they said yes
- Liked the summary information at the top showing the number of alerts and said that probably explained why larger results took slightly longer to load
- Said the filtering system felt similar, if not easier, than filters used on online shopping websites

### Feedback and Improvements
The alert filtering system was easy to use and the colour coding helped make information stand out quickly. Some improvements around readability could still help, especially when large amounts of alert data are shown all at once


***


## Task 3 – Mobile / Smaller Screen Testing

### Task
The participant was shown the system using Chrome Dev Tools mobile simulation on an iPhone XR sized layout and asked to
- navigate between pages
- use filters
- view graphs and alerts
- test how the system behaved offline

### Notes and Observations
- An iPhone sized layout similar to the participantss own iPhone XR was used
- Immediately noticed that the graph area felt quite cramped on the smaller display
- Didnt seem to struggle navigating the system and in some cases actually appeared faster than on desktop
- Mentioned that buttons and filters being larger and more centralised made them easier to use on mobile
- Nothing appeared merged together or difficult to read
- Read information out loud while navigating, which suggested the pages were still easy to follow visually
- Only small issue noticed was on the alerts page where some severity text became slightly cut off on the smaller layout
- Offline mode was then enabled using browser tools where the participnt quickly realised the graphs weren't loading
- Said that for someone like them, the graphs were less important than the main dashboard information
- Felt that as long as the latest readings and alerts remained visible on the main page, the system was still useful
- Tried opening other pages while offline and noticed they no longer loaded properly
- Said that for a less technical user, this probably would not matter too much as long as the important information stayed available on the dashboard


<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/1ee72bba-ec9c-4ab7-8826-a2b5219d6b87" />
<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/8ff59a07-460b-4870-96ec-7dcfc8c76d44" />
<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/d9da9975-1d82-467a-822b-a5ecee0abf2b" />
<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/0b3e8619-1a1a-4f33-b172-a71378dbdbb1" />
<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/6d0b6941-2d6b-4248-b476-1b90b4284677" />


### Feedback and Improvements
The system remained usable on smaller mobile layouts, especially for simple workflows such as checking readings and alerts. Graphs became harder to read on very small screens and some alert text became slightly cramped, although the overall navigation and main dashboard information still remained accessible.


## Overall Feedback From UX Test 2

Overall, the less technical participant was still able to use the main parts of the system without needing much explanation. Features such as the colour coding, filtering, dropdowns, and simple dashboard layout helped make the system feel relaxed and easy to navigate

This testing also highlighted a few useful improvements that could make the system even clearer for non technical users, such as stronger visual indicators for safe and unsafe readings, slightly cleaner mobile graph layouts, and improvements to handling large alert tables. However despite this, the participant was still able to complete all main tasks successfully and understood for the most part the most important information the system was presenting



***




# UX Test 3 – Accessibility and Keyboard Navigation Testing (P3)

This UX test focused on accessibility features within the system, mainly looking at keyboard navigation and screen reader behaviour. The testing checked whether important workflows could still be completed without relying fully on a mouse

The aim was to see whether users could still move around the system, understand important information, as well as use the main features in an accessible way, so the app could be as inclusive as possible

---

## Task 1 – Keyboard Only Navigation

### Description
The participant was asked to navigate around the system using only the keyboard. This included:
- changing monitoring sites
- changing graph views
- moving between pages
- using filters
- exporting CSV data

The mouse was not used during this task.

### Notes and Observations
- Started by changing the monitoring site as the dropdown was immediately visible near the top of the dashboard
- Successfully changed sites and saw the dashboard update correctly
- Used Enter and arrow keys to move through dropdown options
- Successfully changed between hourly and daily trend graph views
- Managed to move between pages without issues
- Was able to export a custom date range CSV fairly easily using only keyboard controls
- The only main issue found was that the sensor filter buttons in the Alert Log and Advanced Graphs pages could not properly be toggled using keyboard navigation alone

### Feedback and Improvements
Most important workflows could still be completed successfully using keyboard only navigation. Dropdowns, page navigation, and exporting worked well, although sensor filter accessibility could still be improved for users relying only on keyboard input

<img width="900" height="155" alt="image" src="https://github.com/user-attachments/assets/1d80ee86-9542-42c6-80e1-82725146c4f9" />


---

## Task 2 – Screen Reader Testing

### Description
The participant used the NVDA screen reader to navigate around the dashboard and alerts pages. The testing focused on whether measurements, buttons, filters, and readings were announced clearly and in a sensible order 

### Notes and Observations
- All dashboard measurements and filter boxes were read out correctly
- The screen reader also announced safe ranges shown underneath the measurements
- Participant mentioned that it could still be slightly awkward hearing the measurement value and then separately hearing the safe range underneath
- Suggested it might be easier if the dashboard directly announced whether readings were safe or unsafe
- Graph content itself was not read out by the screen reader
- Sensor filters correctly announced both the sensor name and whether the filter was checked or unchecked
- If nothing was selected for a short period, the screen reader announced the number of alerts and selected date period automatically, which worked well
- Alert readings and table information were successfully read out

### Feedback and Improvements
The screen reader testing showed that most important dashboard and alert information remained accessible. Filters and readings were announced clearly, although graphs themselves were not accessible through screen reader navigation. More direct spoken feedback around safe and unsafe readings could also maybe improve usability further 

---

## Task 3 – Accessibility While Filtering

### Description
The participant tested filtering and navigation features while combining keyboard navigation with the screen reader

This focused on whether filters, dropdowns, and important controls could still be accessed properly

### Notes and Observations
- Successfully used the export page using accessibility tools
- Successfully changed dashboard sites and hourly/daily graph views
- On the Alerts and Advanced Graphs pages, site and date filters still worked correctly
- Sensor filters on these pages still couldnt properly be controlled using keyboard only navigation
- Sensor filters could still be accessed when using the screen reader alongside keyboard controls
- Despite some filtering limitations, most of the important workflows still remained accessible

### Feedback and Improvements
The system still remained mostly usable when combining accessibility tools with keyboard navigation. Most filters and controls worked correctly, although sensor filter accessibility could still be improved to make the experience more consistent across all pages


***

# Improvements Based off UX Tests

During the UX testing, a few smaller usability issues and interface improvements were identified. Some of these were adjusted afterwards to make the system clearer and easier to use for different users and personas

## Export Page Layout Improvements

During UX Test P1 (technical/research focused user similar to Jack), feedback was given that the export settings box felt fairly small and slightly off centre on the page compared to the rest of the interface. Although the export feature itself worked, the layout looked slightly awkward and not as polished as the other pages 

The export section was updated afterwards by:

- Increasing the size of the export settings panel
- Moving the panel more centrally on the page

This made the export page feel cleaner and more balanced.

During the same UX test, it was also noticed that the preset date range options starting with 'Last' (last 7/14/30/90 days)  were not filtering data correctly. Restricting the export page to a custom date range removed this issue and made the export behaviour more reliable, especially for users such as Jack who may spend longer filtering and exporting datasets for analysis, and can't be wasting their time with incorrectly filtered datasets.

A before and after can be seen below:

<img width="900" height="200" alt="image" src="https://github.com/user-attachments/assets/6b264395-dd4a-48c1-a8eb-bbbd4f002e14" />
<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/8ba6050c-53d7-40fc-861b-771f7a329e10" />


## Alert Filter Wording Improvements

During UX Test P1, it was also noticed that the alert sensor filter wording was slightly inconsistent. The filter button displayed 'Water Level', whilst some alert results displayed 'Sensor Fault' instead, which caused slight confusion when identifying the measurement type.

The wording was updated afterwards so the filter labels and displayed results matched more consistently across the interface

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/a5a7143e-6b8c-4c24-b696-9f47a19d455d" />


## Dashboard Reading Colour Improvements

During UX Test P2 (non technical commnity user similar to Lebo), feedback was given that although the dashboard readings were easy to read, it was not always obvious what measurements such as pH or turbidity actually meant in terms of water safety.

The participant mentioned that clearer colour indicators would help quickly show whether a reading was safe or potentially concerning without needing technical knowledge about the measurement itself.

Based on this feedback, colour coded measurement values were added to the main dashboard cards. Readings now visually indicate safer or more concerning values more clearly, helping users quickly understand the condition of the water at a glance. 

To be clear, green means safe for drinking and use, yellow is to use with caution, and red is to not use that water at all currently.

This improvement was especially useful for non technical users such as farmers or members of the public who may need to make quick decisions without fully understanding the technical meaning of each sensor reading.

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/676193b5-6dd8-407a-85d6-79371f8ec2bd" />



# Final UX Feedback After Improvements

After the main UX testing and UI improvements were completed, both participants were briefly asked to review the updated features that had been changed based on their earlier feedback.

The goal of this final check was to see whether the improvements actually helped usability and addressed the original concerns raised during testing


# accessibility features

Web app is fully keyboard navigable and screen reader works for those who are visually impaired. Also supports Mobile/tbalet use for this who don't have access to a desktop. Web page features high contrast colour scheme so that users in bright areas can still use it comfortably


## P1 Follow Up Feedback (Technical / Research Focused User)

### Reviewed Features
- updated export page layout
- Simplified export filtering
- Improved alert wording consistency

### Feedback

P1 immediately noticed that the export section looked more balanced and cleaner compared to before. They mentioned that centering the export settings made the page feel more professional and easier to focus on.

The updated export filtering also worked correctly during testing, just by deleting the 'last ... days' filters, fixing the earlier issue where some preset date ranges were not filtering data properly.

The updated alert wording was also noticed, with P1 happy it now looked consistent

### Result

The updated changes successfully addressed the usability concerns originally raised during UX Test P1


## P2 Follow Up Feedback (Non Technical / General User)

### Reviewed Features
- Dashboard colour coded readings

### Feedback

P2 responded positively to the updated colour coded dashboard readings and said it was now much easier to quickly understand whether values looked safe or concerning without needing to fully understand measurements such as pH or turbidity

The participnt also mentioned that the colours helped important readings stand out much more clearly and made the dashboard easier to quickly understand at a glance

### Result

The updated dashboard improvements helped make the system more understandable for non technical users and improved quick readability of important information, important for someone like Lebo. 


# Final Addition

As a final change, based off feedback from P2, the mobile designs were updated to look a bit less cluterred, especially in terms of graphing. This should further help someone like Lebo Xhosa, who might need to access the site on a different device such as a mobile. The layout is much cleaner and accessible.

<img width="875" height="816" alt="image" src="https://github.com/user-attachments/assets/491da43e-f6e9-49d5-93c7-40cefc369e4c" />
<img width="940" height="790" alt="image" src="https://github.com/user-attachments/assets/8e08a50d-700c-44f5-8435-6b9f276d1954" />
<img width="825" height="827" alt="image" src="https://github.com/user-attachments/assets/81f43d14-6d84-40e8-8bde-446023b70f69" />
<img width="833" height="858" alt="image" src="https://github.com/user-attachments/assets/82e3b89e-9749-46ad-b72f-603c8452fbbd" />





