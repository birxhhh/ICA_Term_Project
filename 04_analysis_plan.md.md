# Analysis Plan: Urban vs. Rural Construction Prices in Pakistan

- **Course:** Introduction to Computer Applications
- **Data source:** Pakistan Bureau of Statistics (PBS), monthly construction-price observations, September 2025 to September 2026
- **Companion document:** Project Charter (this plan implements Sections 2, 3, 4 and 5 of the charter)

---

## 1. Purpose and how to use this plan

This plan turns the charter's 20 analytical questions (five each for descriptive, diagnostic, predictive and prescriptive analysis) into runnable Python for one Jupyter Notebook. Cells run top to bottom in a single notebook, because later cells reuse tables built earlier.

Two things to do before running anything:

1. Read **Section 3 (Assumptions to verify)** and edit the settings cell in Section 4.1 so it matches the real CSV.
2. Run Sections 4 and 5 first. Every question depends on them.

---

## 2. Main Research Question

> "Do construction prices in urban and rural areas of Pakistan differ, has the gap changed between September 2025 and September 2026, and can a centre's area type (urban or rural) be predicted from its construction prices?"

The question has three parts, and each part is answered in the analysis:

| Part | Question | Analysis type | Plan questions |
| :--- | :--- | :--- | :--- |
| **Difference** | Do urban and rural construction prices and daily wages differ, and by how much? | Descriptive and diagnostic | D2, Dg1, Dg3, Dg5 |
| **Change** | Has the urban–rural gap changed between September 2025 and September 2026? | Diagnostic, comparing the two ends of the period | Dg2 (and D3, Dg4, Dg5 as supporting evidence) |
| **Prediction** | Can a centre's area type be predicted from its construction prices? | Predictive, using a classification model | P3, P4, P5 |

D1, D4 and D5 describe the dataset and the fuel series. P1 and P2 (local cement price model) and the four prescriptive questions extend the project beyond the three-part question, as the charter requires.

---

## 3. Assumptions to verify before running

The code was written without seeing the real CSV and was tested only on a synthetic dataset with the same shape. Check each item below against the real file. Every one is a setting in Section 4.1.

| # | Assumption | If wrong |
| :-- | :--- | :--- |
| 1 | One row per centre per month, in **wide format** (one column per item), with columns `Month`, `Centre`, `Area Type` | Rename the three `*_COL` settings |
| 2 | `Area Type` values are `Urban` / `Rural` (case and spaces are normalised) | The check in 4.2 stops with a message |
| 3 | Missing prices are stored as `-`, blank, or text with thousands commas | Anything else unparseable is counted and printed in 4.3 |
| 4 | Fuel prices are columns whose names contain "petrol" or "diesel" and are the same for every centre in a month | If fuel comes from a separate PBS table, load it separately (see D4) |
| 5 | A `Province` column exists, or a `centre_province_map.csv` (`Centre`, `Province`) is supplied by the Data Lead | Province counts in D5 show as missing. Do not guess provinces |
| 6 | Labour and wage items are identified from column names by `LABOUR_PATTERN` | **Read the printed list in 4.4 and edit the pattern if it is wrong** |
| 7 | Exactly one shared item is local cement | Set `CEMENT_COL` by hand in 4.1 |

---

## 4. Setup and data preparation

### 4.1 Settings and imports

```python
import re
import warnings
from pathlib import Path

import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from scipy.stats import spearmanr

pd.set_option("display.width", 170)
pd.set_option("display.max_columns", 40)
pd.set_option("display.max_rows", 120)

OUT = Path("outputs")            # all tables, figures and logs are saved here
OUT.mkdir(exist_ok=True)

# ---- SETTINGS: edit to match the real file --------------------------------
RAW_CSV = "pbs_construction_prices.csv"
MONTH_COL, CENTRE_COL, AREA_COL = "Month", "Centre", "Area Type"
PROVINCE_COL = "Province"
PROVINCE_MAP_CSV = "centre_province_map.csv"  # only used if the raw file has no Province column
EXTRA_META = []                  # any other non-price columns, e.g. ["S.No"]
M0, M1 = pd.Timestamp("2025-09-01"), pd.Timestamp("2026-09-01")   # first and last month
FUEL_PATTERN = r"petrol|diesel"
LABOUR_PATTERN = (r"\b(?:labou?r(?:er)?|mason|carpenter|plumber|electrician|"
                  r"painter|helper|wage|per day|daily)\b")
CEMENT_COL = None                # set to the exact column name if auto-detection fails
MIN_CENTRES = 5                  # minimum centres behind any item-level statistic
RANDOM_STATE = 42
# ---------------------------------------------------------------------------

def save_fig(name):
    plt.tight_layout()
    plt.savefig(OUT / name, dpi=300)
    plt.show()
```

### 4.2 Load the raw file and restrict to the study window

Raw values are never edited. Everything is read as text first so that `-` and comma-formatted numbers stay visible.

```python
raw = pd.read_csv(RAW_CSV, dtype=str)
raw.columns = raw.columns.str.strip()
n_source_cols = raw.shape[1]     # true column count of the source file

raw["Month_dt"] = pd.to_datetime(raw[MONTH_COL]).dt.to_period("M").dt.to_timestamp()
raw[CENTRE_COL] = raw[CENTRE_COL].str.strip()
raw[AREA_COL] = raw[AREA_COL].str.strip().str.title()
assert set(raw[AREA_COL].dropna().unique()) <= {"Urban", "Rural"}, (
    f"Unexpected Area Type values: {raw[AREA_COL].unique()}")

window = raw[(raw["Month_dt"] >= M0) & (raw["Month_dt"] <= M1)].copy()
months = pd.date_range(M0, M1, freq="MS")
n_months = len(months)
absent = sorted(set(months) - set(window["Month_dt"]))
print(f"Rows in raw file: {len(raw)} | rows in window: {len(window)}")
print("Months missing from the window:", [m.strftime('%b %Y') for m in absent] or "none")

# Province: use the column if present, otherwise a team-supplied mapping, never a guess
if PROVINCE_COL not in window.columns:
    if Path(PROVINCE_MAP_CSV).exists():
        pmap = pd.read_csv(PROVINCE_MAP_CSV).rename(columns={"Centre": CENTRE_COL})
        window = window.merge(pmap[[CENTRE_COL, "Province"]], on=CENTRE_COL, how="left")
    else:
        window["Province"] = np.nan
        print("No province information available: province counts in D5 will be empty.")
elif PROVINCE_COL != "Province":
    window = window.rename(columns={PROVINCE_COL: "Province"})
```

### 4.3 Convert price columns to numbers (log, do not hide)

`-`, blanks and `N/A` become `NaN`. Text that is neither a number nor a recognised dash is **counted and reported** rather than silently coerced.

```python
META = {MONTH_COL, "Month_dt", CENTRE_COL, AREA_COL, "Province", *EXTRA_META}
candidate_cols = [c for c in window.columns if c not in META]
fuel_cols = [c for c in candidate_cols if re.search(FUEL_PATTERN, c, re.I)]
item_cols = [c for c in candidate_cols if c not in fuel_cols]

DASHES = {"-", "–", "—", "", "nan", "NaN", "NA", "N/A"}

def to_number(series):
    txt = series.astype("string").str.replace(",", "", regex=False).str.strip()
    is_dash = txt.isna() | txt.isin(list(DASHES))
    num = pd.to_numeric(txt.mask(is_dash), errors="coerce").astype("float64")
    unparseable = (~is_dash) & num.isna()
    return num, is_dash, unparseable

df = window.copy()
conv_log = []
for c in item_cols + fuel_cols:
    num, is_dash, bad = to_number(window[c])
    df[c] = num
    conv_log.append({"Column": c, "Dash_or_blank": int(is_dash.sum()),
                     "Unparseable_text": int(bad.sum())})
conv_log = pd.DataFrame(conv_log).set_index("Column")
conv_log.to_csv(OUT / "qa_numeric_conversion_log.csv")

print(f"Item columns: {len(item_cols)} | fuel columns: {fuel_cols}")
if conv_log["Unparseable_text"].sum() > 0:
    print("WARNING: text that is not a number or a dash was found. Inspect before continuing:")
    print(conv_log[conv_log["Unparseable_text"] > 0])
```

### 4.4 Which items belong to which survey, and which are labour items

