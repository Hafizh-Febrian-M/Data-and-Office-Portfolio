# Sentiment Analysis of Laptop Reviews using Machine Learning


## Description
This project focuses on sentiment analysis of English laptop reviews obtained from Kaggle. The primary objective is to extract customer feedback insights that can support business decision-making. The workflow covers text preprocessing, sentiment labeling, model training, and evaluation. A Support Vector Machine (SVM) model was selected as the final classifier due to its reliable performance in capturing sentiment patterns.

The analysis highlights how sentiment classification can reveal customer perceptions, enabling businesses to identify strengths, address common concerns, and improve overall customer satisfaction. Visualizations such as sentiment distribution and word clouds further illustrate the most frequent expressions in positive, negative, and neutral reviews.


## Methodology
- **Importing Libraries and Load Data**

    - Used Python libraries such as pandas, numpy, matplotlib, seaborn, scikit-learn, and nltk.
    - Loaded dataset containing laptop sales and customer reviews.

- **Data Understanding**

    - Explored dataset structure, variables, and distributions to gain initial insights.
    - Focused on review texts and ratings as the main variables for sentiment analysis.

- **Data Quality Check**

    - Checked for missing values and duplicates.
    - Verified consistency of review text column.

- **Data Cleaning and Dataset Modification**

    - Duplicate removal.
    - Null handling.
    - Regex-based text cleaning (removal of emojis, special characters, etc.).
    - Text normalization (lowercasing, stopwords removal).
    - Dropped irrelevant columns (e.g., number of ratings).

- **Sentiment Label Creation**

    - Created sentiment labels (positive, neutral, negative) based on rating column.
    - Provided structured target variable for supervised learning.

- **Feature Extraction from Text**

    - Applied TF-IDF vectorization to convert review text into numerical features.

- **Train-Test Split**

    - Split dataset into training and testing sets for evaluation.

- **Model Selection and Evaluation**

    - Evaluated multiple models: Logistic Regression, Naive Bayes, Random Forest, and Support Vector Machine (SVM).
    - Compared precision, recall, and F1-score across models.
    - Identified SVM as the most suitable model.

- **Final Model Training and Prediction**

    - Trained the final Linear SVC model on the full dataset.
    - Implemented prediction function to classify new incoming reviews.

- **Model Performance Reporting and Data Visualization**

    - Visualized model performance using classification metrics.
    - Generated word clouds to highlight most frequent positive and negative terms.
    - Created bar and line charts to show sentiment distribution and trends.


## Tools Used
- Python 3.13.1
- Jupyter Notebook
- Visual Studio Code
- Power BI
- PowerPoint


## Dataset
- **Data Source:** [Laptop reviews dataset(flipkart)](https://www.kaggle.com/datasets/gitadityamaddali/flipkart-laptop-reviews)
- **Author:** sublimE009
- **License:** [MIT License](https://opensource.org/license/mit/)


## Author
**Hafizh Febrian Muhaemin**

[LinkedIn](https://www.linkedin.com/in/hafizh-febrian-muhaemin-550502358/)