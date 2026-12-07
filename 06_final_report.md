# Final Report: Urban vs. Rural Construction Prices in Pakistan

| Project Metadata | Details |
| :--- | :--- |
| **Course** | Introduction to Computer Applications |
| **Group Lead** | Raja Aaish Abdullah Janjua |
| **Data Lead** | Hitesh Kumar |
| **Analysis Lead** | Syed Zain Hussain Rizvi |
| **Story Lead** | Areeba Sultan |
| **Dataset** | Pakistan Bureau of Statistics (PBS) Monthly Inflation Report (Sep 2025 – Sep 2026) |
| **Status** | Final project report based on real, verified government survey data |

---

## 1. Executive Summary

We analyzed **13 months** of real construction-price data from the Pakistan Bureau of Statistics (PBS), covering **62 survey centres** across Pakistan from September 2025 to September 2026. Following our project charter and analysis plan, we evaluated descriptive trends, diagnostic urban–rural price gaps, predictive modeling capabilities, and prescriptive monitoring priorities. 

While national diesel and petrol prices jumped sharply over the year, most building materials and daily worker wages increased at a much slower pace. By September 2026, urban prices were generally higher than rural prices—most notably for crushed stone (*bajri*)—though rural areas paid slightly more on average for plumbers and sand. Crucially, centre-to-centre variation within the same area type often exceeded the overall urban–rural gap, highlighting the importance of local market tracking.

---

## 2. Main Research Question

> "Do construction prices in urban and rural areas of Pakistan differ, has the gap changed between September 2025 and September 2026, and can a centre's area type (urban or rural) be predicted from its construction prices?"

| Analytical Dimension | Core Focus | Methodology Applied |
| :--- | :--- | :--- |
| **Difference** | Do urban and rural construction prices and daily wages differ, and by how much? | Descriptive summaries (D2) and percentage gap comparisons (Dg1, Dg3, Dg5) |
| **Change** | Has the urban–rural gap changed between September 2025 and September 2026? | Matched-centre end-to-end comparison with bootstrap intervals (Dg2, D3, Dg4) |
| **Prediction** | Can a centre's area type be predicted from its construction prices? | Grouped cross-validated classification & walk-forward Ridge regression (P1–P5) |
| **Action & Monitoring** | Where do cost pressures fall, and what indicators should be tracked? | Premium/pressure rankings and illustrative baseline targets (Pr1–Pr5) |

---

## 3. Data Preparation and Quality Audit

The raw PBS dataset contains **806 monthly records** across **62 centres** (35 urban and 27 rural) and tracks **15 construction inputs** (materials, daily labor wages, and fuel). To adhere strictly to our data integrity guardrails without inventing or imputing missing values:

* **Missing Value Standardization:** Converted `-`, blanks, and `N/A` entries into true missing values (`NaN`) so prices could be evaluated numerically without guessing missing cells.
* **Survey Scope Documentation:** Separated shared items from single-survey items (such as iron bars, cement blocks, and enamel paint tracked in urban surveys, and carpenters tracked in rural surveys) so uncollected items were never miscounted as missing data.
* **Duplicate & Outlier Audit:** Verified zero exact or conflicting duplicate `(Centre, Area Type, Month)` keys. Flagged **160 unusual values** (mostly sand and *bajri* rates) using peer-group IQR checks (`1.5 × IQR` within the same item, area type, and month), retaining them in the dataset as potentially valid local market rates.
* **Geographic Enrichment:** Mapped each survey centre to its respective province and standardized comparisons using percentage changes, percentage gaps, and price indices rather than averaging raw prices across differing units.

---

## 4. Analytical Findings

### 4.1 Descriptive Findings (D1–D5)

* **Dataset Coverage:** Out of 806 monthly rows, **663 true missing price entries** occur across 34 centres (concentrated primarily in rural Balochistan and Sindh). Mason wages, unskilled labor wages, petrol, and diesel have **100% complete coverage**.
* **Fuel Surge:** National petrol and diesel prices—uniform across all centres within each month—rose fastest over the 13-month window. Diesel jumped by **47.8%** and petrol rose by **41.6%**, peaking in April 2026 before dipping slightly and climbing again.
* **Material & Wage Changes (Sep 2025 – Sep 2026):** Measured via within-centre median percentage changes:

| Category | Input Item | 1-Year Median Change | Key Observation |
| :--- | :--- | :--- | :--- |
| **Fuel** | Diesel | **+47.8%** | Sharpest overall increase across all tracked inputs |
| **Fuel** | Petrol | **+41.6%** | Peaked in April 2026 |
| **Material** | Bricks | **+17.2%** | Highest median increase among building materials |
| **Material** | Sand | **+14.8%** | Sensitive to bulk transport distances |
| **Material** | Cement Blocks | **+11.1%** | Tracked in urban surveys |
| **Material** | Cement Bags | **+10.4%** | Consistent price growth across regions |
| **Labor** | Unskilled Labor | **+10.4%** | Moderate daily wage growth |
| **Labor** | Mason | **+5.7%** | Slowest positive wage growth |
| **Labor** | Plumber, Electrician, Carpenter | **0.0%** | Median daily wage rates stayed flat over the year |

### 4.2 Diagnostic Findings: Urban–Rural Gaps & Co-Movement (Dg1–Dg5)

* **September 2026 Price Gaps:** Measuring the gap as `(Urban − Rural) / Rural × 100`:

