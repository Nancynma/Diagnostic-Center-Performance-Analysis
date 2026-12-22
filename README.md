# Diagnostic Centre Operational Performance Analysis

## Project Overview

This project examines the operational performance of a diagnostic centre using data analysis. It focuses on patient visits, laboratory test turnaround time, test charges and payment patterns.

The goal is to transform operational data into meaningful insights, identify areas requiring attention and provide practical recommendations to support better decision-making.

## Project Objectives

- Analyse patient visits and departmental activity.
- Evaluate laboratory test turnaround time.
- Examine test completion, pending and cancellation rates.
- Analyse test charges and payment patterns.
- Identify operational gaps and recommend improvements.

## Tools Used

- **PostgreSQL (Neon):** Data exploration, querying, data quality checks and analysis.
- **Microsoft Excel:** KPI reporting, data summaries and visualisation.
- **Microsoft Power BI:** Interactive dashboards and performance reporting.

## Dataset Overview

The project uses a synthetic dataset containing four related tables:

| Table | Records |
|---|---:|
| Patients | 1,000 |
| Visits | 1,500 |
| Laboratory Tests | 2,000 |
| Payments | 2,000 |

**Data note:** The dataset is simulated for learning and portfolio demonstration. It contains no real patient information.

## Key Performance Indicators (KPIs)

- Total Patients: 1,000
- Total Visits: 1,500
- Total Laboratory Tests: 2,000
- Total Recorded Test Charges: ₦22,000,000
- Test Completion Rate: 92%
- Pending Test Rate: 5%
- Cancelled Test Rate: 3%
- Average Turnaround Time: Approximately 12 hours

## Key Findings

- A total of 1,000 patients and 1,500 visits were recorded.
- Laboratory tests had a 92% completion rate, 5% pending rate and 3% cancellation rate.
- KFT and FBC recorded the highest average turnaround time at 13.10 hours each.
- Total recorded test charges amounted to ₦22 million.
- Payment records showed 60% paid, 20% partially paid and 20% unpaid.
- Each of the five departments recorded 300 visits.

## Power BI Dashboard

The interactive dashboard presents key operational performance indicators, patient activity, laboratory test performance, turnaround time and payment patterns.

**Dashboard Screenshots**

### Dashboard Page 1
## Power BI Dashboard

### Dashboard Page 1

![Power BI Dashboard Page 1](powerbi-page-1.png)

### Dashboard Page 2

![Power BI Dashboard Page 2](powerbi-page-2.png)

## How I Think as an Analyst

Good data analysis is not just about finding numbers. It is also about understanding what those numbers can and cannot tell us.

For example, 20% of payment records were marked as unpaid. However, the dataset did not contain actual amounts paid or outstanding balances. Therefore, I could identify the percentage of unpaid records but could not calculate the actual amount owed.

I also observed that all five departments recorded exactly 300 visits. Since the dataset is synthetic, I would not conclude that all departments have equal patient demand in a real diagnostic centre.

These observations demonstrate the importance of understanding data limitations before making conclusions or recommendations.

## Recommendations

- Investigate the reasons behind pending and cancelled laboratory tests.
- Review processes associated with KFT and FBC to understand their longer turnaround times.
- Improve payment records by capturing actual amounts paid and outstanding balances.
- Validate departmental activity against real operational records.
- Establish regular monitoring of patient visits, test completion, turnaround time and payment patterns.

## Project Limitations

- The dataset is synthetic and may not reflect real-world operational patterns.
- Actual amounts collected and outstanding balances could not be calculated.
- Reasons for pending and cancelled tests were not provided.
- Additional operational information would be required to investigate the causes of turnaround time differences.

## Project Files

- **SQL Scripts:** SQL queries used for data exploration and analysis.
- **Excel KPI Report:** Summary of operational performance indicators.
- **Power BI Dashboard:** Interactive dashboard file (.pbix).
- **Dashboard Screenshots:** Visual representation of the dashboard.

## Project Outcome

This project demonstrates how PostgreSQL, Microsoft Excel and Power BI can be used together to explore operational data, communicate findings and develop practical recommendations to support informed decision-making.

It also highlights the importance of data quality, critical thinking and responsible interpretation of analytical results.

