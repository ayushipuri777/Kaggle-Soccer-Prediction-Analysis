# Parsing and using Soccer data

## First Part - Parsing data

The first part aims to parse data from multiple websites : games, teams, players, etc.  
To collect data about a team and dump a json file (must have created a ``./teams`` folder) :
parsing soccer ways.ipynb 


# ⚽ Soccer Data Parsing & Rating Prediction

## 📌 Objective
Collect soccer data (games, teams and players) from the web, turn it into a clean dataset, and analyze it to **predict player ratings** from performance statistics.

## 📂 Data Source
- Scraped from **Soccerway** and other soccer websites
- Includes match results, team details, player profiles and performance statistics
- Each team's data is saved as a JSON file in the `./teams` folder

## 🛠 Tools Used
Python • Pandas • NumPy • Matplotlib • Seaborn • Scikit-learn • BeautifulSoup • Requests • Jupyter Notebook

## ⚙️ Project Workflow

### Part 1 – Data Collection & Parsing
- **`parser.py`** – extracts game, team and player information from web pages
- **`dumper.py`** – saves the parsed data for each team as a JSON file
- **`Parsing Soccer Ways.ipynb`** – runs the full parsing process step by step

> ⚠️ Create a `./teams` folder before running the parser.

### Part 2 – Data Wrangling & Analysis
- Converted the JSON files into a structured DataFrame
- Handled missing values, fixed data types and removed duplicates
- Transformed and created new features from player statistics
- Built a **correlation matrix** to find which stats relate most to player ratings

### Part 3 – Rating Prediction
- **`Predicting Ratings.ipynb`** – trains models to predict player ratings from performance data

## 📊 Key Insights
- Some performance stats show a strong correlation with player ratings
- Player position affects which stats matter most
- Clean, structured data greatly improves prediction accuracy

## 📁 Files
| File | Purpose |
|------|---------|
| `parser.py` | Parses soccer data from web pages |
| `dumper.py` | Saves team data as JSON |
| `Parsing Soccer Ways.ipynb` | Data collection notebook |
| `Predicting Ratings.ipynb` | Analysis & prediction notebook |

## 🚀 Next Steps
- Try more models (Random Forest, XGBoost) and compare results
- Predict match outcomes using team-level statistics
## Second Part - Data Analysis

The second part is to analyze the dataset to understand what I can do with it.

![Correlation Matrix]
