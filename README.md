# Solar Panels in Sindh: A Rural-Urban and District-Wise Analysis of Household Lighting

**Course:** Introduction to Computer Applications — Python Data Analytics  
**Team ID:** 101488-7 
**Team Members:** Umar Salman Abbasi, Muhammad Irtiza Awan, Naveed Ahmed, Zahid Nadir  

## Research Question
How does the use of solar panels for household lighting differ across the 29 districts of Sindh, and how do these patterns vary between urban and rural households?

## Key Findings (PSLM 2019–20)
- **Overall Sindh Adoption:** Out of **37,106** surveyed households across **29 districts** in Sindh, **2,145 households (5.78%)** use solar energy as their main source of lighting. Grid electricity remains dominant at **85.20%** (31,614 households).
- **Massive Rural–Urban Divide:** **10.20%** of rural households (1,867 of 18,302) rely on solar lighting compared to only **1.48%** of urban households (278 of 18,804)—a **6.9x higher adoption rate** in rural areas.
- **Top vs. Bottom Districts:** Adoption is highest in **Thatta (18.25%)**, **Jamshoro (17.88%)**, **Jacobabad (17.83%)**, and **Ghotki (17.15%)**, while urban-heavy Karachi districts show the lowest rates (**Korangi 0.07%**, **Karachi Central 0.11%**, **Karachi South 0.11%**).
- - **Predictive Model Performance:** A stratified 80/20 logistic regression model trained solely on `region` and `district` achieved **94.22% test accuracy** and a **0.810 ROC-AUC score**, demonstrating strong geographic predictability of household solar lighting adoption across Sindh.

## Repository Contents
- `notebooks/sindh_solar_lighting_analysis.ipynb` — Complete Python analysis, cleaning, and visualization code.
- `data/clean/sindh_solar_lighting_cleaned.csv` — Cleaned Sindh subset (37,106 rows, 34 columns).
- `figures/` — High-resolution charts saved by the notebook.
- `report/` — Full project documentation (`01_project_charter.md` through `08_presentation_plan.md`).
- `SOURCES.md` & `AI_USE_LOG.md` — Data provenance and Generative AI verification log.

## How to Reproduce
1. Install dependencies: `pip install -r requirements.txt`
2. Open `notebooks/sindh_solar_lighting_analysis.ipynb` in Jupyter Notebook.
3. Select **Kernel → Restart & Run All** to regenerate all tables, metrics, and PNG figures.

## Limitations & GenAI Disclosure
- Data come from the cross-sectional **PBS PSLM 2019–20** survey and reflect *primary* lighting source only (capturing pre-2023 adoption levels and excluding secondary/backup solar setups).
- Generative AI was used to assist with Python debugging, chart formatting, and documentation structure; all code and statistics were verified directly against the dataset (see `AI_USE_LOG.md`).
