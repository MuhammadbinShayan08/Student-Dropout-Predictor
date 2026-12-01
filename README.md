<div align="center">

<img src="images/banner.svg" alt="Student Dropout Prediction Using Machine Learning" width="100%">

<br>

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![pandas](https://img.shields.io/badge/pandas-Data-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Math-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Flask](https://img.shields.io/badge/Flask-Website-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)

![Accuracy](https://img.shields.io/badge/Accuracy-86.7%25-24B89B?style=flat-square)
![Dropout Recall](https://img.shields.io/badge/Dropout%20Recall-74.3%25-E85D75?style=flat-square)
![ROC-AUC](https://img.shields.io/badge/ROC--AUC-0.913-6C5CE7?style=flat-square)
![Students](https://img.shields.io/badge/Students-4%2C424-3498DB?style=flat-square)

**Can we spot students at risk of dropping out, and how early?**

[Results](#-results) · [How early?](#-how-early-can-we-predict) · [Run it](#-how-to-run) · [Limitations](#-limitations)

</div>

---

## 👋 About

A semester project for **Introduction to Data Science** at **FAST-NUCES Karachi**. We predict whether a university student will **drop out** or **not drop out** from their academic and background records, compare four classifiers, and show the selected model in a small Flask website.

| | |
|---|---|
| 👤 **Team** | Muhammad Bin Shayan (25K-2519) and Muhammad Arqam  (25K-2542) |
| 🎯 **Task** | Binary classification: Dropout vs Non-Dropout (Non-Dropout = Enrolled + Graduate) |
| 📊 **Data** | 4,424 real students, 16 input features (3 engineered) |
| 🤖 **Models** | Decision Tree, Random Forest, SVM, AdaBoost |
| 🏆 **Selected** | AdaBoost, picked by a rule fixed before touching the test set (highest 5-fold CV dropout recall) |

## 🔄 Pipeline

<div align="center">
<img src="images/pipeline.svg" alt="Project pipeline: data, features, pipeline, four models, AdaBoost and Flask" width="100%">
</div>

## ✨ Highlights

- 🎓 **86.7% accuracy and 74.3% dropout recall** on 885 unseen students. A model that always guesses Non-Dropout gets 67.9% accuracy and finds no dropouts.
- 🕒 **Early warning works after semester 1.** Recall rises from 47.9% at enrollment to 66.2% after semester 1.
- 🔍 **Honest findings.** The four models perform very similarly, a plain Logistic Regression does about as well, and results depend strongly on first- and second-semester pass rates.
- 🌐 **Flask website** with quick mode, full mode, and a mode that loads a real held-out student.

<div align="center">
<img src="images/dashboard.png" alt="Final performance dashboard" width="90%">
</div>

## 📈 Results

Test set of 885 students (never used for training, tuning or model selection):

| Model | Accuracy | Macro F1 | Dropout recall | ROC-AUC |
|---|---|---|---|---|
| 🥇 **AdaBoost (selected)** | 0.867 | 0.843 | 0.743 | 0.913 |
| SVM | 0.869 | 0.842 | 0.711 | 0.908 |
| Random Forest | 0.864 | 0.837 | 0.704 | 0.914 |
| Decision Tree | 0.860 | 0.836 | 0.743 | 0.887 |
| Always Non-Dropout (baseline) | 0.679 | 0.404 | 0.000 | 0.500 |
| Logistic Regression (reference only) | 0.872 | 0.846 | 0.718 | 0.912 |

## 🕒 How early can we predict?

The same students and validation folds, using only the information available at each time (AdaBoost, test set, 284 dropouts):

| Prediction time | Dropout recall | Missed dropouts | False alarms |
|---|---|---|---|
| At enrollment | 47.9% | 148 | 43 |
| After semester 1 | 66.2% | 96 | 35 |
| After semester 2 | 74.3% | 73 | 45 |

The first semester accounts for 52 of the 75 additional dropouts found between enrollment and the end of semester 2. These scores describe **retrospective detection**: the dataset has no withdrawal dates, so some students may already have left when their results were recorded.

<div align="center">
<img src="images/prediction_time.png" alt="Dropout recall by prediction time" width="85%">
</div>

<details>
<summary><b>🧪 Other analyses in the notebook (click to expand)</b></summary>

<br>

- Multiclass (3 outcomes) vs binary comparison with the same models and settings
- Models with and without the overall pass rate (accuracy falls to 77-79%, dropout recall to 32-47%)
- Engineered parent scores vs the original parent columns (almost the same results)
- 95% bootstrap intervals and McNemar tests (the four models are not clearly different)
- Error analysis (who is missed) and a fairness check by gender and scholarship
- Threshold choice (0.45 vs 0.50) and the cost of mistakes
- Class balancing with SMOTENC was tested separately and treated as a trade-off, not a free gain

</details>

## 📁 Project structure

```
IDS Final Project/
├── README.md
├── IDS_Project.ipynb                    # Full analysis: data to models to website
├── data.csv                             # UCI dataset (semicolon separated)
├── Dropout_Prediction_Presentation.pptx # Slides
├── Student_Dropout_Report.docx          # Report
├── requirements.txt
├── .gitignore
├── images/                              # Banner, pipeline and result pictures used here
└── IDS_Flask_Website_Pro/               # Local prediction website
    ├── app.py
    ├── export_bundle.py
    ├── requirements.txt
    ├── student_dropout_web_bundle.joblib   # saved model (created by the notebook)
    ├── templates/
    │   └── index.html
    └── static/
        ├── app.js
        └── style.css
```

## 🚀 How to run

**1. Clone the repository**

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

**2. Create an environment and install the libraries**

```bash
python -m venv .venv
# Windows:  .venv\Scripts\activate
# Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

**3. Open the notebook**

```bash
jupyter notebook IDS_Project.ipynb
```

The notebook reads `data.csv` from the same folder, so start Jupyter from the repository folder. Then use **Kernel > Restart & Run All**. The full run takes several minutes because of model tuning and cross-validation.

**4. Start the website**

Section 26 of the notebook saves a file called `student_dropout_web_bundle.joblib` inside `IDS_Flask_Website_Pro/` and starts the site. To start it by hand afterwards:

```bash
cd IDS_Flask_Website_Pro
python app.py
```

Open <http://127.0.0.1:5000>. The site has a quick mode (6 inputs), a full mode (16 inputs) and a mode that loads a real student from the held-out test set. Every numeric input has a valid range and gives a clear error outside it.

> **Security note:** only load a `.joblib` bundle that you created yourself. The bundle is about 30 MB. If you do not upload it, the notebook rebuilds it.

## 🧠 Method in short

1. **Target:** Enrolled and Graduate are merged into Non-Dropout. Enrolled students are still studying, which made the three-class task very hard.
2. **Features:** 16 inputs, including an overall pass rate (semesters 1 and 2) and two scores built from the parents' qualification and occupation codes.
3. **Split:** stratified 80/20 (3,539 train, 885 test, seed 42).
4. **Preprocessing:** median fill and scaling for numbers, most-frequent fill and one-hot encoding for categories, all inside one scikit-learn pipeline so nothing leaks from the test set.
5. **Tuning:** RandomizedSearchCV with 5-fold CV on the training data.
6. **Selection:** highest 5-fold CV dropout recall (tie-break: macro F1).
7. **Final check:** one evaluation on the test set, plus the extra analyses above.

## 🚧 Limitations

- **Not an admission-time predictor.** At enrollment the model finds fewer than half of the dropouts. It becomes useful after semester 1.
- **Retrospective detection.** There are no withdrawal dates, so we cannot say how many flagged students could still have been supported.
- **Non-Dropout is mixed.** Enrolled students may still drop out later.
- **One dataset, one split.** Results come from one Portuguese institution and may not transfer elsewhere.
- **About 1 in 4 dropouts is missed**, mostly students with a good pass rate who paid their fees.
- **Scholarship students are missed more often**, but the group is small (19 dropouts in the test set), so this needs a closer look before any real use.
- **Gender and scholarship are model inputs.** Using the model for real decisions needs care.
- **The website is a local demo.** It is not a production system and should not be used for real student decisions.

## 📚 Data

The dataset is *Predict Students' Dropout and Academic Success* from the UCI Machine Learning Repository. Please check the UCI page for its license and cite the original paper:

> Realinho, V., Machado, J., Baptista, L., Martins, M. V. (2022). Predicting student dropout and academic success. *Data*, 7(11), 146.

## 🙏 Acknowledgements

Course: Introduction to Data Science, FAST-NUCES Karachi.

<div align="center">

⭐ If this project helped you, consider giving it a star.

</div>
