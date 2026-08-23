# Sales and Inventory Optimization for a Small Retail Beauty Store

## A Case Study on Sringar Saurav

**BDM Capstone Project - IITM Online BS Degree Program**

**Author:** Aditya Anand
**Roll Number:** 24f2003177
**Institution:** Indian Institute of Technology Madras

---

## Project Overview

This project focuses on **sales and inventory optimization for Sringar Saurav**, a small unorganised retail store dealing in cosmetics, artificial jewellery, hair accessories, handbags, toys, gifts, and women's accessories.

The store primarily relies on manual record-keeping and experience-based decision-making. This creates challenges in identifying fast-moving and slow-moving products, managing different price ranges, anticipating seasonal demand, and maintaining appropriate inventory levels.

The project applies **Business Data Management techniques** to convert transaction-level sales data into actionable insights for better sales planning, inventory control, and purchasing decisions.

---

## Objectives

The project aims to:

* Identify high-value products using **ABC Analysis**.
* Classify products according to their movement using **FSN Analysis**.
* Identify revenue concentration using **Pareto Analysis**.
* Analyse customer purchasing patterns across **Low, Medium, and High price bands**.
* Study monthly and seasonal sales patterns.
* Develop practical recommendations for inventory and purchase planning.

---

## Dataset

The analysis uses transaction-level sales data collected for the period:

**September - November 2025**

The dataset contains:

* **733 transactions**
* **2,251 units sold**
* **₹4,86,515 total revenue**

### Main Variables

| Variable      | Description                    |
| ------------- | ------------------------------ |
| Date          | Date of the transaction        |
| Category      | Broad product category         |
| Product       | Specific product sold          |
| Quantity Sold | Number of units sold           |
| Unit Price    | Average realised selling price |
| Sales Value   | Quantity Sold x Unit Price     |

Because bargaining is common at the store, the recorded unit price represents the **average realised selling price** rather than a fixed printed MRP.

---

## Methodology

The analysis follows a structured pipeline:

**Data Collection -> Data Cleaning -> Feature Engineering -> Descriptive Analysis -> Aggregation -> Analytical Techniques -> Insights -> Recommendations**

### 1. Data Cleaning and Preparation

The data was prepared by:

* Standardising product and category names
* Handling incomplete or inconsistent records
* Standardising dates
* Validating numerical fields
* Recalculating sales values
* Detecting manual-entry errors
* Creating Low, Medium, and High price bands

### 2. Descriptive Analysis

Sales were analysed across:

* Categories
* Products
* Months
* Quantity sold
* Revenue
* Price bands

### 3. Analytical Techniques

The project applies:

* **ABC Analysis** - revenue-based inventory classification
* **FSN Analysis** - fast, slow, and non-moving product classification
* **Pareto Analysis** - revenue concentration
* **Price Band Analysis** - low, medium, and high price segments
* **Seasonal and Trend Analysis** - monthly demand patterns
* **Conceptual EOQ, Reorder Point and Safety Stock models**

---

## Key Findings

### Revenue Concentration

ABC analysis showed that revenue is highly concentrated among a relatively small number of products.

The top four products were:

1. **Necklace**
2. **Handbags**
3. **Clutches**
4. **Wallets**

Together, these products contributed approximately **52.86% of total revenue**.

This indicates that maintaining adequate availability of high-value products is important for protecting revenue.

### Product Movement

Low-priced products such as **Hair Clips, Scrunchies, and Hair Bands** showed high sales volume and contribute to consistent daily cash flow.

At the same time, premium products such as **Necklaces, Handbags, and Clutches** contribute disproportionately to revenue.

Therefore, quantity sold and revenue contribution do not necessarily point to the same products.

### Seasonal Demand

**November recorded the highest sales**, influenced by the festival and wedding season.

The analysis indicates a gradual increase in demand from:

**September -> October -> November**

This suggests that inventory should be built up progressively before peak-demand periods.

### Price Bands

The analysis divides realised selling prices into:

* **Low Price Band** - budget/basic variants
* **Medium Price Band** - regular variants
* **High Price Band** - premium/designer variants

Low-priced products generally drive transaction volume, while higher-priced products contribute significantly to revenue.

---

## Recommendations

Based on the analysis, the project recommends:

* Maintain higher stock levels for fast-moving, low-price products.
* Use frequent replenishment for high-volume products.
* Maintain controlled inventory levels for premium products to balance profitability and holding costs.
* Build inventory progressively before festivals and wedding seasons.
* Monitor and clear slow-moving products to reduce capital blockage.
* Give priority to high-value **A-category products**.
* Introduce basic digital record-keeping for future sales and inventory tracking.
* Use historical sales patterns to support future purchasing decisions.

---

## Tools Used

* **Microsoft Excel** - data cleaning, aggregation, analysis and visualisation
* **Google Sheets** - dataset validation and storage
* **Pivot Tables** - category, product and monthly analysis
* **Descriptive Statistics**
* **ABC / FSN / Pareto Analysis**
* **Price Band Analysis**
* **Inventory Management Concepts**

---

## Project Files

### Reports

* [Proposal](./Proposal.pdf)
* [Midterm Submission](./Midterm-Submission.pdf)
* [Final Submission](./Final-Submission.pdf)

### Presentation

* [BDM-P Presentation](./BDM-P-Presentation.pdf)

### Data and Analysis

* [Sringar Saurav Dataset](./Sringar-Saurav-Dataset.xlsx)
* [Sringar Saurav Analysis](./Sringar-Saurav-Analysis.xlsx)
* [Sringar Saurav Analysis 2](./Sringar-Saurav-Analysis-2.xlsx)

---

## Project Outcome

The project transforms manually maintained retail sales information into structured business insights.

The analysis provides the store with a clearer understanding of **which products generate revenue, which products move frequently, how pricing affects sales, and how demand changes across the study period**.

The resulting recommendations are intended to support better inventory planning, reduce stock-outs and overstocking, improve purchasing decisions, and strengthen data-driven decision-making.

---

## Author

**Aditya Anand**
IITM Online BS Degree Program
Indian Institute of Technology Madras

**Roll Number:** 24f2003177
