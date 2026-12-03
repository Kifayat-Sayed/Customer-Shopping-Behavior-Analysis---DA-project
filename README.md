# 🛍️ Customer Shopping Behavior Analysis
## DA PROJECT
### Transforming Retail Transactions into Customer & Revenue Intelligence

<p align="center">
  <strong>Python · PostgreSQL · SQL · Pandas · NumPy · Power BI · Data Analytics</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-Retail%20Analytics-2563EB?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Domain-Customer%20Intelligence-7C3AED?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Focus-Shopping%20Behaviour-059669?style=for-the-badge" />
</p>

---

## 🎯 Project Overview

Every purchase tells a story. Understanding that story is what enables businesses to make smarter decisions.

In today's competitive retail landscape, understanding customer preferences, purchasing patterns, subscription behaviour, and discount sensitivity is essential for sustainable business growth.

This project explores **3,900 customer purchase transactions across multiple product categories**, using Python, PostgreSQL, and Power BI to uncover meaningful patterns in customer shopping behaviour.

The analytical workflow combines data preparation, feature engineering, SQL-based business analysis, and interactive visualisation to answer critical retail questions:

- Who are the most valuable customer segments?
- Which products and categories attract the most purchases?
- Do subscription customers generate higher revenue?
- How do discounts influence purchasing decisions?
- Which customer groups contribute most to overall revenue?
- What strategies can improve customer loyalty and retention?

**The objective:** Transform raw transactional data into actionable customer intelligence that supports revenue growth, customer engagement, and data-driven retail strategy.

---

## 📊 Dataset Overview

The analysis is based on a customer shopping behaviour dataset containing transactional and demographic information.

<grid columns={2} gap={3}>
  <grid-item>
    <box border radius="lg" padding={3} gap={1}>
      <title size="2xl" color="default" tabularNums>3,900</title>
      <text color="secondary" size="xs">Purchase Records</text>
    </box>
  </grid-item>
  <grid-item>
    <box border radius="lg" padding={3} gap={1}>
      <title size="2xl" color="default" tabularNums>18</title>
      <text color="secondary" size="xs">Original Features</text>
    </box>
  </grid-item>
  <grid-item>
    <box border radius="lg" padding={3} gap={1}>
      <title size="2xl" color="default" tabularNums>37</title>
      <text color="secondary" size="xs">Missing Review Ratings</text>
    </box>
  </grid-item>
  <grid-item>
    <box border radius="lg" padding={3} gap={1}>
      <title size="2xl" color="default">3</title>
      <text color="secondary" size="xs">Core Analytical Stages</text>
    </box>
  </grid-item>
</grid>

### Key Dataset Attributes

| Category | Variables |
|---|---|
| Customer Demographics | Age, Gender, Location |
| Customer Relationships | Subscription Status, Previous Purchases |
| Transaction Details | Item Purchased, Category, Purchase Amount |
| Product Attributes | Size, Color, Season |
| Shopping Behaviour | Discount Applied, Promo Code Used, Purchase Frequency |
| Customer Experience | Review Rating, Shipping Type |

### Data Quality Considerations

- Identified 37 missing values in the `review_rating` column.
- Imputed missing ratings using the median rating of the corresponding product category.
- Standardised column names using snake_case conventions.
- Evaluated redundant variables between `discount_applied` and `promo_code_used`.
- Removed the redundant `promo_code_used` feature following the consistency check.

---

## 🛠️ Technology Stack

| Technology | Application |
|---|---|
| Python | Data preparation and analytical processing |
| Pandas | Data manipulation and transformation |
| NumPy | Numerical operations and feature engineering |
| PostgreSQL | Relational data storage and business analysis |
| SQL | Aggregations, segmentation, and analytical queries |
| Power BI | Interactive dashboards and visual storytelling |

**Core Competencies:** Data Cleaning · Exploratory Data Analysis · Feature Engineering · PostgreSQL Integration · Business SQL · Customer Segmentation · Retail Analytics · KPI Development · Dashboard Development · Business Intelligence

---

## ⚙️ Project Workflow

