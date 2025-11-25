# COVID-19 Analyzer

This project is a Python-based interactive console application that
allows users to analyze COVID-19 datasets.\
It provides features for loading CSV data, exploring the dataset,
performing filtering operations, handling missing values, generating
statistics, and visualizing data.

------------------------------------------------------------------------

## 📌 Features

### 1. Load CSV File

-   Accepts a CSV file path from the user.
-   Automatically converts the `Date` column to datetime format (if
    available).
-   Shows the number of rows and columns.

### 2. Explore Data

-   Displays the first 5 rows.
-   Shows column names and dataset info.

### 3. DataFrame Operations

-   View unique countries.
-   Filter dataset by a specific country.

### 4. Handle Missing Data

-   Detect missing values.
-   Options to fill missing values with `0` or drop rows completely.

### 5. Generate Statistics

-   Displays descriptive statistics using `df.describe()`.

### 6. Visualize Data

Generates 6 types of plots: - Total Confirmed Cases Over Time - Total
Deaths Over Time - Top 10 Countries by Confirmed Cases - Daily New
COVID-19 Cases - Correlation Heatmap - Active Cases Over Time

### 7. Exit Program

-   Stops the application.

------------------------------------------------------------------------

## 📂 Requirements

Install the following Python libraries before running the script:

``` bash
pip install pandas matplotlib seaborn
```

------------------------------------------------------------------------

## ▶️ How to Run

Run the script using:

``` bash
python covid_analyzer.py
```

Then follow the on-screen menu options.

------------------------------------------------------------------------

## 📁 File Structure

    CovidAnalyzer/
    │── covid_analyzer.py
    │── README.md

------------------------------------------------------------------------

## 🙌 Author

Generated with the help of ChatGPT.
