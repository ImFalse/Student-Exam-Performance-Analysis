# Student Exam Performance Analysis with Python & Pandas

## Overview
This project analyzes student exam performance to understand how demographic and educational factors
impact academic outcomes. Using Python and pandas, the project explores relationships between test
preparation, parental education, and exam scores, and builds a simple predictive model to identify
high-performing students.

## Dataset
File: `StudentsPerformance.csv`

Columns:
- gender
- race/ethnicity
- parental level of education
- lunch
- test preparation course
- math score
- reading score
- writing score

## Business Questions
- Do students who complete test preparation perform better?
- Are there performance gaps by gender or race/ethnicity?
- Does parental education level correlate with student outcomes?
- Which factors best predict high-performing students?

## Tools Used
- pandas, numpy
- matplotlib, seaborn
- scikit-learn
- Jupyter Notebook

## Project Workflow
1. Data loading and validation
2. Data cleaning and feature engineering
3. Exploratory data analysis (EDA)
4. Correlation analysis
5. Predictive modeling using logistic regression

## How to Run

```bash
# Install required packages
pip install -r requirements.txt

# Launch Jupyter notebook
jupyter notebook