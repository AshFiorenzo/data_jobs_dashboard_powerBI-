# Data Jobs Market Analysis | Power BI Project

An end-to-end data analytics project using Microsoft Power BI to explore job market trends, identify in-demand technical skills, and analyze salary distributions across data-related professions.

This project demonstrates the complete Power BI workflow, from sourcing and preparing raw data to building a relational data model, developing DAX measures, and designing an interactive dashboard.

![Market Overview](images/market_overview.png) 

---

## 1. Project Objectives



- Analyze demand for different data-related job positions.
- Identify the most in-demand technical skills.
- Explore salary distributions across job titles.
- Understand job characteristics such as remote work, degree requirements, and  schedules.
- Build an interactive dashboard that allows users to explore the data job market using Power BI. 

---
## 2. Dashboard Design & Functionality

The dashboard consists of 3 pages, each designed to explore the data job market from a different perspective. 
### Page 1: Data Jobs Market Overview

![Market Overview](images/market_overview.png) 
**Purpose:** Provide an overall overview of the data job market, focusing on job demand, popular technical skills, and salary comparisons.

**Key Visualizations & Features:**

- **KPI Cards:** Display total job postings, average skills needed per job, median yearly salary, and median hourly salary to provide a quick summary of the market.
- **Top Skills in Data:** A horizontal bar chart ranking the most frequently requested technical skills.
  - Users can toggle between **Job Count** and **Job Percentage** to analyze skill demand using either absolute numbers or relative proportions.
- **Top Paying Jobs in Data:** A horizontal bar chart comparing salary levels across different job titles.
  - Users can toggle between **Median Hourly Salary** and **Median Yearly Salary** to explore compensation from different perspectives.
- **Job Title Slicer:** Filter the dashboard based on specific job positions.
- **Job Location Slicer:** Filter the dashboard by geographical location.
- **Clear Slicers Button:** Reset the applied filters and return to the default dashboard view.

### Page 2: Individual Job Title Analysis
![Job Details](images/job_details.png) 
**Purpose:** Provide a detailed analysis of an individual job position. 

**Key Visualizations & Features:**

- **Job Title Filter:** A dropdown slicer allows users to select any available job title. All KPIs and visualizations on the page dynamically update according to the selected position.
- **Average Yearly Salary:** A gauge chart displaying the average annual salary.
- **Average Hourly Salary:** A gauge chart displaying the average hourly salary.
- **Job Count:** Displays the total number of postings for the selected job title.
- **Average Skill Count:** Shows the average number of skills required for the selected position.
- **Degree Requirement:** A pie chart showing the distribution of job postings mentioning degree requirements.
- **Health Insurance Availability:** Displays the proportion of postings indicating health insurance availability.
- **Work From Home:** Shows the distribution of remote and non-remote opportunities.
- **Job Schedule Type:** Displays the breakdown of employment arrangements, such as full-time and contractor positions.
- **Top Required Skills:** A horizontal bar chart ranking the most frequently requested skills for the selected job title.
- **Job Platforms:** Shows the platforms where vacancies for the selected position are posted.
- **Job Locations:** An interactive map displaying the geographical distribution of job opportunities.

### Page 3: Job Market Comparison & Trends

![Graphs](images/graphs.png) 
**Purpose:** Compare job posting demand across different criteria while examining relationships between job demand, salary, and required skills.

**Key Visualizations & Features:**

- **Job Count by Selected Category:** A horizontal bar chart ranks the categories based on the number of job postings.
  - Selecting Job Title displays the most frequently posted positions.
  - Selecting Company Name displays companies with the highest number of job postings.
  - Selecting Country displays countries with the highest number of job postings.

- **Job Postings Over Time:** A line chart displays monthly job posting volumes, allowing users to examine changes in job demand throughout the year.
- **Skill per Job and Job Count by Job Title:** A scatter chart compares the average number of required skills against job posting volume for different job positions.
- **Median Yearly Salary and Skill per Job by Job Title:** A scatter chart compares median yearly salary with the average number of required skills. A trendline helps visualize the overall relationship between these variables.
---
## 3. Project Workflow

