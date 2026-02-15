# Advanced_Excel_Project_using_IMDB_Data

## Analysis Steps and Process

## 1. Data Cleaning and Preprocessing
Data cleaning is the most important step before performing any analysis. In this project, unnecessary columns that do not contribute to the analysis are removed. Rows containing null or missing values in critical columns such as `budget`, `gross`, `imdb_score`, `title_year`, and `director_name` are either dropped or handled appropriately. Data types are corrected where required, and duplicate movie records are removed to ensure data consistency and accuracy.

---

## 2. Profit Calculation
A new column named `profit` is created to evaluate the financial success of each movie. The profit is calculated as the difference between the `gross` and `budget` columns:
  
**profit = gross − budget**

Only movies with valid budget and gross values are considered for this calculation.

---

## 3. Movies with the Highest Profit
Movies are sorted in descending order based on the `profit` column to identify the most profitable films. A scatter plot is created with `budget` on the x-axis and `profit` on the y-axis. This visualization helps in identifying outliers, such as movies with low budgets but exceptionally high profits.

---

![imdb](imdb_img.png)

## 4. IMDb Top 250 Movies Identification
A new column named `IMDb_Top_250` is created to store the top 250 movies based on IMDb ratings. The selection criteria include:
- Highest `imdb_score`
- `num_voted_users` greater than 25,000  
This ensures that only highly rated and widely voted movies are included.

---

## 5. Ranking the IMDb Top 250 Movies
A new column called `Rank` is added to rank the IMDb Top 250 movies from 1 to 250. The ranking is assigned based on descending IMDb scores, making it easy to compare and identify the best-performing movies.

---

## 6. Identification of Top Foreign Language Films
From the IMDb Top 250 list, movies that are not in the English language are filtered and stored in a new column called `Top_Foreign_Lang_Film`. This step highlights internationally acclaimed films and recognizes global cinema contributions.

---

## 7. Best Directors Analysis
The dataset is grouped using the `director_name` column, and the mean IMDb score for each director is calculated. Directors are then sorted based on:
1. Highest average IMDb score
2. Alphabetical order in case of ties  
The top 10 directors are stored in a new column named `top10director`.

---

## 8. Popular Genres Analysis
The `genres` column is analyzed to identify the most popular genres. Each genre is separated and counted to determine how frequently it appears across movies. This analysis provides insights into audience preferences and dominant movie genres.

---

## 9. Critic-Favorite and Audience-Favorite Actors
Three new columns—`Meryl_Streep`, `Leo_Caprio`, and `Brad_Pitt`—are created by extracting movies where these actors appear as lead actors using the `actor_1_name` column. All extracted rows are appended into a single column called `Combined`. The data is grouped by `actor_1_name`, and the mean of `num_critic_for_reviews` and `num_users_for_review` is calculated to identify critic-favorite and audience-favorite actors.

---

## 10. Decade-Wise Audience Trend Analysis
A new column named `decade` is created based on the `title_year` of each movie (e.g., 1995 → 1990s). The data is grouped by decade, and the total number of voted users is calculated for each decade. The result is stored in a new dataframe called `df_by_decade`. A bar chart is used to visualize the change in audience engagement across different decades.

---
