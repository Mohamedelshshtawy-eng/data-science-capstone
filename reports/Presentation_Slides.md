# SpaceX Falcon 9 Landing Prediction

## Capstone Project Presentation - IBM Data Science

---

## 1. Executive Summary

- **Problem:** Predict Falcon 9 first stage landing success to estimate launch costs.
- **Methods:** API collection, Web Scraping, SQL, Data Visualization, ML.
- **Results:** 83.3% Accuracy on test data using Logistic Regression/SVM/KNN.
- **Insight:** Success rates increase with flight number and specific orbits.

---

## 2. Introduction

- **Project Goal:** Build a predictive model for SpaceX landing success.
- **Data Scientist Role:** Helping a competitor estimate launch costs.
- **Context:** Reuse of rocket boosters saves millions ($165M vs $62M).

---

## 3. Data Collection - SpaceX API

- **Tool:** `requests.get()` from SpaceX API v4.
- **Data Points:** Rocket, Payload, Launchpad, Cores.
- **Processing:** Filtered for Falcon 9, extracted specific technical features.
- [GitHub URL/1_Data_Collection_API.ipynb]

---

## 4. Data Collection - Web Scraping

- **Tool:** BeautifulSoup & Wikipedia.
- **Process:** Extracted HTML tables, cleaned strings, handled Unicode.
- **Focus:** Historical launch records and additional booster versions.
- [GitHub URL/2_Data_Collection_Web_Scraping.ipynb]

---

## 5. Data Wrangling Methodology

- **Process:** Missing value mean imputation, Type conversion.
- **Target Labeling:** Created 'Class' (1 = Success, 0 = Failure).
- **Final Dataset:** 90 launch records with 18 features (cleaned).
- [GitHub URL/3_Data_Wrangling.ipynb]

---

## 6. EDA with Data Visualization

- **Flight Number vs Success:** Positive correlation observed.
- **Payload vs Launch Site:** Success rates vary by site (VAFB vs CCAFS).
- **Orbit Success Rate:** ES-LEO, GEO, HEO, SSO are highly successful.
- [GitHub URL/4_EDA_Visualization.ipynb]

---

## 7. EDA with SQL

- **Database:** SQLite.
- **Key Findings:**
  - First success on Ground Pad: 2015-12-22.
  - Highest payload capacity observed for specific boosters.
  - Ranking of landing outcomes shows higher success frequency in later years.
- [GitHub URL/5_EDA_SQL.ipynb]

---

## 8. Interactive Visual Analytics (Folium)

- **Geospatial Insights:**
  - Sites are coastal for safety and recovery.
  - Distances to highways and railways allow for heavy logistics.
  - Proximity to coastline minimizes risk to populations.
- [GitHub URL/6_Interactive_Visual_Analytics_Folium.ipynb]

---

## 9. Plotly Dash Dashboard

- **Features:** Site dropdown, Payload Range Slider.
- **Visuals:** Success Pie Chart, Payload-Outcome Scatter Plot.
- **Insight:** Dashboard allows dynamic exploration of failure patterns.
- [GitHub URL/7_Plotly_Dash_App.py]

---

## 10. Predictive Analysis & Conclusion

- **Models Tested:** Logistic Regression, SVM, Decision Tree, KNN.
- **Performance:**
  - Best: Logistic Regression/SVM /KNN (83.3% test accuracy).
  - Best Parameters found via GridSearchCV.
- **Conclusion:** Machine Learning reliably predicts success; SpaceX's reliability is maturing rapidly.
- [GitHub URL/8_Predictive_Analysis.ipynb]
