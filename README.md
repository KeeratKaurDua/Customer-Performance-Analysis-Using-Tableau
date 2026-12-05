# Customer Performance Analysis: An Interactive Tableau Dashboard

An interactive Tableau dashboard that analyses customer sales and profit on the **Sample – Superstore** dataset (orders from January 2014 to December 2017). It shows who the biggest customers are, whether they are actually profitable, and how sales and profit vary by time, segment and state.

> **Main finding:** judge customers by profit, not just sales. The highest-selling customer made a net loss.

![Dashboard overview](images/dashboard_overview.png)

**Live dashboard:** [View on Tableau Public](ADD-YOUR-LINK-HERE)

---

## Table of Contents

- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Dashboard Features](#dashboard-features)
- [Key Findings](#key-findings)
- [Tools Used](#tools-used)
- [Repository Structure](#repository-structure)
- [How to Use](#how-to-use)
- [Limitations](#limitations)
- [Future Scope](#future-scope)
- [Authors](#authors)

---

## Project Overview

Customers are the main source of revenue for a retail business, but not every customer contributes equally to profit. A customer who buys heavily can still be unprofitable if their orders carry high discounts or low margins.

This project turns a large transactional dataset into a single interactive dashboard that moves from the overall picture (KPIs) to the details (customers, time, segments, geography and profitability).

**Objectives**

- Summarise overall business performance with five KPIs
- Identify top customers by sales and check whether high sales mean high profit
- Show how sales changed month by month from 2014 to 2017
- Compare sales across customer segments and US states
- Show how profit is distributed across customers and highlight loss-making ones
- Let users explore the data with interactive filters

---

## Dataset

| Item | Details |
|---|---|
| Name | Sample – Superstore (CSV) |
| Records | 9,994 order lines |
| Columns | 21 |
| Date range | 3 Jan 2014 to 30 Dec 2017 |
| Unique orders | 5,009 |
| Unique customers | 793 |
| Segments | Consumer, Corporate, Home Office |
| Regions | Central, East, South, West |
| Distinct states | 49 |
| Missing values / duplicates | None found |

---

## Dashboard Features

**5 KPIs:** Sales ($2.30M), Profit ($286.40K), Customers (793), Orders (5,009), Profit Margin (12.47%)

**6 visualizations**

1. Top 10 Customers by Sales (horizontal bar chart)
2. Sales Trend by month (line chart)
3. Sales by Customer Segment (pie chart)
4. Discount vs Profit (scatter plot)
5. Sales by State (filled map)
6. Sales vs Profit by customer (scatter plot)

**4 filters:** Order Date, Region, State, Segment

---

## Key Findings

- **High sales do not guarantee profit.** The highest-selling customer (about $25,043 in sales) made a net loss of about $1,981.
- **About 1 in 5 customers loses money.** 155 of 793 customers were loss-making, with combined losses of about $71K. The remaining 638 were profitable.
- **Sales and profit are only moderately related.** The correlation between customer sales and profit is about 0.51.
- **Sales grew strongly in 2016 and 2017.** Yearly sales were $484,247 (2014), $470,533 (2015), $609,206 (2016) and $733,215 (2017). September, November and December together account for about 43% of all sales.
- **Consumer is the biggest segment, but not the most profitable per dollar.** It contributes about 50.6% of sales, while Home Office (14.0%) and Corporate (13.0%) earn higher margins than Consumer (11.6%).
- **Sales are concentrated.** The top five states account for about 52% of sales. Texas ($170,188 in sales) has a net loss of about $25,729, and Ohio and Pennsylvania are also unprofitable.
- **Deep discounts hurt.** In the discount vs profit view, discounts of 40% and above almost always lose money. Many marks overlap at the same discount value, so treat this as a pattern, not proof of cause.

| Segment | Sales ($) | Profit ($) | Margin |
|---|---|---|---|
| Consumer | 1,161,401 | 134,119 | 11.6% |
| Corporate | 706,146 | 91,979 | 13.0% |
| Home Office | 429,653 | 60,299 | 14.0% |

---

## Tools Used

- **Tableau** for connecting the data, building worksheets and designing the dashboard
- **Sample – Superstore CSV** as the data source
- **Microsoft Word** for the project documentation

---

## Repository Structure

```
.
├── README.md
├── data/
│   └── Sample - Superstore.csv
├── tableau/
│   └── Customer_Performance_Analysis.twbx
├── images/
│   ├── dashboard_overview.png
│   ├── top_10_customers.png
│   ├── sales_vs_profit.png
│   └── discount_vs_profit.png
└── docs/
    └── Customer_Performance_Analysis_Tableau_Project.pdf
```

Adjust the file names to match what you upload.

---

## How to Use

1. Open the live dashboard on [Tableau Public](ADD-YOUR-LINK-HERE), or download the `.twbx` workbook from the `tableau/` folder and open it in Tableau Desktop or Tableau Public.
2. Read the dashboard from top to bottom: KPIs first, then the charts.
3. Use the filters on the right to explore a period, region, state or customer segment.
4. See `docs/` for the full project report, including the interpretation of each chart.

---

## Limitations

- The data covers only 2014 to 2017 and is a sample dataset, so findings illustrate analytical technique and should not be generalised to a real business.
- The dashboard covers customers, sales and profit only. It does not break profit down by product category or shipping, so the reasons behind losses are not fully explained.
- The Discount vs Profit scatter plot does not show how many records sit at each discount level.

---

## Future Scope

- Add product category and sub-category analysis to explain which products drive profit and loss
- Analyse the effect of discount on profit in more depth
- Segment customers using RFM (recency, frequency, monetary value) for targeted marketing
- Add sales forecasting using the 2014 to 2017 trend
- Add a top-N parameter, tooltips and dashboard actions so selecting a customer or state updates all charts
- Extend the dashboard to shipping performance

---

## Authors

- **Keerat Kaur Dua**
- **Sarvesh Jadhav**

MSc Data Science (First Year), Nilkamal School of Mathematics, Applied Statistics and Analytics, NMIMS. Subject: Story Telling with Data.

---

## Acknowledgements

The Sample – Superstore dataset is a sample dataset provided with Tableau and used here for learning purposes.
