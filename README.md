# Amazon India Sales Dashboard

An interactive, management-ready Excel dashboard built for a non-technical manager. It turns 10,000 Amazon India orders (Jan 2024 – Aug 2026) into simple KPIs and charts.

## Business objective

Give a manager a one-page view of sales, profit, products, order status, payments, fulfilment and geography, so business performance is clear without technical knowledge.

## What the dashboard shows

| Section                                | Contents                                                                                                                   |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **1. Overall Sales & Profit**          | Total Sales, Total Profit, Total Orders, Units Sold, Average Order Value, Profit Margin %, monthly sales & profit trend    |
| **2. Category & Product**              | Category-wise sales, profit and units sold; Top 10 products by sales; auto-generated Key Insights                          |
| **3. Order Status & Revenue Loss**     | Delivered / Shipped / Returned / Cancelled orders, Return Rate %, Cancellation Rate %, returns & cancellations by category |
| **4. Payment, Fulfilment & Geography** | Sales and profit by payment method, by fulfilment method and by state; state-wise orders                                   |

**Filters:** Year and Category dropdowns at the top right update every KPI and chart. The monthly trend follows the Category filter only.

## Files

| File | Description |
| `Amazon_India_Dashboard.xlsx` | Final dashboard (Dashboard, Calculations and Data sheets/Raw data) |

## How it works

- **Data** sheet: the raw orders plus two helper columns (Year, Month_Key).
- **Calc** sheet: all calculations (`SUMIFS` / `COUNTIFS`) that respond to the dropdowns.
- **Dashboard** sheet: KPI cards, native Excel charts and insight text linked to the Calc sheet.
- **Insights** panel: It updates with the dropdowns, and the profit-margin line there also reports the gross margin.

## Key definitions

- **Total Sales** = gross value of all orders, including returned and cancelled ones.
- **Profit** is recorded only on delivered and shipped orders (0 on returned/cancelled in the source data).
- **Profit Margin** = Profit ÷ Total Sales.
- **Average Order Value** = Total Sales ÷ Total Orders.
- **Return / Cancellation Rate** = Returned (or Cancelled) orders ÷ Total Orders.
- Currency is in ₹ (L = Lakh, Cr = Crore).

## Headline results (all years, no filters)

- Total Sales: ₹15.58 Cr | Total Profit: ₹3.32 Cr | Profit Margin: 21.3%
- 10,000 orders | 24,926 units | Average Order Value: ₹15,579
- Return rate 4.9% | Cancellation rate 5.0% | about ₹1.56 Cr of sales lost to returns and cancellations

## How to use

1. Download `Amazon_India_Dashboard.xlsx`.
2. Open it in Microsoft Excel and go to the **Dashboard** sheet.
3. Use the **Year** and **Category** dropdowns to explore.

## Tools

Microsoft Excel, with formulas and native charts. No macros are used.

## Prepared by

Mrigakshy Kalita
