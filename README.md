# 📊 Sales Analysis Dashboard — Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-185FA5?style=for-the-badge&logo=powerbi&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-1D9E75?style=for-the-badge)

A fully interactive, multi-page business intelligence dashboard built in **Microsoft Power BI Desktop** that transforms 4 years of raw retail sales data into actionable strategic insights — covering sales performance, customer behavior, product profitability, regional analysis, and operational efficiency.

---

## 🖥️ Dashboard Preview

> *3-page interactive dashboard on a 1280×720 dark-themed canvas*

| Page | Focus Area |
|---|---|
| **Page 1 — Overview** | KPI cards, monthly trends, category performance, region profit, ship mode |
| **Page 2 — Customers & Products** | Top customers, scatter analysis, sub-category revenue, segment comparison |
| **Page 3 — Operations & Geography** | US city map, cumulative growth, YoY table, running total, stacked category chart |

---

## 📁 Project Structure

```
sales-analysis-dashboard/
│
├── 📂 data/
│   └── Sales_Analysis_Dashboard_Datasets.xlsx   # Raw source data (9,994 rows)
│
├── 📂 dashboard/
│   └── Sales_Analysis_Dashboard.pbix            # Power BI report file
|   └── Sales_Analysis_Dashboard.pdf             # Power BI Dashboard Easy View
│
├── 📂 report/
│   └── Sales_Analysis_Report_Vaibhavi_Hambire.docx  # Full project documentation
│
└── README.md
```

---

## 📌 Problem Statement

The business holds four years of transactional sales records with no centralized reporting system. Decision-makers could not:

- Track sales and profit trends across years and regions
- Identify top-performing products, categories, and customers
- Understand the impact of discounts on profitability
- Analyze geographic sales distribution
- Monitor shipping efficiency across modes

This dashboard solves all of the above in a single, interactive interface.

---

## 🗂️ Dataset Overview

| Property | Detail |
|---|---|
| **Source** | Excel Workbook (`.xlsx`) |
| **Rows** | 9,994 transactions |
| **Columns** | 21 fields |
| **Date Range** | January 2016 – December 2019 |
| **Unique Customers** | 793 |
| **Unique Products** | 1,850 |
| **Unique Cities** | 531 |
| **Unique Orders** | 5,009 |

### Key Fields

`Order ID` · `Order Date` · `Ship Date` · `Ship Mode` · `Customer Name` · `Segment` · `City` · `State` · `Region` · `Category` · `Sub-Category` · `Product Name` · `Sales` · `Quantity` · `Discount` · `Profit`

---

## ⚙️ Tech Stack

| Tool | Purpose |
|---|---|
| **Microsoft Power BI Desktop** | Dashboard design, visuals, interactivity |
| **Power Query (M Language)** | Data cleaning and transformation |
| **DAX (Data Analysis Expressions)** | Custom measures and calculated columns |
| **Microsoft Excel** | Source data format |

---

## 🔧 Power Query Transformations

15 transformation steps applied before loading into the data model:

- Changed `Order Date` and `Ship Date` from Text → **Date** type
- Set `Postal Code` to **Text** type (preserves leading zeros)
- Set `Sales`, `Profit`, `Discount` to **Decimal Number**
- Set `Quantity`, `Row ID` to **Whole Number**
- Replaced **11 null** Postal Code values with `00000`
- Removed **8 duplicate** rows (matched on Order ID + Product ID)
- Added **Year** column — `Date.Year([Order Date])`
- Added **Month Number** — `Date.Month([Order Date])`
- Added **Month Name** — `Date.MonthName([Order Date])`
- Added **First Name** — `Text.BeforeDelimiter([Customer Name], " ")`
- Added **Last Name** — `Text.AfterDelimiter([Customer Name], " ")`
- Added **Sales Tax** — `[Sales] * 0.10`
- Added **Sales Category** — `if [Sales] > 100 then "High" else "Low"`
- Created `Sales_2019` filtered query (Order Date year = 2019)
- Created `Sales_Discounted` query (Discount > 0)

---

## 📐 Data Model

**Star Schema** with one fact table and two dimension tables:

```
DateTable (Dimension)
    │
    │ One-to-Many (Date → Order Date)
    ▼
Sales (Fact Table) ◄── One-to-Many ── Sheet2/Region (Dimension)
    9,994 rows
    21 base columns + 5 derived columns
```

- `DateTable` created via DAX `CALENDAR()` function
- Single-direction filter flow from dimensions into fact table
- Active relationship on `Order Date` field

---

## 📊 DAX Measures

