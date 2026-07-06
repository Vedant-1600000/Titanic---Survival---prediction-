# 🚢 Titanic - Survival Prediction

A machine learning project that predicts passenger survival on the Titanic using classification algorithms. Built as part of the iconic Kaggle Titanic challenge.

## 📊 Dataset

- **Source**: [Kaggle - Titanic Dataset (heptapod)](https://www.kaggle.com/datasets/heptapod/titanic)
- **File**: `train_and_test2.csv`

### Features Description

| Feature | Description |
|---|---|
| `Pclass` | Passenger class (1 = 1st, 2 = 2nd, 3 = 3rd) |
| `Sex` | Gender of the passenger |
| `Age` | Age of the passenger |
| `SibSp` | Number of siblings/spouses aboard |
| `Parch` | Number of parents/children aboard |
| `Fare` | Ticket fare paid |
| `Embarked` | Port of embarkation (C, Q, S) |
| `Survived` | **Target** — 1 if survived, 0 if not |

## 🧠 Approach

- **Exploratory Data Analysis (EDA)**: Visualizing survival rates by gender, class, age, and more
- **Data Preprocessing**: Handling missing values, encoding categorical variables
- **Feature Engineering**: Creating meaningful features from existing data
- **Modeling**: Classification models to predict survival
- **Evaluation**: Accuracy, confusion matrix, and other classification metrics

## 📁 Project Structure

```
titanic-survival-prediction/
│
├── titanic.ipynb      # Main Jupyter Notebook
└── README.md          # Project documentation
```

## 🛠️ Libraries Used

- `numpy` — Numerical computations
- `pandas` — Data manipulation
- `matplotlib` — Data visualization
- `seaborn` — Statistical plots
- `scikit-learn` — Machine learning models

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Vedant-1600000/Titanic---Survival---prediction-.git
   ```

2. Install dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn
   ```

3. Open the notebook:
   ```bash
   jupyter notebook titanic.ipynb
   ```

## 📈 Key Insights

- Women had significantly higher survival rates than men
- 1st class passengers had better survival odds than 2nd and 3rd class
- Age was a key factor — children were prioritized during evacuation

> Full analysis and model results are available inside the notebook.

## 👤 Author

**Vedant** — [GitHub Profile](https://github.com/Vedant-1600000)

---
⭐ If you found this helpful, please consider giving the repo a star!
