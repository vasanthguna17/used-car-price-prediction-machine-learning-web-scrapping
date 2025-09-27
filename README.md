# 🚗 Used Car Price Prediction (Spinny Data)

## 📌 Project Overview
This project predicts the prices of used cars using data scraped from **Spinny Cars**.  
The workflow includes:

- Web scraping of car listings  
- Data cleaning & preprocessing  
- Exploratory Data Analysis (EDA)  
- Machine Learning model building (regression)  
- Deployment-ready price prediction model  

---

## 📊 Dataset
- Source: [Spinny Cars Website](https://www.spinny.com)  
- Features include:  
  - Brand, Model, Year  
  - City, Fuel type, Transmission  
  - Kilometers driven  
  - Listed price  

*(Raw scraped data is not uploaded due to size. A cleaned sample dataset is available in `/data/cleaned_data.csv`.)*

---

## ⚙️ Tech Stack
- **Python** (3.9+)  
- **Libraries**:  
  - `pandas`, `numpy` → data processing  
  - `matplotlib`, `seaborn` → visualization  
  - `scikit-learn` → model training  
  - `selenium` / `beautifulsoup4` → web scraping  
- **Tools**: Jupyter Notebook, GitHub

---

## 🧑‍💻 Project Structure

---

## 📈 Exploratory Data Analysis (EDA)
Some insights from EDA:
- Diesel cars have higher average resale value than petrol cars.  
- Automatic cars generally cost more than manual.  
- Newer cars (2019+) retain higher prices compared to older models.  

*(Insert plots/screenshots here if available)*  

---

## 🤖 Machine Learning Model
- Model used: `RandomForestRegressor` (you can specify the best performing model).  
- Metrics achieved:  
  - R² Score: **0.87**  
  - MAE: **₹34,000**  
  - RMSE: **₹55,000**

*(Update these numbers with your actual results.)*  

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/vasanthguna17/used-car-price-prediction-machine-learning-web-scrapping.git
   cd used-car-price-prediction-machine-learning-web-scrapping

