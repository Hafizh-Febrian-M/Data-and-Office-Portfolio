# Supermarket Customer Segmentation with RFM Analysis and K-Means Clustering


## Description
This project focuses on customer segmentation using RFM (Recency, Frequency, Monetary) analysis combined with K-Means clustering to uncover meaningful insights into purchasing behavior. The objective is to identify distinct customer segments, evaluate their contribution to overall sales, and derive actionable insights that can support strategic business decisions such as targeted marketing, retention strategies, and revenue optimization.

The analysis begins by calculating RFM metrics for each customer and applying K-Means clustering to form data-driven segments. From these segments, a series of business questions were formulated to explore purchasing patterns, seasonal behaviors, product preferences, and revenue contributions. The findings were further enhanced through clear data storytelling and visualizations, allowing for intuitive interpretation of customer behavior across different segments.

Ultimately, this project highlights how data-driven segmentation can reveal critical differences in customer value, loyalty, and sensitivity to pricing, enabling businesses to design more effective and personalized engagement strategies.


## Methodology

- **Importing Libraries and Loading Data**

    Python was utilized as the primary tool for analysis, supported by libraries such as pandas for data manipulation, matplotlib and seaborn for visualization, and scikit-learn for clustering. The dataset was imported into a structured format to enable further analysis.

- **Data Understanding**

    An initial exploration was conducted using df.info() and df.describe() to assess the structure, data types, and basic statistical distributions. This step provided a preliminary understanding of the dataset and guided the identification of key variables for RFM analysis.

- **Data Quality Check**

    A systematic review was performed to detect anomalies, including missing values, duplicate records, and outliers. These checks ensured that data irregularities were identified before analysis.

- **Data Cleaning and Dataset Modification**

    Data quality issues were addressed by removing null values, duplicates, and outliers. Additionally, modifications were made to create new features (e.g., Revenue, PriceCategory) that supported deeper analysis and customer segmentation.

- **RFM Analysis and Clustering**

    RFM (Recency, Frequency, Monetary) metrics were calculated for each customer. The data was standardized to ensure equal weight across variables, followed by log transformation to reduce skewness. K-Means clustering was applied to segment customers, with the optimal number of clusters determined using the Elbow Method. After clustering, each segment was labeled for interpretability.

- **Business Questions and Insights Generation**

    Business questions were formulated after customer segments were established. These questions were designed to uncover actionable insights about customer behavior, spending patterns, and segment-specific characteristics.

- **Dashboard Creation (Power BI)**

    A Power BI dashboard was developed to highlight sales patterns and customer segments through clear visualizations. This served as a visual complement to the analysis, providing a high-level overview of customer insights.

- **Reporting (PowerPoint)**

    Key findings and insights were consolidated into a PowerPoint presentation, focusing on storytelling and business relevance. This step highlighted the most important results for decision-making and strategic consideration.


## Tools Used
- Python 3.13.1
- Jupyter Notebook
- Visual Studio Code
- Power BI
- PowerPoint


## Dataset
- **Data Source:** [Supermarket Dataset](https://www.kaggle.com/datasets/saurabhbadole/supermarket-data)
- **Author:** Saurabh Badole
- **License:** [MIT License](https://opensource.org/license/mit/)


## Author
**Hafizh Febrian Muhaemin**

[LinkedIn](https://www.linkedin.com/in/hafizh-febrian-muhaemin-550502358/)