```python
urban_items = {c for c in item_cols if df.loc[df[AREA_COL] == "Urban", c].notna().any()}
rural_items = {c for c in item_cols if df.loc[df[AREA_COL] == "Rural", c].notna().any()}
shared_items = sorted(urban_items & rural_items)
urban_only, rural_only = sorted(urban_items - rural_items), sorted(rural_items - urban_items)

labour_items = [c for c in shared_items if re.search(LABOUR_PATTERN, c, re.I)]
material_items = [c for c in shared_items if c not in labour_items]

print(f"Shared: {len(shared_items)} | urban-only: {len(urban_only)} | rural-only: {len(rural_only)}")
print("\nLABOUR items (check this list is right):", *labour_items, sep="\n  ")
print("\nMATERIAL items:", *material_items, sep="\n  ")

d0 = df[df["Month_dt"] == M0]    # September 2025
d1 = df[df["Month_dt"] == M1]    # September 2026
```

> **Never average raw prices across items.** Items have different units (a bag of cement, 1,000 bricks, a day of labour). Every cross-item summary in this plan uses percentages or indices.

---

## 5. Data quality log (charter objectives 2 and 3)

This log supports the "source data notes and quality logs" deliverable. It identifies problems. It never changes a price.

### 5.1 Duplicate records

Exact duplicate rows are removed (and counted). Conflicting records that share a month, centre and area type are **not** resolved automatically. The notebook stops so the Data Lead can document a decision.

```python
KEY = [CENTRE_COL, AREA_COL, "Month_dt"]

n_exact = int(df.duplicated().sum())
df = df.drop_duplicates().reset_index(drop=True)
print(f"Exact duplicate rows removed: {n_exact}")

key_dupes = df[df.duplicated(subset=KEY, keep=False)].sort_values(KEY)
print(f"Rows sharing a (centre, area, month) key with different values: {len(key_dupes)}")
if len(key_dupes):
    key_dupes.to_csv(OUT / "qa_conflicting_duplicate_keys.csv", index=False)
    raise ValueError("Conflicting duplicate keys found. See outputs/qa_conflicting_duplicate_keys.csv "
                     "and record a cleaning decision before continuing.")

d0 = df[df["Month_dt"] == M0]
d1 = df[df["Month_dt"] == M1]
```

### 5.2 Unusual values (flag only, never drop)

A value is compared with **its own peers** (same item, same area type, same month), not the whole dataset. Otherwise ordinary urban–rural differences or price inflation would be flagged as "unusual".

```python
long = df.melt(id_vars=KEY, value_vars=item_cols, var_name="Item", value_name="Price")
long = long.dropna(subset=["Price"])
grp = long.groupby(["Item", AREA_COL, "Month_dt"])["Price"]
q1 = grp.transform(lambda s: s.quantile(0.25))
q3 = grp.transform(lambda s: s.quantile(0.75))
n_peers = grp.transform("size")
iqr = q3 - q1

long["Flag"] = np.select(
    [long["Price"] <= 0,
     (n_peers >= MIN_CENTRES) & (long["Price"] < q1 - 1.5 * iqr),
     (n_peers >= MIN_CENTRES) & (long["Price"] > q3 + 1.5 * iqr)],
    ["Non-positive", "Low vs peers", "High vs peers"], default="")
unusual = long[long["Flag"] != ""].sort_values(["Item", "Month_dt"])
unusual.to_csv(OUT / "qa_unusual_values_log.csv", index=False)

print(f"Flagged observations: {len(unusual)} of {len(long)} ({len(unusual)/len(long)*100:.1f}%)")
print(unusual.groupby(["Item", "Flag"]).size().sort_values(ascending=False).head(15))
```

---

## 6. Charter coverage map

| Charter question | Section | What it produces |
| :--- | :--- | :--- |
| D1 size, coverage, missing patterns | 7.1 | Size table, missingness by area, item and centre, month coverage |
| D2 Sep 2026 mean and median by area | 7.1 | Urban and rural mean, median and N per shared item |
| D3 largest and smallest rises | 7.1 | Median % change per item (all, urban, rural), top and bottom 5 |
| D4 petrol and diesel by month | 7.1 | Monthly fuel table, month-on-month change, line chart |
| D5 centres by area and province; one-survey items | 7.1 | Centre counts, province table, urban-only and rural-only item lists |
| Dg1 gap per item (mean and median %) | 7.2 | Gap table for Sep 2026 (plus Sep 2025 and full-year robustness) |
| Dg2 has the gap changed | 7.2 | Gap change in percentage points per item with bootstrap interval, monthly gap trend |
| Dg3 within-area variation vs gap | 7.2 | Centre-to-centre CV, effect size, ratio to the gap |
| Dg4 co-movement with fuel | 7.2 | Spearman correlation of monthly changes, with lag and sample size |
| Dg5 the 13 centres in both surveys | 7.2 | Matched-centre gaps vs full-sample gaps, direction agreement |
| P1 Ridge vs carry-forward (cement) | 7.3 | Walk-forward MAE and RMSE, skill, failure analysis |
| P2 cement model inputs and stability | 7.3 | Coefficients by fold, sign consistency, rank stability |
| P3 can a classifier predict area type | 7.3 | Grouped cross-validated classifier vs majority-class baseline |
| P4 performance and wrong centres | 7.3 | Accuracy, precision, recall, AUC, confusion matrix, centre error table |
| P5 most useful fields | 7.3 | Permutation importance and coefficient stability |
| Pr1 largest urban premium; who monitors | 7.4 | Ranked premium table with suggested monitoring group |
| Pr2 largest rises and wage pressure; focus centres | 7.4 | Centre-level price and wage pressure rankings |
| Pr3 action, actor, place | 7.4 | Action table (hypotheses, clearly labelled) |
| Pr4 indicator and baseline | 7.4 | Indicator series with September 2026 baseline |
| Pr5 illustrative targets and required change | 7.4 | Illustrative targets labelled as not predictions |

---

## 7. Analytical Questions

### 7.1 Descriptive (what does the data show?)

#### D1. What are the size, coverage, and missing-value patterns of the dataset, by area type and by centre?

```python
size = pd.Series({
    "Rows (Sep 2025 to Sep 2026)": len(df),
    "Columns in source file": n_source_cols,
    "Price item columns": len(item_cols),
    "Fuel columns": len(fuel_cols),
    "Months": df["Month_dt"].nunique(),
    "Centres (distinct names)": df[CENTRE_COL].nunique(),
})
print(size.to_string(), "\n")

by_area = df.groupby(AREA_COL).agg(Rows=(CENTRE_COL, "size"),
                                   Centres=(CENTRE_COL, "nunique"),
                                   Months=("Month_dt", "nunique"))
print(by_area, "\n")

# Missingness is measured only over items that the survey actually collects,
# so urban-only items are not counted as "missing" in rural centres
parts = []
for area, items_a in [("Urban", urban_items), ("Rural", rural_items)]:
    f = df[df[AREA_COL] == area]
    ms = f[sorted(items_a)].isna().mean(axis=1) * 100
    parts.append(f[[CENTRE_COL, AREA_COL, "Month_dt"]].assign(Missing_pct=ms))
miss_rows = pd.concat(parts)

print("Average missing % of collected items, by area type:")
print(miss_rows.groupby(AREA_COL)["Missing_pct"].mean().round(2), "\n")

miss_item = pd.DataFrame({
    a: df[df[AREA_COL] == a][sorted(items_a)].isna().mean() * 100
    for a, items_a in [("Urban", urban_items), ("Rural", rural_items)]
}).round(2)    # NaN = item not collected in that survey
print("Items with the most missing values:")
print(miss_item.assign(Worst=miss_item.max(axis=1)).sort_values("Worst", ascending=False).head(15), "\n")

centre_cov = (miss_rows.groupby([CENTRE_COL, AREA_COL])
              .agg(Months_Present=("Month_dt", "nunique"), Rows=("Missing_pct", "size"),
                   Avg_Missing_pct=("Missing_pct", "mean"))
              .sort_values("Avg_Missing_pct", ascending=False).round(2))
print(f"Centres with fewer than {n_months} months of data:")
print(centre_cov[centre_cov["Months_Present"] < n_months], "\n")
print("Centres with the highest missing share:")
print(centre_cov.head(10))

centre_cov.to_csv(OUT / "d1_centre_coverage.csv")
miss_item.to_csv(OUT / "d1_item_missingness_by_area.csv")
```

