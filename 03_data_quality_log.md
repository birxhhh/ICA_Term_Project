# Data Quality Log

## File inspected
`construction_prices_urban_rural_sep2025_sep2026.csv`: **806 rows and 18 columns** (PBS construction input prices, Sep 2025 to Sep 2026).
All checks are run in `data_cleaning_and_descriptive.ipynb`.

## Checks and results
| Check | Method / rule | Result | Decision |
|---|---|---|---|
| Row and column count | Inspect shape | 806 rows, 18 columns | Recorded |
| Rows per month | Count rows in each month | 62 in every one of the 13 months | Accepted |
| Duplicate records | Check duplicate rows, and duplicate month + area type + centre | 0 and 0 | No rows removed |
| Similar centre names | Compare names that look alike | *Karachi* / *Karachi (Malir)*, *Hyderabad* / *Hyderabad (Matiari)*, *Mirpukhas* / *Mirpur Khas*, *Nawabshah* / *Shaheed Benazir Abad*: in each pair one is urban and one is rural, each with 13 rows | Kept as separate centres; names not changed |
| Data types | Inspect with `df.info()` | 9 price columns read as **text** because PBS writes `-` for "not reported" | Read `-` as missing, so all 15 price columns are numbers |
| Missing values (`-`) | Count `-` cells by column | **663** cells: bricks 143, cement blocks 234, sand 117, plumber 52, bajri 26, painter 26, electrician 26, carpenter 26, cement 13 | Left as missing; **not filled in** |
| Missing values (blank) | Count blank cells by column | **1,508** cells: cement blocks, iron bars and enamel paint blank for all 351 rural rows; carpenter blank for all 455 urban rows | Recorded as **not collected** in that survey, not as errors |
| Missing by centre | Count `-` cells per centre | 34 of 62 centres have at least one; most in rural Sibbi (52) and Khuzdar (52) | Recorded |
| Empty rows | Rows with no price at all | 0 | Accepted |
| Dates | Convert `Month` text ("September, 2025") to a date | All 806 converted; 13 months from 2025-09-01 to 2026-09-01 | Accepted |
| Plausible ranges | Prices must be above 0 | 0 zero or negative values (lowest is 170, electrician per point) | Accepted |
| Odd values | Flag a price less than half or more than double the median for the same item, survey and month | **160** flagged: sand 106, bajri 54 (no other items) | **Flagged, kept**: may be real local prices |
| Fuel prices | Check if petrol and diesel differ between centres | Same price in every centre each month | Recorded: fuel cannot show regional gaps |
| Province | Map each centre to its province | All 49 centres mapped; 0 unmapped | Added as new column `province` |
| Values unchanged | Compare every price in the clean file with the raw file | Identical (except `-` now blank) | Confirmed |
| Units | Confirm column meanings | Units are in the PBS column names; all prices in PKR | Recorded in `02_data_source_and_dictionary.md` |

## Cleaning decisions
| Change | Reason | Rows / cells affected |
|---|---|---|
| Read `-` as missing (blank) | `-` means "not reported"; as text it stops the column being used as numbers | 663 cells in 9 columns |
| Converted `Month` to a date | So months sort in order and can be used on a time axis | All 806 rows |
| Renamed columns to short names (e.g. `cement_per_bag`) | Original names have spaces, quotes and brackets that are hard to type in code | All 18 columns (old names listed in the data dictionary) |
| Added `province` column | Needed to compare groups by province; not in the PBS file | All 806 rows |
| Saved `construction_prices_clean.csv` | One clean file for the whole team | 806 rows, 19 columns |

**No price was changed, removed or estimated, and no rows were removed.**

## Remaining concerns
- **Missing prices** (663 cells) are not spread evenly. They are mostly in rural centres and in bricks, cement blocks and sand. Averages for these items rest on fewer centres.
- **Urban and rural cannot be compared** for cement blocks, iron bars, enamel paint or carpenter wages, because each is collected in only one survey.
- **160 odd sand and bajri prices** were kept. From this data we cannot tell if they are real local prices or recording errors.
- **Province was added by us**, not by PBS.
- **13 months is short.** It shows change over one year, not a long-term trend.
- Each value is a **centre average**. It does not show differences in quality, or prices inside the same town.
