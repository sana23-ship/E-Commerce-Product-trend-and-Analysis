# 🛒 E-commerce Product Trend Analysis

## 📌 Project Overview
This project analyzes an E-commerce dataset to uncover key business insights such as top-performing products, monthly sales trends, and regional revenue contributions.  
Python was used for data cleaning and exploratory data analysis (EDA), while Power BI was used to create an interactive dashboard that visualizes business performance.

---

## 🧰 Tools & Technologies
- **Python** – Data Cleaning & EDA (Pandas, Matplotlib, Seaborn)
- **Power BI** – Dashboard creation & data visualization
- **Excel** – Initial dataset validation and quick checks

---

## 🎯 Objectives
- Identify **top-selling products** and their contribution to revenue  
- Analyze **monthly sales trends** and seasonality  
- Compare **regional performance** to find top countries by revenue  
- Understand **customer behavior** through repeat and bulk purchases  

---

## 🧹 Data Preparation
- Removed duplicates, missing values, and cancelled orders  
- Parsed and standardized `InvoiceDate` for time-series analysis  
- Created calculated columns like `TotalSales = Quantity × UnitPrice`  
- Filtered out negative quantities and non-transactional entries  

---

## 📊 Exploratory Data Analysis (EDA)
Performed in Python to identify patterns and trends before visualization.

### Key EDA Charts
1. **Top 10 Products by Quantity Sold** – Identified best-selling items driving the majority of sales.  
2. **Revenue by Country** – Highlighted the UK as the top revenue contributor.  
3. **Monthly Sales Trend** – Showed peak sales during November–December (holiday season).  
4. **Quantity Distribution** – Revealed small orders dominate, but large bulk orders exist.  
5. **Unit Price vs Quantity (Scatter)** – Found price sensitivity among customers.  
6. **Box Plot: Revenue per Transaction** – Detected high-value transactions contributing significantly to revenue.

---

## 📈 Power BI Dashboard
An interactive Power BI dashboard was created to visualize KPIs and insights dynamically.

### Dashboard Features
- 📅 **Monthly Sales Trend:** Shows sales growth and seasonality  
- 🧾 **Top Products Table:** Displays product-wise revenue contribution  
- 🌍 **Revenue by Country:** Visualizes regional performance using a donut chart  
- 👥 **Top 10 Customers:** Highlights key customer segments  
- 🔁 **Repeat Customer Trend:** Shows loyalty and retention behavior  
- 🧭 **Interactive Filters:** By Country, Month, and Product  

### Dashboard Insights
- UK accounts for ~75–80% of total sales  
- Peak sales occur in November–December due to holiday demand  
- 10 products generate 65% of revenue (high product concentration)  
- Repeat customers have higher order values than new buyers  

---

## 💡 Business Recommendations
- Focus marketing and inventory on high-performing products  
- Plan inventory ahead of Q4 holiday surge  
- Introduce loyalty rewards for repeat customers  
- Explore emerging regions to diversify sales channels  

---

## 📁 Dataset
- **Source:** [Kaggle – E-commerce Data](https://www.kaggle.com/datasets/carrie1/ecommerce-data)  
- **Rows:** ~500,000  
- **Columns:** InvoiceNo, Description, Quantity, UnitPrice, CustomerID, Country, InvoiceDate  

---


## 🚀 Outcome
This project demonstrates the ability to transform raw E-commerce data into meaningful business insights using data analytics and visualization tools.  
It reflects key skills in **data cleaning, EDA, storytelling with data, and dashboard design** — all crucial for Business Analyst and Data Analyst roles.

---

## 👩‍💻 Author
**Sahana L**  

🔗 [LinkedIn](https://linkedin.com/in/sahana-l-37543a323)  


