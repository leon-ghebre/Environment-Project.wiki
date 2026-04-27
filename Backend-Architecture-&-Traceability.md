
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