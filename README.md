# 🏠 House Price Prediction using Machine Learning

A machine learning project that predicts house prices based on various property features using **Linear Regression**. This project demonstrates the complete workflow of building a regression model—from data loading and visualization to training, evaluation, and prediction.

---

## 📌 Project Overview

House prices depend on multiple factors such as the number of bedrooms, bathrooms, living area, and property condition. This project uses **Linear Regression** to predict house prices based on these features.

The notebook covers:

- Data Loading
- Data Exploration
- Data Visualization
- Feature Selection
- Model Training
- Model Evaluation
- Prediction Visualization

---

## 🚀 Features

- 📊 Exploratory Data Analysis (EDA)
- 📈 Data Visualization using Seaborn
- 🤖 Linear Regression Model
- 📉 Model Evaluation using MSE and R² Score
- 📌 Actual vs Predicted Price Visualization

---

## 🛠️ Technologies Used

- Python 3
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📂 Project Structure

```
House-Price-Prediction/
│
├── house-price.ipynb
├── data.csv
├── README.md
└── requirements.txt
```

---

## 📊 Dataset

The dataset (`data.csv`) contains various house-related features used to predict house prices.

### Features Used

| Feature | Description |
|---------|-------------|
| bedrooms | Number of bedrooms |
| bathrooms | Number of bathrooms |
| sqft_living | Living area in square feet |
| sqft_lot | Lot size in square feet |
| floors | Number of floors |
| waterfront | Waterfront property (0/1) |
| view | View rating |
| condition | House condition |
| sqft_above | Above-ground living area |

### Target Variable

- **price**

---

## 📈 Exploratory Data Analysis

The project performs:

- Statistical Summary (`describe()`)
- Pairplot Visualization
- Data Inspection

---

## 🤖 Machine Learning Model

**Algorithm Used**

- Linear Regression

The dataset is split into:

- **80% Training Data**
- **20% Testing Data**

using:

```python
train_test_split(test_size=0.2, random_state=39)
```

---

## 📊 Model Evaluation

The model performance is measured using:

- Mean Squared Error (MSE)
- R² Score

Example:

```python
mse = mean_squared_error(y_test, y_pred)
r2 = r2_score(y_test, y_pred)
```

---

## 📉 Visualization

The notebook generates a scatter plot comparing:

- Actual House Prices
- Predicted House Prices

This helps visualize the prediction accuracy of the model.

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/House-Price-Prediction.git
```

Go to the project folder:

```bash
cd House-Price-Prediction
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
house-price.ipynb
```

Run all the cells to:

1. Load the dataset
2. Train the model
3. Evaluate performance
4. Predict house prices

---

## 📦 Requirements

Create a `requirements.txt` file with:

```
numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter
```

Install using:

```bash
pip install -r requirements.txt
```

---

## 🔮 Future Improvements

- Feature Engineering
- Data Cleaning and Missing Value Handling
- Hyperparameter Optimization
- Compare Multiple Regression Models
- Deploy the model using Flask or Streamlit
- Build a web-based prediction interface

---

## 📸 Output

The notebook includes:

- Pairplot for feature relationships
- Scatter plot of Actual vs Predicted Prices
- Model evaluation metrics

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Push your branch
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Zaheer Alam**

GitHub: https://github.com/your-github-username

---

⭐ If you found this project helpful, consider giving it a **Star** on GitHub!
