
# 📊 DataBuzz | UK Real Estate Analytics

<p align="center">
  <img src="Certificate.png" width="180" alt="DataBuzz Certificate"/>
</p>

<h1 align="center">UK Real Estate Buyer & Realtor Analytics</h1>

<p align="center">
  <b>Transforming Real Estate Data into Business Intelligence</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Analytics-F2C811?style=for-the-badge&logo=powerbi&logoColor=black"/>
  <img src="https://img.shields.io/badge/DAX-Advanced-blue?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Excel-Data%20Modeling-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white"/>
  <img src="https://img.shields.io/badge/Status-Portfolio%20Project-success?style=for-the-badge"/>
</p>

---

## 👨‍💻 About This Repository

Welcome to my DataBuzz Analytics Portfolio.

This repository showcases my analytical projects, business intelligence solutions, interactive dashboards, and data-driven problem-solving capabilities.

My focus is on converting complex datasets into meaningful insights that support business decisions through data analytics, visualization, and advanced DAX calculations.

---

# 🏆 My Top 3 Analytics Projects

These projects represent my selected portfolio highlights.

| Rank | Project | Category | Recognition |
|---|---|---|---|
| 🥇 01 | UK Real Estate Analytics | Business Intelligence | ⭐ TOP PERFORMER |
| 🥈 02 | Amazon Sales Analytics | E-Commerce Analytics | Featured Project |
| 🥉 03 | Flipkart Sales Analytics | Retail Analytics | Featured Project |

> Note: The Top Performer designation is my portfolio selection, not an externally verified competition award.

---

# 🥇 TOP PERFORMER PROJECT

## UK Real Estate Buyer & Realtor Analytics Dashboard

**Domain:** Real Estate & Financial Analytics  
**Tool:** Microsoft Power BI  
**Data Modeling:** Star Schema  
**Language:** DAX  
**Data Source:** Excel

### 🎯 Business Problem

The UK real estate market involves multiple stakeholders, including property buyers, investors, estate agents, mortgage advisers, and agency directors.

However, analysing property transactions, buyer affordability, rental performance, agent productivity, and mortgage scenarios independently makes it difficult to identify business opportunities.

The objective of this project is to build an integrated Business Intelligence solution that transforms property market data into actionable insights.

### 💡 Project Objectives

- Analyse property sales and rental performance.
- Evaluate buyer affordability and mortgage scenarios.
- Monitor agent productivity and conversion performance.
- Identify regional property market trends.
- Analyse price discounts and days on market.
- Evaluate investment viability through rental yield and DSCR.
- Support data-driven decisions through interactive dashboards.

---

## 🖥️ Dashboard Preview

The dashboard contains multiple analytical views designed to support different business decisions.

### Dashboard Screenshots

<p align="center">
  <img src="Dashboard/S1.png" width="100%" alt="Dashboard Overview"/>
  <br/>
  <b>01. Dashboard Overview</b>
</p>

<p align="center">
  <img src="Dashboard/S2.png" width="100%" alt="Real Estate Analysis"/>
  <br/>
  <b>02. Real Estate Analysis</b>
</p>

<p align="center">
  <img src="Dashboard/S3.png" width="100%" alt="Property Market Insights"/>
  <br/>
  <b>03. Property Market Insights</b>
</p>

<details>
<summary><b>View All Dashboard Screenshots (S4–S15)</b></summary>

<p align="center">
  <img src="Dashboard/S4.png" width="100%"/>
  <img src="Dashboard/S5.png" width="100%"/>
  <img src="Dashboard/S6.png" width="100%"/>
  <img src="Dashboard/S7.png" width="100%"/>
  <img src="Dashboard/S8.png" width="100%"/>
  <img src="Dashboard/S9.png" width="100%"/>
  <img src="Dashboard/S10.png" width="100%"/>
  <img src="Dashboard/S11.png" width="100%"/>
  <img src="Dashboard/S12.png" width="100%"/>
  <img src="Dashboard/S13.png" width="100%"/>
  <img src="Dashboard/S14.png" width="100%"/>
  <img src="Dashboard/S15.png" width="100%"/>
</p>

</details>

---

## 🗂️ Data Architecture

The analytical model follows a Star Schema architecture.

### Dimension Tables

- DIM_Agent
- DIM_Buyer
- DIM_Calendar
- DIM_MetricSelector
- DIM_MortgageProduct
- DIM_Property
- DIM_RateScenario

### Fact Tables

- FACT_Leads
- FACT_Rentals
- FACT_Transactions

### Model Design

- Structured fact and dimension tables.
- Defined relationships between business entities.
- Disconnected parameter tables for dynamic calculations.
- Active and inactive date relationships.
- Controlled filter propagation.

### Dataset Files

All available Excel source tables are organised in the `Dataset/` directory.

---

## ⚙️ Technical Implementation

### 1. Advanced DAX

Implemented analytical calculations using:

