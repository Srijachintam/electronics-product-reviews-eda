# Exploratory Data Analysis (EDA)

## Project Overview

This project performs Exploratory Data Analysis on an electronics product reviews dataset using Python, Pandas, and Matplotlib.

The goal is to understand the dataset, identify patterns and trends, analyze customer ratings and recommendations, explore helpful votes, and summarize useful insights and recommendations.

## Dataset

The dataset contains electronics product review information such as:

- Brand
- Product name
- Review rating
- Recommendation status
- Helpful votes
- Review date
- Review text

Dataset size:

- 7,299 rows
- 27 columns

## Dataset

The original dataset is not included in this repository because of its large file size.

## Data Source

The dataset used in this project is the **Amazon and Best Buy Electronics** dataset provided by **Datafiniti**.

Source: Kaggle – Datafiniti, *Amazon and Best Buy Electronics*

The dataset contains over 7,000 customer reviews for approximately 50 electronic products collected from websites such as Amazon and Best Buy.

To run the notebook, download the dataset separately and place it in the same folder as the notebook.

## Tools Used

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## EDA Steps

The analysis includes:

- Loading and understanding the dataset
- Checking dataset shape and column names
- Data type inspection using `df.info()`
- Statistical summary using `df.describe()`
- Duplicate row checking
- Missing-value analysis
- Rating distribution analysis
- Histogram and boxplot analysis
- Top brands by review count
- Top products by review count
- Recommendation status analysis
- Average rating by recommendation status
- Helpful-vote analysis
- Rating vs helpful-vote relationship
- Average rating by brand
- Review activity over time
- Review-text length analysis
- Correlation analysis
- Final findings and recommendations

## Key Insights

- The average customer rating is approximately 4.37 out of 5.
- The median rating is 5 out of 5.
- Five-star reviews are the most common.
- Customer feedback is generally positive.
- Recommended reviews have a much higher average rating than non-recommended reviews.
- Review volume is concentrated among a limited number of brands and products.
- Most reviews receive very few helpful votes.
- Rating and helpful votes have almost no linear relationship.
- Review activity changes significantly across years.
- Brand comparisons should consider both average rating and number of reviews.

## Recommendations

- Use both star rating and recommendation status to evaluate customer satisfaction.
- Study low-rated and non-recommended reviews to identify product problems.
- Compare brands using both average rating and review count.
- Do not use helpful votes as a direct measure of customer satisfaction.
- Review highly helpful comments separately to identify useful customer feedback.
- Be careful when comparing yearly trends because review volume is uneven.
- Improve missing-data completeness for future analysis.

## Project Files

Exploratory-Data-Analysis/
|
|-- DatafinitiElectronicsProductData.csv
|-- Electronics_EDA.ipynb
|-- EDA_Report_Electronics_Product_Reviews.pdf
|-- README.md
```

## How to Run the Project

1. Download or clone the repository.
2. Make sure Python and Jupyter Notebook are installed.
3. Keep the CSV dataset and notebook in the same folder.
4. Open the notebook:

```bash
jupyter notebook
```

5. Open `Task5_Electronics_EDA_Fully_Tested.ipynb`.
6. Run the notebook cells from top to bottom.

## Conclusion

The analysis shows that electronics product reviews in this dataset are mostly positive. Recommendation status has a strong relationship with customer ratings, while helpful votes appear to represent review engagement rather than satisfaction.

The project demonstrates a beginner-friendly EDA workflow using Pandas and Matplotlib, with clear charts, insights, findings, and recommendations.
