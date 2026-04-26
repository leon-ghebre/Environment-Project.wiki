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

# Updated Database Design

### --- Add reasoning