<box border radius="lg" padding={3} gap={3}>
  <list connector="solid" marker="number" gap={3}>
    <list-item>
      **Python — Data Preparation**

      <text color="secondary" size="sm">Load, inspect, clean, transform, and engineer customer-level analytical features.</text>
    </list-item>
    <list-item>
      **PostgreSQL — Business Analysis**

      <text color="secondary" size="sm">Store cleaned transactional data and execute SQL queries to answer retail business questions.</text>
    </list-item>
    <list-item>
      **Power BI — Data Visualisation**

      <text color="secondary" size="sm">Translate analytical findings into interactive dashboards and business performance indicators.</text>
    </list-item>
    <list-item>
      **Business Intelligence — Recommendations**

      <text color="secondary" size="sm">Convert customer and revenue patterns into actionable marketing, subscription, and loyalty strategies.</text>
    </list-item>
  </list>
</box>

---

## 🐍 Phase 01 — Exploratory Data Analysis using Python

The first phase focused on preparing the raw transactional dataset for reliable downstream analysis.

### 1. Data Loading & Initial Exploration

- Imported the dataset using Pandas.
- Examined dataset dimensions, column names, and data types using `info()`.
- Generated descriptive statistics using `describe()`.
- Inspected distributions and identified potential data quality issues.

### 2. Missing Value Treatment

- Identified 37 missing values in the `review_rating` column.
- Applied category-level median imputation.
- Preserved category-specific rating distributions instead of using a single overall median.

### 3. Data Standardisation

- Converted column names into consistent `snake_case` format.
- Reviewed data types and variable consistency.
- Checked the relationship between discount and promotional code indicators.
- Removed `promo_code_used` after identifying redundancy with `discount_applied`.

### 4. Feature Engineering

Developed additional variables to improve customer-level analysis.

| Engineered Feature | Purpose |
|---|---|
| `age_group` | Group customers into meaningful demographic segments. |
| `purchase_frequency_days` | Represent the interval associated with customer purchase frequency. |

These features enable more structured comparisons across customer demographics and purchasing behaviour.

### 5. PostgreSQL Integration

Connected the Python analytical workflow to PostgreSQL and loaded the cleaned DataFrame into the database.

This established a structured data pipeline for performing SQL-based business analysis.

---

## 🗄️ Phase 02 — Business Analysis using PostgreSQL

Performed SQL-driven analysis to answer ten key business questions.

### Business Questions & Analytical Approach

| # | Business Question | Analytical Objective |
|---:|---|---|
| 01 | Revenue by Gender | Compare total revenue generated by male and female customers. |
| 02 | High-Spending Discount Users | Identify discount users spending above the overall average purchase amount. |
| 03 | Top 5 Products by Rating | Identify the highest-rated products based on average customer reviews. |
| 04 | Shipping Type Comparison | Compare average purchase amounts across Standard and Express shipping. |
| 05 | Subscribers vs Non-Subscribers | Evaluate differences in average spending and total revenue. |
| 06 | Discount-Dependent Products | Identify five products with the highest proportion of discounted purchases. |
| 07 | Customer Segmentation | Classify customers into New, Returning, and Loyal segments. |
| 08 | Top 3 Products per Category | Identify the three most purchased products within each category. |
| 09 | Repeat Buyers & Subscriptions | Investigate whether customers with more than five purchases are more likely to subscribe. |
| 10 | Revenue by Age Group | Measure revenue contribution across customer age segments. |

### SQL Concepts Applied

- `SELECT`, `WHERE`, and `ORDER BY`
- Aggregate functions: `SUM()`, `AVG()`, and `COUNT()`
- `GROUP BY` and `HAVING`
- Conditional logic using `CASE WHEN`
- Subqueries and Common Table Expressions (CTEs)
- Window functions and ranking
- Customer segmentation and comparative analysis

**Analytical Focus:** Move beyond basic transaction summaries to understand the relationships between customer demographics, purchasing decisions, product performance, and subscription behaviour.

---

## 📊 Phase 03 — Interactive Dashboard using Power BI

Developed an interactive Power BI dashboard to present customer shopping patterns and business performance in a visually accessible format.

### Dashboard Objectives

- Present an overview of shopping and transaction behaviour.
- Compare customer spending across demographic segments.
- Highlight product and category performance.
- Evaluate subscription and discount-related purchasing patterns.
- Enable interactive exploration of customer and transaction attributes.

<p align="center">
  <em>Dashboard Preview</em>
</p>

<!-- Add your Power BI dashboard screenshot below -->
<!-- ![Customer Shopping Behavior Dashboard](visualizations/customer_shopping_dashboard.png) -->

*Replace the placeholder above with your actual dashboard screenshot.*

---

## 💡 Business Insights & Strategic Recommendations

