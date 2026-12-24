
# Zomato Restaurant Data Analysis | Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

## Project Overview 

This project focuses on Exploratory Data Analysis (EDA) of Zomato restaurant data to understand restaurant ratings, customer voting patterns, ordering behaviour, table-booking availability, and dining costs.

The analysis involves inspecting, cleaning, and exploring restaurant records using Python to identify patterns and answer business-related questions that can support better decision-making.

## Objectives

- Analyse restaurant ratings and customer voting patterns.
- Identify popular restaurant categories based on customer votes.
- Examine online and offline ordering behaviour.
- Understand table-booking availability.
- Compare average ratings and dining costs across restaurant types.
- Identify meaningful patterns through data visualization.

## Tools & Technologies

| Tool / Library | Purpose |
|---|---|
| Python | Data analysis and programming |
| Pandas | Data manipulation, cleaning, and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Jupyter Notebook | Interactive analysis environment |

## Dataset Description

The dataset contains **148 restaurant records and 7 columns** representing restaurant details, ratings, customer votes, ordering options, and approximate dining costs.

| Column | Description |
|---|---|
| Restaurant Name | Name of the restaurant |
| Online_Order | Availability of online ordering |
| Book_Table | Availability of table booking |
| Rate | Restaurant rating |
| Votes | Number of customer votes |
| Approx_Cost (For Two People) | Approximate dining cost for two people |
| Listed_In (Type) | Restaurant category, such as Buffet or Dining |

## Data Cleaning & Preparation

The following data preparation steps were performed:

- **Data inspection:** Used `head()`, `info()`, and `describe()` to examine the dataset, understand column details, and review statistical summaries.
- **Data type conversion:** Converted the `Rate` column into a numeric data type to enable numerical analysis.
- **Column standardization:** Converted column names to lowercase for consistency.
- **Column renaming:** Renamed the approximate cost column to `cost_for_two` for easier access and readability.
- **Missing value validation:** Checked for missing values using `isnull()`. No missing values were identified.
- **Duplicate validation:** Checked duplicate records using `duplicated()`. No duplicate records were identified.

Since the missing-value and duplicate checks returned no records, no missing-value imputation or duplicate removal was required.

## Exploratory Data Analysis

The analysis focused on answering the following business questions:

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. What type of restaurant do the majority of customers order from?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Which order mode — online or offline — gets better ratings?
10. Which restaurant types have more offline-ordering records?

### Analysis Techniques

- Used `groupby()` with aggregation functions such as `sum()` and `mean()` to analyse restaurant categories.
- Used `value_counts()` to examine categorical distributions.
- Used `nlargest()` and `sort_values()` to identify restaurants with the highest votes.
- Used `pd.crosstab()` and pivot-table analysis to compare ordering modes across restaurant types.
- Used histograms, bar charts, and scatter plots to explore distributions, comparisons, and relationships.

### Special Analysis Techniques

- **Rating Categorization:** Divided restaurant ratings into ranges to analyse rating distribution using `pd.cut()`.
- **Pivot-Style Analysis:** Used `pd.crosstab()` to compare online and offline ordering across restaurant types.
- **Pivot Table Analysis:** Used `pivot_table()` to summarize data across different categories.
- **Correlation Analysis:** Used scatter plots to explore the relationship between restaurant ratings and customer votes.
- **Distribution Analysis:** Used histograms and box plots to examine rating distributions and compare rating patterns.

## Key Findings

The analysis highlighted the following observations:

- **Table Booking:** 8 out of 148 restaurants (5.4%) offered table booking, while the remaining 140 restaurants (94.6%) did not.
- **Most Voted Restaurant:** Empire Restaurant received the highest number of customer votes, with 4,884 votes.
- **Other Highly Voted Restaurants:** Meghana Foods (1,769 votes), Onesta (908 and 755 votes), and Kabab Magic (672 votes) were among the top five records by votes.
- **Average Dining Cost:** Buffet restaurants recorded the highest average approximate cost for two people, at 671.42.
- **Offline Ordering:** Dining restaurants had the highest number of offline-ordering records, with 77 records.

## Conclusion

This project demonstrates the use of Python-based Exploratory Data Analysis to examine restaurant data and investigate business questions related to ratings, customer votes, restaurant categories, ordering preferences, table booking, and dining costs.

Through data inspection, cleaning, aggregation, and visualization, the analysis provides insights into restaurant patterns and customer preferences while strengthening practical skills in Python and data analysis.

---

**Project Focus:** Data Cleaning | Exploratory Data Analysis | Data Visualization | Business Insights
