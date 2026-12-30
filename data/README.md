# Florida ICE detention and arrest data

Files behind the [Florida ICE detention dashboard](https://isabellasantan.github.io/florida-dashboard/). Each data set comes as Excel (`.xlsx`, one tab per year), `.csv` (all years, plus one file per year) and `.parquet`.

To make it harder to recognize a person, these files leave out IDs, ages, religion, ethnicity, health comments, arrest locations and exact dates. Please do not use them to try to identify anyone.

## 1. Detention stays: `florida_detention_stays`

One row per detention stay that passed through at least one Florida facility (103,197 stays, data through August 6, 2026). One person can have more than one stay. Yearly files use the calendar year of arrival at the first Florida facility.

**2021 and most of 2022 are incomplete.** Counts are very low before October 2022, so do not read the rise after that as a trend.

| Column | Meaning |
|---|---|
| `first_florida_facility` | First Florida facility the person was held in during the stay |
| `book_in_month` | Month they arrived there |
| `country_of_citizenship` | As recorded by ICE |
| `conviction` | Most serious conviction category. "None" = no conviction on record |
| `state_detention_began` | State of the first facility in the stay (not home state) |
| `stay_length_days` | Length of the whole stay, including time outside Florida. Blank = no book-out date |
| `release_reason` | How the stay ended |

Source: ICE records obtained through FOIA, provided by the [Deportation Data Project](https://deportationdata.org), which also has the full records.

## 2. I-213 arrest forms: `florida_i213`

One row per I-213 form completed by a Florida ICE office (38,964 forms, December 2021 through August 21, 2025). Yearly files use the federal fiscal year (October to September). FY2022 starts in December 2021 and FY2025 ends in August 2025. These forms cannot be matched to the detention stays.

"Florida" means ICE's Miami region minus its Puerto Rico and U.S. Virgin Islands offices. Exact duplicate rows were removed.

| Column | Meaning |
|---|---|
| `fiscal_year`, `form_month` | When the form was completed |
| `ice_office` | ICE office that filed the form |
| `country_of_citizenship` | As recorded by ICE |
| `arrest_method` | ICE's label. Labels changed around July 25, 2025, so do not compare methods across that date |
| `processing_outcome` | What ICE did next with the case |
| `criminal_charges` | Most serious status listed: Convicted, Pending, Other or unknown, None listed |
| `children_listed` | Minor children listed. **Blank = none recorded, which does not mean no children** |
| `us_citizen_children_listed` | How many of those are U.S. citizens. Blank means the same as above |

A child can be counted more than once, for example if both parents were arrested.

Source: I-213 records obtained and released by the Guardian. Please cite the Guardian. Full records: [guardian/I-213-Data](https://github.com/guardian/I-213-Data).
