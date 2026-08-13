# Netflix_EDA-

# Netflix EDA – Exploratory Data Analysis

##  Project Overview

This project focuses on performing **Exploratory Data Analysis (EDA)** on a Netflix Movies and TV Shows dataset.

The main purpose is to understand the dataset, clean the data, explore different variables, identify patterns and trends, and present meaningful insights using visualizations.

##  Objective

The objective of this EDA project is to:

- Understand the structure and features of the dataset.
- Identify and handle missing values and data-quality issues.
- Explore individual variables using univariate analysis.
- Study relationships between variables using bivariate analysis.
- Analyze multiple variables using multivariate analysis.
- Identify important patterns, trends, and insights from the data.

##  Dataset

The dataset contains information about **8,807 Netflix titles** and **12 features**, including:

- Type
- Title
- Director
- Cast
- Country
- Date Added
- Release Year
- Rating
- Duration
- Genre
- Description

##  Data Cleaning

The following steps were performed before analysis:

- Checked the dataset structure and data types.
- Checked and handled missing values.
- Checked for duplicate records.
- Converted `date_added` into a date format.
- Extracted year and month from the date.
- Separated movie duration from TV Show seasons.
- Cleaned categorical and text-based data.

##  Analysis Performed

### Univariate Analysis
- Movies vs TV Shows
- Rating distribution
- Release year distribution
- Top countries
- Top genres
- Movie duration
- TV Show seasons
- Top actors and directors

### Bivariate Analysis
- Type vs Rating
- Type vs Country
- Release Year vs Type
- Movie Duration vs Rating
- Added Year vs Type

### Multivariate Analysis
- Added Year × Type
- Added Year × Type using heatmap
- Release Year × Added Year × Type
- Rating × Type × Added Year

##  Key Findings

- Movies are more common than TV Shows in the dataset.
- The United States contributes the largest amount of content.
- TV-MA is one of the most common ratings.
- Most movies have a duration around the typical feature-film length.
- Most TV Shows have a relatively small number of seasons.
- Netflix contains content from a wide range of countries, genres, and release years.
- TV Shows became more noticeable in the later years of the dataset.

##  Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

##  Project Files

- `Netflix_EDA.ipynb` – Complete EDA notebook
- `netflix_titles.csv` – Dataset
- `README.md` – Project documentation

## 📝 Conclusion

This EDA provides an overview of Netflix's content and highlights important patterns related to content type, ratings, countries, genres, release years, and duration. It also helped in understanding how the Netflix catalog has changed over time.

## 👤 Author
CHANDRA JALAL (DATA SCIENTIST)








**Chandra Jalal**  
Data Science Student
