# Emergency-operations-and-patients-flow-analytics
Power BI project analyzing ER patient flow, waiting times, patient demographics, admission status, and satisfaction using Power Query, DAX, and interactive dashboards.
# Emergency Room (ER) Wait Time & Patient Flow Analysis – Power BI

## Project Overview

This project analyzes Emergency Room (ER) patient data using Microsoft Power BI. The objective is to understand patient volume, waiting times, patient demographics, admission status, and satisfaction levels.

The dashboard helps identify busy periods, compare patient groups, and support better hospital resource planning and patient-flow management.

## Business Problem

Hospitals need to monitor patient waiting times and emergency department workload to improve operational efficiency and patient experience.

This project answers questions such as:

- How many patients visited the emergency department?
- What is the average patient waiting time?
- Which days and hours have higher patient waiting times?
- Which age groups account for the patient volume?
- What is the admission status distribution?
- How does patient satisfaction vary with monthly patient volume?
- Which department referrals have higher patient volumes?

## Tools & Technologies

- **Power BI Desktop** – Dashboard development and visualization
- **Power Query** – Data cleaning and transformation
- **DAX** – Calculated columns and measures
- **Microsoft Excel / CSV** – Dataset source

## Dataset Description

The dataset contains 9,216 patient records, including:

- Patient ID
- Patient Admission Date
- Patient Gender
- Patient Age
- Patient Race
- Department Referral
- Patient Admission Flag
- Patient Satisfaction Score
- Patient Wait Time

## Data Cleaning & Transformation

The following activities were performed using Power Query:

1. Renamed columns for easier understanding.
2. Checked and corrected data types.
3. Handled missing department values.
4. Preserved missing satisfaction scores as blank values.
5. Checked patient waiting-time values.
6. Created age groups.
7. Extracted admission hour and day of week.
8. Created three-hour time windows for workload analysis.

## Dashboard KPIs

| KPI | Description |
|---|---|
| Total Patients | Total unique patient records |
| Average Wait Time | Average recorded patient waiting time |
| Average Satisfaction | Average available satisfaction score |
| Total Admitted | Number of admitted patients |

## Dashboard Visualizations

1. **KPI Cards:** Overall patient volume, average waiting time, satisfaction, and admissions.
2. **Waiting Time Heatmap:** Average waiting time by day of week and hour of day.
3. **Patient Volume vs Satisfaction:** Monthly patient volume and average satisfaction using a combo chart.
4. **Age Group Analysis:** Patient volume by age group and admission status.
5. **Department Referral Analysis:** Patient volume by department.
6. **Admission Status Distribution:** Admitted vs not admitted patients.
7. **Interactive Slicers:** Date, gender, age group, race, department, and admission status.

## Key Findings

- Total patient records: **9,216**.
- Average recorded waiting time: approximately **35.26 minutes**.
- Average satisfaction score: approximately **4.99 out of 10**, based on 2,517 available responses.
- The earlier analysis identified Monday, 03:00–05:59, as the busiest three-hour window, with 187 patient records.
- The 19–35 age group had the highest average waiting time in the earlier analysis, at approximately 35.50 minutes.

These findings should be checked against the final dashboard and its filters before being used in a presentation.

## Business Recommendations

- Monitor busy days and hours to support staff scheduling.
- Review waiting-time patterns across age groups.
- Monitor patient satisfaction and improve response collection.
- Review department referral workload.
- Track admission trends to support resource planning.

## Data Limitations

- The dataset does not contain separate arrival and doctor consultation timestamps. The available Patient Waittime field was used for waiting-time analysis.
- Discharge timestamps are not available, so Length of Stay (LOS) cannot be calculated.
- Detailed Admission Type is not available; AdmissionFlag was used to analyze admission status.
- Satisfaction scores are missing for many records, so satisfaction findings are based only on available responses.

## Project Files

- `ER_Wait_Time_Patient_Flow_Analysis.pbix` – Power BI dashboard file
- `Hospital ER_Data.csv` – Dataset
- `Dashboard_Screenshot.png` – Dashboard image

## Conclusion

This project demonstrates how Power BI can be used to transform hospital patient data into meaningful business insights. It covers data cleaning, data modeling, DAX calculations, interactive visualizations, and business recommendations to support emergency department operations.

**Skills Demonstrated:** Data Cleaning | Power Query | DAX | Data Visualization | Dashboard Development | Business Analysis