- CALCULATE()
- FILTER()
- SWITCH()
- SELECTEDVALUE()
- USERELATIONSHIP()
- RANKX()
- ALLSELECTED()
- STDEVX.P()
- EDATE()
- DATEADD()

### 2. Dynamic Analytics

- Dynamic metric selection using disconnected tables.
- Mortgage repayment scenario analysis.
- Rolling 12-month average sale price.
- Year-over-year price momentum.
- Agent ranking and percentile analysis.
- Regional market temperature classification.
- Z-score-based anomaly detection.

### 3. Business Intelligence

- Interactive KPI cards.
- Regional performance analysis.
- Property type segmentation.
- Agent productivity comparison.
- Sales and rental performance analysis.
- Conditional formatting and drill-through analysis.

---

## 📈 Business Questions Addressed

The project addresses key analytical questions:

1. How does agent seniority influence performance?
2. How can agent performance be compared against agency averages?
3. What is the average property price per square foot?
4. What proportion of properties are new builds?
5. How does sales revenue change over transaction dates?
6. What is the difference between listing-date and transaction-date revenue?
7. How much rental income is generated?
8. How can multiple KPIs be analysed through one dynamic metric selector?
9. How do mortgage rates and LTV scenarios affect monthly repayments?
10. What does the rolling 12-month sale price trend reveal?

---

## 🎯 Business Value

This dashboard is designed to support:

| Stakeholder | Business Value |
|---|---|
| Property Buyers | Understand affordability and mortgage scenarios |
| Investors | Evaluate rental yield and investment viability |
| Estate Agents | Monitor productivity and conversion |
| Agency Directors | Compare regional and agent performance |
| Mortgage Advisers | Evaluate repayment scenarios |

---

# 🥈 SECOND PROJECT

## Amazon Sales Analytics Dashboard

**Category:** E-Commerce Analytics  
**Tool:** Power BI

A business intelligence project focused on analysing Amazon sales performance, identifying sales patterns, monitoring key performance indicators, and supporting business decisions.

**Key analytical areas:**
- Sales performance
- Revenue trends
- Product analysis
- Business KPIs
- Interactive reporting

---

# 🥉 THIRD PROJECT

## Flipkart Sales Analytics Dashboard

**Category:** Retail Analytics  
**Tool:** Power BI

An interactive retail analytics project designed to explore sales performance, product trends, and business metrics.

**Key analytical areas:**
- Sales and revenue analysis
- Product performance
- Category-level analysis
- Trend analysis
- Business performance monitoring

---

## 🛠️ Technology Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,mysql,postgresql,excel&perline=4"/>
</p>

| Technology | Application |
|---|---|
| Power BI | Dashboard Development |
| DAX | Advanced Calculations |
| Excel | Data Preparation |
| Power Query | Data Transformation |
| Star Schema | Data Modeling |
| GitHub | Project Documentation |

---

## 📁 Repository Structure

```text
data-buzz/
│
├── Dashboard/
│   ├── S1.png
│   ├── S2.png
│   ├── S3.png
│   ├── ...
│   └── S15.png
│
├── Dataset/
│   ├── DIM_Agent.xlsx
│   ├── DIM_Buyer.xlsx
│   ├── DIM_Calendar.xlsx
│   ├── DIM_MetricSelector.xlsx
│   ├── DIM_MortgageProduct.xlsx
│   ├── DIM_Property.xlsx
│   ├── DIM_RateScenario.xlsx
│   ├── FACT_Leads.xlsx
│   ├── FACT_Rentals.xlsx
│   └── FACT_Transactions.xlsx
│
├── Certificate.png
├── README.md
├── Judgment_Criteria_UK_RealEstate.docx
└── Questions_UK_RealEstate_Challenge.docx
```

---

## 🏅 Certification & Recognition

This repository also includes the certificate associated with my DataBuzz project participation.

<img src="Certificate.png" width="350" alt="Project Certificate"/>

---

## 👨‍💻 About Me

**Harsh Soni | Data Analyst**

I am passionate about Data Analytics, Business Intelligence, and Data Engineering.

My goal is to transform raw data into meaningful business insights using analytical thinking, SQL, Python, Power BI, and modern data technologies.

**Areas of Interest:**
- Data Analytics
- Business Intelligence
- Data Engineering
- Business Analysis
- Advanced Data Visualization

---

## 🤝 Let's Connect

<p align="center">
  <a href="https://www.linkedin.com/in/harsh-soni-data-analyst/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin"/>
  </a>
  <a href="https://github.com/data-analyst-harsh-soni">
    <img src="https://img.shields.io/badge/GitHub-Follow-black?style=for-the-badge&logo=github"/>
  </a>
</p>

<p align="center">
  <b>Turning Data into Decisions. Building Insights that Matter.</b>
</p>

<p align="center">
  ⭐ If you find this repository useful, consider giving it a star!
</p>

---

<p align="center">
  © 2026 Harsh Soni | DataBuzz Analytics Portfolio
</p>
