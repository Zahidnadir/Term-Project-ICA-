# Data Quality Log

## File inspected
`data/clean/sindh_solar_lighting_cleaned.csv` (filtered from PBS `secf1.dta`) — **37,106 rows and 34 columns**.

## Checks and results
| Check | Method / rule | Result | Decision |
|---|---|---|---|
| Row and column count | `df.shape` after filtering `province == 'sindh'` | 37,106 rows, 34 columns | Recorded |
| District coverage | `df['district'].nunique()` | 29 Sindh districts | Confirmed complete |
| Missing values | `df[key_cols].isna().sum()` | 0 missing values in `hhcode`, `psu`, `province`, `region`, `district`, `sf1q10`, `uses_solar` | No imputation needed |
| Duplicate records | `df.duplicated().sum()` and `df['hhcode'].duplicated().sum()` | 0 duplicate rows; 37,106 unique `hhcode` IDs | Accepted |
| Categorical cleanup | Convert STATA categoricals to plain strings | Removed 100+ zero-count non-Sindh district categories from plotting axes | Applied in cleaning |
| Urban-only districts | Cross-tabulate `district` vs. `region` | 4 Karachi districts (`karachi central`, `karachi east`, `karachi south`, `korangi`) have 0 rural records (`NaN` in rural pivot cells) | Documented as expected urban geography |

## Cleaning decisions
1. Filtered the national PSLM `secf1.dta` dataset strictly to `province == 'sindh'` (37,106 households).
2. Identified `sf1q10` as Main Source of Lighting (after verifying via variable labels that `sf1q09` was cooking fuel).
3. Converted `district` and `region` from STATA categoricals to clean text strings so non-Sindh districts do not appear with 0% bars in charts.
4. Created binary column `uses_solar` (`1` where `sf1q10 == 'solar energy'`, `0` otherwise).

## Remaining concerns
Four Karachi districts (`Karachi Central`, `Karachi East`, `Karachi South`, `Korangi`) are 100% urban in the sample, so they have no rural comparison bar/cell. Additionally, `sf1q10` records only the *primary* lighting source and does not capture households using solar panels solely for daytime fans or backup power.
