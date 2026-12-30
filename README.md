# 🏏 MS Dhoni Batting Analytics & Finisher Predictive Pipeline

An end-to-end **Data Analytics & Machine Learning** project built using raw, unstructured ball-by-ball IPL match data from **Cricsheet**. Rather than relying on pre-cleaned CSV datasets, this pipeline parses **1,244 nested JSON match files** to extract MS Dhoni's career batting trajectory, analyze situational performance, run interactive head-to-head bowler matchups, and predict **Not Out (finisher)** probabilities.

---

## 📌 Project Overview

Most cricket analytics projects start with ready-made tables. This project follows a real-world data engineering and analytics workflow:
1. **Extract & Transform:** Parse nested Cricsheet JSON files (`innings` → `overs` → `deliveries`) into a flat, analysis-ready CSV (`dhoni_batting_clean.csv`).
2. **Feature Engineering:** Build cricket-specific features such as match phases (`Powerplay`, `Middle Overs`, `Death Overs`), boundary indicators, opponent extraction, and bowler style mappings.
3. **Exploratory Data Analysis (EDA):** Visualize strike rate progression, team-wise scoring, dismissal breakdowns, and bowling-type weaknesses.
4. **Interactive Analytics:** Provide a lookup function to evaluate MS Dhoni's head-to-head record against specific IPL bowlers.
5. **Predictive Modeling:** Train a **Random Forest Classifier** to handle class imbalance and estimate finisher survival ("Not Out") probabilities under different innings scenarios.

---

## 🚀 Key Features

- **Raw JSON Parsing Pipeline:** Iterates across 1,244 match files using Python's `os` and `json` modules with `try-except` error handling to safely filter MS Dhoni's ball-by-ball deliveries.
- **Custom Feature Engineering:**
  - `Match_Phase`: Segments overs into `Powerplay` (0–5), `Middle Overs` (6–15), and `Death Overs` (16–19).
  - `is_boundary`: Binary flag tracking 4s and 6s across phases.
  - `Opponent_Team`: Dynamically parses match headers to isolate opposing franchises.
  - `Bowler_Type` & `Bowler_Arm`: Classifies top IPL bowlers into **Pace vs. Spin** and **Left-arm vs. Right-arm**.
- **Comprehensive EDA & Visualizations:**
  - **Phase-Wise Performance:** Strike rate and boundary percentage across innings phases.
  - **Team-Wise Breakdown:** Horizontal bar chart ranking total IPL runs scored against each franchise.
  - **Dismissal Analysis:** Clean pie chart with custom legends detailing Caught, Bowled, Run Out, LBW, Stumped, and Retired Out percentages.
  - **Weakness Matrix:** Comparative bar plots showing dismissal rates per 100 balls against Pace vs. Spin and Left-arm vs. Right-arm bowlers.
- **Interactive Head-to-Head Matchup Tool (`check_matchup`):**
  - Accepts a bowler's name (e.g., `JJ Bumrah`, `Rashid Khan`, `SP Narine`).
  - Outputs balls faced, runs scored, dismissals, strike rate, and a rule-based verdict on who dominates the matchup.
- **Machine Learning Finisher Model:**
  - Aggregates ball-by-ball data to match-level summaries (`Total_Runs`, `Total_Balls`, `Is_Not_Out`).
  - Uses a **Random Forest Classifier** (`n_estimators=100`) instead of linear **Logistic Regression** to handle career class imbalance.
  - Evaluates performance via **Classification Report** and **Confusion Matrix** heatmap.

---

## 🛠️ Tech Stack

| Category | Tools / Libraries |
| :--- | :--- |
| **Language** | Python 3 |
| **Data Engineering** | `os`, `json`, `pandas` |
| **Visualization** | `matplotlib`, `seaborn` |
| **Machine Learning** | `scikit-learn` (`RandomForestClassifier`, `train_test_split`, `classification_report`, `confusion_matrix`) |
| **Environment** | Jupyter Notebook / VS Code |

---

## 📂 Dataset

- **Source:** [Cricsheet.org](https://cricsheet.org/) — IPL Male JSON Dataset (`1,244` match files).
- **Processed Output:** `dhoni_batting_clean.csv` containing:
  - `match_file`, `teams`, `over`, `bowler`, `runs_batter`, `is_out`, `dismissal_kind` (plus engineered columns generated during analysis).

---

## ⚙️ Project Workflow

```text
Raw Cricsheet JSONs (1,244 files)
        │
        ▼
[1] JSON Parsing & Nested Loops ──► dhoni_batting_clean.csv
        │
        ▼
[2] Feature Engineering ──► Match_Phase, is_boundary, Opponent_Team, Bowler_Type
        │
        ▼
[3] EDA & Visualizations ──► Phase SR, Team Runs, Dismissal Pie Chart, Weakness Matrix
        │
        ▼
[4] Interactive Matchup Tool ──► check_matchup("Bowler Name")
        │
        ▼
[5] ML Pipeline ──► Random Forest Classifier ──► Not Out Probability & Confusion Matrix
