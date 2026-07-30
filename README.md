# Job Analytics — Tableau Internship Project

## Overview
A one-month Tableau internship project analyzing a 1.6M-row synthetic job postings dataset ([Kaggle: Job Description Dataset](https://www.kaggle.com/datasets/ravindrasinghrana/job-description-dataset)). The project covers 6 assigned visualization tasks — bar charts, scatter plots, box plots, stacked bar charts, treemaps, and geographic mapping — each built with a chain of specific business filters and calculated fields.

## Live Dashboards

**All 6 Tasks Dashboard**
[View on Tableau Public](https://public.tableau.com/shared/5WRCXGYKH?:display_count=n&:origin=viz_share_link)
Combines all 6 assigned tasks into a single interactive dashboard.

**Training / Job Analytics Dashboard**
[View on Tableau Public](https://public.tableau.com/views/Training_Dashboard_17851512783580/JobAnalyticsDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
A broader exploratory dashboard covering job market trends across the full dataset.

## Tasks Summary

| Task | Chart Type | Description |
|------|-----------|-------------|
| 1 | Bar Chart | Preference vs Work Type (Intern), filtered by salary and company size |
| 2 | Scatter Plot | Company Size vs Company Name for Mechanical Engineer roles, with country/vowel-count filters |
| 3 | Box-and-Whisker Plot | Salary distribution for Intern roles across multiple demographic/date filters |
| 4 | Stacked Bar Chart | India vs Germany job posting comparison across 3 job titles |
| 5 | Treemap | Top companies hiring Data Scientists/Data Engineers on LinkedIn |
| 6 | Map | African country job postings meeting a 9-condition filter chain |

## Key Findings

Several tasks in this project involved stacking 6–9 simultaneous filter conditions. A significant and consistent finding across the internship was that **heavily compounded filters often reduced the qualifying dataset to a single result or zero results**, even when each individual condition was reasonable on its own:

- **Task 2**: Filter chain narrowed results to 6 qualifying companies.
- **Task 4**: Full filter chain (B.Tech + Full-Time + Experience >2 years) eliminated all India postings — only Germany + Art Teacher survived, undermining the task's own "India vs Germany comparison" premise.
- **Task 5**: Only 2 companies qualified before the posting-date filter; adding the date range (01/01/2023–06/01/2023) reduced this to 0.
- **Task 6**: 11 African countries qualified before the "Contact Person's name starts with A" filter; none of the surviving contacts' names started with A, reducing the result to 0.

These findings were documented with supporting evidence (intermediate filter states, screenshots, and diagnostic tables) and flagged for clarification during the internship.

## Tools & Skills
- **Tableau Public** — dashboard/visualization building, calculated fields (REGEXP_EXTRACT, string parsing), box plots, treemaps, geographic mapping, dashboard actions
- **Data Cleaning** — parsing text-based ranges (Salary Range, Experience) into numeric fields via regex
- **Diagnostic Analysis** — systematically isolating which filter in a chain caused unexpected zero-row results

## Dataset
[Job Description Dataset (Kaggle)](https://www.kaggle.com/datasets/ravindrasinghrana/job-description-dataset) — a synthetic dataset of ~1.6M job postings generated for practice/training purposes.






