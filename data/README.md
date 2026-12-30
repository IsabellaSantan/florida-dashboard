# Florida ICE detention and arrest data

Files behind the [Florida ICE detention dashboard](https://isabellasantan.github.io/florida-dashboard/). You can [preview the data](https://isabellasantan.github.io/florida-dashboard/preview.html) before downloading. Each data set comes as Excel (`.xlsx`, one tab per year), `.csv` (all years, plus one file per year) and `.parquet`.

Each row describes a real person's detention or arrest. The records contain no names. Please do not use them to try to identify anyone.

## 1. Detention stays: `florida_detention_stays`

One row per detention stay that passed through at least one Florida facility (103,197 stays, 64 columns, data through August 6, 2026). One person can have more than one stay. Yearly files use the calendar year the person first reached a Florida facility.

**2021 and most of 2022 are incomplete.** Counts are very low before October 2022, so do not read the rise after that as a trend.

Columns are as published by the [Deportation Data Project](https://deportationdata.org), which [explains them here](https://deportationdata.org/docs/ice.html). Geographic columns for statistical areas and federal courts are not included. Two columns were added:

| Column | Meaning |
|---|---|
| `florida_facilities` | Florida facilities the person was held in during the stay, in order of first arrival |
| `at_alligator_alcatraz` | True if the stay included the facility known as Alligator Alcatraz (code FLDSSFS) |

`stay_length_days` covers the whole stay, including time outside Florida. It is blank when there is no book-out date.

Source: ICE records obtained through FOIA, provided by the Deportation Data Project.

## 2. I-213 arrest forms: `florida_i213`

One row per I-213 form completed by a Florida ICE office (38,964 forms, December 2021 through August 21, 2025). Yearly files use the federal fiscal year (October to September). FY2022 starts in December 2021 and FY2025 ends in August 2025. These forms cannot be matched to the detention stays.

"Florida" means ICE's Miami region minus its Puerto Rico and U.S. Virgin Islands offices. Exact duplicate rows were removed, and a `FISCAL_YEAR` column was added. The health comments column (`HEALTH_STATUS_COMMENT_TEXT`) was left out because it describes medical conditions.

Columns are as released by the Guardian, which [explains them here](https://github.com/guardian/I-213-Data#column-definitions). Two cautions:

- `CHILD_COUNT` lists minor children. **Blank means none were recorded, which does not mean no children.** A child can be counted more than once, for example if both parents were arrested.
- `APPREHENSION_METHOD_DESCR` labels changed around July 25, 2025, so do not compare methods across that date.

Source: I-213 records obtained and released by the Guardian. Please cite the Guardian. Full records: [guardian/I-213-Data](https://github.com/guardian/I-213-Data).
