# 🏏 IPL Performance Analysis Using Python

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on Indian Premier League (IPL) cricket data using Python.
The analysis focuses on understanding team performance, match trends, toss decisions, player achievements, and scoring patterns through data visualization and statistical insights.

The project demonstrates practical skills in **data cleaning, data analysis, and visualization** using real-world sports data. It is designed as a beginner-to-intermediate level data analytics project suitable for academic, portfolio, and internship purposes.

---

## 🎯 Objectives

* Analyze IPL match data to identify winning trends
* Determine the most successful teams and players
* Study toss decision patterns and their impact on match results
* Visualize match statistics using charts and graphs
* Demonstrate data analysis workflow using Python and Jupyter Notebook

---

## 🗂️ Project Structure

```
IPL-Data-Analysis/

│
├── data/
│      matches.csv
│      deliveries.csv
│
├── notebook/
│      IPL_Analysis.ipynb
│
├── requirements.txt
│
└── README.md
```

---

## 📊 Dataset Description

The dataset contains historical IPL match data including:

### matches.csv

This file contains match-level information such as:

* Season
* City
* Date
* Team names
* Toss winner
* Toss decision
* Match winner
* Player of the match
* Venue
* Match result

### deliveries.csv

This file contains ball-by-ball delivery data including:

* Match ID
* Batting team
* Bowling team
* Batsman
* Bowler
* Runs scored
* Extras
* Wickets

---

## 🧰 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook
* Git
* GitHub

---

## 🔧 Installation and Setup

### Step 1 — Install Required Libraries

Run the following command:

```
pip install pandas numpy matplotlib seaborn jupyter
```

---

### Step 2 — Clone the Repository

```
git clone https://github.com/your-username/IPL-Data-Analysis.git
```

---

### Step 3 — Navigate to Project Folder

```
cd IPL-Data-Analysis
```

---

### Step 4 — Run Jupyter Notebook

```
jupyter notebook
```

Open:

```
notebook/IPL_Analysis.ipynb
```

---

## 🧹 Data Cleaning Techniques Used

The following preprocessing steps were applied:

* Handling missing values using `fillna()`
* Removing duplicate records using `drop_duplicates()`
* Checking data types using `info()`
* Validating dataset integrity

---

## 📈 Exploratory Data Analysis (EDA)

The following analyses were performed:

### 1 — Most Successful IPL Teams

* Identified teams with the highest number of wins
* Compared overall team performance

### 2 — Toss Decision Analysis

* Analyzed whether teams prefer batting or fielding first
* Studied toss strategies

### 3 — Matches Per Season

* Evaluated the number of matches played each season
* Observed league growth trends

### 4 — Top Players (Player of the Match)

* Identified players with the highest awards
* Measured individual performance consistency

### 5 — Matches by City

* Analyzed distribution of matches across venues
* Identified popular IPL locations

### 6 — Runs Distribution

* Visualized scoring patterns
* Studied match intensity and performance

---

## 📊 Visualization Techniques

The project uses:

* Bar Charts
* Count Plots
* Histograms
* Distribution Plots

Libraries used:

* Matplotlib
* Seaborn

---

## 📌 Key Insights

* Certain teams consistently perform better across seasons
* Toss decisions influence match outcomes in specific scenarios
* Some players dominate in Player of the Match awards
* Match distribution varies significantly across cities
* Run scoring patterns show typical match intensity trends

---

## 🚀 Future Enhancements

* Machine Learning model for match outcome prediction
* Player performance prediction
* Interactive dashboard using Power BI or Tableau
* Real-time IPL data integration
* Advanced statistical analysis

---

## 📚 Skills Demonstrated

* Data Cleaning
* Exploratory Data Analysis (EDA)
* Data Visualization
* Statistical Analysis
* Python Programming
* Data Handling using Pandas
* GitHub Project Management

---

## 👨‍💻 Author

**Sangeeth Darsan**

Artificial Intelligence and Data Science Student
Data Analytics and Machine Learning Enthusiast

---

## 📄 License

This project is for educational and portfolio purposes.
