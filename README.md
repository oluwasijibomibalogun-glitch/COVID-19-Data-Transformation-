# COVID-19-Data-Transformation-
## Description
This project analyses global COVID-19 data from the Johns Hopkins University CSSE GitHub repository to generate insights on confirmed cases, recovered cases, and deaths over time. The study transforms raw time-series data into a tidy format suitable for analysis and visualization.
The main goal is to clean, reshape, and consolidate COVID-19 data to facilitate tracking trends and performing comparative analysis by location and date.

## Data Content
•	Source: CSSE COVID-19 GitHub Repository
•	Rows: Varies depending on date and location
•	Columns: Initially 4+ date columns (Province/State, Country/Region, Lat, Long + Dates)
•	Status: Confirmed, Recovered, Death

## Tool Used
•	Microsoft Power BI / Power Query
(Unpivot columns, merge/append queries, create dashboards)

## Data Cleaning & Transformation Actions
1.	Load the three datasets (Confirmed, Recovered, Death) from GitHub URLs
2.	Remove unnecessary columns: Lat, Long, Province/State (optional if focusing on country-level)
3.	Unpivot all date columns → transform from wide to long format
4.	Rename columns:
o	Country/Region → Location
o	Attribute → Date
o	Value → Cases
5.	Add a Status column in each query to indicate Confirmed, Recovered, or Death
6.	Create a Location query from one of the tables (distinct list of countries)
7.	Create a Consolidated query by appending Confirmed, Recovered, and Death table
   
## Steps
Transform Each Dataset
1.	Remove irrelevant columns (Lat, Long, Province/State)
2.	Unpivot date columns → create Date and Cases columns
3.	Add Status column (Confirmed / Recovered / Death)
Create Location Query
•	Duplicate Confirmed query
•	Keep only Location column
•	Remove duplicates to get distinct country list
Consolidate Data
•	Append Confirmed, Recovered, and Death queries → Consolidated
•	Final columns: Location | Date | Cases | Status

## Key Questions Answered
1.	Total confirmed, recovered, and death cases by location
2.	Trends of COVID-19 cases over time
3.	Countries with the highest number of confirmed cases
4.	Recovery and fatality rates by country
5.	Daily and cumulative case counts

## Section Details
Queries Created:
•	Confirmed: Location | Date | Cases | Status
•	Recovered: Location | Date | Cases | Status
•	Death: Location | Date | Cases | Status
•	Location: Location (distinct countries)
•	Consolidated: appended version of Confirmed, Recovered, and Death
Data Transformation Tools
•	Power Query → Unpivot Columns, Remove Columns, Append Queries
•	Power BI → Measures & visuals

## Analytics Dashboard (Optional)
You can create dashboards to visualize:
•	Trend line for confirmed, recovered, and death cases
•	Heatmaps of COVID-19 cases by country
•	Comparison of cumulative cases across continents
•	Recovery and fatality rate per location

## Findings (Example)
•	Some countries have high confirmed cases but high recovery rates
•	Death cases are concentrated in a few regions
•	Trends over time show waves of infection

## Conclusion
By transforming COVID-19 data into a tidy, consolidated format, it is easier to generate insights and dashboards. This workflow demonstrates the use of Power BI and Power Query for data cleaning, reshaping, and consolidation, which is essential for accurate data-driven decision making.


<img width="867" height="484" alt="COVID-19 Transformation" src="https://github.com/user-attachments/assets/e25f9705-cbd9-4d38-b5eb-1bc4733f25c1" />

