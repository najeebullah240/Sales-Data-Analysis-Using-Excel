# Vindra Store Annual Sales Report 2022 (Excel Dashboard)

An interactive Excel dashboard that analyzes one year of sales data for Vindra Store, a fashion retailer. It uses Pivot Tables, Pivot Charts, and Slicers to show sales, orders, customers, and locations in one view.

(sales_data_analysis_using_excel.png)

## Files

| File | Description |
|------|-------------|
| `sales_data_analysis_using_excel.xlsx` | Main workbook (data, pivot tables, dashboard) |
| `sales_data_analysis_using_excel.png` | Screenshot of the dashboard |

## Workbook Sheets

- **data set** – Raw data, about 31,000 rows, stored as an Excel Table.
- **Sheet2** – Pivot tables that feed the charts.
- **dashboard** – Final dashboard with charts and slicers.

## Dataset Columns

Order ID, Cust ID, Gender, Age group, Age, Date, Month, Status, Channel, SKU, Category, Size, Qty, Currency, Amount, ship-city, ship-state, ship-postal-code, ship-country, B2B.

**Calculated columns**
- `Age group`: Age 50 or more = senior, 30 to 49 = adult, below 30 = teenager.
- `Month`: Month name taken from the order date.

## Dashboard Charts

1. **Order Status** (pie) – Delivered, Cancelled, Returned, Refunded.
2. **Men vs Women** (pie) – Sales share by gender: 69% women, 31% men.
3. **Sales and Order** (column chart) – Monthly total amount and order count.
4. **Orders: Channel** (pie) – Orders by platform: Amazon, Myntra, Flipkart, Ajio, Meesho, Nalli, Others.
5. **Orders: Age vs Gender** (column chart) – Orders by age group and gender.
6. **Top 5 States** (bar chart) – Maharashtra, Karnataka, Uttar Pradesh, Tamil Nadu, Telangana.

## Slicers (Filters)

- **Category** – Blouse, Bottom, Ethnic Dress, Kurta, Saree, Set, Top, Western Dress
- **Channel** – Ajio, Amazon, Flipkart, Meesho, Myntra, Nalli, Others
- **Month** – Jan to Dec

Click any slicer button and all charts update together.

## Key Insights

- Most orders are delivered (28,641). Few are cancelled (844), returned (1,045), or refunded (517).
- Women make up 69% of sales.
- Amazon is the top channel (35.48%), followed by Myntra (23.36%) and Flipkart (21.59%).
- Adult women (30 to 49) place the most orders (34.59%).
- Maharashtra has the most orders among states, then Karnataka.
- Sales and orders are highest in the first months of the year and lower toward the end.

## Excel Skills Used

- Data cleaning and Excel Tables
- Formulas (`IF`, `TEXT`)
- Pivot Tables and Pivot Charts
- Slicers
- Dashboard design

## How to Use

1. Download and open `sales_data_analysis_using_excel.xlsx` in Microsoft Excel (2013 or later).
2. Go to the **dashboard** sheet.
3. Use the slicers to filter by category, channel, or month.
