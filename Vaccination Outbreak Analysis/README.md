# Vaccination Coverage vs. Disease Outbreak Analysis

An Excel-based analysis of WHO/UNICEF immunisation coverage data (WUENIC) and WHO measles surveillance data, covering 194 countries and 6 WHO regions, 2010-2024.

Prepared by Abdulhamid Modibbo, MEAL Consultant, ABSAF Consulting.

## Project goal

Answer three questions using a formula-driven Excel workbook (no static pivot tables, no hardcoded results):

1. **Coverage gaps** — how far is each country from the 95% DTP3/MCV1 target, and how persistent is that gap over the last decade (2015-2024)?  
2. **COVID-era drop and recovery** — how much did coverage fall by WHO region during the pandemic, and has it recovered by 2024?  
3. **Lagged outbreak incidence** — where coverage fell sharply, did reported measles cases rise in the following 1-2 years?

## Files in this project

| File | Description |
| :---- | :---- |
| `vaccination_outbreak_analysis.xlsx` | The full analysis workbook. All summary figures are formulas (SUMIFS, COUNTIFS, AVERAGEIFS, INDEX/MATCH), not pasted values. |
| `vaccination_outbreak_report.docx` | An 8-page narrative report: how the project was built, skills demonstrated, key findings with charts, and recommendations. |
| `vaccination-coverage-who-unicef.md` | Source data: WHO/UNICEF WUENIC coverage estimates (via Our World in Data). |
| `reported-cases-of-measles.md` | Source data: WHO measles surveillance data (via Our World in Data). |
| `README.md` | This file. |

## Workbook structure

| Sheet | Contents |
| :---- | :---- |
| `Read Me` | Data sources, sheet map, and every method assumption/threshold used, kept inside the workbook itself. |
| `Data_Countries` | Clean panel: 194 countries × 2010-2024 — DTP3 coverage, MCV1 coverage, reported measles cases. |
| `Data_Regions` | Clean panel: 6 WHO regions \+ World × 2010-2024, same three metrics, using WHO's own regional aggregates. |
| `Q1_CoverageGap` | Country-by-country gap to the 95% target (2015 vs. 2024), plus a count of years below target across the decade. |
| `Q2_CovidRecovery` | Region-level coverage at 2019 (pre-COVID), 2021 (trough), and 2024 (latest), with drop/recovery/net-change columns. |
| `Q3_OutbreakLag` | 2,716 country-year rows (2011-2024) flagging coverage drops and checking for a measles case rise in the following 1-2 years. |
| `Dashboard` | 4 KPI cards and 4 native charts, fed entirely from the three summary sheets above. |

## Method notes

- **Country scope**: a row is treated as a country only if its code is a 3-letter ISO code. Regional, continental, and income-group aggregates present in the source files are excluded from `Data_Countries` and handled separately via the official WHO region rows in `Data_Regions`.  
- **Missing data**: left blank, never coded as zero, so formulas don't mistake missing coverage for 0%.  
- **95% target**: the standard WHO/UNICEF benchmark for DTP3 and MCV1 population immunity.  
- **Coverage drop** (used in Q3): DTP3 or MCV1 falling 5 percentage points or more year over year. A working threshold for this analysis, not an official WHO definition.  
- **Outbreak follows a drop** (used in Q3): reported cases rising at least 50% AND at least 50 absolute cases within the next 1-2 years. Both conditions guard against small case counts producing misleading swings.  
- **Associative, not causal**: the Q3 flags show a drop was followed by a case rise. They do not prove the drop caused it — conflict, displacement, or health-system disruption can drive both at once.

## Headline findings

- Only 66 of 194 countries (34%) met the 95% DTP3 target in 2024; 82 (42%) missed it in every year from 2015 to 2024\.  
- WHO regional DTP3 coverage fell an average of 3.5 percentage points between 2019 and 2021\. Africa, Americas, and South-East Asia have since recovered; Eastern Mediterranean, Europe, and Western Pacific remain below their 2019 level.  
- A significant coverage drop was followed by a measles case increase within 2 years in 21.2% of country-years, versus 25.2% for country-years with no drop — a weaker signal than expected, suggesting a single-year lag test is too blunt to isolate the relationship (see report recommendations for a sharper follow-up design).

Full findings, charts, and recommendations are in `vaccination_outbreak_report.docx`.

## How to refresh this analysis

1. Replace the data in `Data_Countries` and `Data_Regions` with an updated WUENIC/measles extract (keep the same column layout and the hidden `Key` column formula).  
2. Recalculate the workbook. Every summary sheet, rollup figure, and dashboard chart pulls from these two sheets, so nothing downstream needs to be rebuilt manually.  
3. Review the thresholds on the `Read Me` tab before re-reporting Q3 findings — they are working definitions, not fixed standards.

## Limitations

- WUENIC coverage figures are modelled estimates, not direct counts.  
- Reported case counts depend on surveillance system strength, which varies by country.  
- The coverage-drop and outbreak-follows thresholds are working definitions chosen for this analysis.  
- The lag analysis is associative and does not establish causation.