### Step 1: Data Source & Collection
- Identified and selected a job posting dataset relevant to the data industry.
- The data set contains data job postings scraped from Google in 2024. 
- A CSV file with the data for the job postings, companies, skills, dates, and employment information in one single table. 

**Data Source:** [Data Files for Data Jobs](./Data%20Source/job_postings_flat.csv.zip) 

### Step 2: Data Import
- Connected and imported the CSV file into Power BI Desktop and loaded the datasets into Power Query Editor for preparation.

### Step 3: Data Cleaning & Transformation
- Reviewed and inspected the imported datasets.
- Checked data types, missing values, and duplicate records.
- Prepared columns and data formats for analysis and modeling.

### Step 4: Data Modeling
- Designed a relational data model using fact, dimension, and bridge tables.
- Established relationships between job postings, companies, skills, dates, and schedules.
- Configured relationships to support cross-filtering and analytical calculations.

![Data Model](images/data_model.png) 

**Fact Table**
- `job_postings_fact` - Central fact table containing job posting records with titles, locations, salaries, posting dates, and employment information.

**Dimension Tables**
- `company_dim` - company information
- `skills_dim` - technical skills and their categories 
- `date_dim` - date-related information for time-based analysis.
- `schedule_dim` - job schedule information

**Bridge Table**
- `skills_job_dim` - bridge table connecting job postings with their required skills

**Support Table**
- `_measures` - A disconnected table used to organize all DAX measures created for the dashboard. It has no relationships with other tables in data model. 
### Step 5: DAX Calculations
- Created DAX measures for job counts, salary metrics, and average skills per job.
- Developed dynamic calculations to support interactive filtering and metric comparisons.
```dax
Job Count =
DISTINCTCOUNT(job_postings_fact[job_id])
```
```dax
Job Percent = 
DIVIDE([Job Count], CALCULATE( [Job Count], REMOVEFILTER(job_postings_fact)),0)
```
```dax
Median Hourly Salary =
MEDIAN(job_postings_fact[salary_hour_avg])
```
```dax
Median Yearly Salary =
MEDIAN(job_postings_fact[salary_year_avg])
```
```dax
Skill per Job =
AVERAGE(job_postings_fact[skill_count])
```



### Step 6: Dashboard Development
- Designed a three-page interactive dashboard with KPI cards, bar charts, line charts, scatter plots, maps, and other visualizations.
- Added slicers, dynamic metric switching, and interactive filtering.

### Step 7: Finalization
- Applied consistent formatting, layouts, and visual styling.
- Configured visual interactions and tested dashboard functionality.
- Reviewed the final report to ensure accurate calculations and a consistent user experience.

## 4. Key Findings

The dashboard provides several insights into the data job market:

- Python and SQL are among the most frequently requested technical skills.
- Data Engineer and Data Analyst positions account for substantial job demand.
- Salary levels vary across different data-related professions.
- Job requirements and employment characteristics differ by job title.
- The number of required skills varies across different professional roles.


## 5. Skills Demonstrated

Through this project, I applied the following Power BI and data analytics skills:

- Data sourcing and preparation
- Connecting multiple CSV data sources
- Data cleaning and transformation with Power Query
- Relational data modeling
- Star schema and bridge table design
- DAX measures and calculations
- Working with filter context
- Interactive dashboard development
- Data visualization and storytelling
- Analytical interpretation and insight generation

---

## 6. Tools & Technologies

- **Power BI Desktop** – Dashboard development and data visualization
- **Power Query** – Data preparation and transformation
- **DAX** – Measures and analytical calculations
- **Data Modeling** – Fact and dimension table relationships

#

## 7. Project Structure

```text
data-jobs-dashboard/
│
├── README.md
│
├── dashboard/
│   └── data_jobs_dashboard.pbix
│
├── images/
│
└── data source/
    └── job_postings_flat.csv
```
## 8. Conclusion

This project demonstrates my ability to work through an end-to-end Power BI analytics workflow, starting with raw datasets and progressing toward a structured data model and interactive business intelligence dashboard.

By combining data modeling, DAX calculations, and interactive visualizations, the dashboard provides an overview of job market demand, technical skill requirements, and salary trends across the data industry.

