# Strategic Logistics Planning and Data Analysis

## 📌 Project Overview

This project focuses on strategic planning and data exploration in logistics using Python and data science techniques. The objective is to analyze delivery operations, identify important performance indicators, understand factors affecting delivery efficiency, and develop analytical models that can support better logistics decision-making.

The analysis uses a logistics delivery dataset containing **25,000 delivery records** with information about delivery partners, package types, vehicle types, delivery modes, regions, weather conditions, delivery distance, package weight, delivery time, expected delivery time, delivery status, customer ratings, and delivery costs.

---

## 🎯 Project Objectives

The main objectives of this project are:

- Analyze logistics and delivery performance.
- Identify key performance indicators (KPIs).
- Evaluate factors affecting on-time delivery.
- Analyze delivery partner performance.
- Study the impact of weather conditions on logistics operations.
- Compare regional and vehicle performance.
- Analyze the relationship between distance and delivery cost.
- Build a machine learning model to predict delivery time.
- Use clustering to identify different delivery segments.
- Provide strategic recommendations for improving logistics efficiency.

---

## 📊 Key Performance Indicators

The following KPIs were analyzed:

- Total Deliveries
- On-Time Delivery Rate
- Delivery Delay Rate
- Average Delivery Time
- Average Delivery Cost
- Average Cost per Kilometer
- Average Delivery Rating

### Overall Results

| KPI                     |     Result |
| ----------------------- | ---------: |
| Total Deliveries        |     25,000 |
| On-Time Delivery Rate   |     73.32% |
| Delivery Delay Rate     |     26.68% |
| Average Delivery Time   | 6.25 Hours |
| Average Delivery Cost   |    ₹864.94 |
| Average Cost per KM     |      ₹7.04 |
| Average Delivery Rating |   3.67 / 5 |

---

## 🔍 Analysis Performed

### 1. Data Exploration and Cleaning

The dataset was examined for:

- Dataset structure
- Data types
- Missing values
- Unique values
- Data consistency

The delivery time and expected delivery time columns required preprocessing and were converted into numerical values for analysis.

### 2. Feature Engineering

New features were created:

- `delay_hours`
- `cost_per_km`
- `on_time_delivery`

These features helped evaluate delivery efficiency and operational performance.

### 3. Exploratory Data Analysis

The following analyses were performed:

- Delivery partner performance
- Weather impact on delivery performance
- Regional performance analysis
- Distance versus delivery cost analysis
- Vehicle type performance

### 4. Machine Learning – Delivery Time Prediction

A **Random Forest Regression** model was developed to predict delivery time.

#### Features Used

- Distance
- Package Weight
- Delivery Cost
- Weather Condition
- Vehicle Type
- Delivery Mode

#### Model Performance

| Metric                  |     Result |
| ----------------------- | ---------: |
| Mean Absolute Error     | 1.36 Hours |
| Root Mean Squared Error | 1.72 Hours |
| R² Score                |       0.70 |

The model explains approximately **70% of the variation in delivery time**.

### 5. K-Means Clustering

K-Means clustering was applied using:

- Distance
- Package Weight
- Delivery Time
- Delivery Cost

Three delivery segments were identified:

| Cluster   | Description                 |
| --------- | --------------------------- |
| Cluster 0 | Heavy Package / Short Route |
| Cluster 1 | Light Package / Low Cost    |
| Cluster 2 | Long Distance / High Cost   |

The **Long Distance / High Cost** cluster contained the largest number of deliveries and represents an important area for route optimization and resource allocation.

---

## 💡 Key Insights

- The overall on-time delivery rate was **73.32%**, while **26.68%** of deliveries experienced delays.
- Delhivery showed the highest on-time delivery performance among the analyzed partners.
- Xpressbees had the lowest on-time delivery rate.
- Weather had a significant impact on delivery performance.
- Stormy conditions resulted in the lowest on-time delivery rate and the longest delivery times.
- East had the highest regional on-time delivery performance.
- Central showed the lowest on-time performance.
- Long-distance deliveries were associated with higher delivery costs and longer delivery times.
- The Random Forest model achieved an R² score of **0.70**, showing useful predictive capability.
- K-Means clustering identified a large segment of long-distance and high-cost deliveries that could be prioritized for optimization.

---

## 🚀 Strategic Recommendations

1. Implement weather-aware route planning during rainy and stormy conditions.
2. Prioritize optimization of long-distance and high-cost deliveries.
3. Investigate lower-performing delivery partners to identify causes of delays.
4. Improve resource allocation in regions with lower on-time delivery performance.
5. Use predictive analytics to estimate delivery times and improve planning.
6. Use delivery clustering to develop different operational strategies for different delivery segments.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📁 Project Structure

```text
Strategic-Logistics-Planning-Data-Analysis/
│
├── Delivery_Logistics.csv
├── requirements.txt
├── README.md
│
└── notebooks/
    └── logistics_analysis.ipynb
```
