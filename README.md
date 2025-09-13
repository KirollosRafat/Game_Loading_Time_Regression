# Game Loading Times Prediction

A machine learning project that predicts game loading times based on computer hardware specifications and game configuration settings.

## 📋 Overview

This project analyzes the relationship between various hardware components and game settings to predict loading times. Using XGBoost regression, the model achieves an impressive **87% R² score**, making it highly effective for predicting game performance.

## 🎯 Objective

Build a predictive model that can estimate game loading times based on:
- CPU specifications
- GPU model
- RAM capacity
- Storage type
- Operating system version
- Display resolution
- Game version

## 📊 Dataset

The dataset contains 1,200 records with the following features:

| Feature | Description | Data Type |
|---------|-------------|-----------|
| CPU | Processor model | Categorical |
| GPU | Graphics card model | Categorical |
| RAM_GB | Memory capacity in GB | Numerical |
| Storage_Type | Storage device type (HDD/SSD) | Categorical |
| OS_Version | Operating system version | Categorical |
| Resolution | Display resolution | Categorical |
| Game_Version | Game version | Categorical |
| Loading_Time_Seconds | Target variable - loading time | Numerical |

### Hardware Components in Dataset:
- **CPUs**: Ryzen 7 3700X, Ryzen 5 3600, Intel i5-9600K, Intel i7-9700K, Ryzen 9 3900X, Intel i9-9900K
- **GPUs**: RTX 2060, RTX 3060, GTX 1660, RTX 3080, RX 5700 XT, RX 580
- **Storage**: HDD, SATA SSD, NVMe SSD
- **Resolutions**: 1080p, 1440p, 4K

## 🔧 Data Preprocessing

### Key preprocessing steps implemented:

1. **Data Cleaning**:
   - Fixed inconsistent RAM values ('sixteen' → 16)
   - Standardized OS version formatting
   - Stripped whitespace from resolution values

2. **Missing Value Handling**:
   - Game_Version: 12 missing values → Mode imputation
   - Loading_Time_Seconds: 60 missing values → Mean imputation

3. **Feature Engineering**:
   - Label encoding for all categorical variables
   - MinMax scaling for numerical features

## 🤖 Machine Learning Models

### Models Tested:

#### 1. XGBoost Regressor (Best Performance)
- **R² Score**: 0.873 (87.3%)
- **Best Parameters**:
  - max_depth: 2
  - n_estimators: 48
- **Cross-validation**: 5-fold KFold

#### 2. Polynomial Linear Regression
- **R² Score**: 0.745 (74.5%)
- **Best Parameters**:
  - polynomial degree: 2

### Hyperparameter Tuning
- Used GridSearchCV with 5-fold cross-validation
- Optimized for R² score
- Tested multiple parameter combinations

## 📈 Feature Importance Analysis

The XGBoost model revealed the following feature importance rankings:

1. **Storage_Type** (4334.73) - Most critical factor
2. **Resolution** (892.90) - Second most important
3. **RAM_GB** (738.51) - Third most important
4. **GPU** (420.57)
5. **CPU** (288.30)
6. **OS_Version** (78.09)
7. **Game_Version** (47.38) - Least important

### Key Insights:
- **Storage type** has the most dramatic impact on loading times
- **Display resolution** significantly affects performance
- **RAM capacity** is crucial for optimal loading speeds
- Game version has minimal impact on loading performance

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn
```

### Usage

1. **Data Preparation**:
```python
# Run the preprocessing notebook
jupyter notebook preparation.ipynb
```

2. **Model Training**:
```python
# Train and evaluate models
jupyter notebook Model.ipynb
```

## 📊 Results Summary

| Model | R² Score | Key Strengths |
|-------|----------|---------------|
| XGBoost | **87.3%** | Best overall performance, handles non-linearity well |
| Polynomial Linear Regression | 74.5% | Good baseline, interpretable results |

## 🔍 Model Performance Details

The XGBoost model demonstrates excellent predictive capability with:
- **Training accuracy**: High performance with proper regularization
- **Cross-validation stability**: Consistent results across folds
- **Feature interpretability**: Clear importance rankings

## 🎮 Practical Applications

This model can be used for:
- **Hardware recommendation systems**
- **Gaming performance optimization**
- **System upgrade planning**
- **Game development optimization**
- **Hardware requirement specifications**

## 🔧 Technical Implementation

### Data Processing Pipeline:
1. Data loading and exploration
2. Missing value imputation
3. Categorical encoding
4. Feature scaling
5. Train-test split

### Model Training Pipeline:
1. Pipeline construction with preprocessing
2. Hyperparameter grid search
3. Cross-validation
4. Model evaluation
5. Feature importance analysis

## 📝 Future Improvements

Potential enhancements:
- **Feature engineering**: Create interaction terms between hardware components
- **Advanced models**: Try ensemble methods or neural networks
- **Additional features**: Include game genre, file sizes, or system optimization settings
- **Real-time prediction**: Deploy model as a web service
- **A/B testing**: Validate predictions against actual user experiences

## 🤝 Contributing

Contributions are welcome! Areas for improvement:
- Additional hardware configurations
- More sophisticated feature engineering
- Model deployment scripts
- Performance benchmarking tools

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

**Note**: This project demonstrates the significant impact of hardware specifications on gaming performance, with storage type being the most critical factor for loading times.