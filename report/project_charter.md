# Project Charter

## Team and project
- **Team ID:** 101488 - 7
- **Project title:** Solar Panels in Sindh: A Rural-Urban and District-Wise Analysis of Household Lighting
- **Team members:** Umar Salman Abbasi (Data & Analysis Lead); Naveed Ahmed (Coordinator); Muhammad Irtiza Awan (Analysis Co-Lead);  Zahid Nadir (Documentation & Presentation)
- **Course:** Introduction to Computer Applications — Python Data Analytics
- **Status:** Completed analysis using official PBS PSLM 2019–20 microdata.

## Problem and research question
Access to reliable household lighting varies sharply across Sindh due to differences in grid infrastructure and geographic remoteness. Our research question is:

> How does the use of solar panels for household lighting differ across the districts of Sindh, and how do these patterns vary between urban and rural households?

## Objectives
1. Load and filter the PBS PSLM 2019–20 Section F1 housing dataset (`secf1.dta`) for Sindh.
2. Inspect dimensions, data types, missing values, and duplicate household records.
3. Quantify overall, district-wise (29 districts), and rural-vs-urban solar lighting adoption.
4. Build three clear visualizations (district ranking bar chart, urban-rural bar chart, and district-by-region heatmap) and a baseline logistic regression classifier.
5. State data limitations and recommend targeted policy actions without making unsupported causal claims.

## Scope
**Included:** 37,106 surveyed households across all 29 districts of Sindh in PSLM 2019–20, descriptive/diagnostic summaries, three figures, and a baseline classification model.  
**Excluded:** Multi-year time-series forecasting, causal claims, electricity tariff calculations, and post-2020 solar market growth.

## Deliverables
- Reproducible Jupyter Notebook (`notebooks/sindh_solar_lighting_analysis.ipynb`)
- Cleaned dataset (`data/clean/sindh_solar_lighting_cleaned.csv`)
- Project documentation (`report/01_project_charter.md` to `08_presentation_plan.md`)
- Three high-resolution charts (`figures/`) and poster/presentation slides
