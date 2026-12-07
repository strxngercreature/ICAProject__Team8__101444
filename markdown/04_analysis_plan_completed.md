# Analysis Plan

## Questions
1. How did the weighted youth unemployment rate in Pakistan change between the 2020–21 and 2024–25 Labour Force Survey rounds?
2. How did youth unemployment rates differ and change across the four provinces: Khyber Pakhtunkhwa, Punjab, Sindh and Balochistan?
3. How did youth unemployment rates differ and change between rural and urban areas?
4. How did youth unemployment rates differ and change across the harmonised educational attainment groups?
5. What patterns can the comparisons identify, and what further questions should be investigated before making policy decisions?

## Planned steps
1. Use the project-ready LFS datasets and the submitted Jupyter Notebook as the basis for the analysis. The data preparation and quality checks are documented separately in `02_data_source_and_dictionary_completed_VERIFIED.md` and `03_data_quality_log_completed.md`.
2. Restrict the analytical population to young people aged 15–24 in each survey round.
3. Calculate the weighted youth unemployment rate for each survey round using the unemployed youth population divided by the youth labour force, multiplied by 100.
4. Compare the overall weighted youth unemployment rates between 2020–21 and 2024–25.
5. Calculate and compare weighted youth unemployment rates by province.
6. Calculate and compare weighted youth unemployment rates for rural and urban areas.
7. Calculate and compare weighted youth unemployment rates across the harmonised education groups.
8. Present the comparisons using clearly labelled charts that show both survey rounds and make differences between groups visible.
9. Describe the direction and size of the observed changes, identify notable differences between groups, and relate the findings to the research question.
10. Review the calculations and chart inputs against the notebook outputs before finalising the written interpretation.

## Interpretation rules
- Treat the results as weighted descriptive estimates from two PBS Labour Force Survey rounds, not as a continuous annual time series.
- Describe changes in percentage points when comparing unemployment rates; do not confuse percentage-point changes with percentage changes.
- Compare the direction and size of changes across provinces, rural and urban areas, and education groups.
- Do not claim that province, residence, or educational attainment causes a particular unemployment outcome. The analysis identifies patterns and differences, not causal effects.
- Do not describe the results as statistically significant because confidence intervals or formal significance tests have not been established in this analysis.
- Interpret the education comparison using the harmonised education categories, not by assuming that identically numbered raw education codes have identical meanings across survey rounds.
- Acknowledge that employment and unemployment screening and questionnaire structures differ between survey rounds. The operational derivation and comparability decisions are documented in File 02 and the submitted notebook; do not imply that the two rounds use identical raw-code rules.
- Do not present the results as a reliable forecast. Two survey rounds are insufficient to establish a dependable time-series trend.
- Keep recommendations cautious and linked to the observed descriptive patterns. Do not infer causes that the data and analysis have not tested.
