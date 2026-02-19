🎬 Netflix Content Strategy Analysis

📌 Project Overview

This project performs an end-to-end Exploratory Data Analysis (EDA) on Netflix’s content catalog to uncover patterns in content production, platform growth, genre distribution, and audience segmentation.

The objective is to analyze how Netflix has expanded its content library over time and identify strategic trends using structured data analysis techniques.

🎯 Business Objectives

    Analyze Netflix’s content growth over time
    Compare distribution of Movies vs TV Shows
    Identify top content-producing countries
    Examine dominant genres
    Study audience rating distribution


📊 Dataset Information

The dataset contains metadata for Netflix titles, including release year, genre classification, duration, country of production, and maturity rating.

Column Description

Column Name	                Description

show_id	                    Unique identifier for each title
type	                    Content type (Movie or TV Show)
title	                    Title of the content
director	                Director of the title
cast	                    Main cast members
country	                    Country of production
date_added              	Date the title was added to Netflix
release_year	            Original release year
rating	                    Audience maturity rating
duration	                Duration (minutes or seasons)
listed_in	                Genre category
description	                Brief summary of the content


🛠 Technologies Used

    Python
    Pandas
    NumPy
    Matplotlib
    Seaborn
    Jupyter Notebook


📂 Project Structure
netflix-content-analysis/
│
├── README.md
├── requirements.txt
│
├── data/
│   ├── raw/
│   │   └── netflix_titles.csv
│   │
│   └── processed/
│       └── netflix_cleaned.csv
│
├── notebooks/
│   └── netflix_analysis.ipynb
│
└── outputs/
    └── figures/

📈 Key Insights

    Netflix experienced rapid content expansion after 2015.

    Movies dominate the platform compared to TV Shows.

    The United States contributes the highest volume of content.

    Drama and International genres are the most common.

    TV-MA is the most prevalent rating category.





📌 Future Enhancements

    Build a content recommendation model

    Perform genre trend forecasting

    Create an interactive dashboard using Power BI

    Deploy as a web-based analytics application



📎 Author

Manjunadh
Aspiring Data Analyst