```dax
-- Total Revenue
Total Sales = SUM(Sales[Sales])

-- Net Earnings
Total Profit = SUM(Sales[Profit])

-- Revenue Efficiency
Profit Margin = DIVIDE([Total Profit], [Total Sales]) * 100

-- Volume
Total Quantity = SUM(Sales[Quantity])

-- Pricing Health
Avg Discount = AVERAGE(Sales[Discount])

-- Customer Ranking (for Top-N filtering)
Customer Rank = RANKX(ALL(Sales[Customer Name]), [Total Sales],, DESC, DENSE)

-- Year-over-Year Growth
YoY Growth =
VAR CurrentSales = [Total Sales]
VAR PrevYearSales = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(DateTable[Date]))
RETURN DIVIDE(CurrentSales - PrevYearSales, PrevYearSales) * 100

-- Cumulative Growth
Running Total Sales =
CALCULATE(
    [Total Sales],
    FILTER(ALL(DateTable), DateTable[Date] <= MAX(DateTable[Date]))
)
```

---

## 📈 Visuals Built (30+)

### Page 1 — Overview
- 5 KPI Cards (Sales, Profit, Margin, Quantity, Avg Discount)
- Line Chart — Monthly Sales Trend by Year
- Clustered Column — Sales & Profit by Category
- Pie Chart — Sales Distribution by Ship Mode
- Horizontal Bar — Profit by Region
- 3 synchronized Slicers (Year, Region, Segment)

### Page 2 — Customers & Products
- Table — Top 10 Customers (Rank ≤ 10 filter, totals off)
- Scatter Plot — Discount vs Profit (negative correlation analysis)
- Horizontal Bar — Top Products by Profit
- Horizontal Bar — Sales by Sub-Category (all 17 sub-categories)
- Column Chart — Sales by Customer Segment
- Bar Chart — Top 5 Products by Profit

### Page 3 — Operations & Geography
- Bubble Map — Total Sales by US City
- Combo Chart — Sales (bars) & Quantity (line) by Month — dual axis
- Donut Chart — Regional Sales Contribution
- Line Chart — Running Total Sales by Quarter
- Stacked Column — Sales by Year and Category
- Table — YoY Sales Growth (2016–2019)
- Column Chart — Total Profit by Month

---

## 💡 Key Insights

| # | Insight |
|---|---|
| 1 | **Sales grew 20% YoY in 2019** after a -3% dip in 2017, confirming strong recovery |
| 2 | **Technology delivers 8× more profit than Furniture** on comparable sales ($145K vs $18K) |
| 3 | **Tables sub-category has negative profit** despite $207K in sales — biggest margin drag |
| 4 | **Discounts above 40% consistently cause losses** — clear negative correlation in scatter plot |
| 5 | **Consumer segment = 50% of revenue** ($1.16M) — most critical segment to retain |
| 6 | **West region leads profit at $108K**; South underperforms relative to geographic size |
| 7 | **60% of orders use Standard Class shipping** — customers are delivery-cost sensitive |
| 8 | **Q4 (Oct–Dec) accounts for ~35% of annual revenue** — strongest seasonal window |
| 9 | **Phones ($330K) and Chairs ($328K)** are the top two revenue sub-categories |
| 10 | **Running total shows uninterrupted growth** from 2016 to 2019 with no plateau |
| 11 | **Top 10 customers are spread across all segments** — no dangerous revenue concentration |
| 12 | **Central region has lowest profit-to-sales ratio** — likely driven by high discount rates |

---

## 🚀 How to Use

1. **Clone the repository**
   ```bash
   git clone https://github.com/Vaibhavihambire/sales-analysis-dashboard.git
   cd sales-analysis-dashboard
   ```

2. **Open the dashboard**
   - Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
   - Open `dashboard/Sales_Analysis_Dashboard.pbix`

3. **Refresh data** *(if needed)*
   - Go to **Home → Transform Data → Data Source Settings**
   - Update the path to `data/Sales_Analysis_Dashboard_Datasets.xlsx`
   - Click **Home → Refresh**

4. **Explore interactively**
   - Use the Year / Region / Segment slicers to filter all visuals
   - Click any bar or pie slice to cross-filter across the page
   - Navigate between pages using the bottom tabs

---

## 📋 Requirements Analysis Coverage

| Task Group | Tasks | Status |
|---|---|---|
| Task 1 — Visualizations | 10 charts | ✅ Complete |
| Task 2 — DAX Measures | 10 calculations | ✅ Complete |
| Task 3 — Advanced Visuals | 10 charts | ✅ Complete |
| Task 4 — Power Query | 9 transformations | ✅ Complete |
| Documentation Report | Full Word document | ✅ Complete |
| **Total** | **39 sub-tasks** | **✅ All Done** |

---

## 👩‍💻 Author

**Vaibhavi Hambire**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/vaibhavi-hambire)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Vaibhavihambire)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:hambirevaibhavi21@gmail.com)

- 🎓 B.E. Information Technology | CGPA: 8.5
- 💼 Data Analytics | Power BI | Python | SQL | Excel

---

## 📄 License

This project is open source under the [MIT License](LICENSE).

---

⭐ **If you found this project useful, consider giving it a star!**
