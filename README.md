# 📊 Enterprise Insurance Analytics Dashboard | Power BI

## 🔍 Executive Summary

This project delivers an **enterprise-grade Insurance Analytics solution** built using **Microsoft Power BI**, designed to address **real-world insurance business challenges** across finance, sales, operations, and executive leadership.

By integrating **multi-source insurance datasets** into a **star-schema data model**, applying **advanced DAX-based financial intelligence**, and delivering **interactive, executive-ready dashboards**, this solution enables stakeholders to make **data-driven decisions** around policy performance, investment returns, customer value, premium inflows, and organizational accountability.

> **Outcome:** A scalable Business Intelligence system that transforms raw insurance data into **actionable business insights**.

---

## 🚨 Business Problems Solved

### 1️⃣ Fragmented Insurance Data & Lack of a Single Source of Truth
Insurance data is often scattered across policy, customer, sales, and management systems, limiting holistic visibility.

**✔ Solution:**  
Designed a **centralized star-schema model** combining 7 datasets to deliver a unified, enterprise-wide analytical view.

---

### 2️⃣ Limited Visibility into Policy Investment Performance
Stakeholders lack clarity on:
- Long-term investment value
- Policy maturity outcomes
- Return on investment across tenures

**✔ Solution:**  
Implemented **financial intelligence metrics** such as:
- Maturity Amount (rule-based)
- Annualized ROI
- CAGR
- Profit / Gain

These metrics enable **fair comparison across policy types and durations**.

---

### 3️⃣ Inefficient Premium Tracking & Cash Flow Forecasting
Organizations struggle to distinguish between:
- Premiums already collected
- Outstanding premium obligations
- Future payment timelines

**✔ Solution:**  
Built **dynamic premium lifecycle analytics** separating:
- Total Premium Amount
- Total Premium Paid
- Total Premium Payable
- Time-based payment buckets

---

### 4️⃣ Weak Accountability Across Sales & Management Hierarchy
Measuring performance across agents, regions, and zones is often manual and inconsistent.

**✔ Solution:**  
Introduced **hierarchical sales analytics** enabling drill-down analysis across:
- Sales Agent
- Regional Manager
- Zonal Manager

---

## 🌍 Real-World Business Impact

- 📈 **Improved strategic decision-making** using ROI-driven policy insights  
- 💰 **Enhanced financial forecasting** for maturity payouts and liabilities  
- 🧭 **Clear sales accountability** across organizational hierarchy  
- ⚙️ **Operational efficiency** via automated refresh-ready modeling  
- 🧠 **Executive-ready dashboards** for leadership reporting  

---

## 🧱 Solution Architecture

### 🔹 Data Modeling Approach
- **Star Schema Architecture**
- **1 Fact Table + 6 Dimension Tables**
- Optimized for **performance, scalability, and analytical clarity**

