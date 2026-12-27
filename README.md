# Olist E-Commerce Analysis in Excel

Interactive Excel dashboards on the Brazilian Olist e-commerce dataset, built with a Power Pivot data model, DAX measures, PivotCharts and slicers.

**Author:** Md Minhaz Uddin

## Business questions

1. Are sales growing, and what drives them?
2. Where are deliveries slow or late, and how does that relate to ratings?
3. How do customers pay, and which sellers need attention?

## Dashboards

### 1. Sales Performance
![Sales Performance dashboard](images/sales_performance.png)

Customers, revenue, orders and paid orders; monthly revenue and order trend; month-over-month growth; revenue by state; top 10 product categories; order status.

### 2. Delivery and Customer Satisfaction
![Delivery and Customer Satisfaction dashboard](images/delivery_satisfaction.png)

On-time rate, average delivery days, average review score and cancellation rate; on-time trend; 10 slowest states; review distribution; rating of on-time vs. late orders.

### 3. Sellers and Payments
![Sellers and Payments dashboard](images/sellers_payments.png)

Active sellers, late carrier handover rate, payment total and average installments; payment share; installment counts; top 10 sellers by revenue.

The workbook also has an **Info Dashboard** that profiles each raw table: row counts, unique IDs, duplicates and missing matches.

## Data

Source: [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (CC BY-NC-SA 4.0).

This project uses a subset of the orders: **45,430 orders from September 2016 to December 2017**.

| Table | Content |
|---|---|
| Raw_Orders | Order status and timestamps |
| Raw_Items | Products, sellers, price and freight |
| Raw_Payments | Payment type, installments and value |
| Raw_Reviews | Review scores and comments |
| Customers, Products, Sellers | Descriptive details |
| Category translation | Portuguese to English category names |

## Process

1. **Data checks:** counted unique, duplicate and missing IDs. 539 orders have no matching item rows.
2. **Data model:** linked the tables and a Calendar table with 8 relationships, with orders at the centre.
3. **Calculated columns:** order date, year-month, delivery status, delivery days and late carrier flag.
4. **DAX measures:** revenue, orders, average order value, unique customers, month-over-month growth, on-time rate, cancellation rate and seller rating.
5. **Dashboards:** PivotTables, PivotCharts, KPI cards and slicers.

Example measure:

```dax
On-Time % :=
DIVIDE(
    CALCULATE([Orders], Raw_Orders[order_status] = "delivered",
        Raw_Orders[Delivery_Status] = "On Time"),
    CALCULATE([Orders], Raw_Orders[order_status] = "delivered",
        Raw_Orders[Delivery_Status] <> BLANK())
)
```

## Key results

| Measure | Value |
|---|---|
| Revenue (price + freight, all statuses) | R$ 7.20M |
| Orders | 45,430 |
| Unique customers | 44,034 |
| Average order value | R$ 160.39 |
| On-time delivery | 94.4% |
| Average delivery time | 13.0 days |
| Average review score | 4.08 / 5 |
| Cancellation rate | 0.64% |
| Active sellers | 1,811 |

## Findings

**Sales**
- Revenue peaked in November 2017 at R$ 1.18M, up 53.3% on October, then fell 26.8% in December.
- São Paulo (35.1%), Rio de Janeiro (14.7%) and Minas Gerais (11.8%) bring in 61.6% of revenue.
- The top 10 product categories account for 62.8% of revenue, led by bed, bath and table (R$ 591K).

**Delivery and satisfaction**
- Late orders average a 2.32 review score, compared with 4.28 for on-time orders.
- The on-time rate dropped to 87.6% for November 2017 orders, the busiest month.
- Delivery takes about 31 days on average in RR and 9 days in SP.
- 57.3% of reviews give 5 stars, while 11.3% give 1 star.

**Payments and sellers**
- Credit cards make up 77.8% of payment value and boleto 19.2%.
- 51.1% of payment records use more than one installment.
- The top 10 sellers earn 17.1% of revenue.
- One of those top 10 sellers handed 24.9% of its items to the carrier late, against about 10% overall.

## Recommendations

- Plan carrier and seller capacity before peak months such as November.
- Warn customers early when an order is likely to miss its estimated date.
- Review delivery estimates and logistics options for remote states.
- Follow up with high-revenue sellers that have a high late handover rate.

## Limitations

- The data covers a subset of orders, and 2016 has very few, so year-over-year comparison is not meaningful.
- Late delivery and low ratings are associated, but this analysis does not prove cause.

## How to use

1. Download the workbook and open it in Microsoft Excel for Windows with Power Pivot enabled.
2. Open a dashboard sheet and use the slicers to filter.

## Skills shown

Excel, Power Pivot, data modelling, DAX, PivotTables and PivotCharts, dashboard design, business analysis.