#### D2. What are the mean and median prices and wages for each shared item in urban and rural centres in September 2026?

```python
def summarise_by_area(frame, items):
    g = frame.groupby(AREA_COL)[items]
    out = pd.concat({"Mean": g.mean().T, "Median": g.median().T, "N": g.count().T}, axis=1)
    out.columns = [f"{stat}_{area}" for stat, area in out.columns]
    return out

d2 = summarise_by_area(d1, shared_items).round(2)
print(f"September 2026: {d1[CENTRE_COL].nunique()} centres reporting")
print(d2)
d2.to_csv(OUT / "d2_sep2026_mean_median_by_area.csv")
```

#### D3. Which items rose the most and which rose the least between September 2025 and September 2026, based on median percentage change?

The change is computed for each centre separately (same centre, same area type, same item) and the **median across centres** is reported. Only centres with a price in both months count.

```python
def pct_change_table(items):
    sub = df[df["Month_dt"].isin([M0, M1])].set_index([CENTRE_COL, AREA_COL, "Month_dt"])[items]
    wide = sub.unstack("Month_dt")
    start = wide.xs(M0, axis=1, level="Month_dt")
    end = wide.xs(M1, axis=1, level="Month_dt")
    return ((end / start - 1) * 100).replace([np.inf, -np.inf], np.nan)

chg = pct_change_table(shared_items)    # rows = (centre, area type), columns = items

def summarise_change(frame):
    return pd.DataFrame({"Median_Change_%": frame.median(), "Mean_Change_%": frame.mean(),
                         "N_Centres": frame.count()})

d3_all = summarise_change(chg)
d3 = (d3_all.join(summarise_change(chg.xs("Urban", level=AREA_COL)).add_prefix("Urban_"))
            .join(summarise_change(chg.xs("Rural", level=AREA_COL)).add_prefix("Rural_")))
d3_ranked = d3_all[d3_all["N_Centres"] >= MIN_CENTRES].sort_values("Median_Change_%", ascending=False)

print(f"Items ranked on {len(d3_ranked)} items with at least {MIN_CENTRES} matched centres")
print("\nFive largest median rises:\n", d3_ranked.head(5).round(2))
print("\nFive smallest median rises (or largest falls):\n", d3_ranked.tail(5).round(2))

top_bottom = pd.concat([d3_ranked.head(5), d3_ranked.tail(5)])
plt.figure(figsize=(9, 5))
plt.barh(top_bottom.index, top_bottom["Median_Change_%"])
plt.axvline(0, linewidth=1)
plt.xlabel("Median % change per centre, Sep 2025 to Sep 2026")
plt.title("Items with the largest and smallest median price change")
plt.gca().invert_yaxis()
save_fig("d3_top_bottom_items.png")
d3.to_csv(OUT / "d3_item_median_pct_change.csv")
```

#### D4. How did national petrol and diesel prices change month by month over the year?

```python
if not fuel_cols:
    print("No fuel columns in this file. Load the PBS fuel series into a table with one row "
          "per month and re-use the cells below.")
else:
    fuel_spread = df.groupby("Month_dt")[fuel_cols].agg(["min", "max"])
    is_national = all((fuel_spread[(c, "min")] == fuel_spread[(c, "max")]).all() for c in fuel_cols)
    print("Same fuel price in every centre each month:", is_national)

    fuel_m = df.groupby("Month_dt")[fuel_cols].median()
    fuel_mom = (fuel_m.pct_change(fill_method=None) * 100).round(2).add_suffix(" MoM_%")
    d4 = fuel_m.join(fuel_mom)
    d4.index = d4.index.strftime("%b %Y")
    print(d4)

    ax = fuel_m.plot(marker="o", figsize=(10, 4.5))
    ax.set_xlabel("Month"); ax.set_ylabel("PKR per litre")
    ax.set_title("National petrol and diesel prices, Sep 2025 to Sep 2026")
    ax.grid(True, alpha=0.3)
    save_fig("d4_fuel_prices.png")
    d4.to_csv(OUT / "d4_fuel_monthly.csv")
```

#### D5. How many centres are in each area type and each province, and which items are collected in only one survey?

```python
centre_tbl = df[[CENTRE_COL, AREA_COL, "Province"]].drop_duplicates()
print("Centres by area type:\n", centre_tbl.groupby(AREA_COL).size(), "\n")
print("Centres by province and area type:")
print(centre_tbl.groupby(["Province", AREA_COL], dropna=False).size().unstack(fill_value=0), "\n")

both_surveys = df.groupby(CENTRE_COL)[AREA_COL].nunique()
print(f"Centres that appear in both surveys: {(both_surveys == 2).sum()}\n")

one_survey = pd.DataFrame({"Item": urban_only + rural_only,
                           "Collected_In": ["Urban only"] * len(urban_only) + ["Rural only"] * len(rural_only)})
print(one_survey.to_string(index=False))
one_survey.to_csv(OUT / "d5_items_in_one_survey.csv", index=False)
```

---

### 7.2 Diagnostic (where is the gap or link?)

The gap is always **(Urban − Rural) / Rural × 100**, so a positive gap means higher in urban centres.

#### Dg1. How large is the urban–rural gap for each shared item, measured as a mean and a median percentage gap?

```python
def gap_table(frame, items):
    g = frame.groupby(AREA_COL)[items]
    mean, med, n = g.mean(), g.median(), g.count()
    out = pd.DataFrame({
        "Urban_Mean": mean.loc["Urban"], "Rural_Mean": mean.loc["Rural"],
        "Mean_Gap_%": (mean.loc["Urban"] / mean.loc["Rural"] - 1) * 100,
        "Urban_Median": med.loc["Urban"], "Rural_Median": med.loc["Rural"],
        "Median_Gap_%": (med.loc["Urban"] / med.loc["Rural"] - 1) * 100,
        "N_Urban": n.loc["Urban"], "N_Rural": n.loc["Rural"]})
    out["Mean_Diff_PKR"] = out["Urban_Mean"] - out["Rural_Mean"]
    out["Median_Diff_PKR"] = out["Urban_Median"] - out["Rural_Median"]
    return out.replace([np.inf, -np.inf], np.nan)

gap_sep26 = gap_table(d1, shared_items)    # main result
gap_sep25 = gap_table(d0, shared_items)    # needed for Dg2
gap_year = gap_table(df, shared_items)     # robustness: all 13 months pooled

print("Urban–rural gap, September 2026:")
print(gap_sep26.sort_values("Median_Gap_%", ascending=False).round(2))
print("\nSummary across items (September 2026):")
print(gap_sep26[["Mean_Gap_%", "Median_Gap_%"]].describe().round(2))
print(f"Items where urban median is higher: {(gap_sep26['Median_Gap_%'] > 0).sum()} "
      f"of {gap_sep26['Median_Gap_%'].notna().sum()}")

plot_gap = gap_sep26[["N_Urban", "N_Rural"]].min(axis=1) >= MIN_CENTRES
s = gap_sep26.loc[plot_gap, "Median_Gap_%"].sort_values()
plt.figure(figsize=(10, max(5, 0.28 * len(s))))
plt.barh(s.index, s.values)
plt.axvline(0, linewidth=1)
plt.xlabel("Median urban–rural gap (%)")
plt.title("Urban–rural median price gap by item, September 2026")
save_fig("dg1_gap_bar.png")
gap_sep26.to_csv(OUT / "dg1_gap_sep2026.csv")
```

#### Dg2. Has the urban–rural gap changed between September 2025 and September 2026?

Only centres with a price in **both** months are used, so a change in the gap reflects prices and not a change in which centres reported. A bootstrap over centres gives an interval for the change, so "no clear change" is a possible answer.