| Input Item | Urban Average (PKR) | Rural Average (PKR) | Price Gap Comparison |
| :--- | :--- | :--- | :--- |
| **Crushed Stone (*Bajri*)** | 10,997 / truck | 9,477 / truck | Urban **16.0% higher** |
| **Unskilled Labor** | 1,300 / day | 1,228 / day | Urban **5.8% higher** |
| **Bricks** | — | — | Urban **1.3% higher** (nearly identical) |
| **Cement** | — | — | Urban **0.9% higher** (nearly identical) |
| **Sand** | 7,432 / truck | 7,544 / truck | Rural **1.5% higher** |
| **Plumber** | 1,814 / day | 1,902 / day | Rural **4.9% higher** |

* **Within-Area Variation vs. Urban–Rural Gap:** Local geography plays a decisive role. Heavy quarry and river materials (*bajri* and sand) exhibit wide centre-to-centre coefficient of variation (CV) within the same area type—meaning two cities can differ in price more than the overall urban-versus-rural average.
* **Co-Movement with Fuel:** Monthly percentage changes in transport-heavy bulk materials (bricks and sand) showed stronger positive association with fuel surges than skilled trade wages, which remained largely rigid.
* **Matched-Centre Robustness:** Evaluating the subset of centres surveyed in both urban and rural capacities confirmed the same directional price relationships observed across the full 62-centre sample.

### 4.3 Predictive Modeling & Evaluation (P1–P5)

To prevent data leakage, all predictive evaluations excluded incomplete rows without imputation and kept all monthly observations of a given centre together:

* **Local Cement Price Estimation (Walk-Forward Ridge Regression):** Evaluated out-of-sample month-by-month against a carry-forward baseline (`last month's price`). Because cement prices stay flat in many individual months and adjust in discrete steps, the carry-forward baseline remains a strong benchmark, while lagged material and fuel changes help capture upward adjustment periods.
* **Area-Type Classification (Grouped Cross-Validation):** Using only shared items with $\ge 80\%$ coverage in both surveys (excluding single-survey items to avoid revealing the target), a standardized logistic regression classifier separated urban and rural centres above the majority-class baseline. Misclassifications occurred primarily in smaller transitional towns and centres appearing in both surveys where local wage and material rates overlap.

### 4.4 Prescriptive Synthesis & Monitoring Indicators (Pr1–Pr5)

Because observational price data cannot prove whether a policy intervention will lower costs, our prescriptive recommendations identify **monitoring priorities and hypotheses** for construction works departments, procurement teams, and labor boards:

1. **Priority Monitoring Items:** Crushed stone (*bajri*) and bricks combine high urban premiums or steep 1-year price growth (+17.2%), making them primary candidates for regional price benchmarking and transport-channel reviews.
2. **Focus Centres:** Survey centres experiencing simultaneous top-decile material price pressure and daily wage pressure require localized rate notifications rather than reliance on national averages.
3. **Tracking Indicators & Illustrative Targets:** Teams should track (a) the monthly urban–rural median percentage gap and (b) a focus-centre price index (`Sep 2025 = 100`) against the **September 2026 baseline**. As an illustrative discussion benchmark (not a forecast), closing 25% of the September 2026 *bajri* gap would require narrowing the PKR 1,520 per-truck differential between urban and rural averages.

---

## 5. Limitations and Interpretation Guardrails

1. **Market Scope:** Findings apply strictly to the 62 PBS-surveyed centres and do not represent every construction market across Pakistan.
2. **Non-Causal Language:** Associations between fuel hikes, material prices, and model features reflect statistical co-movement rather than proven causal effects.
3. **Short Timeframe (13 Months):** Covers September 2025 to September 2026, providing a one-year inflation snapshot rather than multi-year cyclical trends.
4. **Centre-Level Market Averages:** Observations represent local market averages rather than individual contractor quotes or retail shop receipts.
5. **Uneven Missingness & Single-Survey Items:** Missing values (663 entries) are concentrated in specific rural centres, and items collected in only one survey (iron bars, cement blocks, enamel paint, carpenters) cannot be compared across area types.
6. **National Fuel Series:** Petrol and diesel have a single national monthly price, explaining month-to-month inflation timing rather than town-to-town price differences.

---

## 6. Conclusion

The team cleaned, audited, and analyzed a real-world Pakistan Bureau of Statistics construction dataset across descriptive, diagnostic, predictive, and prescriptive dimensions. While construction costs rose across most categories between September 2025 and September 2026—led by diesel (+47.8%), petrol (+41.6%), bricks (+17.2%), and sand (+14.8%)—price differences between urban and rural centres depend heavily on the specific input and local supply proximity. Builders, estimators, and public planners should rely on centre-level price indices and local material benchmarks rather than national averages alone.

---

## 7. Team Contribution Statement

| Team Member | Role | Key Contributions |
| :--- | :--- | :--- |
| **Raja Aaish Abdullah Janjua** | Group Lead | Project coordination, charter alignment, task distribution, progress tracking, and final report oversight. |
| **Hitesh Kumar** | Data Lead | Raw data ingestion, missing-value and outlier quality logs (`qa_*`), province mapping, data dictionary, and cleaned CSV preparation. |
| **Syed Zain Hussain Rizvi** | Analysis Lead | Implementation of the Python analysis notebook (D1–D5, Dg1–Dg5, P1–P5, Pr1–Pr5), statistical verification, and visual charts. |
| **Areeba Sultan** | Story Lead | Research narrative synthesis, prescriptive monitoring framework, limitations audit, final report drafting, and presentation preparation. |

> *All team members reviewed the final report, verified the numbers against the cleaned dataset and output tables, and can explain the methodology and findings.*