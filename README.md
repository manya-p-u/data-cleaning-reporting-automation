
# Data Cleaning & Reporting Automation

An automated Python workflow that cleans raw sales data and generates a report — built as an internship project.

## Overview

Raw business data usually has missing values, duplicates, and inconsistent entries. This project takes a raw sales dataset and automatically cleans it, analyzes it, creates charts, and generates a final report — with reusable functions instead of manual fixes.

## Problem Statement

Manually cleaning and reporting on data is slow and error-prone. This project automates that process so it can be repeated easily on new data.

## Dataset

A retail sales transactions dataset with columns like OrderID, OrderDate, Region, ProductCategory, Quantity, UnitPrice, TotalAmount, and PaymentMethod. The raw data intentionally includes missing values, duplicate rows, inconsistent text (e.g. "north" vs "NORTH"), invalid values, and mixed date formats — to demonstrate the cleaning process.

## Technologies Used

- Python (Google Colab)
- Pandas, NumPy
- Matplotlib, Seaborn
- OpenPyXL

## Workflow

Raw Dataset → Data Quality Check → Data Cleaning → Cleaned Dataset → Data Analysis → Visualizations → Automated Report → Output Files

## Data Cleaning Steps

- Removed extra whitespace from text fields
- Standardized inconsistent category names
- Fixed data types (dates, numbers)
- Handled invalid values (negative quantities, zero prices)
- Filled missing values sensibly (median for numbers, most common value for categories)
- Removed duplicate rows

## Output Files

- `cleaned_data.csv` — the cleaned dataset
- `data_quality_report.csv` — missing values and data types, before vs after
- `summary_report.csv` — row counts and key statistics
- `final_report.html` — full report with charts and insights
- `visualizations/` — all generated charts

## Key Insights

- Insights are generated automatically from the cleaned data (region with highest revenue, top product category, most used payment method, average order value, etc.)
- See `final_report.html` for exact figures

