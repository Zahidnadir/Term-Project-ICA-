# GenAI Use and Verification Log

## Team disclosure
We used a generative AI assistant (Google Gemini) to help locate the correct PSLM Section F1 variable (`sf1q10`), troubleshoot Python `pandas`/`seaborn` errors, and structure our GitHub markdown documentation. Every number, table, and chart in this repository was generated and verified directly from our Python notebook and `sindh_solar_lighting_cleaned.csv`.

## Activity record
| Date | Task | AI assistance | Human verification | Outcome |
|---|---|---|---|---|
| 2026-12-01 | Identify lighting variable in `secf1.dta` | Provided script using `StataReader.variable_labels()` to inspect `sf1q06`–`sf1q10` | Caught that `sf1q09` was cooking fuel and verified `sf1q10` was Main Source of Lighting | Accepted after checking `value_counts()` |
| 2026-12-02 | Fix `KeyError` & extra districts in bar chart | Explained that STATA categoricals retained non-Sindh districts and suggested `.astype(str)` | Ran updated notebook cell and confirmed all 29 Sindh districts plotted cleanly | Accepted after test |
| 2026-12-03 | Structure GitHub repo & documentation | Suggested folder hierarchy and markdown templates aligned with rubric | Verified every count, percentage, and district figure directly against CSV output | Accepted after verification |

## Verification checklist
- [x] No personal or confidential information was entered.
- [x] AI-suggested code was read and tested by a team member.
- [x] Numerical claims were checked against the CSV or notebook output.
- [x] Unsupported causal explanations were removed.
- [x] AI assistance is disclosed.
- [x] Team members can explain the submitted work.
