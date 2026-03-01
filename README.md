# Port Authority Bus Terminal Strategic Analytics – Fall 2025

**Course:** 6430_02  
**Semester:** Fall 2025  
**Project Type:** Group Project  

---

## 🚀 Project Overview

This project was completed as part of a group assignment focused on improving planning and operations at the Port Authority Bus Terminal.

The main goal was to move from scattered Excel files to a centralized SQL Server Data Warehouse. As a team, we built a structured system that collects, cleans, stores, and analyzes passenger data in a more organized and scalable way.

To achieve this, we used:

- SQL Server for building the Data Warehouse and Star Schema  
- SSIS for creating the ETL (Extract, Transform, Load) pipeline  
- Python (Prophet & OLS Regression) for forecasting and statistical analysis  
- Power BI for dashboards and visual reporting  

This project demonstrates how raw operational data can be transformed into meaningful insights for decision-making.

---

## 📊 Key Analytical Insights

### Recovery Analysis  
Our analysis shows that passenger traffic has recovered to approximately 94.6% of pre-pandemic levels as of mid-2025. This indicates that the terminal is close to full operational recovery.

### Demand Forecasting  
Using Prophet time-series forecasting in Python, we projected that annual passenger volume could reach around 7 million passengers by 2030. This suggests continued long-term growth and supports future infrastructure planning.

### Driver Analysis  
Through OLS regression modeling, we found that calendar-based factors such as Month and Day of Week have a stronger impact on passenger traffic than weather conditions. This means staffing and planning decisions should focus more on seasonal and commuter patterns rather than weather alone.

---

## 📂 Deliverables & Repository Structure

### `/Database_DWH`
Contains SQL Server schema scripts and warehouse design files used to implement the Star Schema structure.

### `/ETL_Pipeline`
Includes the SSIS project responsible for extracting, cleaning, and loading data into the warehouse.

### `/Analytics_Models`
Contains Jupyter Notebooks used for regression analysis and passenger forecasting.

### Project Report
Final written report summarizing methodology, analysis, and recommendations.

### Dashboard
Power BI file with interactive visualizations and forecasting dashboards.

---

## 👤 My Role in the Group Project

This was a collaborative group project. As a team member, I contributed to:

- Supporting data cleaning and validation processes  
- Assisting with forecasting model development  
- Participating in regression analysis  
- Contributing to technical documentation and reporting  

---

## 🛠 Technical Note

All Power BI dashboards use Import Mode, meaning the data is embedded within the file for easy review. The system is designed to be structured, scalable, and aligned with data engineering best practices.
