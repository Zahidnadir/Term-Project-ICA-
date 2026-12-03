# Data Source and Data Dictionary

## Dataset provenance
- **Cleaned File:** `data/clean/sindh_solar_lighting_cleaned.csv`
- **Original Source File:** `secf1.dta` (PSLM District-Level Survey 2019–20, Section F1: Housing Characteristics)
- **Publisher:** Pakistan Bureau of Statistics (PBS)
- **Collection Period:** 2019–2020
- **Source URL:** https://www.pbs.gov.pk/content/microdata
- **Coverage:** 37,106 households across 29 districts in Sindh (18,302 rural; 18,804 urban).

## Key fields data dictionary
| Field | Meaning | Type | Unit / allowed values |
|---|---|---|---|
| `hhcode` | Unique household identifier | Integer | 9-digit PBS household code |
| `psu` | Primary Sampling Unit code | Integer | 7-digit cluster code |
| `province` | Province name | Text | `sindh` (filtered from national dataset) |
| `region` | Urban or rural classification | Text | `urban`, `rural` |
| `district` | Administrative district in Sindh | Text | 29 Sindh districts (`badin` through `umer kot`) |
| `sf1q10` | Main source of household lighting | Text | `electricity`, `solar energy`, `candles`, `firewood`, `kerosene oil\petrol\diesel`, `gas`, `othersself-explanatory` |
| `uses_solar` | Derived binary indicator for solar lighting | Integer | `1` = `solar energy`, `0` = all other lighting sources |

## Data handling
No personally identifiable information (names, CNICs, or street addresses) is present in the microdata. All analysis is aggregated at the province, region, and district levels.
