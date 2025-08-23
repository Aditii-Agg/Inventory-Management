# Food Demand Forecasting

This project focuses on forecasting weekly food demand using historical order data from multiple fulfillment centers.  
The dataset was originally released as part of a machine learning hackathon by Genpact and Analytics Vidhya.  
The project leverages machine learning techniques to predict demand, aiming to optimize supply chain and inventory management.

---

## 📂 Repository Structure

```
.
├── fulfilment_center_info.csv   # Metadata about fulfillment centers (location, type, etc.)
├── meal_info.csv                # Metadata about meals (category, cuisine)
├── train.csv                    # Training dataset with historical demand
├── test.csv                     # Test dataset for predictions
├── sample_submission.csv        # Sample format for submission file
├── major_project.py             # Main script for training and prediction
└── README.md
```

---

## 🚀 Features

- Data preprocessing and feature engineering for demand forecasting.
- Machine learning models for predicting food demand.
- Evaluation using standard regression metrics.
- Submission file generation in required format.

---

## 🔧 Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/Food-Demand-Forecasting.git
   cd Food-Demand-Forecasting
   ```

2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the project script:
   ```bash
   python major_project.py
   ```

---

## 📊 Dataset

- **train.csv**: Historical weekly demand data.
- **test.csv**: Data for generating predictions.
- **fulfilment_center_info.csv**: Information about fulfillment centers.
- **meal_info.csv**: Meal details like category and cuisine.
- **sample_submission.csv**: Required submission format.

---

## 📜 License

This project is provided for educational purposes based on a publicly available dataset from Analytics Vidhya.  
