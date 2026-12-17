# Restaurant Sales Analysis | Excel + Power BI

An end-to-end data analytics project: cleaning two years of restaurant order data in Excel and building an interactive Power BI dashboard to understand sales, menu performance, and customer payment behavior.

---

## Project Overview

A restaurant records every order (item, price, quantity, payment method, date), but raw data has gaps and no ready-made view of performance. This project:

1. Audits and cleans the raw order data
2. Adds calculated fields (price, month, weekday, item name recovery)
3. Builds a one-page Power BI dashboard with KPIs, trends, and slicers

**Period covered:** 1 Jan 2022 to 31 Dec 2023 (730 days)
**Tools:** Microsoft Excel (formulas, XLOOKUP), Power BI Desktop (DAX measures, visuals)

---

## Repository Structure

```
restaurant-sales-analysis-excel-powerbi/
├── data/
│   ├── restaurant_sales_data_original.csv     # Raw data (17,534 orders)
│   └── restaurant_sales_data_cleaned.xlsx     # Cleaned data (17,104 orders)
├── dashboard/
│   └── Restaurant_Sales_Dashboard.pbix        # Power BI dashboard
├── images/
│   └── dashboard_preview.png                  # Dashboard screenshot (add yours)
└── README.md
```

---

## Dataset

| Column | Description |
|---|---|
| Order ID | Unique order identifier (e.g. `ORD_705844`) |
| Customer ID | Customer identifier (100 unique customers) |
| Category | Main Dishes, Starters, Desserts, Side Dishes, Drinks |
| Item | Menu item ordered (26 unique items) |
| Price | Price per unit |
| Quantity | Units ordered (1 to 5) |
| Order Total | Price x Quantity |
| Order Date | Date of order |
| Payment Method | Cash, Credit Card, Digital Wallet |

**Raw file:** 17,534 rows, 9 columns, no duplicate orders.

---

## Data Cleaning Process

Missing values found in the raw data:

| Column | Missing values |
|---|---|
| Item | 1,758 |
| Payment Method | 1,082 |
| Price | 876 |
| Quantity | 430 |
| Order Total | 430 |

Steps taken in Excel:

- **Removed 430 orders** with missing Quantity and Order Total (they cannot be used to measure sales). Result: 17,104 rows.
- **Recovered Price** as `Order Total / Quantity` for rows where it was blank.
- **Recovered missing item names** in a new `Items` column using an `XLOOKUP` on Category + Price. If no match exists, the value is `Unknown`. The original `Item` column is kept untouched.
- **Filled missing Payment Method** with `Other`.
- **Converted Order Date** to a proper date type.
- **Added `Order Month` and `Order Day`** columns using `TEXT()` for time-based analysis.

> The `Items` column uses `XLOOKUP`, so the Excel file needs Excel 2021 or Microsoft 365 to recalculate.

---

## Dashboard

The Power BI report is a single 1920x1080 page.

**KPI cards**
- Total Sales
- Total Orders
- Total Items Sold

**Visuals**
- Monthly sales trend (line chart)
- Quantity sold by category and month (bar chart)
- Quantity sold by item (column chart)
- Sales by weekday (funnel chart)
- Quantity share by category (pie chart)
- Payment method split (donut chart)

**Slicers:** Order Date, Category, Items

![Dashboard preview](images/dashboard_preview.png)

---

## Key Insights

| Metric | Value |
|---|---|
| Total sales | 340,617.50 |
| Total orders | 17,104 |
| Total items sold | 51,554 |
| Average order value | 19.91 |

- **Main Dishes drive revenue:** about 47% of all sales (160,553), far ahead of Starters (60,044) and Desserts (56,883). Drinks bring in the least (22,589).
- **Top 3 items by sales:** Pasta Alfredo (40,332), Grilled Chicken (40,155) and Steak (38,080).
- **Seasonality:** March is the strongest month (30,682) and February the weakest (25,431).
- **Weekday sales are fairly even:** Tuesday leads (49,723) and Wednesday is lowest (47,014), a gap of only about 6%.
- **Year over year:** sales fell about 4% from 174,102 in 2022 to 166,516 in 2023.
- **Payments are balanced:** Cash, Credit Card and Digital Wallet each hold roughly 31 to 32% of orders. Only about 5.5% fall under `Other`.

---

## Recommendations

- Promote high-margin Main Dishes and bundle them with Drinks, the lowest-selling category, to lift average order value.
- Investigate the 2023 decline and the February dip with targeted offers or seasonal menu items.
- Fix data capture at the source (item and payment method are the most often missing fields).

---

## How to Use

1. Download this repository.
2. Open `dashboard/Restaurant_Sales_Dashboard.pbix` in **Power BI Desktop** (free, Windows).
3. If Power BI asks for the data source, point it to `data/restaurant_sales_data_cleaned.xlsx`.
4. Explore the slicers to filter by date, category or item.

No code or package installation is required to run this project.

---

## Skills Demonstrated

Data cleaning, Excel formulas (XLOOKUP, IF, TEXT), data modeling, DAX measures, dashboard design, business insight storytelling.

---

## Author

**Ramandeep Saini**
