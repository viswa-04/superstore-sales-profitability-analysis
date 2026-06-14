# 📊 Superstore Sales & Profitability Analysis

An end-to-end exploratory data analysis (EDA) of the Superstore retail dataset, focused on uncovering **why losses occur even when sales look strong**, and translating those findings into actionable business recommendations.

This project goes beyond surface-level descriptive statistics — it traces losses down to specific cities, products, and discount levels, and pairs the analysis with an interactive Power BI dashboard for stakeholder reporting.

---

## 🎯 Business Objective

Analyze Superstore sales and profitability data to identify:

- High-performing regions, cities, and products
- Loss-making products and categories
- Revenue trends over time
- The impact of discounts on profit
- Concrete business opportunities and recommendations

---

## 🗂️ Repository Contents

| File | Description |
|------|-------------|
| `superstore.ipynb` | Full EDA notebook — data cleaning, outlier analysis, correlation analysis, geographical/product/time-based insights |
| `Superstore_Dashboard.pbix` | Interactive Power BI dashboard for visual exploration of sales, profit, and discount metrics |
| `README.md` | Project documentation (this file) |

---

## 🧰 Tools & Tech Stack

- **Python** (Pandas, NumPy)
- **Matplotlib & Seaborn** for visualization
- **Jupyter Notebook** for analysis
- **Power BI** for interactive dashboards

---

## 📁 Dataset Overview

The dataset contains order-level retail transaction data, including:

- Order information (Order Date, Order ID)
- Product details (Category, Sub-Category, Product Name)
- Customer & location attributes (Region, State, City)
- Sales, Profit, Discount, and Quantity metrics

---

## 🔍 Workflow

### 1. Data Cleaning
- Checked for missing values
- Removed duplicate records
- Converted date columns to proper datetime format
- Validated data types across all columns

### 2. Outlier Analysis
Outliers were detected in **Sales**, **Profit**, and **Quantity**.

| Outlier Type | Percentage |
|--------------|------------|
| Positive | 58.72% |
| Negative | 41.28% |

**Key finding:** Outliers represented legitimate transactions (bulk orders and high-value products) and were retained. Extreme loss-making outliers were heavily concentrated in transactions with discounts **above 50%**.

---

## 🌍 Geographical Analysis

| Metric | Top Performer |
|--------|----------------|
| Highest sales region | West |
| Highest profit region | West |
| Highest sales state | California |
| Highest profit state | California |
| Highest sales city | New York City |
| Highest profit city | New York City |

**High-sales but loss-making cities:**
Philadelphia, Houston, San Antonio, Lancaster, Chicago, Burlington, Dallas, Phoenix, Aurora, Jacksonville

> These cities contribute **35.28%** of total losses, despite generating strong revenue.

---

## 📈 Correlation Analysis

**Key questions investigated:**
- Is discount strongly correlated with profit?
- Does increasing discount always reduce profit?
- Where are extreme losses concentrated?
- Are discounts the sole reason for losses?

**Findings:**

| Relationship | Correlation with Profit |
|--------------|--------------------------|
| Negative-profit correlation | -0.081 |
| Positive-profit correlation | -0.070 |

**Insights:**
- Only a weak linear relationship exists between discount and profit
- Extreme losses are concentrated around **50–80% discount levels**
- Large profits mostly occur at lower discount ranges
- Profit behavior is influenced by additional variables beyond discount alone

---

## 📦 Product Analysis

- **Highest sales category:** Technology
- **Highest profit category:** Technology

**Loss-making sub-categories and their profit margins:**

| Sub-Category | Profit Margin |
|---------------|----------------|
| Tables | -14.77% |
| Bookcases | -12.66% |
| Supplies | +11.20% |

**Insight:** Tables and Bookcases show persistent losses driven by a combination of high discount rates, structurally negative margins, city-specific concentration, and product-level inefficiencies.

---

## 🗺️ Product vs. Location Analysis

| Category | Strongest Region |
|-----------|-------------------|
| Furniture | West |
| Office Supplies | West |
| Technology | East |

**Insights:**
- Product demand varies significantly by geography
- Losses are concentrated specifically in Philadelphia and Houston
- A small group of products drives a disproportionate share of losses
- Product-city interactions matter more than category-level totals alone

---

## 🕒 Time Period Analysis

**Key questions:**
- Which month generated the highest revenue?
- Is seasonality present?
- Do sales and profit move together?

**Findings:**
- Highest revenue month: **November 2017**
- Sales rise consistently toward year-end
- Early-year months consistently underperform
- The business shows overall growth over time, but **revenue growth does not always imply profit growth**

---

## 💡 Business Recommendations

1. **Reduce aggressive discounting** for Tables and Bookcases, and introduce discount approval thresholds
2. **Audit pricing strategies** in Philadelphia and Houston, the largest loss-contributing cities
3. **Reevaluate high-loss products** at the SKU level rather than category level
4. **Create region-specific pricing strategies** based on local demand and margin behavior
5. **Prioritize high-margin products** in marketing and inventory planning
6. **Introduce alerts for high-discount transactions** (especially above 50%)
7. **Prepare inventory ahead of year-end demand spikes** to capture seasonal sales
8. **Track profit margin as a core KPI**, not just sales volume

---

## ✅ Project Outcome

The business does **not** primarily suffer from weak demand — demand clearly exists. The larger issue is a combination of:

- Localized pricing inefficiencies
- Aggressive, poorly-controlled discounting
- Loss concentration in a small set of products and cities

**Targeted pricing and product strategy improvements are likely to be more impactful than simply increasing sales volume.**

---

## 📊 Power BI Dashboard

The `Superstore_Dashboard.pbix` file provides an interactive visual layer on top of this analysis, allowing stakeholders to:

- Drill down into sales and profit by region, state, and city
- Explore discount impact on profitability
- Track monthly/yearly revenue trends
- Identify top and bottom-performing products and sub-categories

> Open the file in **Power BI Desktop** to explore the dashboard interactively.
![Executive Dashboard](images/Executive_Dashboard.png)

![Profitability Analysis Dashboard](images/Profitability_Analysis_Dashboard.png)


---

## 🚀 Future Improvements

- Pareto (80/20) analysis of products and customers driving sales/profit
- Customer segmentation (RFM analysis)
- Predictive profit modeling using machine learning
- Executive summary dashboard for leadership reporting

---

## 📬 Contact

If you have questions, feedback, or suggestions related to this analysis, feel free to open an issue or reach out via GitHub.
