# 📊 Machine Learning: Life Satisfaction & Housing Analysis

This repository contains two foundational machine learning projects. The primary focus is exploring the relationship between economic indicators and human well-being, alongside a data-fetching pipeline for housing market analysis.

---

## 📂 Project 1: Life Satisfaction Prediction

**Objective:** Build a Linear Regression model to predict a country’s "Life Satisfaction" score based on its **GDP per Capita**. This project explores the age-old question: *Does money make people happy?*

### 🛠️ Process

1. **Data Sourcing:** Combines the **OECD Better Life Index** and **IMF World Economic Outlook** databases.
2. **Preprocessing:** * Joins datasets on the "Country" index.
* Filters data for total population consistency.
* Selects GDP per Capita as the feature () and Life Satisfaction as the target ().


3. **Modeling:** Implements `sklearn.linear_model.LinearRegression`.
4. **Prediction:** Uses the trained model to estimate the satisfaction score for **Cyprus**, a country missing from the original OECD index.

### 📈 Results & Visualization

The model generates a "Line of Best Fit" through the raw scatter plot data.

* **Cyprus Prediction:** For a GDP per capita of **$22,587**, the model predicts a life satisfaction of approximately **5.96**.

---

## 📂 Project 2: California Housing Data Pipeline

**Objective:** Create an automated pipeline to download and inspect the California Housing dataset, identifying key geographical and demographic factors.

### ⚙️ Features

* **Automated Retrieval:** Python scripts to clone data from GitHub and extract compressed `.tgz` files.
* **Exploratory Data Analysis (EDA):** * Inspection of feature distributions (longitude, latitude, housing age, etc.).
* Analysis of `ocean_proximity` categorical values.
* Identification of missing data (e.g., `total_bedrooms`).



---

## 🛠️ Tech Stack

* **Language:** Python 3.9
* **Libraries:**
* `Pandas`: Data manipulation and merging.
* `NumPy`: Numerical array handling.
* `Matplotlib`: Statistical visualizations.
* `Scikit-Learn`: Linear Regression modeling.



---

## 🚀 How to Use

1. **Install dependencies:**
```bash
pip install pandas numpy matplotlib scikit-learn

```


2. **Run the notebook:**
Open the `.ipynb` file in Jupyter or Google Colab and run the cells in order. The data will be automatically cloned from the source repositories.

