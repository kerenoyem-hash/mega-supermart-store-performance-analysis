# Store Performance 2024 vs 2025: Mega Supermart (Group 1)

Python, DuckDB and Power BI analysis of two retail stores, ST03 Red Deer and ST04 Vancouver. It combines two years of sales and hourly footfall data, measures how net sales, footfall and purchase conversion changed, and tests whether busier days tend to generate higher sales.

## Business questions

1. **How did net sales, footfall and purchase conversion change from 2024 to 2025** in each store and for the group?
2. **Within each store and year, is higher daily footfall associated with higher daily net sales?**

## Key findings

| Measure | ST03 Red Deer | ST04 Vancouver | Group |
|---|---|---|---|
| Net sales change | +10.0% | +11.4% | +11.1% (CAD 66.7m to 74.1m) |
| Footfall change (100% coverage) | +6.1% | +7.1% | +6.9% |
| Purchase conversion | 32.2% to 32.6% (+0.35 pp) | 37.7% to 38.2% (+0.43 pp) | 36.2% to 36.6% (+0.42 pp) |

- Sales, footfall and conversion moved in the same direction in both stores. The analysis describes what changed, not why.
- Every store-month grew year on year. ST03 in January grew slowest (mean daily net sales +4.5%).
- Busier days tend to have higher net sales in every store and year: Pearson 0.854 and 0.922 (ST03, 2024 and 2025) and 0.952 and 0.967 (ST04). This is association, not cause.
- 9 unusual days were checked: all were weekend days and 6 were in December. Removing them changes the correlations by about 0.01 at most.

## Data

The raw data was supplied by the programme and is **not included** in this repository. The notebook expects seven CSV files in a `data/` folder:

`Stores.csv`, `SalesTransactions2024.csv`, `SalesTransactions2025.csv`, `SalesLineItems2024.csv`, `SalesLineItems2025.csv`, `StoreFootfall2024.csv`, `StoreFootfall2025.csv`

An optional `Dataset_Record_Counts.csv` placed beside the notebook is used to reconcile row counts.

## Method

1. **Preserve the originals.** Raw files are only read. SHA-256 fingerprints are taken before and after and must match.
2. **Check the data.** Row counts, missing values, date ranges, opening hours, key uniqueness, unmatched references, sign rules and footfall coverage. Every check is written to `Data_Quality_Log.csv`.
3. **Combine the years.** 2024 and 2025 are appended with `source_year` and `source_file`.
4. **Summarise before joining.** Net sales and purchases are summarised per store-hour, visitors are summarised separately per store-hour, and only then are the summaries joined. This avoids repeating visitor counts.
5. **Check the results.** Control totals and before and after record counts are compared at every stage.
6. **Answer the two questions**, then validate everything with a PASS/FAIL table.

### Definitions

| Measure | Definition |
|---|---|
| Net sales (CAD) | Sum of `Quantity x UnitPriceCAD - DiscountAmountCAD`. Signed returns and discounts are kept. Nominal CAD excluding sales tax. |
| Purchases | Distinct `TransactionID` where the type is `Sale`. Returns are excluded. |
| Footfall | Sum of known hourly visitor counts, reported with coverage. |
| Purchase conversion | `100 x matched purchases / matched visitors` over exactly the same store-hours. Group conversion uses summed counts, not an average of store rates. |
| Change | Sales and footfall: `100 x (2025 / 2024 - 1)`. Conversion: percentage points. |
| Complete day | A store-day with all 12 opening-hour visitor counts. |

Missing visitor counts are never converted to zero. They are excluded from footfall, matched conversion and complete days, and coverage is reported.

### Question 2 method

One observation is one store on one date. Each store and year is analysed separately. Pearson is used when the pattern is close to a straight line and unusual days (more than 3 standard deviations from the mean) barely change it. Spearman is used otherwise.


## How to run

1. Clone the repository and place the seven CSV files in `data/`.
2. Install the requirements:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `Group1_Task3_Analysis.ipynb` in Jupyter and choose **Kernel > Restart and Run All**.
4. Results are written to `outputs/`. The final validation section must show no `FAIL`.

To change locations, edit `DATA_DIR` and `OUT_DIR` in the setup cell.

## Dashboard

The Power BI dashboard reads only the exported `pbi_*.csv` files and `Question2_Results.csv`, so every dashboard number matches an analysis table. It shows the monthly sales trend, store performance changes, matched conversion by store, and a footfall versus daily sales scatter plot (select one store and one year), with units and coverage notes. A PDF export is in `dashboard/` for viewing without Power BI Desktop.

## Data quality and validation

- Loaded row counts match the reference counts exactly.
- Net sales (CAD 140,893,696.52 across both years and stores) and purchases (495,755) are identical after every join.
- 47 validation checks passed, 1 is informational and 0 failed. The Data Quality Log records 59 checks, all passing, and no rows were excluded.

## Limitations

- Correlation shows association, not cause. Weekends, seasons, promotions, prices and product mix can raise both footfall and sales.
- Only two stores, which differ greatly in size (27,487 and 64,062 sq ft), so differences between them are context, not a ranking.
- Daily totals do not control for other factors. Figures are nominal CAD excluding sales tax, and 2024 has 366 days (per-day figures are shown beside totals).

## Tools

Python 3.13, DuckDB 2.0, pandas 3.0, NumPy 2.4, Matplotlib 3.10, Jupyter and Microsoft Power BI Desktop.

## Author and acknowledgements

Completed by **Keren Oyem** as an individual submission for Group 1. An AI assistant (Claude) was used to plan the work and to help draft code, slides and notes; all code was run and the outputs checked by the author. The dataset and task brief were provided by the programme.
