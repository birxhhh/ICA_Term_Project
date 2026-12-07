# Urban vs Rural Construction Prices in Pakistan: A Data Analysis

- **Course:** Introduction to Computer Applications
- **Instructor:** Irfan Nabi
- **Data Source:** Pakistan Bureau of Statistics (PBS), Monthly Inflation Report for September 2026 (https://www.pbs.gov.pk/monthly-inflation-report-for-sep-2026/)
- **Data Period:** September 2025 to September 2026 (13 monthly releases)
- **Charter Status:** Draft for group review and instructor confirmation

---

## 1. Team and Project

| Role | Member | Main Responsibilities |
| :--- | :--- | :--- |
| Group Lead | Raja Aaish Abdullah Janjua | Coordinates the group, distributes tasks, maintains this charter, the final report and follows up with members on progress, and oversees final submission. |
| Data Lead | Hitesh Kumar | Loads and inspects the dataset, documents variables in the data dictionary, checks missing values and duplicates, records cleaning decisions in the data quality log, and prepares the cleaned CSV. |
| Analysis Lead | Syed Zain Hussain Rizvi | Conducts statistical analysis, answers the analytical questions, develops tables and charts, builds and tests the predictive models, and verifies the results. |
| Story Lead | Areeba Sultan | Coordinates the research story, writes the final report, develops recommendations, prepares the presentation and poster, and checks sources and limits. |

All members must understand the main results and take part in the final presentation. Roles describe the main responsibility for each task; members may help each other on any task.

---

## 2. Main Research Question

> "Do construction prices in urban and rural areas of Pakistan differ, has the gap changed between September 2025 and September 2026, and can a centre's area type (urban or rural) be predicted from its construction prices?"

The question has three parts, and each part is answered in the analysis:

1. **Difference:** Do urban and rural construction prices and daily wages differ, and by how much? (Descriptive and diagnostic analysis)
2. **Change:** Has the urban–rural gap changed between September 2025 and September 2026? (Diagnostic analysis, comparing the two ends of the period)
3. **Prediction:** Can a centre's area type be predicted from its construction prices? (Predictive analysis, using a classification model)

---

## 3. Project Objectives

1. Load, inspect, and understand the PBS construction-price dataset using Python, `pandas`, and Jupyter Notebook.
2. Identify duplicate records, missing values, and unusual values, and record how each was handled.
3. Prepare a usable, cleaned dataset without changing or estimating values to produce preferred results.
4. Conduct descriptive, diagnostic, predictive, and prescriptive analysis of the dataset.
5. Create prescriptive recommendations that are linked to specific findings.
6. Create clear tables, charts, and visualisations that show the results accurately.
7. Present the findings, methods, data limitations, and recommendations in a final report, a poster, and a short group presentation.

---

## 4. Scope of the Project

### 4.1 Included

- Monthly PBS construction-price observations from September 2025 to September 2026, for 62 centres (35 urban, 27 rural) across 49 named places.
- Construction materials (bricks, cement blocks, bajri, sand, cement, iron bars, enamel paint), daily wages for skilled and unskilled labour (painter, mason, labourer, plumber, carpenter), the electrician's rate per point, and national petrol and diesel prices.
- Comparison of urban and rural prices for the nine items collected in both surveys.
- Examination of price changes between September 2025 and September 2026.
- Descriptive, diagnostic, predictive, and prescriptive analytics.
- A total of 20 analytical questions: five in each analytics category (listed in Section 8).
- Data inspection, cleaning, and documentation using Python.
- Recommendations linked to the findings.

### 4.2 Excluded

- Claims that the dataset represents every construction market or location in Pakistan.
- Treating a statistical relationship as proof of causation.
- Treating an illustrative target as a prediction.
- Inventing, estimating, or filling in missing construction-price observations.
- Presenting model estimates as guaranteed facts about a centre's area type.
- Making recommendations that are presented as proven solutions when the dataset does not establish their effectiveness.
- Identifying any individual person or household. The data contains only centre-level averages.

---

## 5. Data Notes

- **What one row means:** One centre in one month, in either the urban or the rural survey. 62 centres × 13 months = 806 rows.
- **Missing values:** PBS writes `-` where no price was reported. These cells are read as missing and are not filled in. Some items are collected in only one survey: cement blocks, iron bars and enamel paint in urban centres only, and carpenter's wage in rural centres only. These are recorded as "not collected," not as errors.
- **Odd values:** Prices below half or above double the median for the same item, survey, and month are flagged and kept, because they may be real local prices.
- **Fuel prices:** Petrol and diesel have one national price per month, so they cannot show differences between centres.
- **Province:** Added by the group. It is not part of the PBS file.
- **Units:** All prices are in Pakistani Rupees (PKR).

---

## 6. Deliverables

- [ ] Data source and data dictionary (`02_data_source_and_dictionary.md`)
- [ ] Data quality log (`03_data_quality_log.md`)
- [ ] Analysis plan (`04_analysis_plan.md`)
- [ ] Cleaned CSV file (`construction_prices_clean.csv`), since the data was cleaned
- [ ] Final Jupyter Notebook (`data_analysis.ipynb`), containing all code, tables, charts, model checks, and limitations
- [ ] Charts and summary tables produced by the notebook
- [ ] List of key findings
- [ ] Final report (`07_final_report.md`)
- [ ] Poster (PDF or image file)
- [ ] Short group presentation (about 5 minutes), with a list of likely questions and answers
- [ ] Source notes and data limitations
- [ ] Generative AI use log (`05_genai_use_log.md`)
- [ ] Project published to the group's GitHub repository

---

## 7. Analytical Questions

### 7.1 Descriptive (what does the data show?)

1. What are the size, coverage, and missing-value patterns of the dataset, by area type and by centre?
2. What are the mean and median prices and wages for each shared item in urban and rural centres in September 2026?
3. Which items rose the most and which rose the least between September 2025 and September 2026, based on median percentage change?
4. How did national petrol and diesel prices change month by month over the year?
5. How many centres are in each area type and each province, and which items are collected in only one survey?

### 7.2 Diagnostic (where is the gap or link?)

6. How large is the urban–rural gap for each shared item, measured as a mean and a median percentage gap?
7. Has the urban–rural gap changed between September 2025 and September 2026?
8. How much do prices vary between centres within the same area type, and is that variation larger than the urban–rural gap?
9. Do material prices and daily wages move together with fuel prices over the year?
10. Do the urban–rural patterns hold for the 13 centres that appear in both survey types?

### 7.3 Predictive (what can we estimate?)

11. Can a time-aware Ridge model estimate local cement prices better than carrying forward last month's price, and where does it fall short?
12. Which inputs contribute most to the cement price model, and how stable is that result?
13. Can a classification model predict whether a centre is urban or rural from its construction prices?
14. How well does the area-type classifier perform, measured by accuracy, precision, recall, and AUC, and which centres does it get wrong?
15. Which price or wage fields are most useful for the area-type classifier?

### 7.4 Prescriptive (what should be done?)

16. Which items show the largest urban premium, and which groups should monitor them most closely?
17. Where do the largest price rises and wage pressures fall, and which centres should be the focus of attention?
18. What action could reduce cost pressure for the highest-impact items, who would need to act, and where?
19. What indicator should be tracked to check whether an action is working, and what is its current baseline?
20. What illustrative targets could be set for the chosen indicators, and what would need to change to reach them?

Each prescriptive recommendation must answer four questions: **What** action is suggested, **Who** should act, **Where** the focus should be, and **How** the group will know whether it worked. Each must link to a specific result in the analysis.


---

## 8. Limitations

- The data covers 13 months only, so it shows change over one year, not a long-term trend.
- Each value is a centre average, not the price from one shop or one worker.
- 663 price cells are missing, and they are not spread evenly across centres. Averages for these items rest on fewer centres.
- Some items can be compared only within one area type, because they are collected in only one survey.
- 160 flagged sand and bajri prices are kept. The data cannot show whether they are real local prices or recording errors.
- Fuel prices are national, so they cannot explain differences between centres.
- Province was added by the group, not by PBS.
- Model results are estimates based on a small number of months and should not be read as predictions.
