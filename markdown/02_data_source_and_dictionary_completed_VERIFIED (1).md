# Data Source and Data Dictionary

## Dataset provenance

This project uses two original Pakistan Bureau of Statistics (PBS) Labour Force Survey (LFS) microdata files and two cleaned CSV outputs prepared in Python.

### Original PBS source files

| Survey round | Supplied archive | Original STATA file inside archive | Observed source fields |
|---|---|---|---:|
| 2020–21 | `LFS2020-21_Microdata_STATA.zip` | `LFS2020-21.dta` | 165 |
| 2024–25 | `LFS-2024-25-STATA.zip` | `LFS 2024-25.sav web.dta` | 167 |

### Project analysis files

| Survey round | Project output | Records in cleaned file | Fields |
|---|---|---:|---:|
| 2020–21 | `LFS_2020_21_clean.csv` | 403,071 | 11 |
| 2024–25 | `LFS_2024_25_clean.csv` | 230,785 | 11 |

- **Original data producer:** Pakistan Bureau of Statistics (PBS).
- **Data type:** Household Labour Force Survey microdata.
- **Cleaning and preparation:** The project team, using the submitted Jupyter Notebook `LFS_Benchmark_Validation_and_Cleaning_VERIFIED.ipynb`.
- **Geographical coverage in the supplied files:** The four observed provinces—Khyber Pakhtunkhwa, Punjab, Sindh and Balochistan—with urban and rural records.
- **Age universe in the cleaned CSVs:** Respondents aged 10 and over. The youth analysis then selects respondents aged 15–24 inclusive. The cleaned CSVs are therefore not youth-only files.
- **Project use:** Weighted descriptive comparison of youth unemployment across survey years, provinces, urban/rural areas and harmonised educational-attainment groups.

The cleaned CSVs are derived project outputs, not unmodified PBS downloads. The original STATA files contain many more fields than the 11 retained in the analysis-ready CSVs. Household/person identifiers and the original questionnaire response fields used during derivation are not retained in the final CSVs.

## Data dictionary: exact cleaned CSV fields

Both cleaned CSVs contain the following 11 columns, in this order:

| Exact CSV field | Meaning / construction | Type in CSV | Values, units or interpretation |
|---|---|---|---|
| `Survey_Year` | Survey-round label added by the notebook; it is not a respondent-level field from the original STATA file. | Text | `2020-21` or `2024-25` |
| `Age` | Respondent's age in completed years, taken from original field `S4C6`. | Numeric | Years; cleaned files retain ages 10 and over. Youth subset: 15–24 inclusive. |
| `Province` | Province code from original field `Province`, converted to its label. | Text / categorical | `Khyber Pakhtunkhwa`, `Punjab`, `Sindh`, `Balochistan`. Original codes: 1=KP, 2=Punjab, 3=Sindh, 4=Balochistan. |
| `Region` | Urban/rural area from original field `Region`, converted to its label. | Text / categorical | `Rural` or `Urban`. Original codes: 1=Rural, 2=Urban. |
| `Education_Code` | Original educational-attainment response from `S4C9`, retained as a numeric code. | Numeric | Survey-year-specific codes; do not compare raw codes across years without the crosswalk below. |
| `Education_Group` | Harmonised broad education category derived from `Education_Code` and survey year. | Text / categorical | `No formal education`, `Below matric`, `Matric`, `Intermediate`, `Degree`, `Postgraduate`; missing or unmapped source codes are labelled separately in the cleaning workflow. |
| `Weight` | Respondent survey weight, copied from original field `Weights`. | Numeric | Survey expansion weight; used to calculate weighted population estimates and unemployment rates. |
| `Employed_13ICLS` | Boolean employment indicator derived from the year-specific Section 5 fields. For 2024–25, the notebook adds own-use agricultural producers to employment for the 13th-ICLS comparison. | Boolean | `True` = classified as employed; `False` = not classified as employed. This is a project microdata derivation benchmark-checked against PBS, not a claim to reproduce every PBS internal processing step. |
| `Unemployed_13ICLS` | Boolean unemployment indicator derived from employment status and year-specific Section 9 job-search/availability fields. | Boolean | `True` = classified as unemployed; `False` = not classified as unemployed. See the important year-to-year rule note below. |
| `Labour_Force` | Derived Boolean equal to `Employed_13ICLS OR Unemployed_13ICLS`. | Boolean | `True` = in the labour force; `False` = outside the labour force under the project's derived classification. |
| `Youth_15_24` | Boolean age flag created using `Age.between(15, 24)`. | Boolean | `True` = age 15–24 inclusive; `False` = outside that age range. |

