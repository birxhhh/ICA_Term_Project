# Presentation Plan (5 minutes)

## Slide 1 — Question and scope
**Headline:** Do urban and rural construction prices in Pakistan differ, and has the gap changed?  
Say that the data is PBS centre-average prices for 62 centres, September 2025 to September 2026, and does not cover every market in Pakistan.

## Slide 2 — Dataset and quality checks
Show the data: 806 rows (62 centres x 13 months), 35 urban and 27 rural centres. Report 663 missing prices (not filled in), no duplicates, and 160 odd sand and bajri prices flagged and kept. Explain that four items are collected in one survey only, so they cannot be compared across urban and rural.

## Slide 3 — Descriptive: what rose
Show the chart of median price change by item. State the exact values: diesel +47.8%, petrol +41.6%, bricks +17.2%, cement +10.4%, unskilled labour +10.4%, and plumber, electrician and carpenter 0%. Label the chart with the period and the median-centre method.

## Slide 4 — Diagnostic: the urban-rural gap
Show the gap chart for September 2026. Explain that bajri (+16.0%) and unskilled labour (+5.8%) have the largest urban premium, that the gap did not clearly change since September 2025, and that differences between centres are larger than the urban-rural gap. Say that the link between bajri and fuel is a link, not proof of cause.

## Slide 5 — Predictive and prescriptive
Show the model results: accuracy 58% against a 63% baseline, precision (urban) 73%, recall (urban) 53%, AUC 0.56. Explain that prices alone cannot reliably tell urban from rural. Then give the action (What, Who, Where, How will we know): a bajri price benchmark, price monitors and works departments, Peshawar and Faisalabad, and the bajri gap (11.1%) and focus-centre rises as indicators. Call the targets (gap 8.3%, rise 13.7%) illustrative, not forecasts.

## Slide 6 — Limits and learning
Emphasize: 13 months only, 62 centres, centre averages, many missing prices, one national fuel price, province added by the group, no causal claims, and the model did not beat the baseline. Close with what the team learned about loading, checking, cleaning, comparing, modelling and presenting data.

## Likely questions
**Q: Did urban prices rise more than rural prices?**  
A: No clear difference. The gap did not change clearly for any of the 9 shared items.

**Q: Does fuel cause material prices to rise?**  
A: We cannot say. Bajri, cement and bricks moved in the same direction as fuel, but that is a link, not proof of cause.

**Q: Why did you not fill in the missing prices?**  
A: Filling them in would mean inventing prices. Averages for those items rest on fewer centres, and we say so.

**Q: Why is the model not useful?**  
A: Urban and rural prices overlap too much, and variation between centres is larger than the urban-rural gap. The model scored below the "always urban" baseline.

**Q: Is the target a prediction?**  
A: No. It is an illustrative target. The data does not show which action would reach it.
