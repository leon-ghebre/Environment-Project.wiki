# Original Database Design:

<img width="650" height="400" alt="image" src="https://github.com/user-attachments/assets/04d7cbb1-41e3-4a7f-9b7e-d3e216e870b1" />

## **Sites**
### _This table stores information about each monitoring location._
Fields:
* id (Primary Key): Unique identifier for each site.
* site_code (varchar, not null, unique): A short, consistent identifier used in the dataset (e.g. site_upstream).
* name (varchar, not null): Human readable name of the monitoring site.
* description (text): Additional contextual information about the site.
* latitude (decimal, optional): Geographic coordinate for mapping purposes.
* longitude (decimal, optional): Geographic coordinate for mapping purposes.
* is_active (boolean, not null, default = true): Indicates whether the site is currently active.
> Notes:
> * Latitude and longitude are not present in the dataset but are included to support future features such as map visualisation.
## Water Readings
### _This is the core table containing all water quality measurements._
Fields:
* id (Primary Key): Unique identifier for each reading.
* site_id (Foreign Key -> sites.id, not null): Links the reading to a specific site.
* recorded_at (timestamp, not null): The time at which the reading was taken (typically every 15 minutes).
### Water Quality Metrics:
* ph (decimal): Acidity/alkalinity level.
* turbidity_ntu (decimal): Water clarity.
* conductivity_us_cm (decimal): Electrical conductivity.
* water_temperature_c (decimal): Water temperature.
* water_level_cm (decimal): Water level.
* light_lux (decimal): Light intensity.
### Weather Metrics:
* wx_temp_c (decimal): Air temperature.
* wx_rh_pct (decimal): Relative humidity.
* wx_rain_mm_hr (decimal): Rainfall rate.
### Alert-Related Fields:
* status (varchar): Overall condition of the reading (normal, warning, critical).
* alert_triggered (boolean, default = false): Indicates whether any alert condition was triggered.
* alert_ph (boolean, default = false): Indicates pH-related alert.
* alert_turbidity (boolean, default = false): Indicates turbidity warning.
* alert_turbidity_crit (boolean, default = false): Indicates turbidity critical level.
* alert_conductivity (boolean, default = false): Indicates conductivity alert.

> Alerts are taken from the dataset, but extension could be making an algorithm to dynamically solve this
## **Alert Events**
### _This table is included to support future functionality for tracking alert durations._
Fields:
* id (Primary Key): Unique identifier for each alert event.
* site_id (Foreign Key -> sites.id, not null): The site where the alert occurred.
* source_reading_id (Foreign Key -> water_readings.id, not null): The reading that triggered the alert.
* alert_type (varchar, not null): The type of issue (e.g. ph, turbidity, conductivity, overall).
* severity (varchar, not null): Level of severity (warning or critical).
* started_at (timestamp, not null): When the alert began.
* ended_at (timestamp, nullable): When the alert ended (null if ongoing).

> Not required for MVP
> Allows multiple consecutive abnormal readings to be grouped into a single alert event.

# Updated Database Design #1

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/df7e1720-c6fd-4f13-81bd-01177dd8fb40" />

## Added:
* sensor_fault (boolean, default = false) : Indicates whether there is a faulty sensor
* fault_reason (varchar) : Explains the reason for the fault


> Whilst writing code for validation on the database, I realised that even if one field had been transmitted wrong or was faulty, it would basically invalidate the whole row. For example, if the pH sensor was faulty and returned 99, in the original database design it would pretty much mean the whole row sample would have to be discarded, even if everything else was working perfectly. I realised this would be a waste of data and so decided to add two extra fields, sensor_fault and fault_reason, which would allow, if a fault occured, the row of data to be kept but marked as a fault with the reason. This will allow faulty data to be skipped over when it comes to graph visualisation, however the raw data kept ready for CSV exportations, for a researcher like Jack Wilshere to download and be able to see any faults and why. 

## Edited:
* status (varchar, not null)

> Made status not null as no matter what it should be of normal, warning or critical


# Updated Database Design #2

<img width="600" height="500" alt="image" src="https://github.com/user-attachments/assets/026439dd-e9fe-4bf0-a70a-79ed17fc8e84" />


## Added:
* message (string, not null): Explanation of the alert

> The message field was added to make sure that alerts can be presented in a clear, and non technical way rather than as flags (e.g. alert_turbidity_crit). When considering the persona of Lebo Xhosa, who needs to quickly understand water safety without technical knowledge, it became clear that simply returning alert types and severity would not be sufficient enough. This change allows the backend to provide simple explanations such as 'Critical turbidity level detected. Water may be unsafe', which will improve usability and reducing the risk of misinterpretation. This also links to issue #15. Also made sure in diagram values were floats not decimals 

