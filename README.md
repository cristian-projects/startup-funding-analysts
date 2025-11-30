# Startup Funding Analysis & Prediction

## 📊 Project Overview
This project analyzes startup funding patterns to identify top-funded startups and sectors, and builds predictive models for future investment trends using machine learning and deep learning techniques.

## 🎯 Research Questions
1. Which startups and sectors receive the most funding?
2. What are the key factors influencing funding amounts?
3. Can we predict future investment trends based on historical patterns?

## 📁 Dataset
- **Source**: Indian Startup Funding Database (2017)
- **Records**: 2,422 funding deals
- **Features**: Startup names, funding amounts, industries, locations, investors
- **File**: `startup_funding.csv`

## 🛠️ Methodology
### Machine Learning Models
- Linear Regression (baseline)
- K-Nearest Neighbors (KNN)
- Random Forest
- Gradient Boosting

### Deep Learning
- Neural Network (4 hidden layers: 128→64→32→16)
- Batch normalization and dropout
- Early stopping for optimal training

### Key Features
- Industry vertical encoding
- Investment type classification
- Geographic location analysis
- Temporal features (year, month, quarter)
- Interaction terms for complex relationships

## 📈 Key Findings
- **Top Industries**: Consumer Internet, eCommerce, Technology
- **Leading Cities**: Bangalore, Mumbai, New Delhi
- **Investment Patterns**: Private Equity shows highest average deal sizes
- **Model Performance**: Comprehensive comparison across ML and DL approaches

## 🏆 Results
- Best performing model identified through R² score comparison
- Feature importance analysis for interpretability
- Cross-validation for robust evaluation
- Predictive scenarios for future funding trends

## 📦 Requirements
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
# Optional for deep learning:
pip install tensorflow keras
```

## 🚀 Usage
1. Clone the repository
2. Install required packages
3. Run the notebook: `CISB 60 - Template.ipynb`
4. Execute cells sequentially for complete analysis

## 👨‍💻 Author
- **Name**: Cristian Rodriguez
- **Course**: CISB 60 – Machine Learning and Deep Learning (Fall, 2025)
- **Institution**: California State University, San Bernardino

## 📄 License
This project is for educational purposes as part of the CISB 60 course requirements.

## 🔗 Links
- [Dataset Source](https://www.trak.in/tag/indian-startup-funding/)
- [Course Repository](#)
