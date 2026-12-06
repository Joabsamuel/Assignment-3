# Assignment 3: IPL Cricket Data Analysis & Match Winner Prediction

Hi! This repository contains my work for Assignment 3 (`Untitled5.ipynb`). For this project, I created a small sample IPL dataset using Python to practice data cleaning, basic exploratory data analysis (EDA), data visualization, and building a simple machine learning model to predict match winners.

## What I Did in This Project

### 1. Creating the Datasets
Instead of loading external CSV files, I built two small DataFrames directly in Python using `pandas`:
* **Matches Dataset (`matches`)**: Includes 3 sample IPL matches from the 2022, 2023, and 2024 seasons with details like teams, toss winners, toss decisions, runs scored, Super Overs, umpires, and match winners.
* **Player Caps Dataset (`caps`)**: Tracks the Orange Cap (most runs) and Purple Cap (most wickets) winners for those same three seasons.

### 2. Data Cleaning & Feature Engineering
* Checked for and removed any missing values or duplicate rows using `.dropna()` and `.drop_duplicates()`.
* Created two new columns to help with analysis:
  * `Toss_Win_Match_Win`: Marks `1` if the team that won the toss also won the match, and `0` otherwise.
  * `Total_Runs`: Adds `Team1_Runs` and `Team2_Runs` together to see total match scoring.

### 3. Cricket Analytics Modules
I wrote a few quick scripts to answer basic questions from the data:
* **Team Wins**: Counted how many matches each team won (MI won 2, RCB won 1).
* **Super Over Matches**: Filtered out matches that ended in a tie and went to a Super Over (1 match in 2024 between RR and MI).
* **Umpire Count**: Checked which umpire appeared most often in the dataset (Nitin Menon with 2 matches).
* **High-Scoring Games**: Found matches where at least one team scored 200 or more runs (2 matches).
* **Player Comparison**: Compared the Orange Cap runs of Shubman Gill (890 runs in 2023) and Virat Kohli (741 runs in 2024).

### 4. Match Winner Prediction (Machine Learning)
I used a `RandomForestClassifier` from `scikit-learn` to test predicting whether `Team1` would win based on `Team1_Runs`, `Team2_Runs`, and whether they chose to bat first (`Toss_Bat`). 
* Because the dataset only has 3 rows, the model got **100% accuracy** on the training data, and I tested a sample prediction for a hypothetical match (205 runs vs 185 runs).

### 5. Visualizations
To practice plotting, I generated three charts using `matplotlib` and `seaborn`:
1. **Bar Chart**: Total IPL wins by team.
2. **Line Graph**: Orange Cap runs trend from 2022 to 2024.
3. **Correlation Heatmap**: Shows how runs and toss wins relate to each other.

## Libraries Used
* `pandas` & `numpy` (for data handling and calculations)
* `matplotlib` & `seaborn` (for charts and heatmaps)
* `scikit-learn` (for the Random Forest model and accuracy score)

## How to Run
1. Clone this repository or download `Untitled5.ipynb`.
2. Open it in **Jupyter Notebook** or click the **Open in Colab** badge at the top of the notebook file.
3. Run all cells to see the printed outputs and charts.

## What I Learned
This assignment helped me understand how to structure raw data into DataFrames, create new features from existing columns, and connect basic data analysis with a machine learning classifier. In the future, I want to try running this same workflow on a full, multi-season IPL dataset so the machine learning predictions are more realistic!
