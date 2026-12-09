# First Responder Response Time Relational Database And Analysis


## Abstract
This study examines emergency-service response times to 911 calls across four North American cities; New York City, San Francisco, Seattle, and Waterloo, during the 2025 calendar year. The goal was to build a combined, relational database from datasets taken from each city's open-data portal and use it to answer five research questions: whether emergency incidents are more frequent in the winter months (November, December, January), whether response times are longer in winter, what the longest recorded response time in each city is, how long first responders take to reach an incident on average, and how city size influences response times.

Each dataset was cleaned independently in Python (pandas): records were restricted to 2025, rows with missing, zero, or negative response times (arrival minus dispatch) were removed, coordinates were standardized, and all four sources were standardized to a common schema (city, dispatch time, arrival time, response time, call type, latitude, longitude). The cleaned files were loaded into MySQL as one table per city and combined with `UNION ALL` into a single table of 3,004,527 calls (NYC 2,450,345 · San Francisco 272,583 · Seattle 175,583 · Waterloo 106,016), which was then analyzed with SQL queries and Python visualizations.

The analysis found that response-time distributions are strongly right-skewed in every city. San Francisco was the fastest city (average about 7 minutes), Waterloo averaged 29.9 minutes, New York City 39.8 minutes, and Seattle was the slowest at about 102.9 minutes, for an overall average of roughly 40 minutes. Contrary to expectation, three of the four cities recorded more incidents during the summer than the winter, and all four cities had longer average response times in summer than in winter. City size showed no clear relationship with response speed: highest populated city (New York) was not the slowest, and second-largest San Francisco was the fastest. Extreme outliers such as a recorded Seattle response of over 16 days, suggest data-quality and reporting inconsistencies that may distort averages.

These findings indicate that response times are driven more by local factors such as geography, traffic, and emergency-service staffing than by season or population alone. Key limitations include non-standardized call-type descriptions across cities, extreme outlier records, and differing data-collection practices. Future work proposed by the team includes standardizing call types into cross-city categories, GIS hotspot analysis of incident locations, and integrating traffic and road-construction data to better explain seasonal and spatial variation in response times.

## What is Response Time
- The time it takes for an emergency service to arrive at an emergency site, it is essentially a travel time from when they are dispatched to when they get to the emergency.


## Motivation
This report examines emergency services response times to 911 calls across four North American cities during the 2025 calendar year. The primary objective is to develop a comprehensive database that can be used to investigate various aspects of emergency response times and address several key research questions. Specifically, this study seeks to answer five questions: Are there more emergency incidents during the winter months (November, December, and January)? Are average emergency response times longer during the winter months? What is the longest recorded emergency response time in each city? How long does it take first responders to reach an incident on average? Finally, how does city size influence emergency response times? 

As residents of North American cities, we wanted to better understand how long it typically takes emergency response teams to respond to an emergency. In addition, one of our group members has a family member who works in Emergency Response Services, providing a personal connection to the topic. The demanding nature of this profession can have a significant impact on family life, as emergency personnel are often required to leave family gatherings and other personal commitments to respond to emergencies. Beyond this personal connection, the topic also has considerable public importance, as the time it takes first responders to reach an emergency can directly affect public safety and potentially influence the outcome of an incident. 


## 2.2 Research Questions

This study seeks to answer five questions:

1. Are there more emergency incidents during the winter months (Nov, Dec, Jan) compared to the summer months (June, Jul, Aug)?
2. Are average emergency response times longer during the winter months?
3. What is the longest recorded emergency response time in each city?
4. How long does it take first responders to reach an incident on average?
5. How does city size influence emergency response times?

Each question is answered in section 4.2 with its query and results.


## References

2025 Occurrence Data | Waterloo Regional Police. (n.d.). https://wrps.ca/resource/2025-occurrence-data

2025 at a glance. (2026c, March 19). Downtown Seattle Association. https://downtownseattle.org/programs-services/research/economic-report/2025-at-a-glance/

Barden, A., & Rowland, T. (2025c). Response to SLI CARE-001S-A: Q3 2025 Report (CARE-001S-A). Seattle CARE Department. https://clerk.seattle.gov/~cfpics/cf_323338_q3-25.pdf

Bleams Road and Trussler Road | region of Waterloo. (n.d.). Region of Waterloo. https://www.regionofwaterloo.ca/programs-and-services/roads-and-transportation/road-construction/construction-projects/bleams-road-and-trussler-road/

Call Data | City of Seattle Open Data portal.  (2026, October 28) https://data.seattle.gov/Public-Safety/Call-Data/33kz-ixgy/about_data

Holthaus, E. (2025, July 16). How climate crisis makes rainstorms that flooded New York more common. The Guardian. https://www.theguardian.com/us-news/2025/jul/16/new-york-floods-storm-climate-change

Maxey, B. & Seattle Police Department. (2025). 2025 Second quarter staffing, overtime, and performance data (SPD-108S-A-002). Seattle Police Department. https://clerk.seattle.gov/~cfpics/cf_323335_2025q2.pdf

Meliora Public Safety Consulting. (2025). Seattle Police Department Patrol staffing analysis: Patrol Overview. https://www.seattle.gov/documents/departments/council/reports/meliora-spd-patrol-staffing-analysis.pdf

NYPD Calls for Service (Year to date) | City of NYC Open Data portal. (2026, August 11). https://data.cityofnewyork.us/Public-Safety/NYPD-Calls-for-Service-Historic-/d6zx-ckhd/about_data

San Francisco Fire Department. (n.d.). Fire department and emergency medical services dispatched calls for service. DataSF. https://data.sf.gov/Public-Safety/Fire-Department-and-Emergency-Medical-Services-Dis/nuek-vuh3/about_data

U.S. Census Bureau. (n.d.). QuickFacts: San Francisco city, California. https://www.census.gov/quickfacts/sanfranciscocitycalifornia

**Note:**

**For section 4.1 Exploratory Data Analysis (EDA) we used Genie AI to help us with the python code for making the graph visualizations**

**For section 3.1.1 Connection to the Database and Loading the Files we used Gene AI to help us with the set up code to make a MySQL environment work in our Databricks Project Pipeline**
