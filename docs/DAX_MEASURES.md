# DAX Measures

The report uses the measures below. The table name in the Power BI model is `global cancer intelligence dashboard dataset`.

> **Note:** these definitions are written to match the measure names and the values shown on the dashboard (120K records, 56.50 average age, 4.33 severity, 5.23 survival, 48.30K cost). Open `dashboard/GLOBAL_ONCOLOGY_INTELLIGENCE.pbix` in Power BI Desktop → *Model view* to confirm they match the exact expressions in your file, and edit this page if any differ.

```DAX
All Records = COUNTROWS ( 'global cancer intelligence dashboard dataset' )

Total Records = COUNTROWS ( 'global cancer intelligence dashboard dataset' )

Average Age = AVERAGE ( 'global cancer intelligence dashboard dataset'[Age] )

Average Severity = AVERAGE ( 'global cancer intelligence dashboard dataset'[Target_Severity_Score] )

Average Survival = AVERAGE ( 'global cancer intelligence dashboard dataset'[Survival_Years] )

Average Treatment Cost = AVERAGE ( 'global cancer intelligence dashboard dataset'[Treatment_Cost_USD] )
```

| Measure | Used on |
|---------|---------|
| All Records | Page 1 KPI card, donut chart |
| Total Records | Page 2 KPI card, map, Top 10 bar chart |
| Average Age | Page 1 KPI card, scatter-plot tooltip |
| Average Severity | KPI card, scatter plot (x-axis), country column chart, tooltips |
| Average Survival | KPI card, scatter plot (y-axis), tooltips |
| Average Treatment Cost | KPI cards (both pages), country treemap, tooltips |
| Records by Year | Annual trend line chart (on the `Calendar` table) |

The model also contains two date tables, `Calendar` (Page 1 Year slicer) and `DimYear` (Page 2 Year slicer).
