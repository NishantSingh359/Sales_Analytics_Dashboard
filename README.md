# Sales Analytics Dashboard

An interactive dashboard for exploring sales, customer, and product performance. Built with Streamlit.

[Open the live dashboard](https://nishantsingh359-sales-dashboard-app-budvdm.streamlit.app/)

## Dashboard sections

- **Sales** — Orders, revenue, profit, quantity, and average order value, with revenue trends and breakdowns by country, category, and product.
- **Customer** — Customer totals, active and repeat customers, average revenue per user, purchase frequency, and customer breakdowns by demographics and country.
- **Product** — Product counts by category, subcategory, and product line, plus the top products by revenue.

Sales and Customer pages can be filtered by year, gender, marital status, and age group. Product can be filtered by product-added year.

## Data

The dashboard reads these local CSV files:

| File | Contents |
| --- | --- |
| `fact_sales.csv` | Sales transactions, dates, quantities, and amounts |
| `dim_customer.csv` | Customer details and demographics |
| `dim_product.csv` | Product names, categories, costs, and added dates |
| `dim_date.csv` | Calendar fields used for time-based analysis |