# Data Science Capstone Project Report: SpaceX Falcon 9 First Stage Landing Prediction

## 1. Executive Summary

This project aims to predict the success of SpaceX Falcon 9 first stage landings. SpaceX offers launch prices at $62 million, whereas other providers cost upwards of $165 million. Much of the savings come from reusing the first stage. By predicting whether the first stage will land, we can determine the cost of a launch.

**Methods used:**

- Data Collection via SpaceX API and Web Scraping.
- Data Wrangling and Exploratory Data Analysis (EDA) using SQL and Visualization.
- Interactive Analytics with Folium maps and Plotly Dash.
- Predictive Modeling using Logistic Regression, SVM, Decision Trees, and KNN.

**Key Results:**

- The overall success rate has significantly improved over time.
- Logistic Regression, SVM, and KNN all achieved an accuracy of ~83% on the test set.
- Payload mass and launch site are significant factors in landing success.

## 2. Introduction

The objective of this project is to build a machine learning pipeline to predict the landing success of Falcon 9 first stages. This information is crucial for competing companies like Space Y to estimate launch costs effectively.

## 3. Data Collection - SpaceX API

Data was collected from the SpaceX REST API. We focused on past launches, retrieving details such as:

- Booster Version
- Payload Mass and Orbit
- Launch Site
- Outcome and Flights
- Core details (Block, Reused, Grid Fins, Legs)

**Link:** [GitHub Repo/1_Data_Collection_API.ipynb]

## 4. Data Collection - Web Scraping

To supplement the API data, we scraped Wikipedia for Falcon 9 launch records. This provided a historical context and additional details on early launches.

- Tool: BeautifulSoup
- Source: Wikipedia "List of Falcon 9 and Falcon Heavy launches"

**Link:** [GitHub Repo/2_Data_Collection_Web_Scraping.ipynb]

## 5. Data Wrangling Methodology

Data from both sources was merged and cleaned:

- Handled missing values (e.g., Payload mass mean imputation).
- Created a binary 'Class' label (1 = Success, 0 = Failure) based on the 'Outcome' column.
- One-hot encoding was applied to categorical features (Orbit, Launch Site, etc.).

**Link:** [GitHub Repo/3_Data_Wrangling.ipynb]

## 6. EDA with Data Visualization

Visualizations provided key insights:

- **Flight Number vs. Payload Mass**: Later flights tend to be more successful.
- **Launch Site Success Rates**: KSC LC-39A and VAFB SLC-4E show high performance.
- **Orbit Types**: ES-LEO, GEO, HEO, and SSO have 100% success rates in our sample.

**Link:** [GitHub Repo/4_EDA_Visualization.ipynb]

## 7. EDA with SQL

Using SQLite, we performed deep-dive queries:

- Identified unique launch sites (CCAFS SLC-40, KSC LC-39A, etc.).
- Calculated average payloads and first successful landing dates.
- Ranked outcomes by date and payload range.

**Link:** [GitHub Repo/5_EDA_SQL.ipynb]

## 8. Interactive Visual Analytics

### Folium Map

- Plotted all launch sites with success/failure markers.
- Calculated distances to coastlines and highways to understand site selection.
- All sites are strategically located near the ocean to ensure safety during aborts or landing attempts.

**Link:** [GitHub Repo/6_Interactive_Visual_Analytics_Folium.ipynb]

### Plotly Dash App

- Built an interactive dashboard to filter results by launch site and payload range.
- Real-time pie charts showing success distributions.
- Scatter plots showing the correlation between payload mass and success.

**Link:** [GitHub Repo/7_Plotly_Dash_App.py]

## 9. Predictive Analysis

Four machine learning models were trained using GridSearchCV for hyperparameter tuning:

- **Logistic Regression**: Best for baseline prediction.
- **SVM**: Handled high-dimensional encoded features well.
- **Decision Tree**: Provided interpretable results but was prone to slight overfitting.
- **KNN**: Successfully grouped similar mission profiles.

**Best Model:** Logistic Regression, SVM, and KNN tied for the highest test accuracy (0.833). Logistic Regression is recommended for its simplicity and interpretability.

**Link:** [GitHub Repo/8_Predictive_Analysis.ipynb]

## 10. Conclusion

SpaceX's landing success is highly correlated with the flight number (experience) and technological improvements (Block version). The predictive models developed here can provide a reliable estimate for landing outcomes, enabling better financial planning and competitive analysis in the aerospace industry.
