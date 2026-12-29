# 📦 Project FORESIGHT – AI-Powered Demand & Inventory Intelligence Platform

### Transforming Sales Data into Smarter Business Decisions

**Project Type:** Data Science | Data Analytics | Machine Learning | Business Intelligence  
**Organization:** Zidio Development  
**Domain:** Demand Forecasting & Inventory Management

## 📌 Project Overview

Project FORESIGHT is an AI-powered Demand Forecasting and Inventory Intelligence Platform designed to help businesses make data-driven inventory management decisions.

The platform analyzes historical sales data, identifies demand patterns, forecasts future product demand, and evaluates inventory risks such as stockouts and overstocking.

It uses Python, Pandas, NumPy, and LightGBM to build a predictive analytics pipeline, while Streamlit provides an interactive dashboard for monitoring demand forecasts, inventory risks, and business insights.

The solution also includes a FastAPI scoring service to provide SKU-level forecasting and inventory risk information through REST API endpoints.

## 🎯 Business Problem

Businesses often rely on manual spreadsheets and historical assumptions to manage inventory, which can lead to:

- Product stockouts and lost sales opportunities.
- Overstocking and unnecessary inventory costs.
- Poor demand forecasting and planning.
- Inefficient inventory management.
- Limited visibility into future demand and business risks.

**Solution:** Project FORESIGHT converts historical sales and inventory data into actionable insights using data analytics and machine learning.

## 🚀 Key Features

- **Data Collection & Processing:** Generates and processes sales, inventory, SKU, and calendar datasets.
- **Data Cleaning:** Handles missing values, duplicate records, inconsistent categories, and invalid sales entries.
- **Exploratory Data Analysis (EDA):** Identifies sales trends, seasonal patterns, product performance, and promotional effects.
- **Demand Forecasting:** Uses LightGBM regression to predict future weekly product demand.
- **Baseline Comparison:** Compares machine learning predictions against a seasonal-naive forecasting baseline.
- **Inventory Risk Analysis:** Identifies stockout and overstock risks for individual SKUs.
- **Business Impact Analysis:** Estimates sales at risk and capital locked in excess inventory.
- **Interactive Dashboard:** Visualizes forecasts, inventory risks, and recommended actions using Streamlit.
- **REST API Integration:** Provides forecasting and inventory risk information through FastAPI.

## 🛠️ Technologies & Tools Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Machine Learning | LightGBM, Scikit-learn |
| Data Visualization | Matplotlib, Altair |
| Dashboard | Streamlit |
| API Development | FastAPI, Uvicorn |
| Data Storage | CSV, JSON |
| Development Tools | VS Code, Git, GitHub |

## 📊 Machine Learning Approach

**Algorithm:** LightGBM Regressor

The forecasting model uses engineered features such as:

- Historical demand (Lag 1, 2, 4, and 52 weeks).
- Rolling mean and standard deviation.
- Weekly and monthly seasonality.
- Promotional indicators.
- Holiday indicators.
- Product category and launch information.

**Model Evaluation:**

The model is evaluated using rolling-origin cross-validation with four folds and an eight-week forecasting horizon.

| Model | WAPE |
|---|---:|
| Seasonal Naive Baseline | 14.85% |
| LightGBM Forecasting Model | 12.47% |
| Improvement | 16.0% |

The LightGBM model outperformed the baseline overall and in three out of four evaluation folds.

## 📈 Inventory Risk Analysis

The platform evaluates two major inventory risks:

**1. Stockout Risk**
- Identifies products that may run out of stock.
- Considers forecasted demand and supplier lead times.
- Calculates estimated sales at risk.

**2. Overstock Risk**
- Identifies products with excess inventory.
- Estimates capital locked in unsold stock.
- Recommends markdown or clearance actions.

**Business Impact Estimates (Simulated Dataset):**
- ₹14.1 Crore in sales at risk from projected stockouts.
- ₹1.16 Crore in capital locked in overstocked inventory.
- 48 SKUs identified for replenishment.
- 3 SKUs identified as overstocked.

## 📊 Interactive Dashboard

The Streamlit dashboard provides three major sections:

1. **Forecast vs Actual:** Compares historical demand with predicted future demand.
2. **Risk & Reorder Plan:** Displays inventory risk levels, recommended actions, and financial impact.
3. **Decisioning Grid:** Visualizes stockout and overstock risks across products.

## ⚙️ Project Structure

```text
foresight/
│
├── app/
│   └── streamlit_app.py
│
├── data/
│   ├── raw/
│   └── processed/
│
├── models/
│   └── lgbm_model.txt
│
├── reports/
│   ├── figures/
│   ├── executive_readout.pptx
│   ├── data_quality_eda_memo.md
│   └── backtest_metrics.json
│
├── service/
│   └── main.py
│
├── src/
│   ├── generate_data.py
│   ├── pipeline.py
│   ├── eda.py
│   ├── forecast.py
│   └── risk.py
│
├── requirements.txt
└── README.md
```

## 💻 Installation & Execution

**Step 1: Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd foresight
```

**Step 2: Install dependencies**

```bash
pip install -r requirements.txt
```

**Step 3: Generate the dataset (if required)**

```bash
python src/generate_data.py
```

**Step 4: Execute the data processing pipeline**

```bash
python src/pipeline.py
```

**Step 5: Perform Exploratory Data Analysis**

```bash
python src/eda.py
```

**Step 6: Train the forecasting model**

```bash
python src/forecast.py
```

**Step 7: Perform inventory risk analysis**

```bash
python src/risk.py
```

**Step 8: Launch the Streamlit dashboard**

```bash
streamlit run app/streamlit_app.py
```

**Step 9: Run the FastAPI service (optional)**

```bash
uvicorn service.main:app --reload --port 8000
```

Access API documentation:

```text
http://localhost:8000/docs
```

## 📌 Key Learning Outcomes

Through this project, I gained practical experience in:

- Real-world data cleaning and preprocessing.
- Exploratory Data Analysis and business insights generation.
- Feature engineering for time-series forecasting.
- Machine learning model development and evaluation.
- Inventory analytics and risk assessment.
- Interactive dashboard development.
- REST API development and integration.
- End-to-end data science pipeline implementation.

## ⚠️ Data Disclaimer

This project uses simulated sales and inventory datasets generated for training and demonstration purposes. The business impact estimates represent analytical outputs from the simulated dataset and are not actual client financial results.

## 👨‍💻 Author

**Suddala Srikar**

Aspiring Data Analyst | Data Science & Machine Learning Enthusiast

**Areas of Interest:** Data Analytics, Python, SQL, Machine Learning, Power BI, and Business Intelligence.

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback!
