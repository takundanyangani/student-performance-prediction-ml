# 🎓 Student Performance Prediction (Machine Learning)

Predicting students' final maths grades with Python and scikit-learn, and showing how much the prediction depends on the earlier term grades.

![Python](https://img.shields.io/badge/Python-3.12+-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9-f7931e)
![License](https://img.shields.io/badge/License-MIT-green)

## 🎯 Goal

Predict the final grade `G3` (0–20) of 395 secondary school students from school, family and study information, then answer a practical question: **how well can we predict final grades before any term grades (`G1`, `G2`) are available?**

## 🔑 Results (5-fold cross-validation)

| Features | Model | R² | MAE (grade points) |
|---|---|---|---|
| With G1 & G2 | Baseline (average grade) | −0.01 | 3.43 |
| With G1 & G2 | Linear Regression | 0.79 | 1.38 |
| With G1 & G2 | Random Forest | 0.87 | 1.01 |
| Without G1 & G2 | Linear Regression | 0.03 | 3.42 |
| Without G1 & G2 | Random Forest | 0.29 | 2.89 |

- With the earlier grades, the models are accurate, but they're mostly predicting the final grade from grades earned earlier in the same year.
- Without them, Linear Regression is no better than guessing the average, and Random Forest explains under a third of the variation. That's the realistic accuracy for early warning.
- **Past failures** are the clearest early signal: students with no past failures average about 11.3, compared with about 5.7 for students with three.
- **Data caveat:** 38 students have a final grade of 0, and all of them have 0 recorded absences. They probably didn't sit the final exam, which also makes "absences" look more important than it really is.

![Horizontal bar chart of the 10 most important features for predicting the final grade without earlier grades, led by absences and past failures](figures/feature_importance.png)

![Scatter plot of predicted against actual final grades for Linear Regression with earlier grades: most points lie close to the diagonal, except students with an actual grade of 0](figures/predicted_vs_actual.png)

## 🗂️ Dataset

[Student Performance](https://archive.ics.uci.edu/dataset/320/student+performance), UCI Machine Learning Repository (P. Cortez and A. Silva, 2008), licensed CC BY 4.0. The file is `data/student-mat.csv`, covering the mathematics course: 395 students, 33 attributes, no missing values.

## 🔬 Method

1. Load and inspect the data, and look at the grade distribution and its zero grades
2. Correlate the numeric features with `G3`
3. One-hot encode the text columns; build two feature sets, with and without `G1`/`G2`
4. Compare a baseline, Linear Regression and Random Forest with 5-fold cross-validation (R² and MAE)
5. Plot predicted vs actual grades and the Random Forest feature importances

## 🚀 How to run

**Requirements:** Python 3.12 or newer.

```bash
git clone https://github.com/takundanyangani/student-performance-prediction-ml.git
cd student-performance-prediction-ml

python -m venv venv
venv\Scripts\activate          # Windows
source venv/bin/activate       # macOS / Linux

pip install -r requirements.txt
```

Then open `notebooks/students_performance_analysis.ipynb` in VS Code, or install Jupyter (`pip install jupyterlab`) and run `jupyter lab`. Running the notebook regenerates the charts in `figures/`.

## 📁 Project structure

```
student-performance-prediction-ml/
├── data/
│   └── student-mat.csv
├── figures/                               # Charts created by the notebook
├── notebooks/
│   └── students_performance_analysis.ipynb
├── requirements.txt
└── README.md
```

## ⚠️ Limitations

- 395 students from one course at two schools, so results may not generalise.
- Correlation and feature importance show association, not cause.

## 📄 License

Code: [MIT](LICENSE) © Takunda Nyangani. Data: Cortez & Silva (2008), UCI Machine Learning Repository, CC BY 4.0.

## 👤 Author

Takunda Stephen Jeremiah Nyangani — BCom Honours Degree in Data Science and Informatics, Midlands State University
