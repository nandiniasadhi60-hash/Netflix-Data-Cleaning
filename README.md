# Netflix Data Cleaning & Preparation

## Project Overview
This project focuses on cleaning and preparing the Netflix Movies and TV Shows dataset using Python and Polars.

The dataset contains information about Netflix movies and TV shows, including titles, directors, cast, countries, release years, ratings, and duration.

## Objectives
- Identify and handle missing values
- Remove duplicate records
- Clean text data
- Convert date formats
- Prepare data for analysis
- Export the cleaned dataset

## Technologies Used
- Python
- Polars
- CSV Dataset
- Visual Studio Code

## Project Structure
```text
NetflixDataCleaning/
├── data/
│   ├── netflix_titles.csv
│   └── netflix_cleaned.csv
├── clean_data.py
├── requirements.txt
└── README.md
```

## Installation

Install the required library:

```bash
pip install -r requirements.txt
```

## How to Run

1. Download the Netflix dataset.
2. Place `netflix_titles.csv` inside the `data` folder.
3. Open the project folder in VS Code.
4. Run the following command:

```bash
python clean_data.py
```

## Output
The cleaned dataset will be saved as:

`data/netflix_cleaned.csv`

## Conclusion
This project demonstrates data cleaning and preparation using Polars. It helps improve data quality and prepares the dataset for further data analysis and visualization.