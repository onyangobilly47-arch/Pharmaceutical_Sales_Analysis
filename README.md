# Pharmaceutical Sales Analysis (Python)

A Python analysis of 254,078 pharmaceutical sales records from 2017 to 2020, covering products, customers, distributors, sales channels and sales representatives in Germany and Poland. The project cleans the data, calculates KPIs, and uses charts to evaluate sales performance and give business recommendations.

## Project files

| File | Contents |
|---|---|
| Pharmaceutical_Sales_Analysis.html | Full notebook export with code, charts and written findings |
| pharma-data.csv | Raw dataset (254,082 rows, 18 columns) |

## Dataset

| Group | Columns |
|---|---|
| Distribution | Distributor, Channel (Hospital / Pharmacy), Sub-channel (Retail / Government / Institution / Private) |
| Customer and location | Customer Name, City, Country, Latitude, Longitude |
| Product | Product Name, Product Class (6 classes) |
| Sales | Quantity, Price, Sales (Quantity × Price), Month, Year |
| Sales team | Name of Sales Rep, Manager, Sales Team (Alfa, Bravo, Charlie, Delta) |

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook.

## Method

1. **Inspection:** shape, data types, descriptive statistics, missing values and duplicates.
2. **Cleaning:** no missing values were found; 4 duplicate rows were removed (254,082 became 254,078).
3. **Derived columns:**
   - Month Number (mapped from the month name)
   - Date (built from Year and Month Number)
   - Sales Category: Low (up to 5,000), Medium (5,000 to 20,000), High (above 20,000)
4. **KPIs:** totals, averages and distinct counts.
5. **Analysis:** sales over time, by country, product, customer, channel, sub-channel, distributor, sales rep and sales team, shown with line, bar and pie charts.

## Key results

| Metric | Value |
|---|---|
| Total sales | 11,798,977,742 |
| Total quantity sold | 28,678,719 |
| Average sales per record | 46,438 |
| Customers | 751 |
| Products | 240 |
| Distributors | 29 |
| Sales representatives | 13 |

## Insights

### 1. Sales rose in 2018, then declined

| Year | Total sales | Change |
|---|---|---|
| 2017 | 2,701,480,000 | |
| 2018 | 3,506,892,000 | +29.8% |
| 2019 | 2,930,933,000 | −16.4% |
| 2020 | 2,659,672,000 | −9.3% |

For example, 2018 growth = (3,506.9 − 2,701.5) / 2,701.5 = 29.8%.

**Important context:** Poland appears only in 2018 (13 distributors, 200 customers, 680.9 million in sales). Germany alone grew by a steadier +4.6% in 2018 and +3.7% in 2019, then fell 9.3% in 2020. So the 2018 peak and the 2019 drop are largely a Poland effect, and the real decline is the 2020 fall in Germany.

### 2. Germany generates almost all sales

Germany contributes 11.12 billion (94.2% of sales) and Poland 0.68 billion (5.8%).

### 3. Pharmacies and Retail lead

| Channel | Share of sales | | Sub-channel | Share of sales |
|---|---|---|---|---|
| Pharmacy | 52.7% | | Retail | 28.3% |
| Hospital | 47.3% | | Government | 25.9% |
| | | | Institution | 24.4% |
| | | | Private | 21.4% |

### 4. Sales are not dependent on a few products or customers

- The top 10 products make up only 9.4% of sales. Ionclotide is the top product by both revenue (169.1 million) and quantity (268,000 units), followed by Tetratanyl and Sumanazole.
- 751 customers share the revenue. The top customer, Mraz-Kutch Pharma Plc (93.6 million), is 0.8% of sales, and the top 10 customers together are 4.5%.

### 5. Distributors are the real concentration risk

| Distributor | Sales | Share |
|---|---|---|
| Gerlach LLC | 3.50 billion | 29.7% |
| Koss | 3.09 billion | 26.2% |

The top two of 29 distributors account for (3.50 + 3.09) / 11.80 = 55.9% of all sales.

### 6. A few large transactions drive revenue

Records above 20,000 in sales (the High category) are 26.2% of all records (66,445) but 93.3% of revenue. Low-category records are 47.2% of records but only 0.7% of revenue.

### 7. Sales team performance

| Team | Sales | Share | Reps | Sales per rep |
|---|---|---|---|---|
| Delta | 3.64 billion | 30.8% | 4 | 909 million |
| Charlie | 2.82 billion | 23.9% | 3 | 942 million |
| Bravo | 2.76 billion | 23.4% | 3 | 919 million |
| Alfa | 2.58 billion | 21.9% | 3 | 860 million |

Delta leads in total sales partly because it has 4 reps instead of 3. Per rep, Charlie performs best. Individual reps are closely matched, from Jimmy Grey (986 million, 8.4%) down to Alan Ray (843 million, 7.1%).

### 8. Product classes

| Class | Share of sales |
|---|---|
| Analgesics | 20.1% |
| Antiseptics | 19.0% |
| Mood Stabilizers | 17.4% |
| Antipyretics | 16.0% |
| Antibiotics | 14.8% |
| Antimalarial | 12.7% |

## Recommendations

1. Investigate the 2020 sales decline in Germany, the company's core market.
2. Decide whether to re-enter Poland, which was active only in 2018.
3. Reduce reliance on Gerlach LLC and Koss by developing smaller distributors.
4. Keep stock and demand forecasts strong for high-volume products such as Ionclotide.
5. Share the practices of the best-performing reps (and the per-rep leader, Charlie) across teams.
6. Focus on large accounts and large orders, which drive most revenue, while growing smaller customers.

## Limitations

- 2,633 records (1.0%) have negative quantities and sales, which look like returns (total −146.5 million). They were kept, so the sales figures are net of returns.
- Only 2 countries are covered, and Poland has data for one year only, which affects trend comparisons.
- The data has no cost or profit information, so "best-performing" refers to revenue, not profitability.
- Distributor and customer names contain stray trailing spaces. This did not create duplicate categories, but stripping them is good practice.

## How to run

1. Download `pharma-data.csv` and `Pharmaceutical_Sales_Analysis.html` (or the original notebook).
2. In the notebook, change the file path in `pd.read_csv(...)` to where the CSV is saved on your computer.
3. Run the cells in order.

## Skills demonstrated

Python, Pandas, data cleaning, feature engineering, exploratory data analysis, data visualization (Matplotlib, Seaborn), KPI analysis, business insights and reporting.
