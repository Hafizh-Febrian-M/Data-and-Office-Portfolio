# Segment-Based Performance Analysis of Bicycle Sales


## Description
This project presents a segment-based analysis of bicycle sales performance using transactional data from multiple store locations. The goal is to explore trends, identify high- and low-performing segments, and provide strategic insights to optimize sales and revenue.

The analysis examines customer preferences and revenue contributions across bicycle models, store locations, customer gender, price categories, age groups, and yearly trends, offering a clear understanding of what drives performance in different market segments.

By leveraging Python for data processing and Power BI for interactive dashboards, this project transforms raw data into actionable business insights. It highlights how product diversification and geographical store expansion have contributed to a balanced distribution of sales, while also revealing dominant patterns that can inform future business strategies.

**Note:** Data from 2024 was excluded because it covers only up to Q3 and does not represent a complete sales year.


## Methodology
The analysis was conducted through a structured and iterative data analytics workflow to ensure a comprehensive understanding of bicycle sales performance. The key stages of the methodology are as follows:

- **Data Understanding**

    Initial exploration of the dataset structure, data types, and relationships between key variables.

- **Data Quality Check**

    Identification of anomalies such as missing values, duplicates, inconsistent formatting, and unusual patterns across relevant fields.

- **Data Cleaning**

    Resolution of identified data issues to ensure consistency, accuracy, and readiness for analysis.

- **Feature Engineering**

    To enhance analytical depth, three additional columns were created:

    - Revenue: calculated by multiplying Price by Quantity, representing the total income per transaction.
    - Price Label: a categorical variable derived from the Price column using frequency-based binning, classifying products into Cheap ($200–$1,799), Middle ($1,800–$3,399), and Expensive ($3,400–$4,999) segments.
    - Age Group: created by grouping customer ages into four segments (Youth, Young Adults, Adults, Seniors), enabling the analysis of sales trends across age demographics.

- **Exploratory Data Analysis (EDA)**

    Visual exploration of trends and distributions using plots and summaries to uncover patterns in customer behavior, product preferences, and store performance.

- **Insight Search (Data Analysis)**

    In-depth query-based analysis to answer specific business questions related to product models, store locations, gender-based purchasing behavior, price categories, age groups, and yearly performance trends.

- **Data Visualization**

    Two levels of visualization were applied:

    - Basic plots during the EDA stage (within Jupyter Notebook).
    - Interactive dashboards developed using Power BI for dynamic exploration of key metrics and insights.

- **Insight Documentation**

    Key findings from the analysis are compiled and summarized in a PowerPoint document, designed to complement the dashboard and provide a concise and accessible overview of the results.


## Tools Used
- Python 3.13.1
- Jupyter Notebook
- Visual Studio Code
- Power BI
- PowerPoint


## Dataset
- **Data Source:** [Bike Sales Data of 100k](https://www.kaggle.com/datasets/jayavarman/bike-sales-data-of-100k)
- **Author:** Jayavarman
- **License:** CC0: Public Domain


## Author
**Hafizh Febrian Muhaemin**

[LinkedIn](https://www.linkedin.com/in/hafizh-febrian-muhaemin-550502358/)