## Original-variable lineage and response coding

The following mapping records the original STATA fields used to create the cleaned CSV fields. The questionnaire references and response codes were checked against the matching PBS questionnaire/coding documentation and the project's revised variable-mapping workbook.

| Cleaned field(s) | Original STATA field(s) | Source meaning / coding |
|---|---|---|
| `Age` | `S4C6` | Age at last birthday, in completed years, Section 4 Column 4.6. |
| `Province` | `Province` | 1=KP; 2=Punjab; 3=Sindh; 4=Balochistan. |
| `Region` | `Region` | 1=Rural; 2=Urban. |
| `Education_Code`, `Education_Group` | `S4C9` | Educational-attainment level, Section 4 Column 4.9. The broad grouping is year-specific, as shown below. |
| `Weight` | `Weights` | Numeric survey weight supplied with each respondent record. |
| `Employed_13ICLS` | 2020–21: `S5C1`, `S5C2`, `S5C3`, `S5C5`, `S5C6`; 2024–25: `S5C1`, `S5C2`, `S5C3`, `S5C4`, `S5C6`, `S5C7`, `S5C10` | Work during the reference week, temporary absence from a job/business, and (for the 2024–25 13th-ICLS comparison) own-use agricultural production. |
| `Unemployed_13ICLS` | Both years: `S9C1`, `S9C4`, `S9C5`, `S9C6`; the original files also contain detailed search-action fields `S9C21`–`S9C213`. | Job-search, desire-to-work/reason and availability questions. The notebook's actual year-specific Boolean rules are stated below. |
| `Labour_Force` | Derived from `Employed_13ICLS` and `Unemployed_13ICLS` | In the labour force if employed or unemployed. |
| `Survey_Year` | Added in Python | Constant label identifying the survey round. |
| `Youth_15_24` | Derived from `Age` | `True` when age is from 15 through 24, inclusive. |

### Education-code harmonisation

| Harmonised group | 2020–21 `S4C9` codes | 2024–25 `S4C9` codes | Note |
|---|---:|---:|---|
| No formal education | 1 | 1 | 2024–25 label is “Never attended school”; wording is not identical. |
| Below matric | 2–5 | 2–5 | Nursery, KG, primary and middle stages grouped together. |
| Matric | 6 | 6 | Matric but below intermediate. |
| Intermediate | 7 | 7 | Intermediate but below degree. |
| Degree | 8–12 | 8–13 | Broad degree-level grouping; qualification structures differ. |
| Postgraduate | 13–15 | 14–16 | Recode by qualification label, not by raw numeric code. |

**Important code change:** `S4C9 = 13` represents MA/MSc in 2020–21 but BS/BE (four years) in 2024–25. It must not be treated as the same qualification across years.

## Employment and unemployment derivation recorded in the Jupyter Notebook

The notebook constructs the indicators from original questionnaire fields rather than treating one raw field as an unemployment flag.

### Employment, 2020–21

- Work during the reference week: `S5C1 == 1` OR `S5C2 == 1`.
- Temporary absence: `S5C3 == 1` AND (`S5C5 == 1` OR `S5C6 == 1`).
- `Employed_13ICLS` is the logical OR of those conditions.

### Employment, 2024–25

- Work during the reference week: any of `S5C1`, `S5C2` or `S5C3` equals 1.
- Temporary absence: `S5C4 == 1` AND (`S5C6 == 1` OR `S5C7 == 1`).
- The notebook then adds own-use agricultural producers where `S5C10` is 3 or 4 to construct the 13th-ICLS comparison indicator. The PBS 2024–25 annual report describes this adjustment for the comparative 13th-ICLS series.

### Unemployment rules actually implemented in the notebook

- **2020–21:** not employed, `S9C6` in `[1, 2]`, and either `S9C1 == 1`, OR (`S9C1 == 2` AND `S9C4 == 1` AND `S9C5` in `[1, 2, 3, 4]`).
- **2024–25:** not employed, `S9C1 == 1`, and `S9C6 == 1`.

**Important comparability issue requiring attention:** The 2020–21 notebook rule also includes a future-start/recall/waiting group who answered `S9C1 == 2`; the 2024–25 rule requires `S9C1 == 1` (looking for work). This is not the same operational screen in both years. The revised Stage 1 mapping workbook describes a primary active-search rule for 2020–21, so its wording and the notebook code are not fully aligned. The current CSVs reflect the notebook code. This difference should be resolved or explicitly justified before describing the unemployment measures as fully harmonised. The detailed `S9C21`–`S9C213` search-action fields are present in the original source files and selected during cleaning, but the final unemployment Boolean expression in the notebook does not directly test those individual action fields.

