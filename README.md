# Retail Demand Forecasting & Price Sensitivity Analysis

An end-to-end data science and econometric framework evaluating daily retail demand patterns, hierarchical sales reconciliation, and price elasticity using a balanced subset of the Walmart M5 dataset.

## Executive Overview
Predictive accuracy in retail inventory management directly impacts profitability—underestimating demand leads to stockouts, while overestimating causes excess holding costs. This project combines gradient boosting, a zero-inflated two-stage hurdle model, bottom-up hierarchical reconciliation, and log-log price elasticity modeling across a balanced 90-item dataset spanning 1,913 days across California, Texas, and Wisconsin.

---

## Key Results

### 1. Predictive Model Performance
A weighted ensemble combining gradient boosting, Random Forest, and a two-stage hurdle model delivered the strongest overall performance:

| Metric | Score | Business Insight |
| :--- | :--- | :--- |
| **MAE** | **3.84** | Average deviation of ~3.8 units per item/day[cite: 1]. |
| **RMSE** | **6.49** | Robust handling of extreme sales spikes and intermittent zeros[cite: 1]. |
| **$R^2$** | **0.736** | Captures ~73.6% of total daily sales variance[cite: 1]. |

### 2. Price Elasticity & Demand Insights
* **Price Inelasticity:** The estimated average price elasticity of demand was **0.304**, indicating highly inelastic price responsiveness in the sample[cite: 1].
* **Linear Dependence:** Unit sales and price exhibited minimal linear correlation ($R^2 = 0.04$, correlation = 0.12)[cite: 1].
* **Scenario Simulations:**
  * A **25% price reduction** resulted in only a **4.41% revenue loss**[cite: 1].
  * A **25% price increase** led to virtually zero loss in sales volume[cite: 1].
* **Primary Demand Drivers:** Sales volume is significantly more responsive to SNAP benefit issuance, calendar events, weekends, and seasonal trends than to price alterations alone[cite: 1].

---

## Technical Methodology

1. **Exploratory Data Analysis:** Identified day-of-week demand spikes, SNAP-related purchasing increases, and product-specific sparsity across 90 items in Foods, Hobbies, and Household categories[cite: 1].
2. **Feature Engineering:** Constructed calendar signals, event indicators, and pricing features optimized for intermittent demand series[cite: 1].
3. **Two-Stage Hurdle Model:** Separates the *probability of a transaction occurring* from the *quantity sold* to resolve zero-inflated daily sales patterns[cite: 1].
4. **Hierarchical Reconciliation:** Implements bottom-up forecasting starting at the item-store level to ensure lower-level forecasts aggregate consistently up to department, store, and total-sales views[cite: 1].
5. **Econometric Elasticity:** Applied log-log regression models to compute point elasticities and simulate revenue impacts under varied pricing scenarios[cite: 1].

---

## Repository Structure

```text
├── Datasets/
│   ├── Rawdata/                 # Original M5 sales, calendar, price, and submission files
│   └── Processed_data/          # Processed and feature-engineered subset
├── Jupyter_Notebooks/
│   ├── 90items_Subset_Analysis_EDA.ipynb # Data preparation and exploratory analysis
│   ├── Final_90Items_subset_Modeling.ipynb # Initial forecasting workflow
│   └── Improvedmodels_Capstone.ipynb    # Improved models, hierarchy, and elasticity work
├── Python_Scripts/
│   ├── 90items_subset_analysis_eda.py   # Exported EDA workflow
│   ├── final_90items_subset_modeling.py # Exported initial modeling workflow
│   └── improvedmodels_capstone.py       # Exported improved modeling workflow
└── Final Capstone report/
    └── Final Presentation_pdf.txt       # Final presentation narrative and findings