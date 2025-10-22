## Netflix Movies Data Analysis 📊🍿

This project involves exploratory data analysis (EDA) on a Netflix movies dataset. The aim is to extract meaningful insights about movie genres, popularity, release trends, and ratings.

## Dataset

The dataset mymoviedb.csv contains information about Netflix movies including:

Movie title

Genre(s)

Release date

Popularity score

Average vote

Other metadata like overview, language, and poster URL (which were later removed during cleaning)

## Libraries Used

pandas: Data manipulation and cleaning

numpy: Numerical operations

matplotlib: Data visualization

seaborn: Advanced plotting and visualizations

## Data Cleaning & Preprocessing

Converted Release_Date to datetime and extracted only the year.

Dropped unnecessary columns: Overview, Original_Language, Poster_Url.

Categorized Vote_Average into labels: not_popular, below_avg, average, popular.

Removed missing values.

Split multiple genres into separate rows for easier analysis.

Converted Genre column to categorical type.

## Exploratory Data Analysis

Genre Distribution: Visualized the most frequent genres.

Vote Distribution: Checked which movies fall into different popularity categories.

Most and Least Popular Movies: Identified movies with the highest and lowest popularity scores.

Release Year Trends: Observed which years had the most movies released.

## Key Insights

Certain genres dominate the Netflix catalog.

Most movies fall into the average vote category.

Popularity varies significantly among titles, highlighting a few standout hits.

Release trends indicate production spikes in specific years.
