# 📊 Machine Learning Portfolio

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Notebooks](https://img.shields.io/badge/notebooks-41-blue)

End-to-end **classical machine-learning** projects on real-world tabular and time-series datasets (Kaggle and public sources). Each notebook covers loading and cleaning data, EDA and visualization, encoding and scaling, model training and comparison, hyper-parameter tuning, and evaluation.

> Deep-learning computer-vision and NLP work lives in dedicated repositories:
> [computer-vision-cnn-projects](https://github.com/ahmedashrafabdeltawab/computer-vision-cnn-projects) ·
> [nlp-language-models-from-scratch](https://github.com/ahmedashrafabdeltawab/nlp-language-models-from-scratch) ·
> [birds-vs-drones-detection](https://github.com/ahmedashrafabdeltawab/birds-vs-drones-detection)

---

## Typical workflow

```
Raw CSV ─► cleaning & missing values ─► EDA / visualization ─► encoding & scaling
        ─► train/test split ─► baseline models (LR, KNN, NB, SVM, DT, RF, XGBoost)
        ─► GridSearchCV tuning ─► evaluation (accuracy / F1 / confusion matrix, R² / MAE / RMSE)
```

## Highlights

<p align="center">
  <img src="assets/student_actual_vs_predicted.png" width="49%" alt="Student performance: actual vs predicted"/>
  <img src="assets/student_feature_importance.png" width="49%" alt="Student performance feature importance"/>
</p>
<p align="center">
  <img src="assets/ad_click_feature_importance.png" width="40%" alt="Ad click feature importance"/>
  <img src="assets/ad_click_confusion_matrix.png" width="27%" alt="Ad click confusion matrix"/>
  <img src="assets/income_kmeans_clusters.png" width="30%" alt="K-Means income clusters"/>
</p>
<p align="center"><sub>Student-performance neural network (R² 0.84) · ad-click Random Forest · K-Means income segments. All exported from the saved notebook outputs.</sub></p>

## Projects

Results are copied **exactly as reported in each notebook's saved output** (test or validation split). Notes flag cases where the metric needs care.

### 🟦 Classification — `classification/`

| Project | Models | Reported result |
|---|---|---|
| [Ad-click prediction](classification/ad-click-prediction.ipynb) | Decision Tree, Random Forest + GridSearchCV | Accuracy **0.72** (tuned) |
| [Banana quality](classification/banana-quality-classification.ipynb) | LR, KNN, NB, SVM, DT, RF, XGBoost | see notebook |
| [Model comparison (classification project)](classification/classification-model-comparison.ipynb) | LR, KNN, Naive Bayes + tuning | Accuracy **0.94** |
| [Customer churn](classification/customer-churn-prediction.ipynb) | LR, KNN, NB, SVM, DT, RF | see notebook |
| [Financial risk / loan approval](classification/financial-risk-loan-approval.ipynb) | 8 classifiers incl. XGBoost | see notebook |
| [Hair-loss prediction](classification/hair-loss-prediction.ipynb) | 7 classifiers + GridSearchCV | see notebook |
| [Healthiest foods](classification/healthiest-foods-classification.ipynb) | Random Forest | Accuracy 0.85 (small test set, n=20) |
| [Heart-attack risk](classification/heart-attack-risk-prediction.ipynb) | LR, RF, XGBoost, SVM, KNN, NB | Accuracy ≈0.64. ⚠️ Imbalanced target, minority-class precision is low; kept as a learning case |
| [Heart disease 2022 (CDC BRFSS)](classification/heart-disease-2022-logistic-regression.ipynb) | Logistic Regression | Accuracy **0.95** (n=49,205) |
| [Loan status (Kaggle Playground S4E10)](classification/loan-status-prediction-playground-s4e10.ipynb) | 7 classifiers + tuning | Kaggle submission |
| [MBA admissions](classification/mba-admissions-classification.ipynb) · [KNN version](classification/mba-admissions-knn.ipynb) | 7 classifiers; KNN + GridSearchCV | Accuracy **0.99** (KNN) |
| [Mushroom edibility](classification/mushroom-classification.ipynb) · [with outlier removal](classification/mushroom-classification-outlier-removal.ipynb) | LR, KNN, NB, SVM, RF, XGBoost | see notebook |
| [Poisonous mushrooms (Kaggle Playground S4E8)](classification/poisonous-mushroom-playground-s4e8.ipynb) · [LR submission](classification/poisonous-mushroom-playground-s4e8-logreg-submission.ipynb) | RF, XGBoost, PCA, …; Logistic Regression | Accuracy **0.99** (RF notebook) · 0.886 validation (LR) |
| [Obesity level](classification/obesity-level-classification.ipynb) | LR, KNN, NB, SVM, DT, RF | see notebook |
| [SUV purchase: Logistic Regression](classification/suv-purchase-logistic-regression.ipynb) · [Random Forest](classification/suv-purchase-random-forest.ipynb) | LR; RF + GridSearchCV | Accuracy 0.84 (LR) · **0.91** (RF) |
| [Titanic survival: LR](classification/titanic-survival-logistic-regression.ipynb) · [model comparison](classification/titanic-survival-model-comparison.ipynb) | LR; 7 classifiers + PCA | Accuracy **0.81** (LR) |

### 🟩 Regression — `regression/`

| Project | Models | Reported result |
|---|---|---|
| [Advertising → sales](regression/advertising-sales-linear-regression.ipynb) | Linear Regression | see notebook |
| [Car price](regression/car-price-prediction.ipynb) | LR, KNN, DT, RF, XGBoost + tuning | see notebook |
| [Crop production](regression/crop-production-prediction.ipynb) | RF, XGBoost, SVR, … | R² **0.922** |
| [Data-science salaries](regression/data-science-salaries.ipynb) | 6 regressors | ⚠️ R² ≤ 0.02. Features explain little salary variance; documented as a negative result |
| [Global water consumption](regression/global-water-consumption.ipynb) | LR, DT, RF, SVR, Gradient Boosting | trend & correlation analysis |
| [House prices (Kaggle)](regression/house-prices-advanced-regression.ipynb) | RF, XGBoost + GridSearchCV | RMSE ≈ 28,684 |
| [Insurance charges](regression/insurance-charges-linear-regression.ipynb) | Linear Regression | R² 0.739 |
| [Laptop price](regression/laptop-price-prediction.ipynb) | Random Forest | R² **0.852** |
| [Mobile price range](regression/mobile-price-range-prediction.ipynb) | 6 models | ⚠️ ~0.47 accuracy. Target is ordinal; framing needs revisiting |
| [Price prediction with an MLP](regression/price-prediction-mlp.ipynb) | Keras MLP | loss curves |
| [Quality-of-life relocation analysis](regression/relocation-quality-of-life-analysis.ipynb) | LR, RF | analysis |
| [Retail store performance](regression/retail-store-performance.ipynb) | SVR, MLP, LR, RF | R² **0.638** (MLP) |
| [Student performance](regression/student-performance-prediction.ipynb) | GB, RF, SVR, Keras NN | best R² **0.84** |
| [Taxi trip price](regression/taxi-trip-price-regression.ipynb) | LR, DT, RF, GB, XGBoost, SVR | see notebook |

### 🟨 Time series — `time-series/`

| Project | Models | Notes |
|---|---|---|
| [Tesla stock price](time-series/tesla-stock-rnn-lstm.ipynb) | SimpleRNN, LSTM | sequence forecasting |
| [Energy consumption](time-series/energy-consumption-rnn-lstm.ipynb) | SimpleRNN, LSTM | sequence forecasting |
| [Samsung next-day closing price](time-series/samsung-next-day-closing-price.ipynb) | LR, DT, RF, XGBoost | next-day target |
| [Amazon stock analysis](time-series/amazon-stock-analysis.ipynb) | LR, DT, RF | ⚠️ R² ≈ 1.00 uses same-day price features (leakage), so treat it as EDA |

### 🟪 Clustering & recommendation

| Project | Method | Reported result |
|---|---|---|
| [Customer segmentation](clustering/kmeans-customer-segmentation.ipynb) | K-Means, elbow method | cluster profiles |
| [Income clustering](clustering/income-clustering-kmeans.ipynb) | K-Means, elbow + silhouette | best silhouette **0.713** |
| [Music recommendation](recommendation/music-recommendation-kmeans.ipynb) | K-Means on song features | content-based recommendations |

---

## Run locally

```bash
git clone https://github.com/ahmedashrafabdeltawab/machine-learning-portfolio.git
cd machine-learning-portfolio
pip install -r requirements.txt
jupyter lab
```

Datasets are **not** committed. Download them from the sources listed in [`data/README.md`](data/README.md) into `data/`. Each notebook reads from `../data/<file>`.

## Author

**Ahmed Ashraf AbdelTawab**, AI Engineer
[LinkedIn](https://www.linkedin.com/in/ahmed-ashraf-aa00b5304) · [Kaggle](https://www.kaggle.com/ahmedashraf299) · [GitHub](https://github.com/ahmedashrafabdeltawab)
