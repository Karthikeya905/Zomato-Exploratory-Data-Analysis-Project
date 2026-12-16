# Zomato Exploratory Data Analysis (EDA) project
## Project Overview
This project explores a Zomato restaurant dataset using Python. It
examines restaurant categories, customer votes, ratings, online
ordering, table booking, and approximate cost for two people. Pandas is
used for data preparation and analysis, while Matplotlib and Seaborn are
used for visualizations.
## Objectives
- Inspect the dataset structure and summary statistics.
- Prepare rating values and column names for analysis.
- Check for missing values and duplicate records.
- Compare restaurant categories by votes, record count, average
  rating, and average cost.
- Explore ratings against votes and online-ordering availability.
## Tools and Libraries
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
## Dataset
The CSV dataset contains 148 rows and 7 columns, with each row
representing a restaurant record.

  Column                          Description
  Restaurant Name               Restaurant name
Online_Order                  Online order availability
Book_Table                    Table booking availability
Rate                          Restaurant rating in x/5 format
Votes                         Number of customer votes
Approx_Cost(For Two People)   Approximate cost for two people
Listed_In(Type)               Restaurant category
## Data Cleaning
- Converted ratings from text values such as 4.1/5 to numeric
  values.
- Standardized column names to lowercase.
- Renamed approx_cost(for two people) to approx_cost.
- Checked for missing values and duplicate rows.
- The report records no missing values and no fully duplicated rows.
## Exploratory Data Analysis
The project investigates these ten questions:
1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurant records have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer
   votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common in the dataset?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?
## Key Findings
- Dining is the most common category, representing 110 of 148
  records (74.3%).
- Dining has the highest total customer votes, with 20,363.
- Table booking is available in 8 records (5.4%); 140 records
  (94.6%) do not offer it.
- Empire Restaurant has the highest vote count (4,884), followed
  by Meghana Foods (4,401). Onesta appears twice among the five
  highest-voted records.
- Ratings and votes have a moderate positive correlation (r ≈
  0.49).
- The Other category has the highest average rating (3.91),
  followed by Buffet (3.84), Cafes (3.77), and Dining (3.57).
- The mean rating is 3.63, the median is 3.7, and the mode is
  3.8. Ratings range from 2.6 to 4.6.
- Buffet has the highest average cost for two (671.43), followed
  by Other (668.75), Cafes (545.65), and Dining (357.27).
- Records with online ordering have a higher average rating (3.86)
  than records without online ordering (3.49).
- Dining has the largest number of records without online ordering,
  with 77 records marked No (and 33 marked Yes).
## Conclusion
The analysis identifies Dining as the largest restaurant category and
the category with the highest total votes. Buffet has the highest
average cost for two, while Other has the highest average rating. Table
booking is uncommon in this dataset, and records offering online
ordering have higher average ratings. These findings describe the 148
restaurant records analyzed and should not be generalized to all Zomato
restaurants.