```python
def gap_change_ci(item, n_boot=2000, seed=RANDOM_STATE):
    nan_row = {"Gap_Sep25_%": np.nan, "Gap_Sep26_%": np.nan, "Gap_Change_pp": np.nan,
               "CI_Low_pp": np.nan, "CI_High_pp": np.nan, "N_Urban": 0, "N_Rural": 0}
    sub = df[df["Month_dt"].isin([M0, M1])]
    w = sub.pivot_table(index=[CENTRE_COL, AREA_COL], columns="Month_dt", values=item).dropna()
    if not {M0, M1} <= set(w.columns):
        return nan_row
    area_lvl = w.index.get_level_values(AREA_COL)
    u = w.loc[area_lvl == "Urban", [M0, M1]].to_numpy()
    r = w.loc[area_lvl == "Rural", [M0, M1]].to_numpy()
    nan_row.update(N_Urban=len(u), N_Rural=len(r))
    if min(len(u), len(r)) < MIN_CENTRES:
        return nan_row

    def gap(a, b):
        return (np.median(a) / np.median(b) - 1) * 100

    g0, g1 = gap(u[:, 0], r[:, 0]), gap(u[:, 1], r[:, 1])
    rng = np.random.default_rng(seed)
    boots = np.empty(n_boot)
    for i in range(n_boot):
        ub = u[rng.integers(0, len(u), len(u))]
        rb = r[rng.integers(0, len(r), len(r))]
        boots[i] = gap(ub[:, 1], rb[:, 1]) - gap(ub[:, 0], rb[:, 0])
    boots = boots[np.isfinite(boots)]
    lo, hi = np.percentile(boots, [2.5, 97.5])
    nan_row.update({"Gap_Sep25_%": g0, "Gap_Sep26_%": g1, "Gap_Change_pp": g1 - g0,
                    "CI_Low_pp": lo, "CI_High_pp": hi})
    return nan_row

dg2 = pd.DataFrame({it: gap_change_ci(it) for it in shared_items}).T
dg2 = dg2.dropna(subset=["Gap_Change_pp"]).astype(float)
dg2["Direction"] = np.select([dg2["CI_Low_pp"] > 0, dg2["CI_High_pp"] < 0],
                             ["Gap widened", "Gap narrowed"], default="No clear change")

print("Change in the median urban–rural gap, Sep 2025 to Sep 2026 (percentage points):")
print(dg2.sort_values("Gap_Change_pp", ascending=False).round(2))
print("\n", dg2["Direction"].value_counts())
print(f"Median change across items: {dg2['Gap_Change_pp'].median():.2f} pp")

# Chart 1: change with 95% bootstrap interval
p = dg2.sort_values("Gap_Change_pp")
plt.figure(figsize=(10, max(5, 0.28 * len(p))))
plt.errorbar(p["Gap_Change_pp"], range(len(p)),
             xerr=[p["Gap_Change_pp"] - p["CI_Low_pp"], p["CI_High_pp"] - p["Gap_Change_pp"]],
             fmt="o", capsize=3)
plt.yticks(range(len(p)), p.index)
plt.axvline(0, linestyle="--", linewidth=1)
plt.xlabel("Change in median urban–rural gap (percentage points), with 95% bootstrap interval")
plt.title("Has the gap changed? Sep 2025 to Sep 2026")
save_fig("dg2_gap_change_ci.png")

# Chart 2: month-by-month gap (median across items of each item's monthly median gap)
def monthly_gap_pct(items, stat="median"):
    m = getattr(df.groupby([AREA_COL, "Month_dt"])[items], stat)()
    return (m.xs("Urban", level=AREA_COL) / m.xs("Rural", level=AREA_COL) - 1) * 100

mg_series = monthly_gap_pct(shared_items)
trend = mg_series.median(axis=1)
plt.figure(figsize=(10, 4.5))
plt.plot(trend.index, trend.values, marker="o")
plt.axhline(0, linestyle="--", linewidth=1)
plt.xlabel("Month"); plt.ylabel("Median across items of the median gap (%)")
plt.title("Month-by-month urban–rural gap, all shared items")
plt.grid(True, alpha=0.3)
save_fig("dg2_monthly_gap_trend.png")
dg2.to_csv(OUT / "dg2_gap_change.csv")
```

#### Dg3. How much do prices vary between centres within the same area type, and is that variation larger than the urban–rural gap?

Two comparisons are given. The coefficient of variation (CV) is the typical centre-to-centre spread inside an area type. The effect size *d* is the urban–rural difference measured in units of that spread. When |d| is small, two centres of the same type can differ as much as an urban and a rural centre.

```python
def within_area_spread(frame, items):
    pieces = []
    for area in ["Urban", "Rural"]:
        f = frame.loc[frame[AREA_COL] == area, items]
        pieces.append(pd.DataFrame({
            f"{area}_CV_%": f.std() / f.mean() * 100,
            f"{area}_SD": f.std(),
            f"{area}_IQR_%_of_median": (f.quantile(0.75) - f.quantile(0.25)) / f.median() * 100,
            f"N_{area}": f.count()}))
    return pd.concat(pieces, axis=1)

dg3 = within_area_spread(d1, shared_items)
dg3 = dg3[(dg3["N_Urban"] >= MIN_CENTRES) & (dg3["N_Rural"] >= MIN_CENTRES)].copy()
dg3["Mean_Within_CV_%"] = dg3[["Urban_CV_%", "Rural_CV_%"]].mean(axis=1)
dg3["Abs_Mean_Gap_%"] = gap_sep26["Mean_Gap_%"].abs()
dg3["Within_to_Gap_Ratio"] = dg3["Mean_Within_CV_%"] / dg3["Abs_Mean_Gap_%"]
pooled_sd = np.sqrt((dg3["Urban_SD"] ** 2 + dg3["Rural_SD"] ** 2) / 2)
dg3["Effect_Size_d"] = gap_sep26["Mean_Diff_PKR"] / pooled_sd
dg3["Within_Variation_Larger"] = dg3["Within_to_Gap_Ratio"] > 1

print("September 2026, centre-to-centre variation vs urban–rural gap:")
print(dg3[["Urban_CV_%", "Rural_CV_%", "Abs_Mean_Gap_%", "Within_to_Gap_Ratio",
           "Effect_Size_d", "Within_Variation_Larger"]].sort_values("Within_to_Gap_Ratio",
                                                                      ascending=False).round(2))
print(f"\nItems where within-area variation exceeds the gap: "
      f"{int(dg3['Within_Variation_Larger'].sum())} of {len(dg3)}")

top4 = dg3.sort_values("Mean_Within_CV_%", ascending=False).head(4).index
fig, axes = plt.subplots(2, 2, figsize=(11, 8))
for ax, col in zip(axes.flatten(), top4):
    sns.boxplot(data=d1, x=AREA_COL, y=col, ax=ax)
    ax.set_title(col, fontsize=9)
    ax.set_ylabel("PKR")
save_fig("dg3_boxplots_top_variation.png")
dg3.to_csv(OUT / "dg3_within_vs_between.csv")
```

#### Dg4. Do material prices and daily wages move together with fuel prices over the year?

Monthly **changes** are correlated, not price levels. Two series that both trend upward look correlated even when unrelated. With 12 monthly changes only a very strong correlation (roughly |ρ| above 0.6) can be told apart from chance, so the result is described as "associated with", never as an effect of fuel.

```python
if not fuel_cols:
    print("Fuel series not available in this file. See D4.")
else:
    monthly_med = df.groupby("Month_dt")[shared_items].median().reindex(months)
    index_df = monthly_med / monthly_med.loc[M0] * 100            # Sep 2025 = 100
    group_idx = pd.DataFrame({
        "Materials index": index_df[material_items].median(axis=1),
        "Wages index": index_df[labour_items].median(axis=1) if labour_items else np.nan})
    fuel_series = df.groupby("Month_dt")[fuel_cols].median().reindex(months)
    fuel_idx = fuel_series / fuel_series.loc[M0] * 100

    def chg_of(frame):
        return frame.pct_change(fill_method=None).iloc[1:] * 100

    def rho(x, y):
        ok = x.notna() & y.notna()
        if ok.sum() < 6:
            return pd.Series({"rho": np.nan, "p": np.nan, "n": int(ok.sum())})
        with warnings.catch_warnings():
            warnings.simplefilter("ignore")
            r, p = spearmanr(x[ok], y[ok])
        return pd.Series({"rho": r, "p": p, "n": int(ok.sum())})

    fuel_chg, group_chg, item_chg = chg_of(fuel_series), chg_of(group_idx), chg_of(monthly_med)

    rows = []
    for fcol in fuel_cols:
        for lag in (0, 1):                       # lag 1 = fuel change of the previous month
            f = fuel_chg[fcol].shift(lag)
            for g in group_idx.columns:
                rows.append({"Fuel": fcol, "Lag_months": lag, "Group": g, **rho(group_chg[g], f).to_dict()})
    dg4_groups = pd.DataFrame(rows)
    print("Group-level association between monthly changes (Spearman):")
    print(dg4_groups.round(3))

    item_rows = []
    for it in shared_items:
        r_ = {"Item": it}
        for fcol in fuel_cols:
            res_ = rho(item_chg[it], fuel_chg[fcol])
            r_[f"rho_{fcol}"], r_[f"n_{fcol}"] = res_["rho"], res_["n"]
        item_rows.append(r_)
    dg4_items = pd.DataFrame(item_rows).set_index("Item")
    strongest = dg4_items.filter(like="rho_").abs().max(axis=1).sort_values(ascending=False)
    print("\nItems with the strongest same-month association with fuel changes:")
    print(dg4_items.loc[strongest.index[:10]].round(3))

    ax = pd.concat([group_idx, fuel_idx], axis=1).plot(marker="o", figsize=(10, 4.5))
    ax.axhline(100, linestyle="--", linewidth=1)
    ax.set_ylabel("Index (Sep 2025 = 100)")
    ax.set_title("Material and wage indices and fuel prices")
    ax.grid(True, alpha=0.3)
    save_fig("dg4_fuel_vs_indices.png")
    dg4_groups.to_csv(OUT / "dg4_group_fuel_association.csv", index=False)
    dg4_items.to_csv(OUT / "dg4_item_fuel_association.csv")
```

