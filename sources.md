# Data Sources & Provenance

- **Primary Dataset:** Pakistan Social and Living Standards Measurement (PSLM) District-Level Survey 2019–20
- **Publisher:** Pakistan Bureau of Statistics (PBS), Government of Pakistan
- **Official Portal:** https://www.pbs.gov.pk/content/microdata (PSLM District Level Survey 2019-20 Microdata → Data in STATA [zip] → `secf1.dta`)
- **Reference Documents:** District Questionnaires PSLM 2019–20 (Section F1, Question `sf1q10`: Main Source of Lighting) and Coding Scheme – Annexure-A (Province Code `3` = Sindh; District Codes `01`–`29`).
- **Derived Clean Dataset:** `data/clean/sindh_solar_lighting_cleaned.csv` (filtered to `province == 'sindh'`, 37,106 rows, with binary indicator `uses_solar`).
- **Redistribution Note:** Raw PBS microdata (`secf1.dta`) is excluded from the repository; follow the official PBS portal link above to download the original archive.
