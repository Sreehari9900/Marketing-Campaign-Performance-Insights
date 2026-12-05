# 📊 Marketing Campaign Performance Insights

An exploratory data analysis project focused on evaluating digital
marketing campaign performance across campaign types, channels, customer
segments, languages, time periods, and locations. The analysis uses
Python to explore campaign metrics and create visualizations that can
help identify patterns related to conversion rates, acquisition costs,
engagement, and return on investment (ROI).

## 🎯 Project Objective

Digital marketing teams need to understand which campaigns and channels
perform effectively so they can make better decisions about future
marketing strategies.

This project explores campaign data to: - Compare campaign performance
using conversion rate, acquisition cost, engagement score, and ROI. -
Examine how campaign type and marketing channel relate to audience
engagement and conversion. - Explore customer segments, target
audiences, and language-based performance. - Analyze campaign trends
over time and differences across geographic locations. - Investigate
relationships between campaign metrics, including acquisition cost and
ROI, and clicks and impressions.

## 🗂️ Dataset

The project uses the **Marketing Campaign** dataset, loaded directly
from the following CSV source:

[Download / View
Dataset](https://raw.githubusercontent.com/ArchanaInsights/Datasets/main/marketing_campaign.csv)

The dataset includes campaign identifiers and attributes, audience and
channel information, performance metrics, and date and location fields.

### Key Columns

  -----------------------------------------------------------------------
  Column                              Description
  ----------------------------------- -----------------------------------
  `Campaign_ID`                       Unique identifier for each campaign

  `Company`                           Organization running the campaign

  `Campaign_Type`                     Type of marketing effort, such as
                                      email, social media, influencer,
                                      display, or search

  `Target_Audience`                   Demographic or audience group
                                      targeted by the campaign

  `Duration`                          Campaign duration in days

  `Channels_Used`                     Platform or medium used to promote
                                      the campaign

  `Conversion_Rate`                   Percentage of impressions or leads
                                      resulting in a desired action

  `Acquisition_Cost`                  Cost incurred to acquire a customer
                                      through the campaign

  `ROI`                               Return on investment

  `Location`                          Geographic area where the campaign
                                      was executed

  `Language`                          Language used in campaign content

  `Clicks`                            Number of clicks generated

  `Impressions`                       Number of times campaign content
                                      was displayed

  `Engagement_Score`                  Score from 1 to 10 representing
                                      campaign engagement

  `Customer_Segment`                  Customer group or category targeted

  `Date`                              Date on which the campaign occurred
  -----------------------------------------------------------------------

## 🛠️ Tools & Libraries

-   **Python** -- analysis and scripting
-   **Pandas** -- data loading, grouping, aggregation, and descriptive
    analysis
-   **Matplotlib** -- chart creation
-   **Seaborn** -- statistical data visualization

## 🔍 Analysis Workflow

### 1. Load the Dataset

-   Read the CSV data into a Pandas DataFrame.

### 2. Descriptive Analysis

-   Preview the first records.
-   Check the number of rows and columns.
-   Review column data types and non-null counts.
-   Generate descriptive statistics for numerical columns.
-   Count unique campaign IDs.
-   Explore unique locations and customer segments.
-   Review the distribution of campaign types and channels.

### 3. Exploratory Data Analysis (EDA) & Visualization

#### Campaign Performance

-   Scatter plot: `Acquisition_Cost` vs. `ROI`.
-   Bar chart: average `Conversion_Rate` by channel and campaign type.
-   Box plot: `Engagement_Score` across campaign types.
-   Bar chart: average `ROI` by company.
-   Heatmap: correlation between `Engagement_Score` and
    `Conversion_Rate`.

#### Customer Segmentation

-   Count plot: target audience distribution.
-   Bar chart: average conversion rate by language and customer segment.
-   Box plot: acquisition cost by customer segment and channel.
-   Bar chart: average conversion rate by language.

#### Channel Effectiveness

-   Bar chart: engagement score by channel and campaign type.
-   Pie chart: total ROI distribution across channels.
-   Scatter plot: clicks vs. impressions, segmented by channel.

#### Time-Based Analysis

-   Histogram: campaign duration distribution.
-   Line chart: conversion rate over time for each company.
-   Line chart: engagement score trend over time.

#### Geographic Analysis

-   Bar chart: average acquisition cost by location.
-   Bar chart: conversion rate by location and target audience.
-   Pie chart: ROI distribution by location.

## 📈 Visualization Highlight

The supplied scatter plot, **"Relationship between Acquisition Cost and
ROI,"** compares acquisition cost with ROI. The plotted observations
show a broad spread of ROI values at lower acquisition costs and a
narrower range of lower ROI values as acquisition cost increases. This
is a visual pattern in the plotted data; it should not be interpreted on
its own as proof that acquisition cost causes ROI to decrease.

![Relationship between Acquisition Cost and ROI](Figure_1.webp)

## ▶️ How to Run the Project

### Prerequisites

-   Python installed
-   VS Code, Jupyter Notebook, or another Python environment
-   Internet connection to load the dataset from the GitHub CSV URL

### Install the Required Libraries

``` bash
pip install pandas matplotlib seaborn
```

### Run the Python Script

1.  Place `Marketing Campaign Performance Insights.py` and
    `Figure_1.webp` in your project folder.
2.  Open the folder in VS Code.
3.  Open the Python script.
4.  Run the script:

``` bash
python "Marketing Campaign Performance Insights.py"
```

The script reads the dataset from the online CSV source and displays the
analysis charts using Matplotlib and Seaborn.

## 📁 Project Structure

``` text
Marketing-Campaign-Performance-Insights/
│
├── Marketing Campaign Performance Insights.py
├── Figure_1.webp
└── README.md
```

## 💡 Potential Business Value

The analysis is intended to support marketing teams in: - Comparing
campaign and channel performance. - Understanding differences in
engagement and conversion across audiences. - Reviewing acquisition-cost
and ROI patterns. - Identifying temporal and geographic variations in
campaign metrics. - Using observed performance patterns to inform future
campaign planning.

## 📝 Notes

-   This repository documents exploratory analysis and visualizations
    implemented in the Python script.
-   The script loads the dataset directly from the source URL; download
    the CSV locally and update the `pd.read_csv()` path if you prefer to
    run the project offline.
-   The visualizations describe patterns in the available dataset and do
    not, by themselves, establish causation.
-   The supplied project materials do not include a separate written set
    of numerical findings or business recommendations; conclusions
    should be drawn from the generated analysis and charts.

------------------------------------------------------------------------

## 👨‍💻 Author

**Y. Srihari**

**Aspring Data Anayst**

**Project:** Marketing Campaign Performance Insights\
**Focus:** Python · Pandas · Matplotlib · Seaborn · Exploratory Data
Analysis
