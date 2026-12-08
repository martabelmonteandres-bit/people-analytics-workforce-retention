# People Analytics: Workforce & Retention Analysis

## 1. Project Overview

This project explores workforce trends and employee turnover in the UK Civil Service.

The main goal is to understand workforce changes, analyse employee movements and identify differences between departments.

The analysis uses official government statistics for 2026 and presents the results through an interactive Tableau dashboard.

## 2. Business Questions

- How has workforce size changed over time?
- How many employees join and leave the organisation?
- How has the employee turnover rate changed?
- Are there differences between departments?
- How is the workforce distributed by gender and responsibility level?

## 3. Dataset

**Source:** UK Government – Civil Service Statistics 2026.

[Official dataset and publication](https://www.gov.uk/government/statistics/civil-service-statistics-2026)

The dataset includes workforce information as of 31 March 2026, together with historical data on employee movements and turnover.

## 4. Tools Used

- **Google Sheets:** Data inspection and basic data preparation.
- **Tableau Desktop:** Data visualisation, calculated fields and interactive dashboard.
- **GitHub:** Project documentation and file management.

## 5. Key Findings

- The Civil Service had 557,825 employees in March 2026.
- There were 42,855 new entrants and 37,945 leavers in 2025/26.
- The turnover rate was 6.9%.
- The resignation rate was 3.1%.
- Employee movements varied across departments.
- Workforce composition differed across gender and responsibility levels.

## 6. Dashboard Preview

![People Analytics Dashboard](images/people-analytics-dashboard.png)

## 7. Limitations

The dataset contains aggregated workforce statistics, not individual employee records.

Some values are rounded or confidential. Department-level totals may not include all reported movements.

The analysis identifies trends and differences, but it cannot explain the individual reasons behind employee decisions or establish causal relationships.

## 8. Project Structure

```text
People_Analytics_Workforce_Retention/
├── data/
│   ├── civil_service_statistics_2026.ods
│   ├── Historical_Movements.csv
│   ├── Turnover_Trends.csv
│   ├── Workforce_Profile.csv
│   ├── Department_Movements.csv
│   ├── Gender_Distribution.csv
│   └── Profession_Distribution_Final.csv
├── tableau/
│   └── People_Analytics_Dashboard.twbx
├── images/
│   └── people-analytics-dashboard.png
└── README.md
```

## 9. Use of AI

AI tools were used to support learning, improve the data preparation process, explore Tableau features and solve technical issues.

They also helped review the analysis and improve project documentation.
