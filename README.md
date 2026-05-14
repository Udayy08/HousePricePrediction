# 🏠 House Price Prediction

> A machine learning project that predicts **California house prices** using a **Random Forest Regressor** — selected after evaluating Linear Regression and Decision Tree models for superior performance.

---

## 📌 Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Dataset](#dataset)
- [How It Works](#how-it-works)
- [ML Pipeline](#ml-pipeline)
- [Model Selection](#model-selection)
- [How to Run](#how-to-run)
- [Output](#output)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## 📖 Overview

**House Price Prediction** is a supervised machine learning project built on the classic **California Housing Dataset**. It predicts the `median_house_value` for districts based on features like income, location, and housing characteristics.

The script is designed with a **smart dual-mode execution**:
- **Training Mode** — If no saved model exists, it trains from scratch and saves the model + pipeline.
- **Inference Mode** — If a saved model exists, it loads it and runs predictions on new input data.

---

## 📁 Project Structure

```
HousePricePrediction/
│
├── housing.csv        # Full California Housing dataset (source data)
├── input.csv          # Auto-generated test set (20% stratified split)
├── main.py            # Core script: trains model OR runs inference
├── pipeline.pkl       # Saved preprocessing pipeline (StandardScaler + OneHotEncoder)
└── model.pkl          # Saved trained Random Forest model (generated on first run)
```

> ⚠️ `model.pkl` is generated after the first run. It is not present initially.

---

## 🛠 Tech Stack

| Library        | Purpose                                      |
|----------------|----------------------------------------------|
| `pandas`       | Data loading, manipulation, CSV I/O          |
| `numpy`        | Numerical operations                         |
| `scikit-learn` | Pipelines, preprocessing, models, evaluation |
| `joblib`       | Saving and loading model & pipeline          |
| `os`           | Checking if model file exists (mode switch)  |

---

## 📊 Dataset

- **File:** `housing.csv`
- **Source:** California Housing Dataset
- **Target Variable:** `median_house_value`

### Features Used:

| Feature              | Type        | Description                               |
|----------------------|-------------|-------------------------------------------|
| `longitude`          | Numerical   | Geographic coordinate                     |
| `latitude`           | Numerical   | Geographic coordinate                     |
| `housing_median_age` | Numerical   | Median age of houses in the district      |
| `total_rooms`        | Numerical   | Total rooms in the district               |
| `total_bedrooms`     | Numerical   | Total bedrooms (contains missing values)  |
| `population`         | Numerical   | District population                       |
| `households`         | Numerical   | Number of households                      |
| `median_income`      | Numerical   | Median income (used for stratified split) |
| `ocean_proximity`    | Categorical | Distance category from the ocean          |

---

## ⚙️ How It Works

### 🔁 Dual-Mode Execution

```
Run main.py
     │
     ▼
Does model.pkl exist?
     │
  ┌──┴──┐
 NO    YES
  │      │
  ▼      ▼
Train   Inference
Mode    Mode
```

---

### 🏋️ Training Mode (`model.pkl` does NOT exist)

1. **Load Data** — Reads `housing.csv`
2. **Stratified Split** — Bins `median_income` into 5 categories `[0, 1.5, 3.0, 4.5, 6.0, ∞]` and uses `StratifiedShuffleSplit` (80% train / 20% test)
   - Test set is saved automatically to `input.csv` for later inference
3. **Prepare Features** — Separates labels (`median_house_value`) from features
4. **Build & Fit Pipeline** — Applies preprocessing transformations on training data
5. **Train Model** — Fits `RandomForestRegressor(random_state=42)`
6. **Save Artifacts** — Dumps `model.pkl` and `pipeline.pkl` using `joblib`

---

### 🔮 Inference Mode (`model.pkl` EXISTS)

1. **Load Artifacts** — Loads `model.pkl` and `pipeline.pkl`
2. **Load Input** — Reads `input.csv` (the stratified test set created during training)
3. **Transform** — Applies the saved pipeline to preprocess the input
4. **Predict** — Runs `model.predict()` to estimate house prices
5. **Save Output** — Appends predictions as `median_house_value` and saves to `output.csv`

---

## 🔧 ML Pipeline

The preprocessing pipeline is built with `ColumnTransformer` combining two sub-pipelines:

```
Input Features
      │
      ├── Numerical Columns (longitude, latitude, housing_median_age, ...)
      │         ├── SimpleImputer(strategy='median')    ← fills missing values
      │         └── StandardScaler()                    ← normalizes feature scale
      │
      └── Categorical Column (ocean_proximity)
                └── OneHotEncoder(handle_unknown='ignore')  ← encodes to binary columns
```

---

## 🌲 Model Selection

Three models were explored during development:

| Model                       | Notes                                         | Selected |
|-----------------------------|-----------------------------------------------|----------|
| Linear Regression           | Simple baseline; limited for non-linear data  | ❌       |
| Decision Tree Regressor     | Overfits easily without tuning                | ❌       |
| **Random Forest Regressor** | Ensemble method; best RMSE & generalization   | ✅       |

Models were evaluated using:
- **RMSE** — `root_mean_squared_error`
- **Cross-Validation** — `cross_val_score`

**Random Forest** was chosen for its ability to handle complex non-linear relationships, resist overfitting, and deliver the lowest cross-validated RMSE.

---

## 🚀 How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/Udayy08/HousePricePrediction.git
cd HousePricePrediction
```

### 2. Install Dependencies

```bash
pip install pandas numpy scikit-learn joblib
```

### 3. First Run — Training Mode

Ensure `housing.csv` is present and `model.pkl` does NOT exist:

```bash
python main.py
```

**Console output:**
```
Model is Trained. Congrats!
```

Files generated:
- `model.pkl` — trained Random Forest model
- `pipeline.pkl` — fitted preprocessing pipeline
- `input.csv` — 20% stratified test set (auto-saved during split)

### 4. Second Run — Inference Mode

Run the script again (now `model.pkl` exists):

```bash
python main.py
```

**Console output:**
```
Inference is complete, results saved to output.csv Enjoy!
```

---

## 📤 Output

After inference, `output.csv` is created. It contains all columns from `input.csv` plus a new predicted column:

| longitude | latitude | ... | ocean_proximity | `median_house_value` |
|-----------|----------|-----|-----------------|----------------------|
| -122.23   | 37.88    | ... | NEAR BAY        | **predicted value**  |

---

## 🔮 Future Improvements

- [ ] Hyperparameter tuning with `GridSearchCV` / `RandomizedSearchCV`
- [ ] Add MAE and R² score to evaluation output
- [ ] Add exploratory data analysis (EDA) notebook
- [ ] Feature engineering (e.g., `rooms_per_household`, `bedrooms_per_room`, `population_per_household`)
- [ ] Build a Streamlit or Flask web app for interactive predictions
- [ ] Experiment with XGBoost or Gradient Boosting
- [ ] Replace `print` statements with proper `logging`

---

## 👤 Author

**Udayy08**
- GitHub: [@Udayy08](https://github.com/Udayy08)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<p align="center">Built with 🌲 Random Forest & ❤️ Python</p>