#### Dg5. Do the urban–rural patterns hold for the 13 centres that appear in both survey types?

```python
areas_per_centre = df.groupby(CENTRE_COL)[AREA_COL].nunique()
both_centres = areas_per_centre[areas_per_centre == 2].index
print(f"Centres in both surveys: {len(both_centres)} (the charter expects 13)")

def matched_gap(month):
    sub = df[(df["Month_dt"] == month) & df[CENTRE_COL].isin(both_centres)]
    w = sub.pivot_table(index=CENTRE_COL, columns=AREA_COL, values=shared_items)
    u, r = w.xs("Urban", axis=1, level=AREA_COL), w.xs("Rural", axis=1, level=AREA_COL)
    return ((u / r - 1) * 100).replace([np.inf, -np.inf], np.nan)    # rows = centres, columns = items

mg1, mg0 = matched_gap(M1), matched_gap(M0)    # gap within each shared centre, per item

dg5 = pd.DataFrame({
    "Full_Median_Gap_%": gap_sep26["Median_Gap_%"],
    "Matched_Median_Gap_%": mg1.median(),
    "N_Matched_Centres": mg1.count(),
    "Full_Gap_Change_pp": dg2["Gap_Change_pp"],
    "Matched_Gap_Change_pp": mg1.median() - mg0.median()})
dg5["Same_Gap_Direction"] = np.sign(dg5["Full_Median_Gap_%"]) == np.sign(dg5["Matched_Median_Gap_%"])
dg5["Same_Change_Direction"] = np.sign(dg5["Full_Gap_Change_pp"]) == np.sign(dg5["Matched_Gap_Change_pp"])
dg5["Gap_Diff_pp"] = dg5["Matched_Median_Gap_%"] - dg5["Full_Median_Gap_%"]
ok5 = dg5[dg5["N_Matched_Centres"] >= 3].dropna(subset=["Full_Median_Gap_%", "Matched_Median_Gap_%"])

print(ok5.round(2))
print(f"\nItems compared (at least 3 matched centres): {len(ok5)}")
print(f"Same urban–rural direction as the full sample: {ok5['Same_Gap_Direction'].mean()*100:.0f}% of items")
print(f"Spearman rank correlation of item gaps (matched vs full): "
      f"{ok5[['Full_Median_Gap_%', 'Matched_Median_Gap_%']].corr(method='spearman').iloc[0, 1]:.2f}")
share_urban_higher = (mg1 > 0).sum().sum() / mg1.notna().sum().sum()
print(f"Share of centre-item pairs where the urban price is higher: {share_urban_higher*100:.0f}%")
ch = ok5.dropna(subset=["Full_Gap_Change_pp", "Matched_Gap_Change_pp"])
print(f"Same direction of gap change as the full sample: {ch['Same_Change_Direction'].mean()*100:.0f}% of items")
dg5.to_csv(OUT / "dg5_matched_centres.csv")
```

---

### 7.3 Predictive (what can we estimate?)

Rules for every model in this section:

- Models are checked on data they did not see during fitting.
- Missing values are **not filled in**. Rows with a missing model input are left out and counted.
- Results are estimates, not facts about any centre.

```python
from sklearn.dummy import DummyClassifier
from sklearn.inspection import permutation_importance
from sklearn.linear_model import LogisticRegression, Ridge
from sklearn.metrics import (accuracy_score, confusion_matrix, precision_score,
                             recall_score, roc_auc_score)
from sklearn.model_selection import StratifiedGroupKFold
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
```

#### P1. Can a time-aware Ridge model estimate local cement prices better than carrying forward last month's price, and where does it fall short?

**Design.** For each centre and month *t*, the model predicts the *change* in the cement price from month *t−1*, using only information known by the end of *t−1*. The estimate is last month's price plus the predicted change. It is compared with the **carry-forward baseline** (estimate = last month's price). Evaluation is **walk-forward**: train on earlier months, test on the next month, then move forward. No future month is used in training. The Ridge penalty is chosen using only the last training month as validation.

