Add incremental changes to wireframes here with annotations of key design choices such as colours, icons, contrast etc as well as link to persona

# Initial Wireframes

<img width="3531" height="400" alt="image" src="https://github.com/user-attachments/assets/331065ed-3e42-4032-bb0a-8081679bdb89" />


- Simple card layout used so key readings can be understood quickly without any technical knowledge, important for someone like Lebo Xhosa who dosent have a technical background 
- Large trend graph included to help users identify changes in water quality over time
- Dropdown page selector keeps navigation simple and avoids any cluttered menus
- Alert feed separated into its own page so warnings can be easier to review
- Alert filter allows users to prioritise whether they want to see important or critical incidents
- Advanced analysis page created for expert/research users who need more detailed trend data, such as the personas Jack Wilshere and George Weah
- Minimal homepage design chosen to reduce information overload for members of the community, such as Lebo Xhosa
- Clear separation between the main dashboard, and alerts and analysis pages, will help improve usability and flow


This initial wireframe focused on keeping the interface simple and easy to navigate for non technical users, while still supporting more advanced analysis features for researchers and public health officers. It was planned to add colour coded status indicators (green, amber, red) to help users quickly identify the difference between the different alerts. Meeting WCAG contrast guidelines was also a priority however colours at this stage was not properly finalised


# Mid Project UI Iteration

After the initial wireframes were created, the dashboard started developing into a working frontend prototype. Compared to the original sketches, the layout became much more structured and closer to the final version of the system

The earlier version mainly focused on getting the dashboard navigation and backend integration working correctly before more detailed styling and UX improvements were added. As development continued, the interface became cleaner and easier to follow, with related controls grouped together to improve usability

The softer green background colour was also decided upon being introduced here during this stage to make the dashboard feel calmer and less bland visually compared to the original wireframes. 


<img width="600" height="200" alt="a973fbbd-74d1-4dbf-958e-dab5d181e413" src="https://github.com/user-attachments/assets/82bfaaaf-836f-4746-b909-fcf8cb42dc68" />
<img width="600" height="200" alt="1d15cd74-5354-404f-b81b-7b2e19c0909d" src="https://github.com/user-attachments/assets/ce45e721-273e-482d-aa11-129f11a7f1c7" />


## Final Dashboard Development

Compared to the original wireframes, the final dashboard became far more detailed and interactive while still keeping the original idea of simple navigation and separated pages for differet features. The original sketches mainly focused on showing basic layouts and page ideas, whereas the later versions introduced fully designed interfaces with filtering, live graphs, alert severity indicators, and export functionality.

The homepage kept the original card based layout from the wireframes, however clearer colours and bordered sections were added so readings could be identified more quickly. This was important for community focused personas such as Lebo Xhosa, who required a dashboard that could be understood without any technical knowledge. The trend graph also became a much larger feature of the dashboard compared to the original sketch, allowing users to analyse changes over time much more easily.

The alert page developed from a simple table concept into a more advanced alert management interface with severity filters, sensor filters, date ranges, and coloured alert indicators. This made it easier for users to prioritise important incidents and navigate large amounts of monitoring data, particularly for public health and monitoring personas such as George Weah. The coloured filters definetly made it visually easier to interpret each sensor.

The advanced graphs page also expanded significantly from the original wireframe ideas. Multiple sensors could now be selected and compared together, with different graph types and date ranges available. This supported researcher focused personas such as Jack Wilshere, who required more detailed trend analysis and comparisons across monitoring sites.

Finally, the export page was added as part of the reporting and analysis extension, which wasn't orignally required for our MVP. This allowed users to download filtered CSV datasets for external analysis while still keeping the interface simple and easy to navigate for less technical users

<img width="533" height="384" alt="image" src="https://github.com/user-attachments/assets/d2e6381d-addd-480f-b52e-bdc4712a7226" />
<img width="598" height="385" alt="image" src="https://github.com/user-attachments/assets/3d150ec3-7417-4bd9-958e-301b0b527b28" />
<img width="648" height="430" alt="image" src="https://github.com/user-attachments/assets/aa54f547-fd22-4855-b4ea-a35dbb1f7e63" />
<img width="542" height="198" alt="image" src="https://github.com/user-attachments/assets/06575f65-d265-4004-b604-16e5fbd63f11" />



## UX Testing and Final Improvements From Feedback

After the main dashboard pages had been developed, further UX testing was carried out before the final version of the system was completed. The aim of these tests was to identify smaller usability issues and see whether participants, similar to the personas of the project, could understand and navigate the system easily.

One issue identified during testing was that the export section appeared too small and difficult to notice quickly. The export controls were later centred and enlarged to make downloading CSV data more straightforward for users. As well as this, UX testing found that the 'last X days' preset time feature in the export download, didnt correctly filter data over this time period. For simplicity, these presets were binned, keeping only the working custom time period filter, where users can filter the water quality data by their own time dates.

An issue in the alerts page found inconsistent wording around sensor_fault and water level alerts. This was corrected so the filter was consistently named sensor_fault.

Finally, traffic light colours were added to the main dashboard readings to make it easier to quickly identify whether water reading values were normal, warning, or critical. This linked back to the original wireframe plans and helped improve readability for less technical users such as the Lebo Xhosa persona


<img width="2508" height="1214" alt="image" src="https://github.com/user-attachments/assets/bf3b59bf-f51b-4a7c-bcf0-e3c4fea6af1f" />
<img width="2364" height="904" alt="image" src="https://github.com/user-attachments/assets/fa478310-1d47-44c6-9774-40f77949d216" />
<img width="1044" height="451" alt="image" src="https://github.com/user-attachments/assets/ad1066af-bbf0-482e-b0f7-9952a5a98960" />




