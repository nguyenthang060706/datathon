# Datathon 2026 Round 1 README

## Overview

This repository contains our team's submission for the Datathon 2026, Round 1. We tackled the **E-commerce Sales Forecasting** challenge, which requires predicting future sales quantities for an online retail platform. Our solution combines in-depth exploratory data analysis with machine learning models to uncover hidden business patterns and generate accurate forecasts. The project is structured as follows:

- **Submission Notebook** ([datathon.ipynb](notebooks/datathon.ipynb)): Includes all steps of the solution — from data preprocessing, EDA, feature engineering, to model training and submission generation.
- **Baseline Notebook** ([baseline.ipynb](notebooks/baseline.ipynb)): Initial baseline approach for benchmarking.
- **Requirements File** ([requirements.txt](requirements.txt)): Lists all Python dependencies.
- **Submission Files** ([submission/](submission/)): Contains the final `submission.csv` and the `sample_submission.csv` from Kaggle.
- **Report** ([report/](report/)): Report document detailing Dataset Overview, Methodology, Results, Insights and Conclusion.
- **README File** ([README.md](README.md)): Contains setup instructions, execution details, and key insights.

Kaggle Competition: https://www.kaggle.com/competitions/datathon-2026-round-1

## Setup Instructions

### Prerequisites

Ensure you have Python installed (recommended: Python 3.9 or above). Install the necessary dependencies using the following command:

```
pip install -r requirements.txt
```

Alternatively, you can create a virtual environment:

```
python -m venv venv
venv\Scripts\activate    # On Windows
source venv/bin/activate # On macOS/Linux
pip install -r requirements.txt
```

### Running the Notebook

To run the Jupyter Notebook and reproduce results:

1. Download the competition data from Kaggle and place all CSV files in the root directory:

```
kaggle competitions download -c datathon-2026-round-1
```

Or download manually from: https://www.kaggle.com/competitions/datathon-2026-round-1/data

2. Launch Jupyter Notebook:

```
jupyter notebook
```

3. Open `notebooks/datathon.ipynb` and execute the cells sequentially.

4. Ensure that the datasets (`orders.csv`, `order_items.csv`, `products.csv`, `customers.csv`, `payments.csv`, `shipments.csv`, `returns.csv`, `reviews.csv`, `geography.csv`, `inventory.csv`, `promotions.csv`, `sales.csv`, `sales_test.csv`, `web_traffic.csv`) are available in the working directory.

## Dataset Overview

The dataset consists of the following key files:

- **Orders** (`orders.csv`): Transactional data containing order IDs, timestamps, customer IDs, and order statuses.
- **Order Items** (`order_items.csv`): Line-item details for each order including product IDs, quantities, and prices.
- **Products** (`products.csv`): Product catalog with categories, descriptions, and pricing information.
- **Customers** (`customers.csv`): Customer demographics and profile data.
- **Payments** (`payments.csv`): Payment method and transaction amount details per order.
- **Shipments** (`shipments.csv`): Shipping and delivery tracking information.
- **Returns** (`returns.csv`): Product return records with reasons and refund details.
- **Reviews** (`reviews.csv`): Customer reviews and ratings for purchased products.
- **Geography** (`geography.csv`): Regional and location-based data for customers and orders.
- **Inventory** (`inventory.csv`): Stock levels, reorder points, and warehouse information.
- **Promotions** (`promotions.csv`): Promotional campaign details including discount types and periods.
- **Web Traffic** (`web_traffic.csv`): Daily page views, sessions, and user engagement metrics.
- **Sales** (`sales.csv`): Historical sales data (training set).
- **Sales Test** (`sales_test.csv`): Sales data for the prediction period (test set).

## Methodology

1. **Data Cleaning & Preprocessing**:
    - Merged multiple datasets (orders, products, customers, payments, shipments, etc.) into a unified analytical dataframe.
    - Handled missing values and removed duplicates.
    - Converted data types for consistency (dates, categorical encoding).
    - Performed sanity checks on data integrity.

2. **Exploratory Data Analysis (EDA)**:
    - **Supply-Demand Gap Analysis**: Identified misalignment between web traffic (demand) and inventory levels (supply). Discovered that ~25% of products were overstocked while key categories like Streetwear and Activewear experienced frequent stockouts.
    - **Time-Series Trend Analysis**: Overlaid page views with stockout days to reveal temporal disconnects — traffic peaks coinciding with empty warehouses, resulting in lost orders.
    - **Promotion Dependency Diagnosis**: Analyzed the impact of mass promotions on gross margins. Found that promotion usage was uniformly ~38-39% across all age groups, indicating an inefficient, untargeted discounting strategy.
    - **Multi-variate Category Analysis**: Used scatter plots with quadrant analysis to classify product categories by operational health (high traffic vs. stockout frequency).

3. **Feature Engineering**:
    - Created time-based features (day of week, month, seasonal indicators).
    - Engineered supply-demand interaction features (traffic-to-inventory ratios).
    - Built promotion impact features (discount depth, promotion frequency).
    - Encoded categorical variables and aggregated customer behavior metrics.

4. **Model Training & Evaluation**:
    - Split data into training and validation sets with time-aware splitting.
    - Trained and compared multiple models for sales forecasting.
    - Evaluated performance using appropriate regression metrics.
    - Generated final predictions for the test period and exported `submission.csv`.

## Key Insights & Findings

- **The Inventory Paradox**: While overall stock appeared adequate, a critical mismatch existed — high-demand categories (Streetwear, Activewear) were consistently out of stock during traffic spikes, while other categories were overstocked. This "blind spot" between Marketing and Supply Chain operations led to significant revenue leakage.

- **The Promotion Trap**: The business exhibited a dangerous dependency on mass promotions. With ~38-39% of orders using promotions uniformly across all demographics (including loyal 55+ customers who are price-insensitive), the company was unnecessarily eroding gross margins without incremental sales lift.

- **The Domino Effect**: Marketing spending drives traffic → warehouse is empty → customers leave → company compensates with deeper discounts → margins collapse further. Breaking this cycle requires predictive demand forecasting integrated with inventory management.

## Business Recommendations

1. **Supply Chain**: Implement an early warning system — when page views for any SKU increase ≥20% week-over-week, automatically trigger restocking alerts to prevent stockouts during demand surges.

2. **Marketing**: Shift from mass promotions to targeted promotions. Segment customers by price sensitivity and loyalty to avoid giving unnecessary discounts to already-loyal customer segments.

## Conclusion

This project provides a data-driven approach to understanding e-commerce sales dynamics, from uncovering the supply-demand disconnect to diagnosing the hidden costs of untargeted promotions. Our forecasting model leverages these insights to predict future sales with improved accuracy. Future improvements may include:

- Incorporating external data sources (holidays, economic indicators) for better seasonality capture.
- Experimenting with deep learning models (LSTM, Transformer) for time-series forecasting.
- Building a real-time dashboard for monitoring supply-demand alignment.

## Team Members

| Name |
|------|
| Trần Quốc Triệu |
| Nguyễn Quang Thắng |
| Nguyễn Duy Quân |
| Nguyễn Đức Hoàng Hải |

## Acknowledgments

We appreciate the opportunity to participate in the Datathon 2026 and thank the organizers for providing valuable datasets and a competitive environment.