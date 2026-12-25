# ProfitLens — Product Margin & Profitability Analysis


![Python](https://img.shields.io/badge/Python-Pandas%20%7C%20Seaborn-3776AB?style=flat-square)
![Database](https://img.shields.io/badge/PostgreSQL-Star%20Schema-336791?style=flat-square)
![BI](https://img.shields.io/badge/Power%20BI-DAX%20Dashboard-F2C811?style=flat-square&logoColor=black)

## 2. Project Overview

ProfitLens is a commercial profitability analysis of 56,046 AdventureWorks order lines spanning January 1, 2015 to June 30, 2017. It combines PostgreSQL star-schema modeling, Python exploratory analysis and quadrant segmentation, a Power BI DAX dashboard, and a CFO decision brief.

High top-line revenue does not automatically translate into healthy profit margins. Finance leaders, category managers, and pricing analysts can use this analysis to diagnose where revenue growth is flowing into lower-margin product lines and evaluate targeted repricing or assortment decisions.

## 3. Business Problem

The business recorded strong revenue growth over the analyzed period, yet margin performance varied markedly across product categories and SKUs. Management needed clear answers to:
- Which product lines and individual SKUs drive revenue versus gross profit margin?
- Are there high-revenue "profit trap" SKUs diluting overall margin?
- How has product mix shifted between 2016 and the first half of 2017?
- Which pricing or portfolio actions warrant evaluation first?

## 4. Project Objectives

- Consolidate three yearly AdventureWorks sales files (`2015`, `2016`, `2017`) into a unified, reconciled fact dataset.
- Design a relational PostgreSQL star schema and handle raw data formatting issues using an ELT pattern.
- Quantify revenue, gross profit, and gross margin across categories, subcategories, and SKUs in SQL, Python, and Power BI DAX.
- Segment SKUs into strategic quadrants (Revenue vs. Margin %) to distinguish star performers from profit traps.
- Summarize findings and break-even repricing scenarios in a finance-ready CFO decision brief.

## 5. Dataset Information

Source: **AdventureWorks sample dataset** stored in `Data/Raw/AdventureWorks-datasets-main/`.

| File | Verified Dimensions | Key Fields |
| --- | --- | --- |
| `AdventureWorks_Sales_2015.csv` | 2,630 rows, 8 cols | `OrderDate`, `StockDate`, `OrderNumber`, `ProductKey`, `CustomerKey`, `TerritoryKey`, `OrderLineItem`, `OrderQuantity` |
| `AdventureWorks_Sales_2016.csv` | 23,935 rows, 8 cols | Same schema as 2015 |
| `AdventureWorks_Sales_2017.csv` | 29,481 rows, 8 cols | Same schema (Jan–Jun 2017 only — half year) |
| `AdventureWorks_Products.csv` | 293 rows, 13 cols | `ProductKey`, `ProductSubcategoryKey`, `ProductSKU`, `ProductName`, `ProductSize`, `ProductCost`, `ProductPrice`, `Unit Profit`, `Margin%` |
| `AdventureWorks_Product_Subcategories.csv` | 37 rows, 3 cols | `ProductSubcategoryKey`, `SubcategoryName`, `ProductCategoryKey` |
| `AdventureWorks_Product_Categories.csv` | 4 rows, 2 cols | `ProductCategoryKey`, `CategoryName` |
| `AdventureWorks_Customers.csv` | 18,148 rows, 13 cols | Demographics, `AnnualIncome` (text with `$` and commas), `Occupation` |
| `AdventureWorks_Returns.csv` | 1,809 rows, 4 cols | `ReturnDate`, `TerritoryKey`, `ProductKey`, `ReturnQuantity` |
| `AdventureWorks_Territories.csv` | 10 rows, 4 cols | `SalesTerritoryKey`, `Region`, `Country`, `Continent` |
| `AdventureWorks_Calendar.csv` | 912 rows, 1 col | `Date` |

- **Combined Fact Sales:** `2,630 + 23,935 + 29,481 = 56,046` order lines.
- **Data Limitations:** Margin is **gross margin** (list price minus standard cost) with no discounts, freight, or tax data; 2017 covers six months only; no historical price elasticity experiments exist.

## 6. Technology Stack

| Category | Tools | Purpose |
| --- | --- | --- |
| Programming | Python 3, Jupyter Notebook | Multi-file concatenation, merge chain, quadrant matrix visualization |
| Database | PostgreSQL | Star schema DDL (`Sql/schema.sql`), ELT staging, analytical queries (`Sql/queries.sql`) |
| Data Processing | `pandas`, Power Query (in `.pbix`) | Appending yearly sales, type casting, income string cleaning |
| Analytics | SQL (CTEs, `DENSE_RANK`, `CASE`, `COALESCE`), DAX | Profitability rollups, return-rate safety, SKU segmentation |
| Visualization | Power BI Desktop, `matplotlib`, `seaborn` | Executive dashboard (`PowerBI/profitlens.pbix`) and quadrant bubble chart |
| Automation / AI | Not applicable | Not used in this project |

## 7. Project Workflow / Methodology

1. **Data Ingestion & Schema Setup (`Sql/schema.sql`)**: Define dimension tables (`dim_product_categories`, `dim_product_subcategories`, `dim_products`, `dim_territories`, `dim_customers`) and fact tables (`fact_sales`, `fact_returns`), set `datestyle` to `MDY`, and stage `annual_income` as `VARCHAR(50)` for safe loading.
2. **Data Cleaning & Consolidation**: Stack 2015–2017 sales CSVs into `56,046` rows; handle mixed `ProductSize` values (`"M"` and `"52"`), Latin-1 customer encoding, and text-typed quantity fields in Power Query.
3. **Analytical Querying (`Sql/queries.sql`)**: Run 11 SQL `SELECT` queries covering category/subcategory margins, returns aggregation (avoiding fact-to-fact fan-out), and profit-trap SKU detection.
4. **Python EDA & Quadrant Chart (`Python/profitlens_eda.ipynb`)**: Merge sales with product/subcategory/category dimensions, compute revenue/cost/profit, and plot the strategic quadrant bubble chart (`Python/profitlens_strategic_quadrant_matrix.png`).
5. **Power BI Model & Decision Brief (`PowerBI/`, `Docs/`)**: Build star-schema relationships, `_Measures` DAX calculations, dashboard visuals (exported as PDF and screenshot), and the CFO brief.

```mermaid
flowchart LR
    A[AdventureWorks CSVs<br/>2015-2017] --> B[PostgreSQL DDL<br/>Sql/schema.sql]
    A --> C[Python Merge & EDA<br/>profitlens_eda.ipynb]
    A --> D[Power Query Append<br/>Star Schema]
    B --> E[SQL Analysis<br/>Sql/queries.sql]
    C --> F[Quadrant Matrix PNG]
    D --> G[Power BI Dashboard<br/>DAX Measures]
    E & F & G --> H[CFO Decision Brief<br/>.docx & PDF]
```

## 8. Data Analysis and Technical Implementation

- **SQL & Schema Craft (`Sql/schema.sql`, `Sql/queries.sql`):** Explicitly typed `product_size VARCHAR(10)` to accommodate mixed alphanumeric sizes (`"M"`, `"52"`), configured `ALTER DATABASE profitlens_db SET datestyle TO 'MDY'`, altered `dim_customers.annual_income` to `VARCHAR(50)` for ELT ingestion, and applied multi-table joins, CTEs, `DENSE_RANK()`, `CASE`, and `COALESCE` across 11 `SELECT` statements.
- **Python EDA (`Python/profitlens_eda.ipynb`):** Uses `pd.concat` for the three yearly sales CSVs, chained inner merges across product hierarchies, `groupby().agg()` summaries, and a `seaborn.scatterplot` bubble chart sized by units sold and colored by category.
- **Power BI DAX Measures (documented in repository README):**
  ```dax
  Total Revenue   = SUMX ( Fact_Sales, Fact_Sales[OrderQuantity] * RELATED ( AdventureWorks_Products[ProductPrice] ) )
  Total Cost      = SUMX ( Fact_Sales, Fact_Sales[OrderQuantity] * RELATED ( AdventureWorks_Products[ProductCost] ) )
  Total Profit    = [Total Revenue] - [Total Cost]
  Profit Margin % = DIVIDE ( [Total Profit], [Total Revenue], 0 )
  Return Rate %   = DIVIDE ( SUM ( AdventureWorks_Returns[ReturnQuantity] ), [Total Units Sold], 0 )
  ```
- **Decision Brief (`Docs/ProfitLens CFO Decision Brief.docx`):** Translates SKU findings into revenue/margin benchmarks and break-even price-increase math.

## 9. Key Findings and Insights

Figures below are reported in the repository's existing README and `Docs/ProfitLens CFO Decision Brief.docx` (from `56,046` reconciled order lines, Jan 2015 – Jun 2017):

- **Portfolio totals:** `$24.91M` revenue and `$10.46M` gross profit (`41.97%` gross margin).
- **Bikes dominate revenue (`94.9%`), with wide margin dispersion:**

| Bike Line | Revenue | Gross Margin |
| --- | ---: | ---: |
| Mountain | $8.58M | 45.79% |
| Road | $11.29M | 38.70% |
| Touring | $3.77M | 37.84% |

- **Profit-trap SKUs:** 9 Road SKUs (`Road-150 Red`, `Road-250 Black/Red`) generate `$5.56M` (`22%` of total revenue) at `39.3%–39.5%` gross margin.
- **Star performers:** 6 `Mountain-200` SKUs deliver `$7.17M` revenue at `46.03%` gross margin.
- **Broad sub-40% exposure:** 48 bike SKUs sit below `40%` margin and account for `58%` of revenue (`$14.6M`).
- **Mix drift:** Lower-margin Touring bikes (`37.8%`) expanded from `15%` to `26%` of revenue between 2016 and H1 2017.

## 10. Dashboard / Application Preview

### Power BI Dashboard Screenshot

![ProfitLens Dashboard](Docs/Screenshot%202026-11-20%20131234.png)

### Python Strategic Quadrant Matrix

![Strategic Quadrant Matrix](Python/profitlens_strategic_quadrant_matrix.png)

Additional deliverables committed in the repository:
- [CFO Decision Brief (`Docs/ProfitLens CFO Decision Brief.docx`)](Docs/ProfitLens%20CFO%20Decision%20Brief.docx)
- [Redesigned Report PDF (`Docs/profitlens_redesigned (5).pdf`)](Docs/profitlens_redesigned%20%285%29.pdf)

### Key Deliverables & Quick Links

| Deliverable | File |
| --- | --- |
| Power BI Dashboard | [`PowerBI/profitlens.pbix`](PowerBI/profitlens.pbix) |
| CFO Decision Brief | [`Docs/ProfitLens CFO Decision Brief.docx`](Docs/ProfitLens%20CFO%20Decision%20Brief.docx) |
| Redesigned Report PDF | [`Docs/profitlens_redesigned (5).pdf`](Docs/profitlens_redesigned%20%285%29.pdf) |
| SQL Schema & Queries | [`Sql/schema.sql`](Sql/schema.sql) · [`Sql/queries.sql`](Sql/queries.sql) |
| Python EDA Notebook | [`Python/profitlens_eda.ipynb`](Python/profitlens_eda.ipynb) |

## 11. Business Recommendations / Practical Applications

These proposals come from the CFO brief and are scenario estimates rather than tested forecasts:

1. **Pilot a 5% price increase on the 9 Road profit-trap SKUs:** Run a 90-day pilot; estimated upside is ~`$65K/year` at the 2017 run rate (up to `$278K` on 2015–2017 volume), remaining profit-positive if unit volume falls less than ~`11%`.
2. **Protect and prioritize Mountain-200:** Maintain supply priority, avoid unnecessary discounting, and favor Mountain over lower-margin Touring lines in promotions.
3. **Renegotiate or rationalize weak apparel:** Review supplier costs on Jerseys (`28.4%` margin) and Caps (`34.0%`), and discontinue items if cost targets cannot be met.

## 12. Project Structure

```text
Profit_Lens/
├── Data/
│   └── Raw/
│       └── AdventureWorks-datasets-main/   # 10 raw AdventureWorks CSV files
├── Docs/
│   ├── ProfitLens CFO Decision Brief.docx
│   ├── Screenshot 2026-11-20 131234.png
│   └── profitlens_redesigned (5).pdf
├── PowerBI/
│   ├── profitlens.pbix
│   └── profitlens_redesigned (5).pdf       # Identical duplicate of PDF in Docs/
├── Python/
│   ├── profitlens_eda.ipynb
│   └── profitlens_strategic_quadrant_matrix.png
├── Sql/
│   ├── schema.sql
│   └── queries.sql
├── .gitignore
└── README.md
```

## 13. How to Run the Project

### Prerequisites
- PostgreSQL (for `Sql/schema.sql` and `Sql/queries.sql`)
- Python 3 with `pandas`, `matplotlib`, `seaborn`, `jupyter`
- Power BI Desktop (for `PowerBI/profitlens.pbix`)

### Setup & Execution
1. **SQL Layer:** Create a database named `profitlens_db`, execute `Sql/schema.sql`, import the CSVs from `Data/Raw/AdventureWorks-datasets-main/` (use `ENCODING 'LATIN1'` for `AdventureWorks_Customers.csv`), and run `Sql/queries.sql`.
2. **Python EDA:** Install libraries (`pip install pandas matplotlib seaborn jupyter`), open `Python/profitlens_eda.ipynb`, update `DATA_DIR` from the local Windows path to `../Data/Raw/AdventureWorks-datasets-main`, and run all cells to regenerate `profitlens_strategic_quadrant_matrix.png`.
3. **Power BI:** Open `PowerBI/profitlens.pbix` in Power BI Desktop and repoint the data source folder path to `Data/Raw/AdventureWorks-datasets-main/` if prompted.

No API keys or `.env` files are required.

## 14. Challenges and Key Design Decisions

- **ELT staging for dirty income strings:** Storing `annual_income` initially as `VARCHAR(50)` in PostgreSQL allows raw load completion before stripping `$` symbols and commas.
- **Preventing fact-to-fact fan-out:** Joining `fact_sales` directly to `fact_returns` multiplies order totals; returns are aggregated separately to preserve metric accuracy.
- **Half-year 2017 adjustment:** Year-over-year comparisons rely on revenue share and annualized run rates rather than raw full-year totals.
- **Threshold transparency:** The `$500K` revenue and `40%` margin cutoffs are analytical benchmarks chosen to spotlight large exposures and are explicitly noted as adjustable.

## 15. Limitations and Future Improvements

### Current Limitations
- Gross margin excludes discounts, shipping, taxes, and customer acquisition costs.
- `Python/profitlens_eda.ipynb` contains a hardcoded local Windows `DATA_DIR` path and emits a `matplotlib` `set_ticklabels()` warning.
- `Docs/ProfitLens CFO Decision Brief.docx` retains a `[Your Name]` placeholder in the `From:` header.
- `profitlens_redesigned (5).pdf` is duplicated identically in both `Docs/` and `PowerBI/`.
- Previous README links for the CFO brief, LinkedIn, and email were broken/missing URL schemes, and its folder tree did not match actual filenames.

### Future Improvements
- Parameterize `DATA_DIR` using `pathlib` relative paths in `Python/profitlens_eda.ipynb` and add a `requirements.txt`.
- Replace `[Your Name]` in `Docs/ProfitLens CFO Decision Brief.docx`, remove the duplicate PDF, and rename screenshot/PDF files descriptively.
- Split `Sql/queries.sql` or add inline comment headers documenting each business question.

## 16. Skills Demonstrated

- Relational star-schema DDL and ELT staging in PostgreSQL
- Analytical SQL (CTEs, `DENSE_RANK`, `CASE`, `COALESCE`, fan-out prevention)
- Python multi-file consolidation, merging, and quadrant segmentation plots
- Power BI data modeling, Power Query cleanup, and DAX measure authoring
- Financial margin analysis, break-even pricing logic, and executive communication

## 17. Author

**Sai Divyashree.B**  
GitHub: [https://github.com/saiworks0311](https://github.com/saiworks0311)  
LinkedIn: [https://www.linkedin.com/in/saidivyashree-bandi](https://www.linkedin.com/in/saidivyashree-bandi)  
Email: [mailto:saidivyashree.0311@gmail.com](mailto:saidivyashree.0311@gmail.com)
