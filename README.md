# 🛒 2Market Customer Behavior & Sales Analysis | Excel · SQL · Tableau

![Excel](https://img.shields.io/badge/Excel-Data%20Cleaning-green?logo=microsoft-excel) ![SQL](https://img.shields.io/badge/SQL-Data%20Analysis-blue?logo=postgresql) ![Tableau](https://img.shields.io/badge/Tableau-Dashboard-orange?logo=tableau) ![LSE](https://img.shields.io/badge/LSE-DA101-red) ![Score](https://img.shields.io/badge/Assignment%20Score-87%25-brightgreen)

> **LSE Business Analytics for Executives | DA101**
> Exploratory Analysis of Customer Demographics, Advertising Effectiveness & Product Performance across 8 Global Markets

---

## 📌 Project Overview

This project was completed as a graded assignment for the **LSE Business Analytics for Executives (DA101)** programme, achieving a score of **87%** (Distinction).

2Market, a global supermarket operating across online and physical stores, sought to better understand customer purchase behaviour to inform strategic decisions. This project analyses **2,216 customer records** spanning **8 countries** and **6 product categories** to answer three core business questions:

1. **Who are 2Market's customers?** — Demographics, income distribution, household composition
2. **Which advertising channels convert best?** — Performance of 5 channels across 8 markets
3. **What products perform best?** — Category preferences across customer segments and geographies

---

## 📁 Repository Structure
```
2market-sales-analysis/
│
├── data/
│   ├── marketing_data.csv           # Customer demographics & purchase history
│   └── ad_data.csv                  # Advertising campaign results by channel
│
├── sql/
│   └── 2market_queries.sql          # 20 analytical SQL queries
│
├── dashboard/
│   └── 2Market_Dashboard.twbx       # Tableau packaged workbook
│
├── report/
│   └── 2Market_Analysis_Report.pdf  # Full analytical report
│
└── README.md
```

---

## 📊 Dataset Overview

| Dataset | Key Variables | Records |
|---------|--------------|---------|
| Marketing Data | Customer ID, demographics, income, purchase history (6 categories) | 2,216 |
| Ad Data | Channel performance (Twitter, Instagram, Facebook, Bulkmail, Brochure) | 2,216 |

**Countries covered:** Spain · Canada · USA · Australia · Germany · India · Montenegro · Saudi Arabia

**Product categories:** Liquor · Meat · Fish · Vegetables · Chocolates · Non-Vegetable Products

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Microsoft Excel** | Data cleaning, age calculation, date standardisation, income formatting |
| **SQL** | 20 queries for spending patterns, channel conversion rates, demographic segmentation |
| **Tableau** | Interactive dashboard with 5 visualisations and dynamic filters |

---

## 🧹 Data Cleaning Highlights

- Created **Age** column from Year of Birth; nulled 3 records with unrealistic ages (120+ years)
- Removed **currency symbols** from Income values to enable calculations
- Standardised **date formats** to DD-MM-YYYY across all records
- Mapped **"2n Cycle"** education to "Master" for 200 records
- Resolved **invalid marital statuses** ("YOLO", "Absurd", "Alone") based on available context
- Expanded **country abbreviations** to full names for reporting clarity
- Retained all **2,216 records** — unique IDs confirm distinct customers even with matching demographics

---

## 🔍 Key Findings

### Customer Demographics
- 💰 **Income is the strongest predictor of spending** — higher-income customers consistently spend more across all product categories
- Age and marital status show weaker direct relationships with spending

### Product Performance
- 🍷 **Liquor accounts for 50%+ of total sales**, followed by non-vegetable products at 27%
- 🥦 Vegetables and chocolates combined represent **less than 10% of sales**

### Geographic Insights
- 🇪🇸 **Spain dominates** — ~50% of total revenue with 1,092 customers
- 🇺🇸 USA contributes **less than 5%** of total sales
- 🇲🇪 Montenegro contributes only **0.2%** — warrants strategic review

### Advertising Effectiveness
- 📱 **Instagram** performs strongly in Spain and Australia
- 🐦 **Twitter** leads in Canada and Germany
- 📧 **Email (Bulkmail)** shows surprising effectiveness in India and the USA
- Twitter, Instagram, and Bulkmail deliver near-identical overall conversion rates of **7.3–7.4%**

---

## 📊 Dashboard

| Visualisation | Chart Type | Insight |
|--------------|-----------|---------|
| Revenue by Country | Map | Geographic footprint |
| Income vs Revenue | Scatter Plot | High-value segment identification |
| Lead Conversions from Ads | Grouped Bar Chart | Channel x country performance |
| Education & Revenue | Pie Chart | Graduation & PhD customers = largest revenue share |
| Product Preferences by Country | Stacked Bar Chart | Category mix by market |

**Filters:** Country · Education · Total Children

---

## 💡 Recommendations

1. **Target high-income customers ($60K+)** — they generate the majority of revenue
2. **Strengthen loyalty programs** — retain high-value customers and increase repeat purchases
3. **Prioritise liquor and meat** — reduce focus on underperforming categories
4. **Adopt a multi-channel regional strategy** — Instagram for Spain/Australia, Twitter for Canada/Germany, Email for India/USA
5. **Pursue targeted expansion in Canada** — high average spending per customer
6. **Implement quarterly performance tracking** — continuously refine channel and product strategies

---

## 👩‍💻 Author

**Vaishnavi Mishra**
LSE Business Analytics for Executives | DA101
[LinkedIn](https://www.linkedin.com/in/yourprofile) | [GitHub](https://github.com/yourusername)
