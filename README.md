# First Responder Efficiency: 911 Response Times Across Four Cities (2025)

**DATA 604 Final Project, Group 9:** Dawson (Waterloo) · Qahir (San Francisco) · Ricky (Seattle) · Sagar (New York City)

We built one relational database of **3,004,527 emergency calls** from the 2025 open data of four North American cities. We then used SQL and Python to test common beliefs about emergency response: that winter is slower, and that bigger cities respond more slowly.

**What we found:** both beliefs were wrong. Every city responded **faster in winter than in summer**, and population size did **not** predict response speed. San Francisco, the second-largest city in the study, was by far the fastest.

------------------------------------------------------------------------

## Contents

- [Key results](#key-results)
- [Research questions and answers](#research-questions-and-answers)
- [Data sources](#data-sources)
- [Pipeline](#pipeline)
- [Repository contents](#repository-contents)
- [Reproducing the analysis](#reproducing-the-analysis)
- [Limitations](#limitations)
- [Future work](#future-work)
- [References](#references)

------------------------------------------------------------------------

## Key results {#key-results}

**Response time** in this project means the travel time from when a unit is **dispatched** to when it **arrives** on scene (`arrival − dispatch`).

| City | Population | Calls (2025) | Avg. response | Summer avg. | Winter avg. | Longest recorded |
|-----------|----------:|----------:|----------:|----------:|----------:|----------:|
| San Francisco | 825,000 | 272,583 | **7.0 min** | 7.0 min | 6.9 min | 3 h 11 min |
| Waterloo | 155,000 | 106,016 | 29.9 min | 31.5 min | 27.5 min | 4 d 21 h |
| New York City | 8,500,000 | 2,450,345 | 39.8 min | 43.8 min | 37.4 min | 1 d 8 h |
| Seattle | 785,000 | 175,583 | 102.9 min | 108.1 min | 96.7 min | 16 d 10 h |
| **All four** |  | **3,004,527** | **40.2 min** |  |  |  |

*Summer = Jun, Jul, Aug. Winter = Nov, Dec, Jan.*

- **Seasons:** all four cities were slower in summer than in winter, and three of the four (all except San Francisco) also had more calls per day in summer.
- **City size:** larger cities had more calls, but not slower responses. NYC has about 10× San Francisco's population and is not the slowest city.
- **Time of day:** NYC, Seattle and Waterloo are slowest between noon and 8 pm, with NYC peaking at 3 to 6 pm. San Francisco is nearly flat across the whole day and year (about 6 to 7.5 min in every cell of the heatmap).
- **Skew:** response times are strongly right-skewed in every city. A few records lasting several days, such as a 16-day Seattle "response", raise the averages and point to data-entry or reporting problems.

**Takeaway:** response times appear to depend more on local factors, such as staffing, geography, traffic and how each agency records its data, than on season or population.

------------------------------------------------------------------------

## Research questions and answers {#research-questions-and-answers}

| \# | Question | Answer |
|------------------------|------------------------|------------------------|
| Q1 | Are there more incidents in winter (Nov, Dec, Jan) than in summer (Jun, Jul, Aug)? | **No**, except in San Francisco. NYC, Seattle and Waterloo had more calls per day in summer. San Francisco had 774 per day in winter and 722 per day in summer. |
| Q2 | Are average response times longer in winter? | **No.** All four cities were slower in summer. The gap ranged from about 0.1 min in San Francisco to about 11 min in Seattle. |
| Q3 | What is the longest recorded response time in each city? | Seattle: 16.4 days (theft). Waterloo: 4.9 days (break & enter). NYC: 1.3 days (investigate possible crime). San Francisco: 3.2 hours (medical). These are probably recording errors, not real travel times. |
| Q4 | How long do first responders take to arrive, on average? | **40.2 minutes** across all calls. San Francisco 7.0, Waterloo 29.9, NYC 39.8, Seattle 102.9. |
| Q5 | Does city size affect response time? | **Not clearly.** Population predicts the number of calls but not response speed. |

Each question has its own SQL query and a written interpretation in Section 4.2 of the report notebook.

------------------------------------------------------------------------

## Data sources {#data-sources}

| City | Agency / dataset | Raw size | Cleaned | Owner |
|---------------|---------------|---------------|---------------|---------------|
| New York City | [NYPD Calls for Service](https://data.cityofnewyork.us/Public-Safety/NYPD-Calls-for-Service-Historic-/d6zx-ckhd/about_data) | 7.0M rows × 20 cols | 2,450,345 rows | Sagar |
| San Francisco | [SFFD & EMS Dispatched Calls for Service](https://data.sf.gov/Public-Safety/Fire-Department-and-Emergency-Medical-Services-Dis/nuek-vuh3/about_data) | \~7.5M rows × 36 cols | 272,583 rows | Qahir |
| Seattle | [Seattle Police Call Data](https://data.seattle.gov/Public-Safety/Call-Data/33kz-ixgy/about_data) | \~11M rows | 175,583 rows | Ricky |
| Waterloo | [Waterloo Regional Police 2025 Occurrence Data](https://wrps.ca/resource/2025-occurrence-data) | 292,876 rows × 23 cols | 106,016 rows | Dawson |

All four datasets come from public open-data portals and can be used without restriction. Waterloo Regional Police add one condition: their data should not be used to draw conclusions about police operations.

> **Note:** the agencies are not all the same kind. NYC, Seattle and Waterloo are **police** calls, while San Francisco is **fire and EMS** calls. This probably explains a large part of San Francisco's fast times, so keep it in mind when comparing cities.

------------------------------------------------------------------------

## Pipeline {#pipeline}

``` mermaid
flowchart LR
    A[4 raw city CSVs<br/>open-data portals] --> B[Clean per city<br/>pandas / PySpark / DuckDB]
    B --> C[Common 7-column schema]
    C --> D[One MySQL table per city]
    D --> E["city_calls view<br/>(UNION ALL)"]
    E --> F[SQL queries<br/>Q1–Q5]
    E --> G[Python EDA<br/>seaborn / matplotlib]
```

**1. Clean each city on its own.** Each team member cleaned the data for their city: - kept only the 2025 calendar year - dropped rows with a missing, zero or negative response time - removed duplicate rows and invalid coordinates, such as (0, 0) - split combined location fields into separate latitude and longitude columns - Seattle only: removed `ONVIEW` calls, where officers were already on scene

**2. Standardize the schema.** Every city was mapped to the same 7 columns:

| Column | Type | Description |
|------------------------|------------------------|------------------------|
| `city` | string | City key: `new york city`, `san francisco`, `seattle`, `waterloo` |
| `dispatch_datetime` | timestamp | When the unit was dispatched |
| `arrival_datetime` | timestamp | When the unit arrived on scene |
| `response_time` | double | `arrival − dispatch`, in **seconds** |
| `final_call_type` | string | The agency's own call-type description (not standardized across cities) |
| `latitude`, `longitude` | double | Incident location |

**3. Load and combine.** Each cleaned CSV is loaded into its own MySQL table with `LOAD DATA LOCAL INFILE`. A `UNION ALL` then stacks the four tables into the `city_calls` view, with `city` converted to lowercase. A row-count check confirms that no rows were lost: the four tables add up to 3,004,527 rows, and so does `city_calls`.

**4. Analyze.** The SQL queries for Q1–Q5 run on `city_calls`. The Python EDA covers per-city histograms, monthly averages, time-of-day bars and a month × hour seasonality heatmap.

**Tooling:** We started on a JupyterHub VM, which could not handle files this large, and moved to **Databricks**. The notebook builds the same tables as Databricks temp views, so every query runs as written in both MySQL and Databricks SQL.

------------------------------------------------------------------------

## Repository contents {#repository-contents}

| File | Description |
|------------------------------------|------------------------------------|
| `First Responder Efficiency Final Report.ipynb` | The full report: abstract, cleaning code, database setup, EDA, Q1–Q5 queries, individual reflections, references |
| `604_presentation.pptx` | Slides for the final presentation |
| `san_francisco_cleaned.csv` | Cleaned San Francisco data (\~28 MB) |
| `seattle_2025_cleaned.csv` | Cleaned Seattle data (\~19 MB) |
| `waterloo_clean.csv` | Cleaned Waterloo data (\~11 MB) |
| `nyc_2025_clean_w_response_time.csv` | Cleaned NYC data (\~295 MB). **Not in the repo** (excluded in `.gitignore`); see below to rebuild it. |

------------------------------------------------------------------------

## Reproducing the analysis {#reproducing-the-analysis}

1.  **Get the data.** Download each raw dataset from the links in [Data sources](#data-sources), filtered to 2025 where the portal allows it. Or use the cleaned CSVs in this repo.
2.  **Rebuild the NYC file.** It is too large for GitHub. Run the *New York City* cleaning cells in Section 3.1 of the notebook on the raw NYPD export to recreate `nyc_2025_clean_w_response_time.csv`.
3.  **Set up the environment.** The notebook was written for **Databricks**: it uses `%python` / `%sql` magics, `spark`, `display()`, and `/Volumes/workspace/data604project/citydata/` paths. To run it somewhere else, change the file paths and replace the Databricks temp views with the MySQL `CREATE TABLE` / `LOAD DATA` statements in Section 3.1.1.
4.  **Run it.** Run the notebook from top to bottom. Python dependencies: `pandas`, `seaborn`, `matplotlib`, and `pyspark` (used only for the Seattle cleaning).

------------------------------------------------------------------------

## Limitations {#limitations}

- **Agencies record data differently.** Each city defines and logs "dispatch" and "arrival" in its own way, and the cities cover different services (police vs. fire/EMS).
- **Call types are not comparable across cities.** NYC has 400+ call-type descriptions and Waterloo has 82, so we could not do a fair comparison by call type.
- **Extreme outliers.** Some responses last several days, which raises the averages. The medians in the EDA charts are a better measure of a typical response.
- **Filtering at the source.** NYC and San Francisco were filtered to 2025 on the portal before download, so some relevant records may have been dropped.
- **Waterloo's area is wider than the city.** Some Waterloo Regional Police calls are in nearby Kitchener and Cambridge. Even if Kitchener's and Cambridge population is added to Waterloo's, the conclusion about city size stays the same.
- **Cleaning mistakes we found and fixed.** An early Seattle cleaning step capped response times at 999 seconds, and an early NYC step kept zero-length calls. Both were corrected before the final analysis.

------------------------------------------------------------------------

## Future work {#future-work}

- Group call types into shared categories (medical, fire, traffic, crime) so services can be compared fairly across cities.
- Use GIS to map hotspots and find the neighbourhoods with the slowest responses.
- Add traffic and road-construction data to explain why summer is slower.
- Split response time into dispatch delay and travel time, and separate emergency from non-emergency calls.

------------------------------------------------------------------------

## References {#references}

Full APA references are in Section 6 of the notebook. Main sources:

- Waterloo Regional Police. *2025 Occurrence Data.* <https://wrps.ca/resource/2025-occurrence-data>
- City of New York. *NYPD Calls for Service.* <https://data.cityofnewyork.us/Public-Safety/NYPD-Calls-for-Service-Historic-/d6zx-ckhd/about_data>
- San Francisco Fire Department. *Fire Department and EMS Dispatched Calls for Service.* DataSF. <https://data.sf.gov/Public-Safety/Fire-Department-and-Emergency-Medical-Services-Dis/nuek-vuh3/about_data>
- City of Seattle. *Call Data.* <https://data.seattle.gov/Public-Safety/Call-Data/33kz-ixgy/about_data>
- Meliora Public Safety Consulting (2025). *Seattle Police Department Patrol Staffing Analysis.* <https://www.seattle.gov/documents/departments/council/reports/meliora-spd-patrol-staffing-analysis.pdf>
- U.S. Census Bureau. *QuickFacts: San Francisco city, California.* <https://www.census.gov/quickfacts/sanfranciscocitycalifornia>

### AI use

We used Databricks Genie AI to help write the plotting code in Section 4.1 (EDA) and the MySQL-in-Databricks setup code in Section 3.1.1.
