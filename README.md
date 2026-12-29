# Employee Attrition & Retention Intelligence – HR Analytics in Power BI

## Project Overview

A four-page interactive Power BI dashboard that shows where employees leave, who leaves, and which work conditions are linked to leaving.

**Headline result:** The overall attrition rate is 16.12% (237 of 1,470 employees). Job Level 1 employees who work overtime have a rate of 52.56%.

## Business Problem

HR knows how many people left, but not who left, where, or under what conditions. The goal is to find the higher-attrition groups and give HR data-based directions to improve retention.

## Dataset

| Item | Detail |
|---|---|
| Source | IBM HR Analytics Employee Attrition & Performance (Kaggle) |
| File | WA_Fn-UseC_-HR-Employee-Attrition.csv |
| Size | 1,470 rows, 35 columns (one row per employee) |
| Quality | No missing values, no duplicate rows |

This is fictional sample data. The CSV file is not included in this repository.

## Tools and Technologies

Power BI Desktop: Power Query, data model, DAX

## Workflow

1. Profiled the data in Power Query.
2. Cleaned and prepared the columns.
3. Created DAX measures.
4. Built a four-page dashboard.
5. Summarised findings and directions for HR.

## Data Cleaning and Preparation

- Removed 3 columns with a single value (`EmployeeCount`, `StandardHours`, `Over18`).
- Added text labels for coded scores, such as Job Satisfaction.
- Created Age, Tenure, Distance, Income and Promotion groups.
- Added an Attrition Flag and sort-order columns, and renamed columns.

## Analysis and Methodology

The model is a single `Employees` table, because the data has one entity.

Key DAX measures: `Total Employees`, `Attrition Count`, `Retained Employees`, `Attrition Rate %`, `Company Attrition Rate` and `Attrition Rate vs Company`.

Rates are read together with group sizes, so that small groups do not mislead.

## Key Business Insights

| Group | Attrition Rate | Employees in Group |
|---|---:|---:|
| Sales Representative | 39.8% | 83 |
| Age 18–25 | 35.8% | 123 |
| 0–1 years at company | 34.9% | 215 |
| Works overtime | 30.5% | 416 |
| Monthly income under 3K | 28.6% | 395 |
| Job Level 1 | 26.3% | 543 |

- **Highest-risk group:** Job Level 1 with overtime is 10.6% of employees but 34.6% of all leavers.
- **Overtime:** 30.5% with overtime vs 10.4% without.
- **Rate and count differ:** Research & Development has the most leavers (133) but a below-average rate (13.8%).
- **Gender:** The difference is small (Male 17.0%, Female 14.8%).

## Business Recommendations

These are directions to test, not proven fixes.

| Finding | Direction | How to Measure |
|---|---|---|
| Job Level 1 with overtime | Check how much overtime they work, and why | Attrition rate of this group |
| High attrition at 0–1 years | Improve onboarding and early support | Attrition rate of the 0–1 year group |
| No stock option or low pay | Review retention options | Attrition rate of these groups |
| Low satisfaction or bad work-life balance | Regular feedback and check-ins | Satisfaction scores and attrition rate |

## Dashboard Preview

### 1. Overview
![Overview](images/page1_overview.png)

### 2. Attrition
![Attrition](images/page2_attrition.png)

### 3. Root Cause
![Root Cause](images/page3_root_cause.png)

### 4. Strategy
![Strategy](images/page4_strategy.png)

## Project Folder Structure

```text
├── power_bi          Power BI dashboard
├── documentation     Project report (PDF)
├── images            Dashboard screenshots
└── README.md
```

## Limitations

- The data is fictional and a single snapshot, so it shows no change over time.
- The patterns do not prove cause, and some factors overlap.
- Risk combinations were found by exploring this same data, so they may be weaker on new data.

## Conclusion

Attrition is concentrated in early-tenure, entry-level and overtime groups. Job Level 1 employees working overtime are the first group HR should look into.
