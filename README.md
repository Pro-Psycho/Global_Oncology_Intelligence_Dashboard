<div align="center">

# 🧬 Global Oncology Intelligence Dashboard

**An interactive Power BI dashboard exploring worldwide cancer incidence, severity, survival and treatment cost across 120,000 patient records.**

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0078D4)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-217346)
![Records](https://img.shields.io/badge/Records-120K-17a2b8)
![License](https://img.shields.io/badge/License-MIT-green)

</div>

![Global Oncology Overview](docs/images/page1-global-oncology-overview.jpg)

---

## Table of Contents

1. [Overview](#overview)
2. [Objectives](#objectives)
3. [Dashboard Pages](#dashboard-pages)
4. [Key Insights](#key-insights)
5. [Dataset](#dataset)
6. [Data Quality Notes](#data-quality-notes)
7. [Tech Stack and Method](#tech-stack-and-method)
8. [Repository Structure](#repository-structure)
9. [How to Use](#how-to-use)
10. [Known Issues and Future Work](#known-issues-and-future-work)
11. [Author](#author)
12. [License](#license)

---

## Overview

Cancer data is large and spread across many countries, which makes it hard to read in a plain table. This project turns **120,000 patient records** into a two-page interactive Power BI report that answers questions such as:

- How many patients are in the data, and how old are they?
- Which cancer types are the most common?
- At what stage are patients recorded?
- How do severity and survival relate?
- How do countries compare on record volume, severity and treatment cost?

Slicers on both pages (Year, Cancer Type, Gender, Country) cross-filter every card and chart, so the data can be explored from any angle.

## Objectives

- Show total records, average age, severity, survival and treatment cost at a glance.
- Track how the number of patient records changes year by year.
- Compare cancer types and stages.
- Link severity with survival across cancer types.
- Compare countries by record volume, severity and treatment cost.

## Dashboard Pages

### Page 1: Global Oncology Overview

Filters: **Year**, **Cancer Type**, **Gender**

| Visual | Type | Purpose |
|--------|------|---------|
| All Records · Average Age · Average Severity · Average Survival · Average Treatment Cost | 5 KPI cards | Headline numbers |
| Global Cancer Metrics by Country | Filled map | Geographic coverage |
| Annual Patient Record Trends | Line chart | Records per year |
| Patient Records by Cancer Type | Bar chart | Most common cancers |
| Cancer Stage Distribution | Donut chart | Share of records by stage |
| Cancer Severity vs. Survival Outcomes | Scatter plot | Severity vs. survival per cancer type |

### Page 2: Geographic Intelligence

Filters: **Country**, **Year**, **Cancer Type**

![Geographic Intelligence](docs/images/page2-geographic-intelligence.jpg)

| Visual | Type | Purpose |
|--------|------|---------|
| Total Records · Average Treatment Cost | 2 KPI cards | Headline numbers |
| Record Count by Country | Map | Where the data comes from |
| Top 10 Countries by Records Count | Bar chart | Volume ranking |
| Average Severity by Country | Column chart | Severity comparison |
| Average Treatment Cost by Country | Treemap | Cost comparison |

## Key Insights

All figures below are calculated directly from the CSV in `data/`.

| Area | Finding |
|------|---------|
| **Scale** | 120,000 records from 22 distinct countries. Average age is **56.50**. |
| **Cancer types** | **Lung** (17,322 · 14.4%) and **Breast** (16,803 · 14.0%) lead, followed by Prostate (13,316 · 11.1%). |
| **Stage** | Stage III is the largest group (26.32%). About **46%** of records are Stage III or IV. |
| **Severity and survival** | Average severity is **4.33** and average survival is **5.23 years**. Across cancer types, lower severity goes with longer survival (Colon: highest severity 4.93, lowest survival 5.03 yrs). |
| **Stage and survival** | Average survival falls from **6.76 yrs (Stage I)** to **3.57 yrs (Stage IV)**, while average treatment cost rises from **$40.2K** to **$57.7K**. |
| **Cost** | Average treatment cost is **$48,298**. Country averages range from about $44.9K to $52.9K. |
| **Top countries** | India (14,113) and China (14,051) together hold about **23%** of all records. |
| **Gender** | Male and Female records look very similar. The "Other" group (13.7% of records) has higher average severity (4.95 vs ~4.24) and cost ($52.7K vs ~$47.6K). |
| **Risk factors** | At record level, Smoking (r = 0.33), Air Pollution (0.27), Alcohol Use (0.27) and Genetic Risk (0.26) show a moderate positive relationship with severity. Survival and severity are moderately negatively related (r = −0.38). |
| **Time** | About 5K records per year from 2015–2020, then 17.6K–19.7K per year in 2021–2024. 2025 has 15.4K. See the note on this step change below. |

> Correlation is not causation. These are descriptive patterns in the dataset, not clinical conclusions.

## Dataset

- **File:** [`data/global_cancer_intelligence_dashboard_dataset.csv`](data/global_cancer_intelligence_dashboard_dataset.csv)
- **Size:** 120,000 rows × 15 columns, no missing values, no duplicate records
- **Grain:** one row per patient

| Column | Description |
|--------|-------------|
| `Patient_ID` | Unique patient identifier |
| `Age` | Age in years (18–95) |
| `Gender` | Male, Female, Other |
| `Country_Region` | Country of the patient |
| `Year` | Record year (2015–2025) |
| `Genetic_Risk`, `Air_Pollution`, `Alcohol_Use`, `Smoking`, `Obesity_Level` | Risk-factor scores (0–10) |
| `Cancer_Type` | 12 cancer types |
| `Cancer_Stage` | Stage 0 to Stage IV |
| `Treatment_Cost_USD` | Treatment cost in US dollars |
| `Survival_Years` | Survival in years |
| `Target_Severity_Score` | Severity score (0–9.16) |

Full details are in the [**Data Dictionary**](data/DATA_DICTIONARY.md).

> **Data source and licence:** add the original source of the dataset and its licence here before publishing, for example `Source: <link>`. If you redistribute the CSV, make sure its licence allows it.

## Data Quality Notes

Please read these before interpreting the dashboard:

1. **Duplicate country labels.** `USA` / `United States` and `UK` / `United Kingdom` appear as separate countries. Merged, the United States has 11,960 records (3rd largest) and the UK 8,139. The two labels also differ in average cost, so "USA has the highest average cost" is partly a labelling effect.
2. **Step change in 2021.** Records jump from about 5K to about 18K per year. This is more likely a change in data collection than a real rise in cancer cases.
3. **Colon vs. Colorectal** are separate categories and may overlap.
4. **Stage 0** has higher average severity and cost than Stage I and II, so these measures do not rise smoothly with stage.

More detail is in the [Data Dictionary](data/DATA_DICTIONARY.md#data-notes).

## Tech Stack and Method

| Tool | Use |
|------|-----|
| **Microsoft Power BI Desktop** | Report design and visuals |
| **Power Query** | Loading, cleaning and setting data types |
| **DAX** | Measures for record counts and averages ([see measures](docs/DAX_MEASURES.md)) |
| **Slicers and cross-filtering** | Interactive exploration |

**Design:** Page 1 uses a dark navy theme with glowing cyan and pink accents and a ribbon/DNA motif. Page 2 uses a light blue healthcare theme. Both pages are built at 1920 × 1080.

## Repository Structure

```
global-oncology-intelligence-dashboard/
├── README.md
├── LICENSE
├── .gitignore
├── dashboard/
│   └── GLOBAL_ONCOLOGY_INTELLIGENCE.pbix        # Power BI report
├── data/
│   ├── global_cancer_intelligence_dashboard_dataset.csv
│   └── DATA_DICTIONARY.md
└── docs/
    ├── GLOBAL_ONCOLOGY_INTELLIGENCE_DASHBOARD_REPORT.pdf   # Full project report
    ├── DAX_MEASURES.md
    └── images/
        ├── page1-global-oncology-overview.jpg
        └── page2-geographic-intelligence.jpg
```

## How to Use

**Requirements:** Windows with [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/global-oncology-intelligence-dashboard.git
   ```
2. Open `dashboard/GLOBAL_ONCOLOGY_INTELLIGENCE.pbix` in Power BI Desktop.
3. If Power BI shows a data-source error, go to **Home → Transform data → Data source settings → Change Source** and point it to `data/global_cancer_intelligence_dashboard_dataset.csv` on your machine, then click **Refresh**.
4. Use the slicers (Year, Cancer Type, Gender on Page 1; Country, Year, Cancer Type on Page 2) to explore the data.

The map visuals need an internet connection (Bing Maps). For the full written walkthrough of every KPI and chart, see the [project report (PDF)](docs/GLOBAL_ONCOLOGY_INTELLIGENCE_DASHBOARD_REPORT.pdf).

## Known Issues and Future Work

**Known issues**

- [ ] Data labels on *Average Severity by Country* show "0K" because of a number-format setting. Change the label format to a decimal number (for example `0.00`).
- [ ] Standardise country names in Power Query (`USA` → `United States`, `United Kingdom` → `UK`).
- [ ] The Page 1 tab is named "GLOBAL ONCOLOGY INTELLIGENCE"; consider renaming it to "Global Oncology Overview" to match the report.

**Future work**

- Survival and cost by cancer stage
- Age-group analysis
- Gender comparison page
- Risk-factor analysis (smoking, pollution, alcohol, obesity, genetic risk)
- Predictive model for survival based on stage, severity and cost

## Author

**Utsav Dhobi**

- GitHub: [@your-username](https://github.com/your-username)
- LinkedIn: [your-profile](https://www.linkedin.com/in/your-profile)

If you find this project useful, please consider giving it a ⭐.

## License

The code and documentation in this repository are released under the [MIT License](LICENSE). The dataset keeps its original licence (see the note in the [Dataset](#dataset) section).

> **Disclaimer:** this project is for data-analysis and learning purposes only. It is not medical advice and should not be used for clinical decisions.
