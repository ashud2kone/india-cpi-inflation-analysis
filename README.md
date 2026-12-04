# India CPI Inflation Analysis (2013 to May 2023)

![Excel](https://img.shields.io/badge/Excel-Dashboard-217346?logo=microsoftexcel&logoColor=white)
![Data](https://img.shields.io/badge/Data-MoSPI%20CPI%20(base%202012%3D100)-1F3864)

An Excel analysis of India's Consumer Price Index from January 2013 to May 2023, built as a briefing for the National Statistical Office. It answers five questions: what makes up the CPI basket, when inflation peaked and why, how food prices moved in the last 12 months, what the first COVID-19 lockdown did to prices, and how closely inflation follows imported crude oil.

**Data:** official All-India CPI from MoSPI / NSO for Rural, Urban and Rural+Urban sectors, 27 categories, 125 months. Crude oil prices are the monthly Indian Basket from PPAC.

![CPI dashboard](images/cpi_dashboard.png)

---

## Questions and answers

| # | Question | Answer |
|---|---|---|
| Q1 | Which broad category contributes most to the CPI basket (May 2023)? | **Food & Beverages, 51.7%** of the equal-weighted basket, followed by Clothing & Footwear (8.9%) and Recreation & Personal Care (8.7%) |
| Q2 | Which year since 2017 had the highest inflation, and why? | **2019 at 7.35%** on a December to December basis (onion and vegetable shock). On an annual-average basis **2022 is highest at 6.62%** (Russia-Ukraine war commodity shock) |
| Q3 | How did food inflation move in the 12 months to May 2023? | The food bucket rose only **3.0%**. Highest month Jun-22 (+1.04%), lowest Feb-23 (-0.66%). **Spices** added the most (+33.1 index points) while oils & fats fell 32.4 points |
| Q4 | What was the impact of the first COVID-19 lockdown (Mar 2020)? | Average headline inflation rose from **4.5% to 5.8%** and food from **5.5% to 7.2%** in the 12 months after. Transport & communication jumped 6.2 pp as fuel taxes were raised |
| Q5 | Which category moves most with imported crude oil (Jan 2021 to May 2023)? | **Meat & fish (r = 0.40)** and **oils & fats (r = 0.38)** on month-on-month changes. Fuel & light responds with a one-month lag (r = 0.45) |

## Key findings

1. **Inflation in India is mostly a food-supply story.** Weather shocks to perishables (onions in 2019, eggs and vegetables in 2022) drove the spikes, so monsoon and supply-chain monitoring matter as much as interest rates.
2. **Two ways to measure the peak give two different years.** December 2019 was the sharpest year-end spike (7.35%), but 2022 had the most sustained inflation, staying above RBI's 6% upper band for most of the year and peaking at 7.79% in April 2022.
3. **Imported inflation enters through edible oils and, with a lag, fuel.** Crude more than doubled from $54.8 (Jan-21) to $116.0 (Jun-22), but administered petrol and diesel prices absorbed much of the shock.
4. **Shocks are getting shorter.** Each peak (2019, 2020, 2022) reversed within about 12 months. By May 2023 headline inflation was back at 4.3%, inside RBI's 2 to 6% band.

---

## Data preparation

| Step | What I did |
|---|---|
| Coverage | 372 source rows (124 months x 3 sectors) for 27 categories. The file is labelled "up to April 2023" but includes May 2023, so May 2023 is used as the latest month |
| Text fixes | Corrected the month typo `Marcrh`, removed a trailing space in `November`, treated `-` and `NA` as missing |
| Missing months | **Apr-2019** is missing for all sectors: imputed as the average of Mar-19 and May-19. **Apr and May 2020** were not compiled during the lockdown: filled by linear interpolation between Mar-20 and Jun-20. Every imputed cell is a visible formula shaded yellow |
| Left blank on purpose | Rural Housing, because MoSPI compiles the housing index for urban areas only |
| Double counting | Food and beverages, Clothing and footwear, Miscellaneous and General index are aggregates of other rows, so they are excluded when building the broad buckets |
| Flagged, not changed | Jul-20 is identical to Jun-20 and Mar-23 is almost identical to Feb-23 in the source, which look like carried-forward values |
| Validation | The Dec-2019 YoY calculated from this data (7.35%) matches MoSPI's officially published Dec-2019 CPI inflation |

Two crude oil values (Mar-21 and Sep-21) are estimates and are flagged on the `Q5_Crude` sheet.

---

## Workbook structure

File: [`excel/India_CPI_Inflation_Dashboard.xlsx`](excel/India_CPI_Inflation_Dashboard.xlsx)

| Sheet | Contents |
|---|---|
| Dashboard | Six KPI cards and eight charts, one panel per question, with a one-line takeaway under each title |
| Q1_Contribution | 22 sub-categories mapped into 10 broad buckets, share of the basket, average index since 2012 |
| Q2_YoY | Year-on-year inflation from 2017 using two methods, with a drop-down (cell C4) that switches the dashboard chart between them |
| Q3_Food | Equal-weighted food bucket, month-on-month change from Jun-22 to May-23, index-point change by food item |
| Q4_COVID | Average YoY inflation in the 12 months before and after March 2020, by category |
| Q5_Crude | Monthly crude prices with sources, MoM changes, correlations (same month, one-month lag, index levels) |
| Data_Clean | Cleaned data with a proper date column and imputed cells highlighted |
| Raw_Data | The original MoSPI data as received (also in [`data/cpi_all_india_raw.csv`](data/cpi_all_india_raw.csv)) |

**Excel techniques used:** `SUMIFS` with `INDEX/MATCH` to pull any category by name, `AVERAGEIFS` with `EDATE` for rolling 12-month windows, `CORREL` (including a lagged version), data validation to switch between methods, dynamic chart titles built with `TEXT`, conditional formatting to mark imputed values, and cell notes to explain data gaps.

---

## Limitations and next steps

- The case uses **equal weights** across sub-categories. Official CPI weights give food about 46%, so food is still the largest contributor, but the next step is to re-run Q1 to Q3 with official weights.
- Correlations in Q5 use 28 monthly observations, so they are suggestive, not proof of cause and effect. Crude priced in rupees and the exchange rate would make this stronger.
- The data ends in May 2023, so the vegetable price spike in the second half of 2023 is not covered.
- Splitting headline inflation into core, food and fuel would show how broad each shock was.

## References

Context for the explanations in the dashboard comes from:
- MoSPI / NSO, Consumer Price Index releases (Dec-2019 CPI 7.35%)
- Business Standard, 14 Jan 2020 and Hindustan Times, 15 Jan 2020 (2019 onion price shock)
- Economic Survey 2022-23, Chapter 5, and RBI Bulletin, Dec 2022 (2022 inflation drivers)
- RBI Bulletin, Aug 2021, and Economic Survey 2020-21 (lockdown price effects)
- PPAC, Snapshot of India's Oil & Gas data, 2021 to 2023 (Indian Basket crude prices)

---

## Author

**Ashutosh Dubey**, Data Analyst
Hyderabad, India | [LinkedIn](https://www.linkedin.com/in/ashutosh-dubey18m2/) | [GitHub](https://github.com/ashud2kone)