📷 *Data Model Diagram*  
![Data Model](https://github.com/mohamedsahadm786/Insurance_Analytics/blob/main/Images/data_model.png)

---

## 🗂️ Dataset Overview (Detailed)

### 🧾 Fact Table

#### `FCT_Insurance_Policy_Table`
Captures the **entire insurance policy lifecycle**, including:

- Policy identifiers & status (Active, Lapsed, Closed)
- Policy start date, purchase date, tenure, anniversary
- Premium amount & payment frequency
- Total premium obligation vs paid amount
- Maturity amount, surrender value, cash value (ULIP)
- Loan eligibility & allowed loan amount
- Underwriting expenses
- Claim reference mapping

📌 **Business Value:**  
Acts as the financial and operational backbone for revenue, profitability, risk, and investment analysis.

---

### 📐 Dimension Tables

#### `DM_Customer_Detail_Table`
- Customer identifiers and demographic attributes  
- Enables customer segmentation and behavioral analysis  

#### `DM_Insurance_Agent_Table`
- Sales agent details and operating state  
- Enables agent-level and state-level performance tracking  

#### `DM_Policy_Protection_Plan`
- Policy product names mapped to product codes  
- Enables product-level profitability and uptake analysis  

#### `DM_Policy_Type`
- High-level policy categories (Term, ULIP, Whole Life, etc.)  
- Enables policy mix and risk profiling  

#### `DM_Regional_Manager`
- Regional leadership mapping  
- Enables mid-level performance accountability  

#### `DM_Zonal_Manager`
- Zonal leadership mapping  
- Enables executive-level oversight  

---

## 🧠 Advanced Analytics & DAX Engineering

### 🔢 Financial Intelligence Metrics
- **Total Annual Premium**
- **Total Premium Amount**
- **Total Premium Paid**
- **Total Premium Payable**
- **Maturity Amount (Rule-Based Return Matrix)**
- **Profit / Gain**
- **Annualized ROI (%)**
- **CAGR (%)**

### 📅 Time & Forecasting Intelligence
- Dynamic tenure end date calculation
- Maturity horizon buckets (5 / 10 / 15 / 20 years)
- Forward-looking payment and liability analysis

### ⚙️ Advanced DAX Techniques
- `SWITCH(TRUE())` for business rule modeling
- `VAR`-based optimization for performance & readability
- `RELATED()` for dimension-based logic
- Compounded growth using `POWER()`
- Field Parameters for metric & dimension switching

---

## 🎛️ Advanced Power BI Features Used

- ✅ **Row-Level Security (RLS)** for controlled data access  
- ✅ **Field Parameters** for dynamic visuals  
- ✅ **Bookmarks & Button-Based Navigation**  
- ✅ **Drill-Through & Cross-Filtering**  
- ✅ **Optimized Relationships (1:M, Single/Bi-Directional)**  
- ✅ **Power Query (ETL & Data Cleaning)**  
- ✅ **Automated Refresh–Ready Design**  

---

## 📊 Dashboard Pages

### 🟦 1. Summary  
![Summary](https://github.com/mohamedsahadm786/Insurance_Analytics/blob/main/Images/summary.png)

### 🟦 2. Insurance Overview  
![Insurance Overview](https://github.com/mohamedsahadm786/Insurance_Analytics/blob/main/Images/insurance_overview.png)

### 🟦 3. Investment Value vs Maturity Value  
![Investment vs Maturity](https://github.com/mohamedsahadm786/Insurance_Analytics/blob/main/Images/investment_vs_maturity.png)

### 🟦 4. Annual Premium vs Protection Value  
![Premium vs Protection](https://github.com/mohamedsahadm786/Insurance_Analytics/blob/main/Images/premium_vs_protection.png)

### 🟦 5. Premium Analysis (5–20 Years)  
![Premium Analysis](https://github.com/mohamedsahadm786/Insurance_Analytics/blob/main/Images/premium_analysis.png)

### 🟦 6. Sales Hierarchy  
![Sales Hierarchy](https://github.com/mohamedsahadm786/Insurance_Analytics/blob/main/Images/sales_hierarchy.png)

---

## 🧰 Technology Stack

- **Microsoft Power BI**
- **DAX (Advanced Financial Modeling)**
- **Power Query (ETL)**
- **Star Schema Data Modeling**
- **Git & GitHub (Version Control & Portfolio)**

---

## 📁 Repository Structure

```text
📦 Insurance-Analytics-PowerBI
├── 📂 datasets
│   ├── FCT_Insurance_Policy_Table.csv
│   ├── DM_Customer_Detail_Table.csv
│   ├── DM_Insurance_Agent_Table.csv
│   ├── DM_Policy_Protection_Plan.csv
│   ├── DM_Policy_Type.csv
│   ├── DM_Regional_Manager.csv
│   └── DM_Zonal_Manager.csv
├── 📂 images
│   ├── summary.png
│   ├── insurance_overview.png
│   ├── investment_vs_maturity.png
│   ├── premium_vs_protection.png
│   ├── premium_analysis.png
│   ├── sales_hierarchy.png
│   └── data_model.png
├── 📂 documentation
│   └── dax_notes.txt
├── 📄 Insurance_Analytics.pbix
└── 📄 README.md
```

---

## ▶️ How to Use This Project

```
# Clone the repository
git clone https://github.com/your-username/Insurance-Analytics-PowerBI.git

# Open the Power BI file
Open Insurance_Analytics.pbix using Power BI Desktop
```

---

## 📌 Key Takeaway

This project is not just a dashboard — it is a business intelligence solution that:

 - Solves real insurance business problems
 - Improves financial transparency
 - Enables strategic and operational decision-making

---

## 👤 Author

Mohamed Sahad M

📍 Data Analytics | Business Intelligence | Power BI

🔗 (LinkedIn:- https://www.linkedin.com/in/mohamed-sahad-m/)
