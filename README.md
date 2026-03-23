# Project 1 - Statistical Models Analysis

## 📋 Project Description

This project performs multiple linear regression analyses in two different contexts: analysis of advertising impact on sales and car price prediction.

## 🎯 Objectives

### Exercise 1: Advertising and Sales Analysis
To analyze the impact of different types of advertising (TV, Radio, and Newspaper) on sales.

### Exercise 2: Car Price Prediction
To develop regression models to predict used car prices, comparing different variable selection approaches.

## 📊 Datasets

### Dataset 1: Advertising
Contains information about advertising investments and resulting sales:
- **TV**: Investment in TV advertising
- **Radio**: Investment in radio advertising
- **Newspaper**: Investment in newspaper advertising
- **Sales**: Resulting sales (target variable)

### Dataset 2: Car Prices
Contains vehicle characteristics and their prices:
- **on road old**: Original vehicle price
- **on road now**: Current market price
- **years**: Vehicle age in years
- **km**: Mileage driven
- **rating**: Vehicle rating
- **condition**: Vehicle condition (1-10)
- **economy**: Fuel economy
- **top speed**: Maximum speed
- **hp**: Horsepower
- **torque**: Engine torque
- **current price**: Current price (target variable)

## 🔧 Technologies Used

- **Python 3.x**
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numeric computing
- **Matplotlib & Seaborn**: Data visualization
- **Scikit-learn**: Machine learning modeling
- **Statsmodels**: Statistical analysis and regression
- **SciPy**: Statistical tests

## 📁 Project Structure

```
Statistical_Models - project_1/
│
├── datasets/
│   ├── propaganda (2).csv         # Advertising dataset
│   └── preco_carro.csv            # Car prices dataset
│
├── Stat_Models.ipynb         # Main notebook
│
└── README.md                      # This file
```

## 🚀 How to Run

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels scipy jupyter
```

### Running the Notebook

1. Clone the repository or download the files
2. Ensure CSV files are in the `datasets/` folder
3. Open Jupyter Notebook:
   ```bash
   jupyter notebook Stat_Models.ipynb
   ```
4. Execute the cells sequentially

## 📈 Methodology

### Exercise 1: Advertising Analysis

#### 1. Descriptive Analysis
- Descriptive statistics of variables
- Distribution of investments

#### 2. Correlation Analysis
- Correlation and covariance matrix
- Correlation heatmap

#### 3. Multiple Regression Model
- Variables: TV, Radio, Newspaper → Sales
- Coefficient and significance analysis

#### 4. Residual Analysis
- Residuals vs fitted values plot
- Q-Q plot for normality verification
- Regression model assumptions verification

#### 5. Multicollinearity Analysis
- VIF (Variance Inflation Factor) calculation
- Identification of multicollinearity problems

### Exercise 2: Car Price Prediction

#### 1. Descriptive Analysis
- Descriptive statistics of vehicle characteristics
- Price distribution

#### 2. Correlation Analysis
- Identification of variables most correlated with price
- Complete correlation matrix
- Covariance matrix

#### 3. Comparative Modeling

**Model 1: All Variables**
- Uses all 10 available variables
- Baseline for comparison

**Model 2: Top 3 Variables**
- Uses the 3 variables most correlated with price
- Simplified model

**Model 3: Top 5 Variables**
- Uses the 5 variables most correlated with price
- Balance between simplicity and precision

#### 4. Model Evaluation
- Comparison of R², adjusted R², AIC and BIC
- Residual analysis
- Multicollinearity verification (VIF)
- Outlier detection (Z-score)

## 📊 Results

### Exercise 1: Advertising and Sales

**Correlations with Sales:**
- **TV**: 0.78 (strong correlation)
- **Radio**: 0.58 (moderate correlation)
- **Newspaper**: 0.23 (weak correlation)

**Regression Model:**
- **R²**: 0.897 (89.7% of variance explained)
- **Adjusted R²**: 0.896
- **Significant coefficients**: TV and Radio (p < 0.001)
- **Non-significant coefficient**: Newspaper (p = 0.860)

**Interpretation:**
- TV has the greatest impact on sales (coef: 0.0458)
- Radio also contributes significantly (coef: 0.1885)
- Newspaper shows no statistically significant effect

**Multicollinearity:**
- VIF < 4 for all variables (no serious problems)

### Exercise 2: Car Prices

**Variables Most Correlated with Price:**
1. **km** (mileage): -0.936 (strong negative correlation)
2. **on road now**: 0.283
3. **on road old**: 0.233
4. **condition**: 0.110
5. **rating**: 0.035

**Model Comparison:**

| Model | R² | Adjusted R² | AIC | BIC |
|--------|-----|-------------|-----|-----|
| **All Variables** | **0.995** | **0.995** | **20,999** | **21,053** |
| Top 3 variables | 0.143 | 0.141 | 26,180 | 26,199 |
| Top 5 variables | 0.147 | 0.143 | 26,179 | 26,208 |

**Best Model: All Variables**
- Explains 99.5% of price variance
- Best performance in all metrics
- Mileage (km) is the most important predictor

**Multicollinearity Observation:**
- Simplified models show high VIF for "on road old" and "on road now" (>70)
- Indicates strong multicollinearity between these variables
- Complete model manages these relationships better

## 🔍 Main Findings

### Advertising
1. TV is the most effective channel for driving sales
2. Radio complements the TV strategy well
3. Newspaper does not demonstrate significant impact on sales
4. Model explains almost 90% of sales variation

### Car Prices
1. Mileage is the most important factor (strong negative correlation)
2. Market prices (old/now) are also relevant
3. Vehicle condition has moderate impact
4. Model with all variables is superior to simplified ones
5. No significant outliers were detected

## 📝 Notes

- Regression linear assumptions verified through residual analysis
- Models show good fit to data
- Multicollinearity controlled in final models
- Complete statistical analyses with significance tests

## 👨‍💻 Author

Project developed by Lucas for study and learning purposes.

## 📄 License

This project is open source and available for educational purposes.

---

**Note**: This project demonstrates fundamental multiple linear regression and statistical analysis techniques applied to real business problems.
