# Franks restaurant analytics in Power BI

This eight-page Power BI report follows a year of restaurant operations across Manchester and Glasgow. It starts with sales and order value, then looks at the pricing test, acquisition costs, customer retention, kitchen workload, and the quality of the source records.

The workbook contains **61,281 synthetic orders** from January through December 2025. This is a portfolio reconstruction using sample data. The results describe the sample.

[Power BI report (.pbix)](Franks%20Power%20BI%20Portfolio.pbix) · [Source workbook (.xlsx)](powerbi-sample-data.xlsx)

## Report walkthrough

| Page | What it answers | What the sample shows |
| --- | --- | --- |
| **Sales overview** | Where is revenue growing? | Total sales were **£1,079,891**. Manchester went from **£45,787** in January to **£55,528** in December, a **21.3%** increase between those months. The monthly matrix uses each preceding month as its comparison. |
| **Average order value** | How much does a customer spend per order? | Overall AOV was **£17.62**. Manchester averaged **£18.41**. Deliveroo had the highest channel AOV at **£18.63**, compared with **£15.85** for in-store POS. |
| **Pricing A/B test** | Did the test group spend more per order? | AOV was **£17.52** across **1,778 control orders** and **£18.98** across **1,730 test orders**. The relative lift was **8.4%**, calculated before rounding the two averages. This is a descriptive comparison of the observed groups. |
| **Customer acquisition cost** | How much did each channel spend per new customer? | **£89,040** in marketing spend divided by **12,947** new customers gave a blended CAC of **£6.88**. In-store POS had the lowest CAC at **£3.23**. |
| **Customer lifetime value** | How does observed customer revenue compare with acquisition cost? | Revenue per active customer was **£56.71**, with **3.2 orders per active customer**. The report's revenue-based CLV-to-CAC ratio was **8.2×**. |
| **Retention** | How many customers ordered again, and how did that vary by cohort? | Of **19,042** active customers, **59.8%** placed at least two orders in the selected period. The cohort matrix follows customers by their first-order month and the number of months since that order. |
| **Fulfillment and capacity** | When is order volume highest, and how long do orders take? | The sample averaged **167.9 orders per day** and **15.1 minutes** per order. **20:00** was the busiest hour. Manchester's average fulfillment time decreased from **17.5 minutes** in January to **13.0 minutes** in December. |
| **Data quality** | Are records arriving and loading consistently across sources? | The sources sent **61,603 records**. The load rate was **97.3%**, the duplicate rate was **1.6%**, and the workbook recorded **9 load failures**. The page compares Deliveroo, Uber Eats, and in-store POS week by week. |

## How the model works

Power Query imports five sheets from the Excel workbook, promotes the headers, and assigns explicit data types. The DAX calendar covers every day of 2025 and supplies the month and weekday fields used in the report.

| Table | Grain | Rows |
| --- | --- | ---: |
| `Orders` | One row per order | 61,281 |
| `Customers` | One row per customer, with their first-order date | 19,947 |
| `MarketingSpend` | One row per month and channel | 36 |
| `DataQuality` | One row per reporting week and source | 153 |
| `Channels` | One row per order channel | 3 |
| `Date` | One row per calendar day | 365 |

The three fact tables record different things at different levels of detail. Seven one-to-many relationships let the date, channel, and customer dimensions filter the relevant facts without joining monthly marketing spend or weekly quality counts onto individual orders.

```mermaid
flowchart LR
    D[Date] -->|Order date| O[Orders]
    D -->|Month start| M[Marketing spend]
    D -->|Week start| Q[Data quality]
    H[Channels] --> O
    H --> M
    H -->|Source| Q
    C[Customers] -->|Customer ID| O
```

This is why the CAC page has a month slicer and no branch slicer. Orders have a branch, while the workbook records marketing spend at channel and month level. Filtering orders to one branch while leaving all marketing spend in the numerator would produce a misleading CAC.

## Metric definitions and trade-offs

**AOV.** The model divides total revenue by total orders in the current filter context. That keeps the overall figure weighted by order volume when branches or channels have different numbers of orders.

```dax
Sales = SUM ( Orders[OrderValue] )
Total Orders = COUNTROWS ( Orders )
AOV = DIVIDE ( [Sales], [Total Orders] )
AOV Lift % = DIVIDE ( [Test AOV] - [Control AOV], [Control AOV] )
```

**New customers and CAC.** An order is tagged as new when its date matches the customer's first-order date. The measure counts distinct customer IDs on those orders, so several orders by the same customer on that day still count as one customer within the current filters. Channel figures can overlap if a customer uses more than one channel on their first day.

**CLV.** The CLV card divides 2025 revenue by active customers. It describes revenue observed during the reporting window. The model has no margin, customer lifespan, or forecast inputs, and later acquisition cohorts have fewer months in which to generate revenue.

**Retention.** The repeat rate counts customers with at least two orders during the selected period. The returning-customer card counts active customers whose first order falls outside that period. The cohort matrix uses a different denominator. Each row starts at 100% in month zero and divides subsequent monthly activity by that cohort's month-zero count. Later months stay blank where the 2025 window provides no observations.

**Capacity and data quality.** Orders per day measures observed throughput on dates with orders. The quality page divides loaded and duplicate records by records received and shows load failures separately. Records received are source-system counts with a different grain from the Orders table.

## Open and refresh

1. Download `Franks Power BI Portfolio.pbix` and open it in Power BI Desktop on Windows. The imported data is saved in the file, so the report is ready to explore.
2. To refresh it, download `powerbi-sample-data.xlsx`. In Desktop, go to **File → Options and settings → Data source settings** and select the Excel source under **Data sources in current file**.
3. Choose **Change Source**, browse to the downloaded workbook, then select **Refresh** on the Home ribbon. Keep the workbook's sheet and column names for the existing queries.

With slicers cleared, the headline checks are **61,281 orders**, **£1,079,891 sales**, **£17.62 AOV**, and **19,042 active customers**. On Sales Overview, select Manchester to check that AOV changes to **£18.41** and only the Manchester line remains. On Retention, month zero should read **100%** for every 2025 cohort.
