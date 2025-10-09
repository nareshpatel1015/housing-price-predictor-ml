# California Housing Price Predictor

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nareshpatel1015/housing-price-predictor-ml/blob/master/notebooks/HousingCorpML.ipynb)

End-to-end machine learning pipeline predicting California housing prices using the 1990 Census data. Achieved **27% error reduction** with Random Forest over baseline Linear Regression.

## 🎯 Key Results

| Model | Train RMSE | CV RMSE | Improvement |
|-------|------------|---------|-------------|
| **Random Forest** ⭐ | 18,725 | **50,305** | **27% better** |
| Linear Regression | 68,628 | 69,104 | Baseline |
| Decision Tree | 0* | 70,898 | Overfitted |
| SVR (RBF) | 95,553 | - | Poor fit |

*Zero training error indicates severe overfitting - caught via cross-validation

**Best Hyperparameters:** `n_estimators=30, max_features=6` (GridSearchCV, 18 configs tested)

## 🛠️ Technical Implementation

**Pipeline Architecture:**
- Stratified train-test split (80-20) on income categories
- Feature engineering: rooms_per_household, population_per_household, bedrooms_per_room
- Sklearn ColumnTransformer: Numerical (imputation → scaling) + Categorical (OneHot encoding)

**Models Evaluated:**
- Linear Regression (baseline)
- Decision Tree Regressor 
- Random Forest Regressor (winner)
- Support Vector Regression

**Key Insight:** Random Forest's ensemble approach handled non-linear price patterns and feature interactions better than linear models, with stable predictions (low CV std dev: 2,248).

## 🚀 Quick Start

**Try it now in Colab** (click badge above) or run locally:

```bash
git clone https://github.com/nareshpatel1015/housing-price-predictor-ml.git
cd housing-price-predictor-ml
pip install -r requirements.txt
jupyter notebook notebooks/HousingCorpML.ipynb
```

Dataset downloads automatically on first run.

## 📊 Dataset

- **Source:** California Housing Prices (1990 Census)
- **Size:** 20,640 samples, 9 features
- **Target:** Median house value per district
- **Features:** Location (lat/long), housing metrics (rooms, age), demographics (income, population), ocean proximity

## 💻 Tech Stack

Python 3.x • Pandas • NumPy • Scikit-learn • Matplotlib • Jupyter Notebook

## 🎯 Future Improvements

- Implement XGBoost/LightGBM for potential 5-10% RMSE reduction
- Add geospatial features (distance to city centers, amenities)
- Build REST API for real-time predictions
- Integrate external data (school ratings, crime stats)

## 📁 Project Structure

```
housing-price-predictor-ml/
├── notebooks/
│   └── HousingCorpML.ipynb    # Complete ML pipeline
├── requirements.txt            # Dependencies
├── LICENSE                     # MIT License
└── README.md                   # Documentation
```

## 📧 Contact

**Naresh Patel** • Software Engineer | ML Enthusiast

🔗 [GitHub](https://github.com/nareshpatel1015) • 💼 [LinkedIn](https://www.linkedin.com/in/naresh-patel-2019/) • ✉️ curious4ai@gmail.com

---

⭐ Star this repo if you find it useful!