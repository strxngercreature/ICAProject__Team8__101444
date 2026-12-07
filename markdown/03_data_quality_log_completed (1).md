# Data Quality Log

## File inspected
The project uses two Pakistan Bureau of Statistics (PBS) Labour Force Survey microdata files:

- `LFS2020-21.dta` — 2020–21 survey.
- `LFS 2024-25.sav web.dta` — 2024–25 survey.

The initial data inspection selected 31 fields for 2020–21 and 35 fields for 2024–25. The original files contained 570,991 and 325,445 records, respectively. The project-ready CSV files contain respondents aged 10 years and over: 403,071 rows × 11 columns for 2020–21 and 230,785 rows × 11 columns for 2024–25.

## Checks and results
| Check | Method / rule | Example result | Decision |
|---|---|---|---|
| Row and column count | Inspect the original data dimensions and exported CSV shapes | Original: 570,991 rows (2020–21) and 325,445 rows (2024–25); cleaned CSVs: 403,071 × 11 and 230,785 × 11 | Recorded; the smaller exported datasets reflect the age-10+ analytical universe |
| Missing values | Inspect missing values by variable; account for questionnaire skip patterns | Missing answers were retained rather than treating every blank as an error | No blanket imputation or whole-row deletion |
| Duplicate respondent IDs | Check the combination `PCode`, `EBCode`, `HHNo` and `SNo` | 0 duplicate respondent IDs in both survey files | No records removed for duplicate IDs |
| Province codes | Inspect distinct values in the province field | Both years contain codes 1, 2, 3 and 4 | Accepted; no unexpected province codes identified |
| Urban/rural codes | Inspect distinct values in the region field | Both years contain codes 1 and 2 | Accepted; no unexpected region codes identified |
| Survey weights | Count missing and non-positive weights | 0 missing and 0 non-positive weights in each year | Accepted |
| Data types | Convert analytical fields to numeric where required and create consistent analytical names | Age, education code, weight, province and region prepared for analysis | Standardised for analysis |
| Exported fields | Inspect the final analysis-ready CSV structure | 11 columns in each file; respondent identifiers are not included | Accepted for shared analysis |

## Cleaning decisions
- The analysis-ready datasets retain respondents aged 10 years and over for the PBS benchmark stage. Youth analysis is then restricted to ages 15–24.
- Missing questionnaire responses were not automatically replaced with zero. Labour Force Survey skip patterns can make some blank responses expected.
- Records were not removed simply because an unrelated questionnaire field was missing. A field is considered when it is required for a particular analysis.
- The respondent identifier fields were used for duplicate checks and then excluded from the shared analysis-ready CSV files.
- The final CSVs were exported with consistent analytical column names and the derived status fields used in the analysis. The detailed variable mapping and derivation rules are documented in `02_data_source_and_dictionary_completed_VERIFIED.md`.

## Remaining concerns
- The two survey rounds have differences in questionnaire structure and employment/unemployment screening. These comparability limitations are documented in `02_data_source_and_dictionary_completed_VERIFIED.md`; the data-quality log does not repeat the detailed variable definitions or harmonisation decisions.
- Missing values should be interpreted in the context of questionnaire routing. They should not automatically be treated as data errors.
- The exported files are analysis-ready project datasets, not replacements for the original PBS microdata.
