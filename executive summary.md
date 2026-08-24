# Executive Summary

## Machine Learning and Time-Series-Based Hierarchical Demand Forecasting and Price Sensitivity Analysis in Retail

This capstone project examines how retailers can improve demand forecasting, inventory planning, and pricing decisions using the Walmart M5 Forecasting Competition dataset.

The study focuses on two connected business questions:

1. How can retailers generate accurate and consistent forecasts across item, store, category, department, and total-sales levels?
2. How strongly does price influence demand, and when are discounts likely to improve revenue?

## Business Context

Retail demand is difficult to forecast because sales are hierarchical, seasonal, and often intermittent. Individual products may have many zero-sales days, while aggregate demand can still show clear weekly and seasonal patterns. Inaccurate forecasts increase the risk of stockouts and excess inventory.

Price is also an important decision variable, but sales-only forecasting models may overlook how demand responds to price changes. This project combines machine learning forecasting with econometric price-elasticity analysis to support more informed retail decisions.

## Data Scope

The analysis uses a balanced subset of **90 items**:

- 30 items each from the Foods, Hobbies, and Household categories
- Stores across California, Texas, and Wisconsin
- **1,913 days** of daily sales and pricing observations

This selection provides a practical test bed containing both relatively stable demand and more volatile, sparse demand patterns.

## Analytical Approach

### Exploratory data analysis

The analysis examined demand patterns across items, categories, stores, states, weekdays, and calendar events. Key patterns included:

- Higher demand on weekends
- Significant sales increases during SNAP benefit periods
- High numbers of zero-sales days for some categories and items
- Smoother, more predictable patterns at aggregate levels than at item level

### Forecasting models

The project compared machine learning and intermittent-demand approaches, including gradient boosting, Random Forest, and a two-stage hurdle model. The hurdle model separates the probability of a sale from the quantity sold, making it suitable for zero-inflated retail demand.

A **weighted ensemble** combined the strengths of gradient boosting, Random Forest, and the hurdle model to produce more balanced and stable forecasts.

### Hierarchical reconciliation

A bottom-up forecasting strategy was used. Demand was first forecast at the item-store level and then aggregated to category, department, store, and total levels. This ensures that forecasts remain mathematically consistent across the retail hierarchy.

### Price elasticity and simulation

A log-log regression model estimated price elasticity of demand. Four pricing scenarios were simulated to assess the effects of price changes on sales volume and revenue.

## Key Results

### Forecasting performance

The weighted ensemble was the best-performing forecasting approach:

| Metric | Result |
| --- | ---: |
| Mean Absolute Error (MAE) | **3.84** |
| Root Mean Squared Error (RMSE) | **6.49** |
| R-squared | **0.736** |

The results indicate that combining complementary models improved predictive accuracy and stability for complex, intermittent retail demand.

### Price sensitivity

The estimated average price elasticity of demand was **0.304**, indicating relatively inelastic demand in the selected sample. Price also had a weak statistical relationship with sales:

- Price-sales correlation: **0.12**
- Price-model R-squared: **0.04**

Scenario analysis produced two notable findings:

- A **25% price reduction** led to only a **4.41% decrease in revenue**.
- A **25% price increase** resulted in almost no volume loss in the tested scenario.

## Business Implications

The findings suggest that demand is influenced more by seasonality, weekends, SNAP effects, calendar patterns, and consumption behavior than by price alone. For the products studied, aggressive discounting may not generate enough additional volume to justify the revenue trade-off.

Retailers should therefore prioritize:

- Product availability during peak-demand periods
- Inventory positioning informed by consistent hierarchical forecasts
- Calendar and behavioral signals in demand-planning systems
- Targeted pricing decisions instead of broad discounting
- Automated machine learning pipelines instead of manual or spreadsheet-based forecasting

## Conclusion

This project demonstrates how an integrated forecasting and pricing framework can turn complex retail data into actionable business insight. The weighted ensemble improved demand prediction, while bottom-up aggregation ensured consistency across management levels. The elasticity results showed that demand in the selected sample was relatively price-insensitive, highlighting the importance of availability and seasonal planning over deep discounts.

Future development could extend the framework with real-time promotions, weather, competitor pricing, and broader product coverage to improve scalability and deployment readiness.
