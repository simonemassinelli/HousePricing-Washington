# Housing Price Modeling: A Generalized Linear Model Approach

## About the Project
This repository contains a University project developed during my Bachelor's degree. 
**Goal:** Build a statistical model capable of predicting the price of a house given features such as location, age, and size. This prediction model aims to support real estate agencies by providing a reliable reference point for human evaluation.

## Dataset & Data Cleaning
The project utilizes the **Kaggle - USA House Prices** dataset, containing over 4,000 records of houses in Washington. 

Initial data cleaning steps included:
* Removing anomalous rows with zero values in the price, bathrooms, and bedrooms columns.
* Eliminating extreme outliers (prices below $10,000 or above $3.7M) and houses with a condition score of 1 to prevent distortion during the model's learning process.

## Feature Engineering
A significant portion of the project focused on transforming raw data into meaningful predictors:
* **Geographical Transformation:** The categorical `statezip` feature was converted into a numerical ratio by dividing the mean price of a specific statezip by the aggregate mean of all other statezips.
* **Temporal Features:** Instead of using the raw construction year, I calculated the `age` of the house and the `time from renovation`. These were combined into an `effective age` metric.
* **Weighted Age:** Because the impact of age on price varies by location, I multiplied the effective age by location-specific correlations to create a `weighted age` variable.
* **Outdoor Space:** Created an `outdoor square footage` feature by subtracting the house's ground floor projection from the total lot size.

## Methodology & Modeling
Exploratory Data Analysis revealed that the target variable (price) followed a Gamma distribution. 
* **Model Selection:** I implemented a **Generalized Linear Model (GLM)** using a **Gamma distribution** and a **Log link function**.
* **Data Split:** The data was split into an 80% training set and a 20% test set.
* **Transformations:** To resolve issues with heteroskedasticity and non-linear relationships observed in the residuals, I applied a logarithmic transformation to the location variable and a square root transformation to the square footage.
* **Bias Correction:** A binary variable labeling "economic houses" (location ratio < 0.65) was added to mitigate a bias that overestimated cheaper homes.

## Results & Evaluation
The final GLM utilized location, view, square footage, condition, weighted age, and waterfront status as predictors.
* **Performance:** The model achieved a **Pseudo R-squared (CS) of 0.955**, meaning the included variables effectively explain the variance in price. All predictors yielded statistically significant p-values (0.00).
* **Error Rate:** The Mean Absolute Percentage Error (MAPE) was reduced to approximately **19%**.
* **Future Improvements:** A slight bias remains (overestimating economic houses and underestimating luxury ones). Future iterations would benefit from additional data regarding interior material quality or negative neighborhood externalities (e.g., proximity to landfills).

## Author
- Simone Massinelli
