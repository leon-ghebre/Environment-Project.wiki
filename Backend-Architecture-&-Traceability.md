
Endpoint | Persona | User Story | Pain Point Addressed
* GET /sites | All | View readings from multiple sites | Data spread across multiple sources
* GET /latest | Lebo Xhosa | Binary safe/unsafe dashboard | Needs immediate status without complex data
* GET /summary | Lebo Xhosa | Simple dashboard showing key metrics | Cannot interpret raw chemical data
* GET /timeseries | Jack Wilshere | View trend charts over time | Manual CSV exports and reformatting
* GET /timeseries | George Weah | Compare current vs historical trends | Cannot determine short-term vs developing risk
* GET /alerts | Lebo Xhosa | Proactive warning notification | Sudden changes need immediate attention
* GET /alerts | George Weah | Detect contamination risks early | Identifying early warning signs is difficult
* GET /export | Jack Wilshere | Export filtered datasets as CSV | Downloads raw data and reorganises manually
* GET /export | George Weah | Access data for reporting | Fragmented data across multiple systems

explain each endpoint's design decision

added two columns: sensor_fault and fault_reason to show sensor failures (outside of valid ranges) - evaluated that some sensor data will be faulty and allows us to be able to not include them with the reason why.


# Architecture Change: Going from a request-driven to streaming-driven data updates:
At first, the backend followed a request-driven architecture. Data was loaded from the CSV dataset into memory through a dedicated data_loader.py module whenever an endpoint required access to water quality readings.

This approach worked for early development and sample datasets but several limitations arose as the system evolved and we wanted to use the actual dataset.
* Repeated dataset loading introduced an unnecessary overhead
* The dataset is very large, with more than 200k rows, which is really time-consuming to fully load
* It didn't reflect how real environmental monitoring systems receive continuously updating sensor readings.

## The Updated Architecture - Streaming-Driven
The system was later redesigned into a streaming-driven architecture which was centered around persistent database access through SQLAlchemy sessions.

Instead of loading data through data_loader.py, readings are now imported once into the database and are accessed through a shared SessionLoca database session.

### Design Changes:
* Removed data_loader.py
* Replaced in memory dataframe sharing with SQL ORM queries
* Introduced persistent database access through SessionLocal
* Endpoints now query live database state directly

### Why we chose this updated architecture?
This design more closely reflects a real world water quality monitoring system where the sensor readings arrive continuously over time which improves scalability as endpoints no longer reload or reprocess the dataset on every request which improves the performance for large datasets.

### Impact on personas
* Lebo Xhosa: The faster database backed responses improve low-bandwidth usability and allow future off-line caching support.
* Jack Wilshere: The persistent structured storage improves large-scale querying, filtering, trend analysis and CSV export reliability.
* George Weah: The streaming-style alert generation better supports the rapid detection of abnormal readings and future real-time public health monitoring.