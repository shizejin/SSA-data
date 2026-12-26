# SSA data

These two CSV files supply the demographic inputs for *Social Security Depletion Lab Flash*, an overlapping generations model. Both use the intermediate assumptions in the [2026 Social Security Trustees Report](https://www.ssa.gov/oact/TR/2026/).

## Files

* [population_by_age_year.csv](population_by_age_year.csv) contains December population counts in persons. Rows give ages 0 through 99 and an open group aged 100 and older. The columns after `age` give calendar years 2025 through 2100. The counts combine men and women from the Trustees' [single-age projections](https://www.ssa.gov/OACT/Downloadables/CY/) (`SSPopDec_Alt2_TR2026.csv`).
* [demographics.csv](demographics.csv) contains one row per calendar year from 2025 through 2100. The two population series come from [Table V.A3](https://www.ssa.gov/oact/TR/2026/lr5a3.html) and the two longevity series from [Table V.A5](https://www.ssa.gov/oact/TR/2026/lr5a5.html).

| Column | Definition | Unit |
| --- | --- | --- |
| `year` | Calendar year | Year |
| `pop2064` | July population aged 20–64 | Thousands of people |
| `pop65` | July population aged 65 and over | Thousands of people |
| `e65m` | Remaining life expectancy of men reaching age 65 in that year | Years |
| `e65f` | Remaining life expectancy of women reaching age 65 in that year | Years |

## Use in the lecture

The notebook uses December counts for adults aged 20 and over. It averages male and female cohort life expectancy at 65. The July population totals are provided for comparison. The lecture holds inputs fixed at the 2025 and 2085 endpoints outside that interval. The files retain the published projection through 2100.

These are prepared extracts of aggregate statistics from the Social Security Administration. The lecture's demographic assumptions and economic calculations are those of the model.
