# Customer Intelligence & Churn Analytics

**End-to-end customer analytics using RFM segmentation and exploratory churn classification.**

This project uses the Online Retail dataset to understand customer purchasing behaviour, identify valuable customer segments, and examine patterns associated with historical inactivity.

> **Important:** The classification model in this project is retrospective. It does not predict future churn and should not be used to select real customers for retention campaigns.

## Project at a glance

| Area | What this project does |
|---|---|
| Data cleaning | Cleans transaction records and prepares customer-level data |
| RFM analysis | Scores customers by Recency, Frequency and Monetary value |
| Segmentation | Groups customers into behavioural segments |
| Classification | Explores how customer aggregates relate to a historical inactivity label |
| Business interpretation | Turns descriptive findings into recommendations and next steps |

**Dataset:** 541,909 transaction records from a UK-based online retailer. After cleaning, 397,884 records remain, representing 4,338 customers.

## Business questions

1. Which customers contribute the most value?
2. How do purchasing patterns differ across customer segments?
3. What customer characteristics are associated with the historical inactivity label?
4. What retention strategies could be explored and tested with more recent data?

## Project workflow

1. **Load and inspect data** — review transaction fields, data types and missing values.
2. **Clean transactions** — remove records without a Customer ID, negative quantities and zero-price transactions for the customer-level analysis.
3. **Build RFM features** — calculate:
   - **Recency:** days since the customer's last purchase, measured against the dataset snapshot date.
   - **Frequency:** number of unique invoices.
   - **Monetary:** total transaction value.
4. **Create customer segments** — use quantile-based RFM scores to group customers.
5. **Explore historical inactivity** — define the project's inactivity label using a 180-day Recency threshold and compare Logistic Regression with other classification approaches.
6. **Interpret results carefully** — distinguish descriptive findings from evidence that would be needed for a deployable prediction model.

## Key analytical decisions

### Why use a 180-day inactivity threshold?

The threshold is an analytical assumption informed by the dataset's Recency distribution: 75% of customers had a Recency value of 142 days or less. The 180-day cutoff provides a buffer beyond that point. It is not a confirmed business definition of churn and should be revisited with domain knowledge and purchase-cycle data.

### Why use RFM segmentation?

RFM is interpretable and connects customer behaviour to three practical questions: how recently a customer purchased, how often they purchase, and how much they spend. It provides a useful descriptive view before applying more complex models.

### Why does the classifier need a major caveat?

The target is derived from full-period Recency (>180 days), while predictors such as Frequency, Monetary and Average Order Value are also calculated over that same period. The predictors therefore contain information from the period used to assign the target. Excluding Recency alone does **not** remove this temporal leakage.

The reported test-split metrics describe how well the classifier reproduces these retrospective labels. They do **not** measure its ability to predict which currently active customer will churn in the future.

## Results and interpretation

- The cleaned analysis contains **397,884 transactions** and **4,338 customers**.
- The 180-day rule labels customers based on their inactivity within the dataset's observation period.
- In the exploratory classification split, Logistic Regression achieved **93% recall** and **37% precision** for the historical inactivity class.
- The low precision means many records flagged by the classifier were not labelled inactive. More importantly, neither metric establishes future predictive performance because of the feature/target time overlap.

These figures are descriptive results from this dataset and modelling setup, not expected performance on new or current customers.

## Business implications

The RFM segments can help a business think about differentiated customer engagement:

- **High-value and loyal customers:** consider loyalty benefits and relevant product recommendations.
- **Customers with declining engagement:** investigate changes in purchase frequency and recency.
- **Historically inactive customers:** analyse their past purchase patterns to understand possible reasons for inactivity.

These are hypotheses for further investigation, not live campaign instructions. The dataset covers 2010–2011, so the findings should not be treated as a current customer list or used to contact customers.

## How to run

### 1. Clone the repository

```bash
git clone https://github.com/vaishnavisingh095/Customer-Intelligence-Churn-Analytics.git
cd Customer-Intelligence-Churn-Analytics
```

### 2. Create and activate a virtual environment (recommended)

```bash
python -m venv .venv
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

On Windows:

```bash
.venv\\Scripts\\activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Run the notebooks in order

Open Jupyter Notebook or JupyterLab and run:

1. `01_Data_Loading.ipynb`
2. `02_Data_Cleaning.ipynb`
3. `03_RFM_Customer_Analysis.ipynb`
4. `04_Churn_Prediction_Model.ipynb`

The notebooks expect the project data files to be in the `data/` directory, as referenced by their relative paths.

## Repository structure

```text
Customer-Intelligence-Churn-Analytics/
├── README.md
├── requirements.txt
├── data/
├── notebooks/
│   ├── 01_Data_Loading.ipynb
│   ├── 02_Data_Cleaning.ipynb
│   ├── 03_RFM_Customer_Analysis.ipynb
│   └── 04_Churn_Prediction_Model.ipynb
├── images/
└── outputs/
```

## Tools and libraries

- **Python** — analysis and modelling
- **Pandas, NumPy** — data cleaning and feature engineering
- **Matplotlib, Seaborn** — visualisation
- **Scikit-learn** — classification and evaluation
- **Jupyter** — interactive analysis

## Limitations and next steps

- The dataset covers **2010–2011** and may not represent current customer behaviour.
- Removing transactions without Customer IDs means guest purchases are not represented in customer-level segmentation.
- The 180-day inactivity threshold is an assumption, not a validated business churn definition.
- The current classifier is retrospective and has temporal leakage because its predictors and target use the same observation period.
- The current customer-level RFM export does not retain the transaction-level dates needed to rebuild historical feature windows.

**Next step for a valid predictive model:** return to dated transaction-level data, choose a historical cutoff, calculate features using only transactions before that cutoff, and define churn using a separate future outcome window. Evaluate the model on a later chronological holdout and compare it with a simple baseline before making operational claims.

## Author

**Vaishnavi Singh**  
Aspiring Product Analyst | Business Analyst

Interested in using data to understand customer behaviour and support better business decisions.

- [LinkedIn](https://www.linkedin.com/in/vaishnavisingh0/)
- [Email](mailto:vaishnavisingh7989@gmail.com)
