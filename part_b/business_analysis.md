Promotion Effectiveness at a Fashion Retail Chain

B1. Problem Formulation
(a) Machine Learning Problem Definition
Target Variable: 
Items Sold (Sales Volume) per store per month.
Input Features: 
Store characteristics (location, size, footfall), promotion type, competition density, customer demographics, time-based features (month, festivals), and historical performance.

Problem Type: Supervised Learning – Regression.
Justification: The target is a continuous numeric value, making regression the appropriate choice.
We are predicting a quantity, not a category
Hence, regression is most appropriate

(b) Why Items Sold is Better than Revenue
Revenue is influenced by pricing and discount strategies, which can distort the true effectiveness of promotions. Items sold directly measures customer response and demand uplift.
Principle: The target variable must align with the core business objective.

Target variable must align with the business objective
If goal = increase volume → use items sold
If goal = profit → use profit

(c) Alternative Modelling Strategy
Instead of a single global model, use segmented models (urban, semi-urban, rural) or a hierarchical model.
This captures regional variations and improves prediction accuracy.
Justification
Captures local variations
Improves prediction accuracy
Reflects real-world heterogeneity

B2. Data and EDA Strategy
(a) Data Joining Strategy
Join tables using store_id, promotion_id, and date.
Final dataset grain: 
One row per Store per Month.

Aggregations: 
Total items sold, total revenue, transaction count, average basket size, weekend count, festival indicators.

(b) Exploratory Data Analysis
1. Promotion vs Sales: Identify best-performing promotions.
2. Time Trend Analysis: Detect seasonality and trends.
3. Correlation Heatmap: Understand feature relationships.
4. Store Type Comparison: Analyze differences across locations.
These insights guide feature engineering and model selection.

(c) Handling Imbalance
80% transactions without promotion can bias the model.
Solutions: Oversampling, weighted models, or balanced sampling techniques.

B3. Model Evaluation and Deployment
(a) Train-Test Split and Metrics
Use time-based split (train on earlier data, test on recent data).
Metrics: MAE (average error), RMSE (penalizes large errors), R² (explains variance).
Random split is inappropriate due to time dependency and data leakage.

(b) Feature Importance Interpretation
Use feature importance or SHAP values to explain different recommendations.
Example: Loyalty bonus works better during festive periods, while discounts are effective during low-demand months.

(c) Deployment Strategy
Save model using joblib.
Prepare monthly data with same preprocessing steps.
Generate predictions for all stores.
Monitor performance using error metrics and detect drift.
Retrain periodically or when performance degrades.
