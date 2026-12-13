# Real Estate Marketing Insights: Excel Dashboard

An interactive Excel dashboard that analyzes property sales to help a **marketing team decide where, and to whom, to focus its budget**.

![Dashboard](dashboard.png)

> **Data note:** this project uses a practice dataset based on the *365 Data Science* real estate example. The first rows match the course data; the remaining rows are simulated for practice. All numbers are for learning purposes only.

---

## Business questions

1. **Who** buys our properties? (individuals vs firms, gender, age)
2. **Where** do our buyers come from? (country and US state)
3. **How** do buyers find us? (website, agency or client referral)
4. **What** drives the price of a property? (buyer age vs property size)
5. **When** did sales happen? (2004–2007 trend)

## Dashboard at a glance

| KPI | Value |
|---|---|
| Properties sold | 187 |
| Total revenue | $54.3M |
| Average price | $291K |
| Average price per sq ft | $295 |
| Website's share of revenue | 53% |

The dashboard has **five KPI tiles**, **five charts** and **four slicers** (Year, Type of property, Purpose, Lead source). Clicking a slicer updates every chart and KPI at once.

## Key insights

1. **California dominates:** it generates **65% of US revenue** from 62% of US sales, so California buyers pay slightly more per property.
2. **The website is the main channel:** it drives **53% of revenue**, more than agencies and referrals combined. **Referred clients buy the most expensive properties** (about $311K on average).
3. **Buyers skew older:** **78%** of individual buyers are 36 or older (mean age 51, standard deviation 16 years).
4. **Size, not buyer profile, drives price:** property size explains **~94%** of price variation (r = 0.97), while buyer age has no meaningful relationship with price (r = 0.05).
5. **Apartments are the core product:** **81%** of properties sold are apartments.

## Recommendations

- **Location:** focus most of the marketing budget on California, with smaller campaigns in Virginia, Nevada and Wyoming, which together reach 81% of US customers.
- **Channel:** keep investing in the website, and test a **client referral programme**, since referrals bring the highest-value buyers.
- **Audience:** target messaging at buyers aged 36+ (stability, investment, upsizing). Run a small test campaign before writing off younger buyers.
- **Pricing:** price mainly by size (price per square foot), not by buyer profile.
- **Data:** start recording **marketing spend per channel** and **all buyers involved** in each purchase. Without spend data we can't measure which channel is most *profitable*, only which brings in the most revenue.

## Workbook structure

| Sheet | What it contains |
|---|---|
| **Dashboard** | Interactive dashboard (KPI tiles, charts, slicers) |
| 365RE | Original data layout |
| Gender | Frequency distribution and pie chart |
| Location | Frequency distribution and Pareto chart by state |
| Age | Age intervals, histograms, mean, median, mode, variance, standard deviation |
| Age and price, size | Covariance, correlation, scatter plots with trend lines |
| Data Insights | Written insights and recommendations |
| Data | Clean Excel Table (`tblRE`) that feeds the PivotTables |
| Pivots *(hidden)* | PivotTables behind the dashboard |

## Skills demonstrated

- **Data preparation:** restructuring data into a clean Excel Table, calculated columns (price per sq ft), structured references
- **Formulas:** COUNTIF/COUNTIFS, SUMIFS, dynamic arrays (UNIQUE, FILTER, SORTBY, LET), absolute vs relative references, IFERROR
- **Statistics:** frequency distributions, Pareto analysis, histograms, mean/median/mode, variance and standard deviation, covariance, correlation, R²
- **Dashboarding:** PivotTables, PivotCharts, GETPIVOTDATA, custom number formats, slicers with report connections, layout and visual design

## How to use

1. Download `Real-Estate-Marketing-Insights.xlsx` and open it in Excel (Microsoft 365 recommended).
2. Go to the **Dashboard** sheet.
3. Click slicer buttons to filter. Hold ⌘ (Mac) or Ctrl (Windows) to select several. Use the funnel icon to clear a filter.
