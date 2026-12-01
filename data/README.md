# Datasets

Datasets are not stored in this repository (size and licensing). Download each file and place it in this `data/` folder. Notebooks read it as `../data/<file name>`.

| File expected | Used by | Source |
|---|---|---|
| `ad_click_dataset.csv` | ad-click-prediction | Kaggle: "Ad Click Prediction Dataset" |
| `banana_quality_dataset.csv` | banana-quality-classification | Kaggle: "Banana Quality" |
| `advertising.csv` / `Advertising.csv` | classification-model-comparison, advertising-sales-linear-regression | Classic ISLR Advertising dataset |
| `customer_churn_data.csv` | customer-churn-prediction | Kaggle: customer churn dataset |
| `Loan.csv` | financial-risk-loan-approval | Kaggle: "Financial Risk for Loan Approval" |
| `hair_loss.csv` | hair-loss-prediction | Kaggle: hair-loss dataset |
| `Top 100 Healthiest Food in the World.csv` | healthiest-foods-classification | Kaggle |
| `heart_attack_dataset.csv` | heart-attack-risk-prediction | Kaggle: heart-attack risk dataset |
| `heart_2022_no_nans.csv` | heart-disease-2022-logistic-regression | Kaggle: "Indicators of Heart Disease (2022 UPDATE)" |
| `train.csv`, `test.csv` | loan-status (Playground S4E10), poisonous-mushroom (Playground S4E8), house-prices, mobile-price-range | The matching Kaggle competition. Use a subfolder per competition if you run several. |
| `MBA.csv` | mba-admissions-* | Kaggle: MBA admission dataset |
| `mushroom_cleaned.csv` | mushroom-classification | Kaggle: "Mushroom Dataset (Binary Classification)" |
| `suv_data.csv` | suv-purchase-* | SUV purchase / social-network ads dataset |
| `titanic.csv`, `titanic_data.csv` | titanic-* | Kaggle: Titanic |
| `cars_info.csv` | car-price-prediction | Kaggle |
| `Crop Production data.csv` | crop-production-prediction | Kaggle: India crop production |
| `ds_salaries.csv` | data-science-salaries | Kaggle: "Data Science Salaries 2023" |
| `cleaned_global_water_consumption.csv` | global-water-consumption | Kaggle |
| `insurance.csv` | insurance-charges-linear-regression | Kaggle: "Medical Cost Personal Datasets" |
| `laptop_price - dataset.csv` | laptop-price-prediction | Kaggle |
| `quality_of_life_indices_by_country.csv` | relocation-quality-of-life-analysis | Kaggle |
| `Store_CA.csv` | retail-store-performance | Kaggle: retail store performance (California) |
| `StudentsPerformance.csv` | student-performance-prediction | Kaggle: "Students Performance in Exams" |
| `taxi_trip_pricing.csv` | taxi-trip-price-regression | Kaggle: "Taxi Price Prediction" |
| `AMZN_1997-05-15_2025-02-21.csv` | amazon-stock-analysis | Kaggle: Amazon stock history |
| `005930.KS.csv` | samsung-next-day-closing-price | Samsung Electronics (Yahoo Finance) |
| `Kmeans.csv`, `income-Kmeans.csv` | clustering notebooks | course / Kaggle |
| `songs.csv` | music-recommendation-kmeans | Spotify songs dataset |

Notebooks originally run on Kaggle (`tesla-stock-rnn-lstm`, `energy-consumption-rnn-lstm`, `price-prediction-mlp`) keep their `/kaggle/input/...` paths and run as-is on Kaggle.
