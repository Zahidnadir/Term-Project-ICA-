# Final Report: Solar Panels in Sindh — A Rural-Urban and District-Wise Analysis of Household Lighting

**Team:** 101488 - 7
**Dataset:** PBS PSLM District-Level Survey 2019–20 (`sindh_solar_lighting_cleaned.csv`)  
**Sample Size:** 37,106 households across 29 districts in Sindh  

## Executive summary
Using official microdata from the Pakistan Bureau of Statistics (PSLM 2019–20), we analyzed primary household lighting sources across 37,106 households in Sindh. Overall, **5.78%** of Sindh households (**2,145 households**) rely on solar energy as their main source of lighting. Adoption is heavily concentrated in rural areas (**10.20%**) compared to urban areas (**1.48%**), and varies sharply by district—from **18.25% in Thatta** and **17.88% in Jamshoro** down to **0.07% in Korangi**.

## Research question
How does the use of solar panels for household lighting differ across the districts of Sindh, and how do these patterns vary between urban and rural households?

## Data and method
We extracted Sindh records (`province == 'sindh'`) from `secf1.dta`, yielding **37,106 households** across **29 districts** with zero missing values or duplicate household codes in our target fields. Using Python (`pandas`, `matplotlib`, `seaborn`, `scikit-learn`), we conducted descriptive, diagnostic, and predictive analyses.

## Key findings
1. **Lighting Mix Across Sindh (`sf1q10`):**
   - Grid electricity: **31,614** households (**85.20%**)
   - Solar energy: **2,145** households (**5.78%**)
   - Other sources: **1,498** (**4.04%**); Candles: **1,316** (**3.55%**); Firewood: **341** (**0.92%**); Kerosene/petrol/diesel: **140** (**0.38%**); Gas: **52** (**0.14%**).
2. **Rural vs. Urban Gap:**
   - **Rural Sindh:** **1,867 / 18,302** households (**10.20%**) use solar lighting.
   - **Urban Sindh:** **278 / 18,804** households (**1.48%**) use solar lighting.
3. **District-Level Extremes:**
   - **Top 5 Districts:** Thatta (**18.25%**, 182/997), Jamshoro (**17.88%**, 125/699), Jacobabad (**17.83%**, 181/1,015), Ghotki (**17.15%**, 253/1,475), and Sukkur (**11.33%**, 126/1,112).
   - **Bottom 5 Districts:** Korangi (**0.07%**, 1/1,361), Karachi Central (**0.11%**, 3/2,667), Karachi South (**0.11%**, 2/1,752), Karachi East (**0.43%**, 10/2,337), and Karachi Malir (**0.55%**, 7/1,268).
   - **Notable Intra-District Contrasts:** In Jamshoro (**25.05% rural** vs. **4.51% urban**) and Karachi West (**22.33% rural** vs. **0.15% urban**), solar lighting is concentrated almost entirely in rural pockets, whereas Thatta shows high adoption in both rural (**18.13%**) and urban (**18.78%**) areas.
     ## Predictive modeling results
To evaluate how strongly geography alone explains household solar lighting adoption, we trained an 80/20 stratified Logistic Regression model predicting `uses_solar` from `region` (urban/rural) and `district` (29 districts):

- **Test Accuracy:** **94.22%** (evaluated on 7,422 held-out test households)
- **ROC-AUC Score:** **0.810**
- **Interpretation:** Because only 5.78% of households in the dataset use solar as their primary lighting source, raw accuracy closely mirrors the majority-class baseline (94.22%). However, the **0.810 ROC-AUC score** confirms that district and urban/rural location strongly distinguish solar-adopting households from non-solar households without needing household income or grid-outage variables.
- **Model Limits:** The model estimates probability based solely on location and cannot capture household-level income, roof ownership, or backup solar usage.

## Recommendations (Prescriptive)
- **What & Where:** Deploy targeted micro-solar home lighting subsidies in underserved rural districts that still have low solar uptake and high non-electric lighting reliance (such as rural **Larkana at 1.90%**, **Mirpur Khas at 3.23%**, and **Umerkot at 3.67%**).
- **Who:** Sindh Energy Department (Sindh Solar Energy Project) in partnership with rural microfinance institutions.
- **How to Measure:** Track district-wise rural solar lighting share in subsequent PSLM survey waves, setting an illustrative target of raising rural adoption in bottom-quartile districts above the provincial rural average (**10.20%**).

## Limitations
1. **Survey Vintage (2019–20):** Reflects pre-2023 adoption and does not capture Pakistan's recent residential solar expansion driven by rising grid tariffs.
2. **Primary Source Only:** `sf1q10` captures only the *main* lighting source, undercounting grid-connected households that use solar panels as secondary backup.
3. **Associational Findings:** District and urban/rural differences reflect geographic and infrastructure patterns rather than direct proof of causation.
