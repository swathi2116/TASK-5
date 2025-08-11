# Titanic Dataset — Exploratory Data Analysis (EDA)
## Overview
This project explores the Titanic dataset (train.csv) to identify patterns, relationships, and factors influencing passenger survival.
The analysis uses statistical summaries and data visualizations to extract actionable insights.

# Dataset Details
Rows: 891

Columns: 12

Target Variable: Survived (0 = Did Not Survive, 1 = Survived)

Key Features: Passenger Class, Sex, Age, Fare, Cabin, Embarked, SibSp, Parch

Missing Data: Age (~20%), Cabin (~77%), Embarked (2 records)

# Analysis Workflow
## Data Loading & Inspection

.info(), .describe(), and missing value analysis.

## Univariate Analysis

Histograms and boxplots for numerical features.

Count plots for categorical features.

## Bivariate Analysis

Survival by Class & Sex (grouped bar charts).

Age/Fare vs Survival (boxplots).

## Multivariate Analysis

Pairplots, scatter plots with color encoding for survival.

## Survival Proportion

Pie chart showing survival vs non-survival rates.

# Key Insights
## Observations from Visuals
Age: Bell-shaped distribution; peak between 20–30 years; few children and elderly.

Fare: Strong right skew; most fares below 20; some high-fare outliers.

Sex: Females had a much higher survival rate in all classes.

Class: Higher class → higher survival rate; 3rd class had lowest rates.

Interaction: Being female in a higher class gave the highest survival odds.

Scatter Plot: Survivors clustered in high-fare, low-class zones; children had better chances.

Pie Chart: ~62% did not survive, 38% survived.

# Summary of Findings
Survival rate 38%; higher for females & first-class passengers.

Sex was the strongest survival predictor (female survival rate ~4× male).

Pclass strongly affected survival; 1st class highest, 3rd lowest.

Age mattered — children had better survival chances.

Fare positively correlated with survival.

Missing Data: Cabin (~77%) & Age (~20%) need handling.

# Tools & Libraries
Google Colab — Code execution & visualization

Python Libraries:

Pandas

NumPy

Matplotlib

Seaborn

SciPy

# Project Files
titanic_eda_findings.pdf — Final PDF report with visual observations & summary.

Visualization Screenshots — Histograms, bar plots, scatter plots, pie charts.

train.csv — Original Titanic dataset.