The notebook's derived measures are **project microdata-derived, benchmark-checked estimates**. We do not claim that the project independently reproduced every internal PBS processing step.

## Data handling

- Both original STATA archives were extracted and read in Python with `pandas.read_stata()`.
- In the notebook, we selected only fields needed for the project, inspected data types and missingness, and retained questionnaire skip-pattern missing values rather than deleting every incomplete record.
- The common analytical fields we identified were standardised while preserving the original questionnaire fields in the working dataframes.
- Respondent identifiers (`PCode`, `EBCode`, `HHNo`, `SNo`) were used for duplicate checks but excluded from the final analysis-ready CSVs.
- The two cleaned CSVs retain respondents aged 10 and over. The youth analysis filters ages 15–24 inclusive.
- The relevant year's `Weights` field is used for weighted estimates.
- The unemployment rate is calculated as weighted unemployed youth divided by weighted youth labour force (employed plus unemployed youth), multiplied by 100.
- Missing or unmapped education responses are excluded from the education-group comparison only; they are not a reason to remove a respondent from every other analysis.
- `Survey_Year` and `Youth_15_24` are created in Python; they are not original PBS questionnaire variables.

## Metadata and survey-design notes

- The supplied 2020–21 STATA file has blank variable-label metadata for the inspected fields and only limited value-label metadata (including `Province` and `Region`). Therefore, its question wording and detailed response coding must be taken from the matching PBS questionnaire and coding documentation, not inferred from the blank STATA labels.
- The supplied 2024–25 STATA file contains variable labels for the inspected questionnaire fields and value labels for relevant fields such as `Province`, `Region`, `S4C9`, `S5C1`–`S5C10` and `S9C1`/`S9C4`–`S9C6`.
- The final CSVs retain `Weight` but do not retain the original design identifiers. The original files include `PCode` and `EBCode`; the project's mapping workbook records their observed structure and relationship. Confirm the exact PBS stratum/PSU specification from the official technical documentation before calculating design-based standard errors, confidence intervals or significance tests.
- Weighted percentages produced by the notebook are descriptive point estimates. They do not, by themselves, establish statistical significance or causation.

## Source and documentation references

**Primary microdata supplied for the project**
- PBS LFS 2020–21: `LFS2020-21_Microdata_STATA.zip` containing `LFS2020-21.dta`.
- PBS LFS 2024–25: `LFS-2024-25-STATA.zip` containing `LFS 2024-25.sav web.dta`.

**PBS questionnaires and technical references**
- PBS, *Questionnaire LFS 2020–21* (the version matching the supplied microdata): https://www.pbs.gov.pk/wp-content/uploads/2020/07/Questionnaire-LFS-2020-21.pdf
- PBS, alternate 2020–21 questionnaire version (not used to map the supplied microdata because its Section 5/9 wording differs): https://www.pbs.gov.pk/wp-content/uploads/2020/07/Questionnaire-LFS-2020-21-1.pdf
- PBS, *Questionnaire of LFS 2024–25*: https://www.pbs.gov.pk/wp-content/uploads/2020/07/Questionnaire-of-LFS-2024-25-Final.pdf
- PBS, *Manual of Instructions, LFS 2024–25*: https://www.pbs.gov.pk/wp-content/uploads/2020/07/MANUAL-of-LFS2024-25-1.pdf
- PBS, *Labour Force Survey 2020–21 Annual Report*: https://www.pbs.gov.pk/wp-content/uploads/2020/07/LFS-2020-21-Final.pdf
- PBS, *Labour Force Survey 2024–25 Annual Report*: https://www.pbs.gov.pk/wp-content/uploads/2020/07/LFS-2024-25-Annual-Report.pdf
- PBS, LFS 2020–21 coding scheme: https://www.pbs.gov.pk/wp-content/uploads/2020/07/Coding_scheme_LFS_2020-21-1.pdf
- PBS, LFS 2024–25 coding scheme: https://www.pbs.gov.pk/wp-content/uploads/2020/07/CODING-SCHEME-LFS-2024-25.pdf
- PBS, Sample Design: https://www.pbs.gov.pk/sample-design/
- PBS, Labour Force Statistics portal: https://www.pbs.gov.pk/labour-force-statistics/

**Project documentation**
- `LFS_Benchmark_Validation_and_Cleaning_VERIFIED.ipynb` — selected original fields, cleaning code, derivation rules and CSV export.
- `LFS_Stage1_Variable_Mapping_REVISED.xlsx` — questionnaire mapping, education crosswalk, employment derivation, survey-design notes and source decisions.