```python
# --- locate the cement column
if CEMENT_COL is None:
    cands = [c for c in material_items if re.search("cement", c, re.I)]
    if len(cands) != 1:
        raise ValueError(f"Set CEMENT_COL by hand. Candidates found: {cands}")
    CEMENT_COL = cands[0]
print("Cement column:", CEMENT_COL)

# --- full centre x month grid, so that shifts always mean "previous calendar month"
units = list(df[[CENTRE_COL, AREA_COL]].drop_duplicates().itertuples(index=False, name=None))
grid = pd.MultiIndex.from_tuples([(c, a, m) for c, a in units for m in months],
                                 names=[CENTRE_COL, AREA_COL, "Month_dt"])
panel = df.set_index([CENTRE_COL, AREA_COL, "Month_dt"]).reindex(grid)
by_unit = [CENTRE_COL, AREA_COL]

other_mat = [c for c in material_items if c != CEMENT_COL]
cem = panel[CEMENT_COL]

feat = pd.DataFrame(index=panel.index)
feat["y_actual"] = cem
feat["y_lag1"] = cem.groupby(level=by_unit).shift(1)
feat["y_lag2"] = cem.groupby(level=by_unit).shift(2)
feat["target_change"] = feat["y_actual"] - feat["y_lag1"]
feat["cement_change_lag1"] = feat["y_lag1"] - feat["y_lag2"]

pct = panel[other_mat + labour_items].groupby(level=by_unit).pct_change(fill_method=None)
lag_pct = pct.groupby(level=by_unit).shift(1).replace([np.inf, -np.inf], np.nan) * 100
feat["other_materials_change_lag1_%"] = lag_pct[other_mat].median(axis=1)
if labour_items:
    feat["wage_change_lag1_%"] = lag_pct[labour_items].median(axis=1)

if fuel_cols:
    fuel_lag = (df.groupby("Month_dt")[fuel_cols].median().reindex(months)
                  .pct_change(fill_method=None).shift(1) * 100)
    for f in fuel_cols:
        feat[f"{f}_change_lag1_%"] = feat.index.get_level_values("Month_dt").map(fuel_lag[f])

feat["is_urban"] = (feat.index.get_level_values(AREA_COL) == "Urban").astype(int)
FEATURES = [c for c in feat.columns if c not in ("y_actual", "y_lag1", "y_lag2", "target_change")]

model_panel = feat.dropna(subset=FEATURES + ["y_actual", "y_lag1", "target_change"])
print(f"Usable centre-months: {len(model_panel)} of {len(feat)} "
      f"({len(feat) - len(model_panel)} left out because an input or the target was missing)")
print("Model inputs:", FEATURES)

# --- walk-forward evaluation
MIN_TRAIN_MONTHS = 4
ALPHAS = [0.1, 1, 10, 100, 1000]
mdate = model_panel.index.get_level_values("Month_dt")
usable_months = sorted(mdate.unique())
test_months = usable_months[MIN_TRAIN_MONTHS:]
print("Test months:", [m.strftime("%b %Y") for m in test_months])

def fit_ridge(train):
    d = train.index.get_level_values("Month_dt")
    last = d == d.max()
    scores = {}
    for a in ALPHAS:
        m = make_pipeline(StandardScaler(), Ridge(alpha=a))
        m.fit(train.loc[~last, FEATURES], train.loc[~last, "target_change"])
        scores[a] = (m.predict(train.loc[last, FEATURES]) - train.loc[last, "target_change"]).abs().mean()
    best = min(scores, key=scores.get)
    final = make_pipeline(StandardScaler(), Ridge(alpha=best))
    final.fit(train[FEATURES], train["target_change"])
    return final, best

records, coef_rows = [], []
for t in test_months:
    train, test = model_panel[mdate < t], model_panel[mdate == t]
    model, alpha = fit_ridge(train)
    pred_change = model.predict(test[FEATURES])
    out = test[["y_actual", "y_lag1"]].reset_index()
    out["Naive"] = out["y_lag1"]
    out["Ridge"] = out["y_lag1"] + pred_change
    out["Alpha"] = alpha
    records.append(out)
    coef_rows.append(pd.Series(model[-1].coef_, index=FEATURES, name=t))

res = pd.concat(records, ignore_index=True).rename(columns={"y_actual": "Actual"})
for name in ("Naive", "Ridge"):
    res[f"AE_{name}"] = (res["Actual"] - res[name]).abs()
    res[f"SE_{name}"] = (res["Actual"] - res[name]) ** 2

def error_table(by):
    g = res.groupby(by).agg(N=("AE_Naive", "size"),
                            MAE_Naive=("AE_Naive", "mean"), MAE_Ridge=("AE_Ridge", "mean"),
                            MSE_Naive=("SE_Naive", "mean"), MSE_Ridge=("SE_Ridge", "mean"))
    g["RMSE_Naive"], g["RMSE_Ridge"] = np.sqrt(g.pop("MSE_Naive")), np.sqrt(g.pop("MSE_Ridge"))
    g["MAE_Skill_%"] = (1 - g["MAE_Ridge"] / g["MAE_Naive"]) * 100    # positive = Ridge better
    return g

res["All"] = "All test rows"
p1_overall = error_table("All")
print("Overall (PKR per bag unless the item uses another unit):")
print(p1_overall.round(2))
print("\nBy test month:\n", error_table("Month_dt").round(2))
print("\nBy area type:\n", error_table(AREA_COL).round(2))

# --- where does the model fall short?
res["Price_Moved"] = res["Actual"] != res["Naive"]
print("\nRows where the price did not move vs rows where it did:")
print(error_table("Price_Moved").round(2))

by_centre = error_table([CENTRE_COL, AREA_COL])
print(f"\nCentres where Ridge is worse than carry-forward: "
      f"{(by_centre['MAE_Skill_%'] < 0).sum()} of {len(by_centre)}")
print(by_centre.sort_values("MAE_Skill_%").head(10).round(2))
print("\nLargest Ridge errors:")
print(res.nlargest(10, "AE_Ridge")[[CENTRE_COL, AREA_COL, "Month_dt", "Actual", "Naive", "Ridge"]].round(1))

p1_overall.to_csv(OUT / "p1_cement_overall.csv")
by_centre.to_csv(OUT / "p1_cement_by_centre.csv")
```

#### P2. Which inputs contribute most to the cement price model, and how stable is that result?

Coefficients are on standardised inputs, so they are comparable. Stability comes from refitting at every walk-forward step. A real driver keeps its rank and its sign.

```python
coefs = pd.DataFrame(coef_rows)
ranks = coefs.abs().rank(axis=1, ascending=False)
p2 = pd.DataFrame({
    "Mean_Coef": coefs.mean(),
    "SD_Coef": coefs.std(),
    "Mean_Abs_Coef": coefs.abs().mean(),
    "Sign_Consistency_%": (np.sign(coefs) == np.sign(coefs.mean())).mean() * 100,
    "Mean_Rank": ranks.mean(),
    "In_Top3_%": (ranks <= 3).mean() * 100}).sort_values("Mean_Abs_Coef", ascending=False)
print(p2.round(3))

rc = coefs.abs().T.corr(method="spearman").to_numpy()
stability = rc[np.triu_indices_from(rc, k=1)].mean()
print(f"\nAverage rank agreement between refits (Spearman): {stability:.2f}  "
      f"(near 1 = stable ranking, near 0 = ranking changes from month to month)")
print(f"Ridge penalty chosen across refits: {sorted(res['Alpha'].unique())}")
p2.to_csv(OUT / "p2_cement_input_stability.csv")
```

#### P3. Can a classification model predict whether a centre is urban or rural from its construction prices?

**Design.** The same centre appears in up to 13 months, and its prices barely change from month to month. A random split of rows would put the same centre in both training and test sets and inflate every metric. Instead, **all rows of a centre stay together** (grouped cross-validation). The 13 centres in both surveys stay together as well. Only shared items with at least 80% coverage in **both** area types are used, and rows with any missing input are left out. Items collected in only one survey are never used, because their presence would reveal the answer. Results are compared with a majority-class baseline.

```python
COVERAGE_MIN = 0.80
cov = pd.concat([df.loc[df[AREA_COL] == a, shared_items].notna().mean() for a in ["Urban", "Rural"]],
                axis=1, keys=["Urban", "Rural"])
clf_items = cov.index[cov.min(axis=1) >= COVERAGE_MIN].tolist()
print(f"Classifier inputs: {len(clf_items)} of {len(shared_items)} shared items "
      f"(at least {COVERAGE_MIN:.0%} coverage in both area types)")

cls_df = df[[CENTRE_COL, AREA_COL, "Month_dt"] + clf_items].dropna().reset_index(drop=True)
print(f"Rows used: {len(cls_df)} of {len(df)} ({len(df) - len(cls_df)} left out for missing inputs)")
print(cls_df[AREA_COL].value_counts().to_string())

X = cls_df[clf_items]
y = (cls_df[AREA_COL] == "Urban").astype(int)        # 1 = Urban, 0 = Rural
groups = cls_df[CENTRE_COL]

cv = StratifiedGroupKFold(n_splits=5, shuffle=True, random_state=RANDOM_STATE)
oof = cls_df[[CENTRE_COL, AREA_COL, "Month_dt"]].copy()
oof["Prob_Urban"] = np.nan
fold_metrics, fold_coefs, fold_perm = [], [], []

for k, (tr, te) in enumerate(cv.split(X, y, groups), start=1):
    model = make_pipeline(StandardScaler(),
                          LogisticRegression(max_iter=2000, class_weight="balanced"))
    model.fit(X.iloc[tr], y.iloc[tr])
    prob = model.predict_proba(X.iloc[te])[:, 1]
    pred = (prob >= 0.5).astype(int)
    oof.loc[te, "Prob_Urban"] = prob
    base = DummyClassifier(strategy="most_frequent").fit(X.iloc[tr], y.iloc[tr])
    two_classes = y.iloc[te].nunique() == 2
    fold_metrics.append({
        "Fold": k, "Test_Centres": groups.iloc[te].nunique(), "Test_Rows": len(te),
        "Accuracy": accuracy_score(y.iloc[te], pred),
        "Baseline_Accuracy": accuracy_score(y.iloc[te], base.predict(X.iloc[te])),
        "Precision_Urban": precision_score(y.iloc[te], pred, zero_division=0),
        "Recall_Urban": recall_score(y.iloc[te], pred, zero_division=0),
        "AUC": roc_auc_score(y.iloc[te], prob) if two_classes else np.nan})
    fold_coefs.append(pd.Series(model[-1].coef_[0], index=clf_items, name=k))
    pi = permutation_importance(model, X.iloc[te], y.iloc[te], scoring="roc_auc",
                                n_repeats=10, random_state=RANDOM_STATE) if two_classes else None
    fold_perm.append(pd.Series(pi.importances_mean if pi is not None else np.nan,
                               index=clf_items, name=k))

fold_metrics = pd.DataFrame(fold_metrics).set_index("Fold")
print("\nPerformance on held-out centres, by fold:")
print(fold_metrics.round(3))
print(f"\nMajority-class baseline accuracy (pooled): {max(y.mean(), 1 - y.mean()):.3f}")
fold_metrics.to_csv(OUT / "p3_classifier_fold_metrics.csv")
```

