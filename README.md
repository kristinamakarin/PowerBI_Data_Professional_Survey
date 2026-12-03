# Data Professional Survey Breakdown — Power BI

An interactive Power BI report exploring responses from **630 data professionals**, covering demographics, average salaries by role and gender, preferred programming languages, and perceived work/life balance and salary satisfaction.

## Dashboard Preview

![Data Professional Survey Breakdown](dashboard.png)

## Key Insights

* **Sample & Demographics:** The dataset includes **630** survey respondents with an average age of **29.87**, led by the United States (**261**), Other regions (**224**), India (**73**), United Kingdom (**40**), and Canada (**32**).
* **Compensation by Role:** **Data Scientist** shows the highest average salary (**$94K**), followed by **Data Engineer** (**$65K**) and **Data Architect** (**$64K**), while entry/student/non-working respondents sit lower (**$27K**).
* **Compensation by Gender:** Average salary is nearly balanced between male (**$55K**, **50.8%**) and female (**$53K**, **49.2%**) respondents, around a **$54K** overall average.
* **Programming Languages:** **Python** is by far the most popular favorite language across roles, ahead of **R** and **Other**.
* **Satisfaction Scores:** Work/life balance averages **5.74 / 10**, while salary satisfaction averages **4.27 / 10**, indicating stronger dissatisfaction with pay than with schedule balance.

## Data Preparation (Power Query)

* **Initial Structuring & Cleanup:** Promoted column headers, removed unused survey metadata and redundant intermediate columns, and standardized data types across all fields.
* **Column Splitting & Standardization:** Used **Split Column by Delimiter** and **Split Column by Character** along with **Replace Values** to clean multi-part survey responses (such as job titles, countries, and programming languages) into standardized categories and an **Other** group.
* **Salary Calculation:** Parsed salary brackets into numeric bounds, converted them to numeric data types, and added a **Custom Column** to compute average salary per respondent.

## Visualizations & Formatting Used

* **KPI Cards:** Highlighted average age (`29.87`) and total respondent count (`630`) at the top of the report.
* **Treemap:** Showed respondent distribution across countries with direct data labels.
* **Horizontal Bar Chart:** Compared average salaries by job title with custom `K` number formatting and data labels.
* **Stacked Column Chart:** Broke down favorite programming languages across job roles.
* **Donut Chart:** Displayed average salary breakdown and share by gender.
* **Gauge Visuals:** Tracked average ratings (`0–10`) for work/life balance and salary satisfaction.
* **Layout & Styling:** Consistent blue-and-gray palette, rounded cards with subtle shadows, and a centered header banner.

## Repository Contents

* `Data_Professional_Survey_Breakdown.pbix` — Power BI report file
* `dashboard.png` — Full report screenshot
* `README.md` — Project overview, Power Query transformations, and key findings

## Acknowledgments

This project was built by following **Alex The Analyst's** Power BI guided project tutorial, with custom layout adjustments, data label refinements, and number formatting applied during implementation.
