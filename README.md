# Retail Sales & Customer Analytics (Power BI)

A four-page Power BI dashboard on 525,461 transaction lines from a UK online retailer (1 Dec 2009 – 9 Dec 2010). It covers revenue trends, product and category performance, customer behaviour, and markets and trading patterns.

<img width="1000" height="553" alt="proj_5" src="https://github.com/user-attachments/assets/9b04f72f-2dd6-4759-9c36-20b25f6629be" />
<img width="1256" height="783" alt="Screenshot 2026-12-06 173156" src="https://github.com/user-attachments/assets/6fe68adb-bfdb-459f-b535-da028421cb09" />
<img width="1291" height="786" alt="Screenshot 2026-12-06 173211" src="https://github.com/user-attachments/assets/b743353c-cb1d-4c6e-a6bf-f87564de4c86" />
<img width="1250" height="787" alt="Screenshot 2026-12-06 173229" src="https://github.com/user-attachments/assets/eff2880b-4971-40e1-9a09-a77f50166b52" />


## Business questions

1. How is revenue trending, and when are the peak periods?
2. Which products and categories drive sales, and which have high returns?
3. Who are the customers, and how much do loyal customers contribute?
4. Which markets matter most, and when do customers order?

## Key findings

- **Loyal customers drive the business:** 942 customers (22%) placed 6+ orders and generated **70%** of identified-customer revenue (£5.85M of £8.35M). One-time buyers (1,421 customers) contributed about 5%, and 67% of customers ordered more than once.
- **Strong seasonality:** September–November 2010 produced **36%** of revenue for Dec 2009 – Nov 2010 (£3.32M of £9.16M). November 2010 (£1.42M) was 2.3x the Jan–Aug monthly average (£630K), so stock and staffing need to be planned from September.
- **UK-centred market:** the UK accounts for **85.9%** of revenue, followed by EIRE (3.7%), Netherlands (2.8%), Germany (2.1%) and France (1.4%).
- **Concentrated trading pattern:** 77% of orders are placed between 10:00 and 15:59, peaking at 12:00 (15.4%). Thursday is the biggest revenue day (20.2%); Saturday has almost no trading (0.1%).
- **Category mix:** Gifts & Decor (22.4%) and Kitchenware (20.7%) together make up 43% of revenue.
- **Returns:** Lighting has the highest return-line rate (11.0%) among the larger categories, against about 2–2.6% for the biggest ones.

## Headline numbers

| Metric | Value |
|---|---|
| Net revenue (quantity × price, returns included) | £9.54M |
| Gross sales / returns value | £10.17M / £0.63M |
| Orders (excluding cancellations) | 24,224 |
| Customers with at least one order | 4,314 |
| Average order value | £393.8 |
| Average items per order | 224.2 |
| Countries served | 40 |

## Dashboard pages

| Page | What it shows |
|---|---|
| Executive Overview | Revenue, orders, customers and return-rate cards; monthly revenue and order trends; revenue by category and country |
| Product Performance | Top 10 products by quantity, bottom 10 by revenue, category distribution, return rate by category |
| Customer Analytics | Customer types (New / Returning / Loyal), revenue by customer type, top 10 customers, orders by hour and day |
| Geographic & Operational Insights | Top markets by volume, average order value by country, revenue by quarter, return rate by country |

Slicers: month and year, country, product category, customer type.

## Tools and techniques

- **Power Query:** cleaning, date and time features (hour, day, month, quarter), return flag, and keyword-based product categorisation (a lookup table of 147 keywords applied to product descriptions).
- **DAX:** 15+ measures, including revenue, orders, customers, average order value, items per order, return rate, loyal and returning customers, and best-selling product.
- **Data modelling:** Sales fact table with a date table, a customer summary table and a category lookup.
- **Visuals:** line, bar, column, donut, treemap, cards, matrix and slicers with page navigation.

## Definitions

- **Revenue:** quantity × unit price, so returns reduce revenue.
- **Return:** a transaction line with negative quantity. Return rate is the share of lines that are returns.
- **Order:** a distinct invoice number, excluding cancellation invoices (starting with "C").
- **Customer type:** based on the number of orders per customer. New = 1 order, Returning = 2–5, Loyal = 6+.

## Data

- Source: [Online Retail II, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii). This project uses the 2009–2010 sheet.
- Period: 1 Dec 2009 – 9 Dec 2010 (December 2010 is a partial month).

**Data notes**

- About 20.5% of lines have no Customer ID (£1.19M, 12.5% of revenue). They are included in revenue, product and market figures but excluded from customer analysis.
- The data includes non-product lines (postage, manual adjustments, bank charges, fees) and negative-quantity lines that are not customer returns, so return rate and returns value include some accounting adjustments.
- Product categories come from keyword matching on descriptions, so a small share (9.2% of revenue) falls into "Other".

## Repository contents

| File | Description |
|---|---|
| `retail_sales_dashboard.pbix` | Power BI dashboard |
| `screenshots/` | Dashboard page previews |
| `README.md` | Project overview |

## How to open

1. Open the `.pbix` file in Power BI Desktop.
2. If you want to refresh the data, download the dataset from UCI and update the file path in Power Query (Transform data → Sales → Source).

## Author

**Nikita Naik** · [LinkedIn](https://www.linkedin.com/in/nikita-naik-bab62a1b9/) · [GitHub](https://github.com/Nikita-p-naik)