#### P4. How well does the area-type classifier perform, measured by accuracy, precision, recall, and AUC, and which centres does it get wrong?

All figures use predictions made on centres the model had **not** been trained on.

```python
oof["Pred_Urban"] = (oof["Prob_Urban"] >= 0.5).astype(int)
oof["Actual_Urban"] = y.to_numpy()
oof["Wrong"] = oof["Pred_Urban"] != oof["Actual_Urban"]

p4 = pd.Series({
    "Accuracy": accuracy_score(oof["Actual_Urban"], oof["Pred_Urban"]),
    "Precision (urban)": precision_score(oof["Actual_Urban"], oof["Pred_Urban"], zero_division=0),
    "Recall (urban)": recall_score(oof["Actual_Urban"], oof["Pred_Urban"], zero_division=0),
    "Precision (rural)": precision_score(oof["Actual_Urban"], oof["Pred_Urban"], pos_label=0, zero_division=0),
    "Recall (rural)": recall_score(oof["Actual_Urban"], oof["Pred_Urban"], pos_label=0, zero_division=0),
    "AUC": roc_auc_score(oof["Actual_Urban"], oof["Prob_Urban"])})
print("Pooled held-out performance (estimates):")
print(p4.round(3))
print("\nFold-to-fold spread:")
print(fold_metrics[["Accuracy", "Precision_Urban", "Recall_Urban", "AUC"]].agg(["mean", "std", "min", "max"]).round(3))

cm = confusion_matrix(oof["Actual_Urban"], oof["Pred_Urban"], labels=[1, 0])
print("\nConfusion matrix (rows = actual, columns = predicted):")
print(pd.DataFrame(cm, index=["Actual Urban", "Actual Rural"], columns=["Pred Urban", "Pred Rural"]))

centre_err = (oof.groupby([CENTRE_COL, AREA_COL])
              .agg(Rows=("Wrong", "size"), Wrong=("Wrong", "sum"),
                   Error_Rate=("Wrong", "mean"), Mean_Prob_Urban=("Prob_Urban", "mean")))
centre_err["In_Both_Surveys"] = centre_err.index.get_level_values(CENTRE_COL).isin(both_centres)
centre_err = centre_err.sort_values(["Error_Rate", "Wrong"], ascending=False)
print(f"\nCentres with at least one wrong prediction: {(centre_err['Wrong'] > 0).sum()} of {len(centre_err)}")
print(centre_err[centre_err["Wrong"] > 0].round(2).head(20))
if (centre_err["Wrong"] > 0).any():
    print("\nShare of wrong predictions that fall in centres present in both surveys: "
          f"{centre_err.loc[centre_err['In_Both_Surveys'], 'Wrong'].sum() / centre_err['Wrong'].sum() * 100:.0f}%")
centre_err.to_csv(OUT / "p4_centre_errors.csv")
```

#### P5. Which price or wage fields are most useful for the area-type classifier?

Permutation importance measures how much AUC drops on held-out centres when one input is shuffled. It is more reliable than raw coefficients when inputs are correlated, as prices usually are, so both are shown.

```python
perm = pd.DataFrame(fold_perm)
coef_f = pd.DataFrame(fold_coefs)
p5 = pd.DataFrame({
    "Perm_Importance_AUC_drop": perm.mean(),
    "Perm_SD_across_folds": perm.std(),
    "Folds_With_Positive_Importance": (perm > 0).sum(),
    "Mean_Std_Coef": coef_f.mean(),
    "Coef_Sign_Consistency_%": (np.sign(coef_f) == np.sign(coef_f.mean())).mean() * 100,
}).sort_values("Perm_Importance_AUC_drop", ascending=False)
p5["Direction"] = np.where(p5["Mean_Std_Coef"] > 0, "Higher in urban", "Higher in rural")
print("Most useful inputs (mean over the 5 held-out folds):")
print(p5.head(10).round(4))

top = p5.head(10).iloc[::-1]
plt.figure(figsize=(9, 5))
plt.barh(top.index, top["Perm_Importance_AUC_drop"], xerr=top["Perm_SD_across_folds"])
plt.xlabel("Drop in held-out AUC when the input is shuffled")
plt.title("Most useful inputs for the urban/rural classifier")
save_fig("p5_permutation_importance.png")
p5.to_csv(OUT / "p5_classifier_inputs.csv")
```

---

### 7.4 Prescriptive (what should be done?)

Recommendations here come from patterns in the data. **The dataset cannot show whether any action works**, so each action is a hypothesis for the responsible group to test, not a proven solution.

```python
MONITORS = {
    "Material": "Construction-material price monitors and procurement or works departments",
    "Labour": "Labour and wage survey teams, contractor associations and vocational bodies"}
ACTION_HYPOTHESIS = {
    "Material": "Hypothesis: compare supplier and transport channels in the listed centres "
                "and publish a regular price benchmark.",
    "Labour": "Hypothesis: review wage-rate notifications and skilled-labour supply in the listed centres."}
EVIDENCE_LIMIT = ("The data show price levels and changes only. They do not show whether this "
                  "action would lower prices.")
```

#### Pr1. Which items show the largest urban premium, and which groups should monitor them most closely?

```python
elig = gap_sep26[(gap_sep26["N_Urban"] >= MIN_CENTRES) & (gap_sep26["N_Rural"] >= MIN_CENTRES)].copy()
elig["Item_Group"] = np.where(elig.index.isin(labour_items), "Labour", "Material")
elig["Suggested_Monitor"] = elig["Item_Group"].map(MONITORS)
elig["Gap_Sep25_%"] = gap_sep25["Median_Gap_%"]
elig["Gap_Change_pp"] = dg2["Gap_Change_pp"]

premium = elig[elig["Median_Gap_%"] > 0].sort_values("Median_Gap_%", ascending=False)
cols = ["Item_Group", "Urban_Median", "Rural_Median", "Median_Diff_PKR", "Median_Gap_%",
        "Gap_Sep25_%", "Gap_Change_pp", "Suggested_Monitor"]
print("Largest urban premiums, September 2026 (median, in % and PKR):")
print(premium[cols].head(10).round(2))
print("\nLargest premiums in PKR terms (can differ from the % ranking):")
print(premium.sort_values("Median_Diff_PKR", ascending=False)[cols].head(5).round(2))
premium[cols].to_csv(OUT / "pr1_urban_premium.csv")
```

#### Pr2. Where do the largest price rises and wage pressures fall, and which centres should be the focus of attention?

A centre's **price pressure** is the median percentage rise across its material items. Its **wage pressure** is the median rise across its labour items. Both use the same matched Sep 2025 to Sep 2026 changes as D3.

```python
def pressure(items, min_items):
    sub = chg[items]
    out = pd.DataFrame({"Median_Change_%": sub.median(axis=1), "Items_Used": sub.count(axis=1)})
    return out[out["Items_Used"] >= min_items].sort_values("Median_Change_%", ascending=False)

mat_pressure = pressure(material_items, 5)
lab_pressure = pressure(labour_items, 2) if labour_items else pd.DataFrame()

print("Where the largest material price rises fall (area type):")
print(chg[material_items].groupby(level=AREA_COL).median().T.round(2).head(10))
print("\nCentres with the largest material price pressure:\n", mat_pressure.head(10).round(2))
if len(lab_pressure):
    print("\nCentres with the largest wage pressure:\n", lab_pressure.head(10).round(2))
    both_top = mat_pressure.head(10).index.intersection(lab_pressure.head(10).index)
    print("\nCentres in the top 10 for BOTH material and wage pressure:", list(both_top) or "none")
else:
    both_top = pd.Index([])

focus_centres = list(both_top) if len(both_top) else list(mat_pressure.head(5).index)
print("\nFocus centres used below:", focus_centres)
mat_pressure.to_csv(OUT / "pr2_material_pressure.csv")
lab_pressure.to_csv(OUT / "pr2_wage_pressure.csv")
```

#### Pr3. What action could reduce cost pressure for the highest-impact items, who would need to act, and where?

"Highest impact" here means an item that ranks high **both** for its urban premium (Pr1) and for its median price rise (D3).

