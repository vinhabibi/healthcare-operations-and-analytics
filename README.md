# Healthcare Operations Dashboard

Interactive Power BI dashboard and live web dashboard analyzing 55,500 patient admission records — built for the *Developing Interactive Dashboards and Business Reports for Data-Driven Decision Making* practical (Internal Attachment, Week 5).

**[View the live dashboard →](https://vinhabibi.github.io/healthcare-operations-and-analytics/)**

---

## Overview

Raw healthcare admission data rarely speaks for itself. This project takes a 55,500-row patient admissions dataset through a full BI workflow — cleaning, modeling, visualization, and data storytelling — to answer a simple question: *what does this data actually tell us, and what doesn't it?*

The result is two versions of the same dashboard:
- A **Power BI report** (`.pbix`) with full interactivity, DAX measures, and cross-filtering slicers
- A **live web version** (`index.html`, hosted via GitHub Pages) built with Chart.js, computing every KPI and chart client-side from the full cleaned dataset — no server required

## Dataset

| | |
|---|---|
| Source | `healthcare_dataset.csv` — patient admission records |
| Raw records | 55,500 |
| Cleaned records | 54,860 |
| Fields | 15 (demographic, clinical, administrative, financial, time-based) |
| Time span | May 2019 – May 2024 |

**Cleaning steps applied:**
- Removed exact duplicate rows (all 15 columns)
- Filtered out invalid negative `Billing Amount` values
- Converted `Date of Admission` / `Discharge Date` from text to proper Date type
- Standardized inconsistent name casing
- Trimmed whitespace across all text columns
- Added `Length of Stay` (Discharge Date − Date of Admission) and `Admission Month` as calculated fields

## KPIs

| Metric | Value |
|---|---|
| Total Billing | ≈ $1.40 billion |
| Total Patients | 54,860 |
| Avg Billing per Patient | ≈ $25,595 |
| Avg Length of Stay | 15.50 days |

## Dashboard

![Healthcare Operations Dashboard](./healthcare_dashboard_static.png)

**Visualizations:**
- **Line chart** — Total Admissions by Year
- **Bar chart** — Average Billing by Medical Condition
- **Donut chart** — Insurance Provider Share
- **Stacked bar chart** — Test Results by Medical Condition (substituted for a map visualization, since the source data has no geographic field)

**Filters:** Gender, Admission Type, Medical Condition, Date of Admission — all cross-filter the KPIs and charts together.

## Key Insights

**Billing doesn't track medical condition.** Average billing per patient varies by less than $700 across all six recorded conditions (~$25,200–$25,900). Cost in this dataset isn't meaningfully driven by diagnosis — the fields behave as if assigned independently rather than reflecting real clinical or financial relationships.

**Apparent yearly dips are a data artifact, not a trend.** Admissions look lower at both ends of the timeline (2019, 2024) — but the dataset only covers partial years at each end (starts May 2019, ends May 2024). Neither point reflects a real change in patient volume.

**Test outcomes, admission type, and insurance coverage are all close to evenly distributed** — no single condition, provider, or admission type dominates. This is a useful reminder that a dataset can be clean and complete while still not containing the correlations you might expect to find in it.

**Full data storytelling and reflection writeup:** see [`Healthcare_Dashboard_Report.docx`](./Healthcare_Dashboard_Report.docx)

## Repository Structure

```
healthcare-operations-and-analytics/
├── index.html                          # Live dashboard (GitHub Pages)
├── dashboard/
│   └── Healthcare_Dashboard.pbix       # Power BI report
├── data/
│   └── healthcare_dataset_clean.csv    # Cleaned dataset
├── report/
│   └── Healthcare_Dashboard_Report.docx
├── presentation/
│   └── Healthcare_Dashboard_Presentation.pptx
├── screenshots/
│   └── healthcare_dashboard_static.png
└── README.md
```

## Tools

- **Power BI Desktop** — data modeling, DAX measures, interactive report
- **Power Query** — data cleaning and transformation
- **Chart.js** — live web dashboard rendering
- **GitHub Pages** — hosting the live version

## Running Locally

The web dashboard is fully self-contained — no build step, no dependencies to install.

```bash
git clone https://github.com/vinhabibi/healthcare-operations-and-analytics.git
cd healthcare-operations-and-analytics
open index.html   # or just double-click it
```

To explore the Power BI version, open `dashboard/Healthcare_Dashboard.pbix` in Power BI Desktop (free download from Microsoft).

## Author

**Vincent Kimutai**
Internal Attachment Practical — Week 5

---

*This project was built as part of a practical assignment on interactive dashboards and business intelligence reporting. The dataset is a public healthcare dataset used for educational purposes.*