The analysis provides a foundation for several retail growth strategies.

### 1. Subscription Growth Strategy

**Observation:** Subscription status provides an important dimension for comparing customer spending and revenue contribution.

**Recommendation:**
- Introduce exclusive subscriber benefits.
- Offer loyalty rewards and early access to selected products.
- Develop targeted campaigns to convert non-subscribers.

### 2. Customer Loyalty & Retention

**Observation:** Purchase history provides a useful basis for distinguishing new, returning, and loyal customers.

**Recommendation:**
- Introduce tier-based loyalty programmes.
- Reward repeat purchases through points and personalised offers.
- Develop re-engagement campaigns for customers with declining purchase frequency.

### 3. Discount Optimisation

**Observation:** Certain products demonstrate a higher proportion of discount-associated purchases.

**Recommendation:**
- Evaluate discount dependency at the product level.
- Balance promotional activity with profitability.
- Avoid excessive discounting of products that already perform well.

### 4. Product Positioning

**Observation:** Product ratings and purchase frequency provide complementary measures of customer preference.

**Recommendation:**
- Feature top-rated products in marketing campaigns.
- Promote best-selling products through category-specific recommendations.
- Use customer feedback to identify opportunities for product improvement.

### 5. Targeted Marketing

**Observation:** Revenue analysis across age groups, customer segments, and shipping preferences can identify valuable audiences.

**Recommendation:**
- Prioritise high-revenue customer segments.
- Develop demographic-specific promotional campaigns.
- Evaluate shipping preferences when designing delivery and fulfilment offers.

---

## 📁 Repository Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── data/
│   └── customer_shopping_behavior.csv
│
├── notebooks/
│   └── Customer_Shopping_Behavior_Analysis.ipynb
│
├── sql/
│   └── customer_behavior_analysis.sql
│
├── dashboard/
│   └── Customer_Shopping_Behavior.pbix
│
├── visualizations/
│   └── customer_shopping_dashboard.png
│
├── README.md
└── requirements.txt
```

*Suggested repository structure; adjust filenames to match the actual uploaded files.*

---

## ▶️ Getting Started

### Prerequisites

- Python 3.9+
- PostgreSQL
- pgAdmin (optional)
- Jupyter Notebook
- Power BI Desktop

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Customer-Shopping-Behavior-Analysis.git
```

### 2. Navigate to the Project Directory

```bash
cd Customer-Shopping-Behavior-Analysis
```

### 3. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn sqlalchemy psycopg2-binary jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Configure PostgreSQL

Create a PostgreSQL database and configure the connection credentials in the notebook or Python script.

Load the cleaned dataset into the database before executing the SQL analysis scripts.

### 6. Explore the Power BI Dashboard

Open the `.pbix` file using Power BI Desktop to explore the interactive report.

---

## 🚀 Future Enhancements

Potential extensions to expand the project from descriptive retail analytics into advanced customer intelligence:

- Develop customer lifetime value (CLTV) estimation.
- Apply RFM (Recency, Frequency, Monetary) segmentation.
- Build customer clustering models using K-Means.
- Develop predictive models for repeat purchase behaviour.
- Analyse discount sensitivity and purchase conversion.
- Introduce cohort-based customer retention analysis.
- Build recommendation systems based on purchase history.
- Integrate automated dashboard refresh and reporting.

---

## 🎓 Key Learnings

This project demonstrates practical experience in:

- Preparing and cleaning real-world transactional datasets.
- Performing category-based missing value imputation.
- Engineering customer demographic and purchasing features.
- Integrating Python with PostgreSQL.
- Writing analytical SQL queries to answer business questions.
- Developing customer segmentation frameworks.
- Evaluating subscription, discount, and product performance.
- Building interactive Power BI dashboards.
- Translating analytical findings into strategic business recommendations.

---

## 👨‍💻 Author

**Kifayat Sayed**

AI Engineer · Data Scientist

Interested in building intelligent, data-driven solutions across customer intelligence, business analytics, healthcare, finance, and applied machine learning.

- **LinkedIn:** [linkedin.com/in/kifayat-sayed](https://linkedin.com/in/kifayat-sayed)
- **GitHub:** [Explore My Projects](https://github.com/YOUR-USERNAME)

---

<p align="center">
  <strong>From Transactions to Insights. From Insights to Decisions.</strong>
  <br/>
  <sub>Understanding customers. Discovering patterns. Driving smarter retail decisions.</sub>
</p>