```python
impact = pd.DataFrame({"Median_Gap_%": elig["Median_Gap_%"],
                       "Median_Change_%": d3_ranked["Median_Change_%"]}).dropna()
impact["Rank_Gap"] = impact["Median_Gap_%"].rank(ascending=False)
impact["Rank_Rise"] = impact["Median_Change_%"].rank(ascending=False)
impact["Rank_Sum"] = impact["Rank_Gap"] + impact["Rank_Rise"]
top_items = impact.sort_values("Rank_Sum").head(5).index.tolist()

rows = []
for item in top_items:
    group = "Labour" if item in labour_items else "Material"
    worst = chg[item].dropna().sort_values(ascending=False).head(3)
    rows.append({
        "Item": item, "Group": group,
        "Urban_Median_Gap_%": round(impact.loc[item, "Median_Gap_%"], 1),
        "Median_Rise_%": round(impact.loc[item, "Median_Change_%"], 1),
        "Largest_Rises_In": "; ".join(f"{c} ({a}) {v:.1f}%" for (c, a), v in worst.items()),
        "Candidate_Action (hypothesis)": ACTION_HYPOTHESIS[group],
        "Who_Would_Act": MONITORS[group],
        "Evidence_Limit": EVIDENCE_LIMIT})
action_table = pd.DataFrame(rows)
print(action_table.drop(columns=["Evidence_Limit"]).to_string(index=False))
action_table.to_csv(OUT / "pr3_action_table.csv", index=False)
```

> The Story Lead should replace the default wording in `ACTION_HYPOTHESIS` and `MONITORS` with actions the team can justify from background reading, and cite those sources in the report.

#### Pr4. What indicator should be tracked to check whether an action is working, and what is its current baseline?

Two indicators are tracked for the chosen items, and the baseline is the latest observed value (September 2026):

1. **Urban–rural median gap (%)** for each chosen item, all centres.
2. **Price index (Sep 2025 = 100)** for the chosen items in the focus centres.

```python
ind_gap = monthly_gap_pct(top_items)                         # month x item, % gap

pairs = set(focus_centres)
in_focus = [(c, a) in pairs for c, a in zip(df[CENTRE_COL], df[AREA_COL])]
focus_monthly = df[in_focus].groupby("Month_dt")[top_items].median().reindex(months)
ind_index = focus_monthly / focus_monthly.loc[M0] * 100

baseline = pd.DataFrame({
    "Indicator1_Gap_Sep25_%": ind_gap.loc[M0],
    "Indicator1_Gap_Sep26_BASELINE_%": ind_gap.loc[M1],
    "Indicator2_FocusCentre_Index_Sep26_BASELINE": ind_index.loc[M1]}).round(2)
print("Indicator baselines:")
print(baseline)

ind_gap.round(2).to_csv(OUT / "pr4_indicator_gap_series.csv")
ind_index.round(2).to_csv(OUT / "pr4_indicator_focus_index_series.csv")
baseline.to_csv(OUT / "pr4_indicator_baseline.csv")
```

#### Pr5. What illustrative targets could be set for the chosen indicators, and what would need to change to reach them?

> **These are illustrative targets, not predictions.** The 25% figure is a team choice made for discussion. It is not estimated from the data, and nothing here says it is likely or achievable.

```python
TARGET_GAP_CLOSURE = 0.25     # illustrative choice: close 25% of the September 2026 gap

t = gap_sep26.loc[top_items, ["Urban_Median", "Rural_Median", "Median_Gap_%"]].copy()
t["Gap_Sep25_%"] = gap_sep25.loc[top_items, "Median_Gap_%"]
t["ILLUSTRATIVE_Target_Gap_%"] = t["Median_Gap_%"] * (1 - TARGET_GAP_CLOSURE)
t["Urban_Median_Needed (rural fixed)"] = t["Rural_Median"] * (1 + t["ILLUSTRATIVE_Target_Gap_%"] / 100)
t["Required_Urban_Change_PKR"] = t["Urban_Median_Needed (rural fixed)"] - t["Urban_Median"]
t["Required_Urban_Change_%"] = t["Required_Urban_Change_PKR"] / t["Urban_Median"] * 100
t["Rural_Median_Needed (urban fixed)"] = t["Urban_Median"] / (1 + t["ILLUSTRATIVE_Target_Gap_%"] / 100)
t["Required_Rural_Change_PKR"] = t["Rural_Median_Needed (urban fixed)"] - t["Rural_Median"]
print("Indicator 1: illustrative gap targets (NOT predictions)")
print(t.round(2).T)

# Indicator 2: focus-centre rise brought down to the all-centre median rise (illustrative)
all_centre_rise = mat_pressure["Median_Change_%"].median()
t2 = mat_pressure.loc[mat_pressure.index.isin(focus_centres), ["Median_Change_%"]].copy()
t2["ILLUSTRATIVE_Target_Rise_%"] = all_centre_rise
t2["Required_Reduction_pp"] = t2["Median_Change_%"] - all_centre_rise
print(f"\nIndicator 2: focus centres vs the all-centre median rise of {all_centre_rise:.1f}% (NOT a prediction)")
print(t2.round(2))
print("\nWhat would need to change: the centre-level price rise would have to be lower than the "
      "baseline by the amount in 'Required_Reduction_pp'. The data do not show which actions "
      "could achieve this.")
t.to_csv(OUT / "pr5_illustrative_gap_targets.csv")
t2.to_csv(OUT / "pr5_illustrative_rise_targets.csv")
```

---

## 8. Exports and deliverables

The notebook saves every table, figure and log to `outputs/`. This is not an analytical question. It supports the charter deliverables (source data notes and quality logs, final notebook, final project and presentation).

| Deliverable | Files |
| :--- | :--- |
| Quality logs | `qa_numeric_conversion_log.csv`, `qa_unusual_values_log.csv`, `qa_conflicting_duplicate_keys.csv` (only if duplicates conflict), `d1_centre_coverage.csv`, `d1_item_missingness_by_area.csv` |
| Descriptive tables | `d2_*.csv`, `d3_*.csv`, `d4_*.csv`, `d5_*.csv` |
| Diagnostic tables | `dg1_*.csv` to `dg5_*.csv` |
| Predictive tables | `p1_*.csv` to `p5_*.csv` |
| Prescriptive tables | `pr1_*.csv` to `pr5_*.csv` |
| Figures (300 dpi) | `d3_top_bottom_items.png`, `d4_fuel_prices.png`, `dg1_gap_bar.png`, `dg2_gap_change_ci.png`, `dg2_monthly_gap_trend.png`, `dg3_boxplots_top_variation.png`, `dg4_fuel_vs_indices.png`, `p5_permutation_importance.png` |

---

## 9. Planned steps

1. **Load and window.** Check the Section 3 assumptions, run Section 4, confirm 13 months and the expected number of centres.
2. **Quality audit.** Run Section 5. The Data Lead records a decision for every flag and every conflicting duplicate. No raw value is edited.
3. **Descriptive analysis.** Run D1 to D5.
4. **Diagnostic analysis.** Run Dg1 to Dg5. Dg2 is the direct answer to the "has the gap changed" part of the main question.
5. **Predictive analysis.** Run P1 and P2 (cement, walk-forward). Run P3 to P5 (classifier, grouped cross-validation). Report the baseline next to every model result.
6. **Prescriptive synthesis.** Run Pr1 to Pr5. The Story Lead turns the action table into recommendations, citing sources for each action and labelling targets as illustrative.
7. **Verify and deliver.** The Analysis Lead checks every number quoted in the report against `outputs/`. The group compiles the final notebook, report, poster and presentation.

---

## 10. Interpretation rules (Project Charter guardrails)

- **Market scope.** Do not claim the dataset represents every construction market or location in Pakistan. It covers the PBS-surveyed centres only.
- **Non-causal language.** Do not treat any difference, correlation or model coefficient as proof of cause. Use "higher in", "differs between", "associated with". This applies especially to fuel (Dg4) and to model inputs (P2, P5).
- **Data integrity.** Do not invent, replace or alter missing construction-price observations. Missing values stay missing. Models leave out incomplete rows and report how many.
- **Fair comparison.** Never average raw prices across items with different units. Compare items by percentage gap, percentage change or index.
- **Small samples.** Report the number of centres behind every item-level statistic. Statistics with fewer than `MIN_CENTRES` centres are not ranked.
- **Model results are estimates.** Present classifier and cement-model results as estimates on data the model did not see, next to a simple baseline, and name the centres or months where they fail.
- **Targets and recommendations.** Do not treat an illustrative target as a prediction. Do not present any action as a proven solution, because the dataset does not establish its effectiveness.
