# 🌫️ Air Quality Data Preprocessing & Analysis

## 📌 Project Overview

This project focuses on **data preprocessing and exploratory data analysis (EDA)** of an air quality dataset. The goal is to clean, transform, and analyze the dataset to make it suitable for further machine learning or statistical modeling.

The dataset contains sensor readings related to pollutants and environmental conditions such as CO, NOx, temperature, humidity, and more.

---

## 📂 Dataset Information

* Original dataset: Air Quality dataset (converted from `.xlsx` to `.csv`)
* Missing values are represented by **-200**
* Features include:

  * CO(GT), NOx(GT), NO2(GT)
  * PT08 sensor readings
  * Temperature (T), Relative Humidity (RH), Absolute Humidity (AH)

---

## ⚙️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 🔧 Data Preprocessing Steps

### 1. Handling Missing Values

* Identified missing values represented as **-200**
* Replaced them with `NaN`
* Filled missing values using **mean imputation**

### 2. Data Understanding

* Calculated:

  * Mean
  * Minimum
  * Maximum
* Helped understand feature distribution and skewness

### 3. Outlier Detection

* Used **IQR (Interquartile Range)** method
* Identified extreme values beyond acceptable range

### 4. Feature Scaling

* Applied **Min-Max Scaling**
* Transformed values into range **[0, 1]**
* Ensured uniformity across features

---

## 📊 Exploratory Data Analysis (EDA)

### Correlation Analysis

* Used heatmap to visualize relationships between features
* Identified strong correlations (e.g., CO(GT) & PT08.S1(CO))

### Scatter Plots

* Visualized trends across:

  * CO(GT)
  * NOx(GT)
  * Temperature (T)
  * Humidity (RH)

---

## 📈 Key Insights

* Presence of **pollution spikes** indicating abnormal events
* **Cyclic patterns** observed in temperature and humidity
* Strong correlation between **sensor readings and gas concentrations**
* Some anomalies may indicate **sensor errors or noise**

---

## 🚀 How to Run the Project

1. Open the notebook in Google Colab
2. Upload the dataset file
3. Run all cells sequentially

Or run locally:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

```bash
jupyter notebook Data_Preprocessing.ipynb
```

---

## 📌 Future Improvements

* Apply advanced imputation techniques
* Perform time-series analysis
* Build predictive machine learning models
* Handle outliers using transformation techniques

---

## 📎 Project Structure

```
├── Data_Preprocessing.ipynb
├── AirQualityUCI.csv
└── README.md
```

---

## 👨‍💻 Author

Piyush Raj

---

## 📜 License

This project is for educational and research purposes.
