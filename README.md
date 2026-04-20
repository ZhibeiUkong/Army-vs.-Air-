# Army-vs.-Air-
2025 Army vs. Air Force SBIR/STTR Award Explorer
# Defense Innovation Award Explorer

## Overview
This project is a lightweight Python application built in Google Colab to visualize and analyze structured award data from two U.S. defense branches: the Army and the Air Force.

The application uses two CSV files containing 2025 award records and compares the two branches by:
- number of awards
- total award funding
- average award amount
- phase distribution
- state distribution
- monthly award trends

It also includes a simple filtering function so users can explore the data by branch, phase, or state.

## Purpose
The purpose of this application is to turn structured government award data into a more understandable and useful form. Instead of reading raw CSV files directly, users can use this app to quickly identify patterns and differences between Army and Air Force innovation funding.

This project demonstrates how an existing information structure can be used to answer practical questions and generate insights.

## Data Source
This project uses two structured CSV datasets from a previous assignment:

- `awards_search_1776103033.csv`
- `awards_search_1776103050.csv`

These files contain award information related to Army and Air Force innovation or procurement activity in 2025.

## Information Structure Used
The project uses **CSV** as its main information structure.

CSV is appropriate for this project because:
- it stores tabular structured data clearly
- it is easy to load into Python with pandas
- it supports filtering, aggregation, and visualization
- it is portable and commonly used in data analysis workflows

The application reads the two CSV files, combines them into one dataset, cleans important fields, and uses the data for comparison and visualization.

## Features
This application includes the following features:

1. Upload and read two CSV files in Google Colab  
2. Clean and combine Army and Air Force award data  
3. Generate summary statistics for each branch  
4. Visualize award counts  
5. Visualize total and average award amounts  
6. Compare phase distribution  
7. Compare top states by award count  
8. Show monthly award trends  
9. Filter award records by branch, phase, or state  

## Libraries Used
The project uses the following Python libraries:
- pandas
- plotly

Install them in Colab with:

```python
!pip install pandas plotly
