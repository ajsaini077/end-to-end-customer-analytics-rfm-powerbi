# Customer Analytics & RFM Analysis Dashboard

An end-to-end Business Intelligence project demonstrating how SQL, Python, and Power BI can transform transactional data into actionable customer and revenue insights.

**Business Case:** BrambleWick Gifting (Fictional Retail Business)

---

## Project Overview

This project focuses on customer behavior analysis, revenue performance, customer segmentation, and churn monitoring. The workflow starts with raw transactional data, cleans and transforms it using SQL and Python, and delivers an interactive Power BI dashboard for executive decision-making.

## Technology Stack

* **SQL** – Data cleaning, filtering, and preparation
* **Python (Pandas)** – Data extraction, transformation, and RFM scoring
* **Power BI** – Data modeling, DAX measures, and interactive dashboard visualization
* **Excel** – Intermediate data validation and export

## Project Workflow

1. **Data Cleaning (SQL)**
   * Cleaned and standardized raw transactional records.
   * Aggregated and structured data for customer-level analysis.
2. **Data Processing (Python)**
   * Used Pandas to extract and transform cleaned datasets.
   * Calculated Recency, Frequency, and Monetary (RFM) metrics.
   * Assigned RFM scores and categorized customers into behavioral segments.
3. **Dashboard Development (Power BI)**
   * Connected the processed dataset and built the data model.
   * Created dynamic DAX measures for retention, churn, and revenue trends.
   * Designed two interactive analytical report pages.

## Dashboard Pages

### 1. Business Overview
* **KPIs:** Total Customers, Total Revenue, Average Customer Amount, Churned Percentage
* **Visuals:** Revenue Retention by Segment, Revenue by Churn Status & Segment, Monthly & Quarterly Revenue Trends

### 2. RFM Analysis
* **KPIs:** Customer Count by Segment, Total Revenue by Segment, Average RFM Scores, Average Customer Value by Segment
* **Visuals:** Monthly & Quarterly Churn Trends

## Customer Segmentation

Customers are grouped into six actionable tiers based on their RFM scores:
* **Champions** – Bought recently, buy often, and spend the most
* **Loyal** – Spend good money consistently and respond well to promotions
* **New** – Bought most recently, but not frequently
* **Needs Attention** – Above-average recency, frequency, and monetary values, but haven't purchased very recently
* **At Risk** – Spent big money and purchased often, but a long time ago
* **Lost** – Lowest recency, frequency, and monetary scores

## Project Demo

https://github.com/ajsaini077/end-to-end-customer-analytics-rfm-powerbi/raw/main/Preview/Demo%20Video.mp4

## Project Screenshots

### Business Overview
![Business Overview](Preview/Business%20Overview.png)

### RFM Analysis
![RFM Analysis](Preview/RFM%20Analysis.png)

## Key Business Objectives

* Understand customer purchasing behavior and lifecycle stages.
* Identify high-value customer segments to prioritize retention efforts.
* Monitor customer churn rates across monthly and quarterly intervals.
* Analyze revenue performance over time to support data-driven business decisions.

## Repository Structure

```text
├── BrambleWick Gifting Analytics/   # SQL scripts, Python notebooks, and Power BI (.pbix) files
├── Preview/                         # Dashboard screenshots and walkthrough demo video
└── README.md                        # Project documentation
