# Project Charter

## Team and project
- **Team ID:** Team 8 — Section 101444
- **Team name:** Error 404
- **Project title:** Changing Patterns of Youth Unemployment in Pakistan (2020–21 to 2024–25): A Comparative Analysis of Provincial, Urban-Rural and Educational Differences
- **Team members:** Hussain Imran (Team Lead); Syeda Laiba Fatima (Spokesperson); Haseeb Khan; Abdul Ahad
- **Course:** Introduction to Computer Applications (ICA)
- **Status:** Analysis, final documentation, poster and written report prepared; presentation to be completed.

## Problem and research question
Youth unemployment is an important labour-market issue, but comparisons across survey years require care because survey questionnaires, classifications, and operational definitions may differ. This project uses Pakistan Bureau of Statistics (PBS) Labour Force Survey microdata for 2020–21 and 2024–25 to examine patterns among young people aged 15–24.

Our research question is:

> How have youth unemployment patterns changed between 2020–21 and 2024–25 across Pakistan’s provinces, urban and rural areas, and educational attainment groups?

## Objectives
1. Load, inspect, and prepare the two PBS Labour Force Survey datasets using Python.
2. Check data quality and document relevant cleaning decisions, including missing values, duplicates, variable definitions, and plausible values.
3. Harmonise the selected analytical variables across the two survey periods, while documenting comparability limitations.
4. Calculate weighted youth unemployment rates for people aged 15–24.
5. Compare overall rates and patterns across provinces, urban-rural locations, and educational attainment groups.
6. Create and interpret charts that communicate the comparisons clearly.
7. Explain the findings, limitations, and cautious recommendations without making unsupported causal or population-wide claims.

## Scope
**Included:** PBS Labour Force Survey microdata for 2020–21 and 2024–25; youth aged 15–24; weighted descriptive unemployment estimates; comparisons by province, urban-rural location, and educational attainment; data cleaning and harmonisation; charts and written interpretation.

**Excluded:** Claims that observed differences establish causation; claims of statistical significance or confidence intervals where survey-design variance estimation has not been established; and a reliable time-series forecast based on only two survey periods.

## Deliverables
- Reproducible Python Jupyter Notebook documenting the data preparation and analysis workflow
- Cleaned CSV dataset for 2020–21
- Cleaned CSV dataset for 2024–25
- Project documentation, including the charter, data-source and dictionary notes, data-quality log, analysis plan, progress log, and GenAI use log
- Final written project report
- Project poster
- Group presentation plan and speaking materials
- README and organised project repository

## Team responsibilities
| Role | Responsibility | Owner |
|---|---|---|
| Team Lead | Plans and coordinates the project, allocates tasks, provides step-by-step guidance, supports debugging, and leads the final review of code, analysis, and graph selection | Hussain Imran |
| Spokesperson | Leads the project presentation, designs the project poster, and supports coding and quality-checking of the analysis and central narrative | Syeda Laiba Fatima |
| Presentation and accessibility support | Develops the spokesperson’s script and short-talk structure, checks that the analysis makes sense to a general audience, and contributes to coding | Abdul Ahad |
| Final review and graph interpretation | Supports final-stage detail-checking, co-writes presentation material, and identifies and comments on key relationships shown in the graphs | Haseeb Khan |

## Milestones
| Stage | Milestone | Completion evidence |
|---|---|---|
| 1 | Research question, scope, and data plan established | Project question and charter |
| 2 | Source datasets inspected and prepared | Python workflow and cleaned CSV files |
| 3 | Data quality and comparability decisions documented | Data dictionary and data-quality documentation |
| 4 | Weighted descriptive analysis completed | Overall and subgroup unemployment estimates |
| 5 | Charts and interpretations prepared | Provincial, urban-rural, and education comparisons |
| 6 | Written report and team contributions completed | Final project report |
| 7 | Poster, presentation, and repository packaging | Poster, presentation materials, and organised project files |

## Success criteria
- All reported values can be traced to the cleaned survey data and documented analysis.
- The unemployment-rate denominator is the labour force, and survey weights are applied in the reported weighted estimates.
- The two survey periods are compared using documented harmonisation decisions, with limitations made explicit.
- Charts have clear titles, labels, units, and readable presentation.
- Findings distinguish observed patterns from interpretations and do not present association as causation.
- No unsupported claims of statistical significance or reliable forecasting are made.
- The notebook and cleaned CSV files are included so that the analysis can be reviewed and reproduced.
- Each team member can explain their contribution and at least one aspect of the project.
