# Weekly Progress Log

- **Team:** 101488 - 7
- **Project:** Solar Panels in Sindh: A Rural-Urban and District-Wise Analysis of Household Lighting
- **Attendees:** Umar Salman Abbasi, Zahid Nadir, Naveed Ahmed, Muhammad Irtiza Awan
### Completed milestones
- **Week 1:** Finalized research question, downloaded PBS PSLM 2019–20 microdata (`secf1.dta`) and Annexure-A coding scheme, and verified Sindh province/district coverage.
- **Week 2:** Inspected `secf1.dta` in Jupyter Notebook, identified `sf1q10` as Main Source of Lighting, verified 0 missing/duplicate records across 37,106 Sindh households, and exported `sindh_solar_lighting_cleaned.csv`.
- **Week 3:** Generated descriptive district rankings, rural-vs-urban comparisons, three high-resolution charts (`figures/`), baseline logistic regression metrics, and GitHub documentation.

### Decisions
- Focused exclusively on Sindh (37,106 households across 29 districts) rather than national comparisons to preserve district-level granularity.
- Included both overall district rankings and a `district × region` heatmap to highlight intra-district rural–urban disparities.
