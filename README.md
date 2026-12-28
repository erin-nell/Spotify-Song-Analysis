# Spotify Song Analysis: Exploring Music Attributes and Streaming Growth

Hi! Welcome to my Spotify song analysis project! I completed this project with a partner as part of my undergraduate data science coursework at Tulane University. We wanted to explore whether a song's musical characteristics could help explain its popularity and predict how its streaming numbers would grow over time.

Music popularity is influenced by a lot of different factors, but we were curious about whether measurable attributes like danceability, speechiness, and valence could tell us anything about a song's success.

## Project Overview

We combined two Spotify datasets from Kaggle, containing information on some of the platform's most-streamed songs in 2023 and 2024.

The datasets included song titles, artists, total stream counts, and various musical attributes. We focused on three attributes in particular:

- **Danceability:** How suitable a track is for dancing based on its musical characteristics.
- **Valence:** How positive or cheerful a song sounds.
- **Speechiness:** How much spoken word a track contains.

Our main goal was to investigate whether these attributes were related to streaming growth between 2023 and 2024.

## Methods

The project involved several stages of data analysis:

- **Data Cleaning:** Loaded, combined, and cleaned the two datasets using Python and pandas, handling missing values and inconsistent data types.
- **Exploratory Data Analysis:** Used summary statistics, visualizations, and correlation analysis to explore relationships between musical attributes and streaming performance.
- **Streaming Growth Analysis:** Compared song stream counts across the two datasets to identify songs with the largest increases in streams and those that maintained popularity.
- **Linear Regression:** Built multiple and simple linear regression models to evaluate whether danceability, valence, and speechiness could predict a song's growth in streams.
- **Model Evaluation:** Compared predictions using Mean Absolute Error (MAE) and R-squared.

## Key Findings

Our analysis found some correlation between musical attributes and streaming growth, but these relationships were not strong enough to accurately predict how a song's streams would grow.

We compared a multiple linear regression model using all three attributes with individual models using one attribute at a time. Across the models, high prediction errors and low R-squared values indicated that these characteristics explained only a small portion of the variation in streaming growth.

This suggests that other factors, such as artist popularity, touring, and social media exposure, likely play a much larger role in determining a song's continued success.

## Repository Contents

| File | Description |
|---|---|
| `Spotify-song-analysis.ipynb` | Jupyter notebook containing the full analysis, data cleaning, visualizations, regression models, and findings. |

## Tools & Technologies

- **Python:** Data analysis and statistical modeling.
- **pandas & NumPy:** Data cleaning and manipulation.
- **Matplotlib & Seaborn:** Data visualization.
- **scikit-learn:** Linear regression and model evaluation.

## Data Sources

Both datasets were obtained from Kaggle:

- [Spotify Songs Streamed 2023 Dataset](https://www.kaggle.com/datasets/abdulszz/spotify-most-streamed-songs)
- [Most Streamed Spotify Songs 2024 Dataset](https://www.kaggle.com/datasets/nelgiriyewithana/most-streamed-spotify-songs-2024)

## Acknowledgments

This project was a fun opportunity to apply statistical and data science methods to something I enjoy outside the classroom. It also reinforced an important lesson in data analysis: finding a relationship between variables does not necessarily mean those variables are strong predictors. Sometimes understanding what a model *cannot* explain is just as interesting as understanding what it can.
