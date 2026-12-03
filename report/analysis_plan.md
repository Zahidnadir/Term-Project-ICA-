# Analysis Plan

## Questions
1. **Descriptive:** What percentage of surveyed households in Sindh use solar panels as their primary lighting source, and which districts rank highest and lowest?
2. **Diagnostic:** How does solar lighting adoption differ between rural and urban households across Sindh and within individual districts?
3. **Predictive:** How well can a baseline logistic regression model classify household solar lighting use using `region` and `district` alone?
4. **Prescriptive:** Which districts and household segments should receive targeted off-grid solar support?

## Planned steps
1. Load `secf1.dta`, filter to Sindh, verify `sf1q10` categories, and export `sindh_solar_lighting_cleaned.csv`.
2. Compute province-wide counts and percentages across all seven lighting categories in `sf1q10`.
3. Group by `district` to calculate total surveyed households, solar households, and solar adoption percentage for all 29 districts (`chart1_district_ranking.png`).
4. Group by `region` (`rural` vs. `urban`) and create a `district × region` pivot table (`chart2_urban_rural_bar.png` and `chart3_district_heatmap.png`).
5. Train an 80/20 stratified logistic regression model predicting `uses_solar` from `region` and `district`, evaluating Test Accuracy and ROC-AUC.
6. Translate findings into targeted recommendations and explicit data limitations.

## Interpretation rules
- Use associative language ("is higher in", "is linked to") rather than claiming solar adoption is caused by a single variable.
- Clearly distinguish between primary lighting source (`sf1q10`) and total solar panel ownership.
- Note that 2019–20 survey figures precede Pakistan's 2023–2024 grid tariff hikes and residential solar boom.
