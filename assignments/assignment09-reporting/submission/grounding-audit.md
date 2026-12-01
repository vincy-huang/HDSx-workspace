# Grounding Audit

| Claim in report | Evidence type | Evidence location | Verified |
|---|---|---|---|
| Mean BMI is summarized for adults age 20-80 by income group. | Code output | `analysis_df`, `missingness`, and `income_summary` chunks; Table 1 | Yes |
| The source is derived from CDC/NCHS NHANES public-use data. | Citation | Data Source; `[@cdc-nhanes]` | Yes |
| The comparison is descriptive and does not establish causality. | Stated limitation | Limitations section | Yes |
| Missing BMI or income-group values are excluded from the grouped summary. | Code output and limitation | `filter(!is.na(BMI), !is.na(IncomeGroup))`; Limitations section | Yes |

## Audit Notes

The report does not state that the estimates represent the U.S. population or result from income effects. It retains "classroom dataset," "unweighted," "descriptive," and missing-data qualifications in the methods and limitations.
