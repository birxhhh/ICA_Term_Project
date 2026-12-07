# Data Source and Data Dictionary

## Dataset provenance
- **Raw file:** `construction_prices_urban_rural_sep2025_sep2026.csv` (kept unchanged)
- **Cleaned file:** `construction_prices_clean.csv` (made by `data_cleaning_and_descriptive.ipynb`)
- **Creator:** Pakistan Bureau of Statistics (PBS), monthly construction input prices survey
- **Coverage:** 13 months, September 2025 to September 2026
- **Places:** 62 centres (35 urban, 27 rural) in 49 named places, across Punjab, Sindh, Khyber Pakhtunkhwa, Balochistan and Islamabad
- **Source URL:** <https://www.pbs.gov.pk/monthly-inflation-report-for-sep-2026/> (PBS Monthly Inflation Report, September 2026). PBS publishes the prices each month as two Excel files, *Urban Construction Items Prices* and *Rural Construction Items Prices*, linked from that month's Monthly Inflation Report page. Our CSV covers the 13 monthly releases from September 2025 to September 2026.
- **Licence/permission:** Public PBS statistics, provided by the instructor for this course project
- **Important:** Each value is an **average price for a centre** in a month, not the price from one shop or one worker.

## What one row means
One row = **one centre in one month**, in either the urban or the rural survey. 62 centres × 13 months = **806 rows**.

## Data dictionary (cleaned file)
All prices are in **Pakistani Rupees (PKR)**. A blank means no price was reported.

| Field | Meaning | Type | Unit / allowed values | Original PBS column |
|---|---|---|---|---|
| `month` | Survey month | Date | First day of the month, `2025-09-01` to `2026-09-01` | Month |
| `area_type` | Which survey the centre belongs to | Text | `Urban`, `Rural` | Area Type |
| `center` | City or town where prices were collected | Text | 49 names, as written by PBS | Center |
| `province` | Province of the centre (**added by us**, not in the PBS file) | Text | Punjab, Sindh, Khyber Pakhtunkhwa, Balochistan, Islamabad (ICT) | — |
| `bricks_per_1000` | Bricks, new first class | Number | PKR per 1,000 bricks | Bricks (New first class) (1000) |
| `cement_blocks_per_100` | Cement blocks, 6"x8"x12" (urban only) | Number | PKR per 100 blocks | Cement Blocks (6"x8"x12") (100) |
| `bajri_per_truck` | Bajri (rata) | Number | PKR per truck (100 cubic feet) | Bajri (rata) (per truck) (100 CFT) |
| `sand_per_truck` | Sand, black pit | Number | PKR per truck (100 cubic feet) | Sand (Black Pit) (per truck) (100 CFT) |
| `cement_per_bag` | Cement, local | Number | PKR per 50 kg bag | Cement (local) (50kg bag) |
| `iron_bars_per_tonne` | Iron bars, 1/2" 40 grade M.S. (urban only) | Number | PKR per tonne | Iron bars (1/2" 40 grade) (M.S. bars) (per tonne) |
| `enamel_paint_per_tin` | Synthetic enamel paint, ICI Balti (urban only) | Number | PKR per 3.64 litre tin | Synthetic Enamel (ICI Balti) (3.64 ltr) |
| `painter_per_day` | Painter's wage | Number | PKR per day | Painter (per day) |
| `mason_per_day` | Mason's (raj) wage | Number | PKR per day | Mason (raj) (per day) |
| `labour_per_day` | Unskilled labourer's wage | Number | PKR per day | Labour (unskilled) (per day) |
| `plumber_per_day` | Plumber's wage | Number | PKR per day | Plumber (per day) |
| `electrician_per_point` | Electrician's rate | Number | PKR per point | Electrician (per point) |
| `carpenter_per_day` | Carpenter's wage (rural only) | Number | PKR per day | Carpenter (per day) |
| `petrol_per_litre` | Petrol, super | Number | PKR per litre (one national price per month) | Petrol Super (per ltr) |
| `diesel_per_litre` | High speed diesel | Number | PKR per litre (one national price per month) | High Speed Diesel (per ltr) |

## Data handling
The data has **no personal information**: each row is a town-level average price, not a person or household.
The raw file is kept as it was given. All changes are made in code in the notebook, so they can be checked and repeated.
