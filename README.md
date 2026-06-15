# 📊 Digital Payments Analytics Dashboard (Power BI)

## 📝 Project Overview
This project is an end-to-end interactive Power BI dashboard designed to analyze digital payment transactions. It processes a robust dataset of over **300,000+ transaction records** across 7 dimensions to extract actionable business insights regarding user demographics, service usage, and temporal transaction trends. 

![Preview](dashboard.jpg) 

## 🗄️ Dataset Details
* **Volume:** 300,000+ Rows
* **Structure:** 7 Columns (including User ID, Payment Status, Transaction Value, Service Type, Date/Month, etc.)
* **Domain:** Fintech / Digital Payments

## 🎯 Key Performance Indicators (KPIs)
The dashboard tracks top-level metrics to gauge platform health and growth:
* **Total Users:** 108K
* **Total Transaction Value:** 3.47 Billion
* **Total Transactions Count:** 300K
* **Growth:** ~8.97% Month-over-Month (MoM) growth in both transaction count and value.
* **Reliability:** Maintained a high **96.0% Success Rate** across all processed payments.

## 💡 Key Business Insights
1. **Service Dominance:** **Loans** account for the overwhelming majority of the total transaction value, significantly outpacing Insurance, Money Transfers, and Recharge Bills.
2. **Usage Patterns:** The platform is heavily relied upon during standard business days, with **Weekdays accounting for 71.6%** of total transactions compared to 28.4% on Weekends.
3. **Demographic Reach:** **Millennials (37.4%)** and **Gen Z (37.3%)** make up nearly 75% of the total user base, indicating strong adoption among younger demographics.
4. **Seasonal Trends:** Transaction values show noticeable volatility month-to-month, with distinct peaks and troughs throughout the calendar year.

## 🛠️ Dashboard Features & Visualizations
* **Dynamic Slicers:** Users can filter the entire dashboard by `Payment_Status` (Successful, Pending, Failed) and specific `Months`.
* **Combo Charts:** Dual-axis line and clustered column chart tracking Monthly Transaction Value vs. Volume.
* **Donut Charts:** Segmentation analysis for Age Groups and Weekend vs. Weekday usage.
* **Bar/Column Charts:** Categorical breakdown of Transaction Value by specific Services and Top Users.

## 🚀 Tech Stack
* **Data Visualization:** Microsoft Power BI
* **Data Transformation:** Power Query / DAX