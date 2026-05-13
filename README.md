# ConnectaTel Customer Usage Analysis 📊

## Project Overview

This project analyzes customer behavior and usage patterns for **ConnectaTel**, a telecommunications company offering different mobile plans.

The main objective of this analysis was to:
- identify customer segments,
- understand usage behavior,
- detect outliers and unusual consumption patterns,
- and generate actionable business insights for future commercial decisions.

The project includes:
- data cleaning,
- exploratory data analysis (EDA),
- customer segmentation,
- visualizations,
- and executive business insights.

---

# Notebook Access ▶️
This project was developed using Google Colab and can be opened directly as a Jupyter Notebook (`.ipynb`) file.

Run the notebook cells sequentially to reproduce the full analysis workflow
---

# Datasets Used

## `plans`
Contains information about the mobile plans offered by ConnectaTel.

### Main columns:
- `plan`
- included messages
- included call minutes
- pricing information

This dataset was mainly used as a reference during the exploratory analysis to better understand plan structures, compare customer usage against plan limits, and support business insights related to consumption behavior and plan optimization.

## `users`
Contains customer demographic and subscription information.

### Main columns:
- `user_id`
- `age`
- `city`
- `plan`
- `registration_date`
- `churn_date`

---

## `usage`
Contains customer interaction history.

### Main columns:
- `id`
- `user_id`
- `type` (`call` or `text`)
- `duration`
- `length`
- `date`

---

# Project Workflow

## 1. Data Exploration
- Initial inspection of datasets
- Review of dimensions and data types
- Identification of relationships between tables

---

## 2. Data Cleaning
Main cleaning actions included:
- replacing invalid city values (`?`, empty spaces) with `NaN`,
- replacing `-999` age sentinels using the median age,
- converting invalid future dates to `NaT`,
- reviewing missing values and outliers,
- validating structural missing values in `duration` and `length`.

---

## 3. Missing Values Analysis
A detailed analysis was performed to understand whether missing values were random or structurally generated.

The project identified that:
- `duration` is missing for text messages,
- `length` is missing for calls.

These values were classified as:
- **MNAR (Missing Not At Random)**

because they depend directly on the interaction type.

---

# 4. Feature Engineering & Aggregation

The `usage` dataset was aggregated by `user_id` to create customer-level behavioral metrics.

New variables included:
- total messages,
- total calls,
- total call minutes.

The aggregated table was later merged with the `users` dataset to build a consolidated customer profile.

---

# 5. Exploratory Data Analysis (EDA)

The analysis focused on:
- age distribution,
- message usage,
- call frequency,
- call duration,
- customer segmentation,
- usage distribution by plan.

Visualizations included:
- histograms,
- boxplots,
- countplots.

---

# 6. Customer Segmentation

Two custom segmentations were created using conditional logic.

## Usage Segmentation
- Low Usage
- Medium Usage
- High Usage

## Age Segmentation
- Young
- Adult
- Older Adult

---

# Key Insights 🔍

## Customer Segments
Most users belong to the **Adult** segment, followed by **Older Adults**, while the **Young** segment represented the smallest proportion of customers.

This distribution remained relatively stable across both plans.

---

## Usage Patterns
Most users were classified as:
- **Medium Usage**

while High Usage and Low Usage groups represented smaller proportions.

Message consumption was surprisingly low compared to the limits included in both plans:
- Basic plan users consumed around **5.5%** of their available messages.
- Premium plan users consumed around **1.1%** of their available messages.

---

## Outliers
The strongest outliers appeared in:
- `total_call_minutes`

This suggests the existence of a smaller group of users with significantly higher communication needs.

One possible hypothesis is that some customers may use personal phone lines for freelance work, independent businesses, or work-related communication.

---

# Business Recommendations 💡

## Commercial Recommendations
- Reevaluate the structure of messaging benefits included in current plans.
- Explore specialized plans for high call-minute users.
- Develop loyalty strategies focused on adult customers.
- Investigate heavy call users as a potential high-value segment.

---

## Data Quality Recommendations
- Implement validation processes during data collection.
- Standardize categorical variables such as `city`.
- Improve missing value handling protocols.
- Prevent future sentinel values and invalid dates.

---

# Tools & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

---

# Reproducibility Guide

To reproduce this analysis:
- use the provided datasets,
- run the notebook in order,
- avoid skipping cleaning steps,
- and ensure all required libraries are installed.

The workflow was designed sequentially, meaning later sections depend on previous preprocessing and feature engineering steps.

---

# Project Status

✅ Data cleaning completed  
✅ Exploratory analysis completed  
✅ Customer segmentation completed  
✅ Executive insights completed  

---

# Author
Julieth Canon Lara

Data Analytics - TripleTen Latam - Bootcamp Project 
