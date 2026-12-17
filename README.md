# Customer Churn Analysis 📊

## 📌 Project Overview

Customer Churn Analysis is a Data Analytics project developed using **Python, SQL, Pandas, NumPy, Matplotlib, and Seaborn**.

The main objective of this project is to analyze customer behavior, identify customer churn patterns, and understand why customers leave a company's services.

The project uses customer information, subscription details, and customer support records to calculate important business metrics and visualize customer behavior.

## 🎯 Project Objectives

- Analyze customer churn and retention rates.
- Identify which subscription plans have higher churn rates.
- Analyze customer churn across different states.
- Calculate Average Revenue Per User (ARPU).
- Calculate average customer tenure.
- Identify monthly revenue associated with churned customers.
- Analyze customer complaints and support escalations.
- Identify customers with low, medium, and high churn risk.
- Visualize customer data using charts and heatmaps.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Writing and executing Python code |
| Pandas | Data cleaning and analysis |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SQLite | Database management |
| SQL | Data retrieval and aggregation |

## 📂 Project Structure

```text
Customer-Churn-Analysis/
│
├── Churn_analyses.ipynb
│
├── customer_churn.db
│
├── test_database.sqlite
│
├── exported_churn_data.csv
│
└── README.md
```
## 📁 Project Files

The following files are included in this repository:

- `Churn_analyses.ipynb` – Main Jupyter Notebook containing data cleaning, analysis, and visualizations.
- `customer_churn.db` – Customer churn database.
- `customer_churn-Copy1.db` – Additional database copy.
- `test_database.sqlite` – SQLite database used for SQL practice.
- `exported_churn_data.csv` – Cleaned and exported dataset.
- `Churn_analyses-checkpoint.ipynb` – Jupyter Notebook checkpoint file.
- `exported_churn_data-checkpoint.csv` – CSV checkpoint file.
- `README.md` – Project documentation.
  ## 📁 Project Files

### Important Files
- `Churn_analyses.ipynb`
- `customer_churn.db`
- `test_database.sqlite`
- `exported_churn_data.csv` (optional, but useful)
- `README.md`

### Unnecessary Files
- `Churn_analyses-checkpoint.ipynb`
- `exported_churn_data-checkpoint.csv`
- `customer_churn-Copy1.db` (duplicate database copy)

## 📊 Dataset Description

The main SQLite database (`customer_churn.db`) contains three tables:

**1. Customer Table (`db_customer`)**
- Customer ID
- Customer Name
- Gender
- Date of Birth
- Country
- State

**2. Subscription Table (`db_subscription`)**
- Customer ID
- Subscription Start Date
- Subscription Type
- Plan Type
- Contract Type
- Monthly Charges
- Cancellation Date
- Cancellation Reason
- Churn Score

**3. Support Table (`db_support`)**
- Customer ID
- Complaint Date
- Escalations
- CSAT Score

## ⚙️ Project Workflow

1. **Data Import:** Connect Python with SQLite and import database tables into Pandas DataFrames.

2. **Data Cleaning:** Handle missing values, remove unnecessary columns, standardize gender values, and convert date columns.

3. **Feature Engineering:** Create a churn flag to identify churned and retained customers.

4. **Data Integration:** Merge customer, subscription, and support tables using Customer ID.

5. **Data Analysis:** Calculate churn rate, retention rate, ARPU, average tenure, revenue at risk, and complaint metrics.

6. **Data Visualization:** Create line charts, bar charts, heatmaps, pair plots, and categorical plots.

7. **Pivot Table Analysis:** Summarize customer information and compare churn rates across subscription plans.

8. **SQL Operations:** Practice creating tables, inserting records, retrieving data, and performing aggregation using SQL.

## 📈 Key Performance Indicators (KPIs)

The project calculates the following metrics:

| KPI | Description |
|---|---|
| Churn Rate | Percentage of customers who cancelled their subscriptions |
| Retention Rate | Percentage of customers who continue using the service |
| ARPU | Average Revenue Per User |
| Average Tenure | Average duration customers use the service |
| Revenue at Risk | Sum of monthly charges associated with churned customers |
| Escalation Rate | Percentage of records with escalated complaints |
| Average Complaints | Average number of complaints per customer |
| Churn Risk | Low, Medium, and High risk categories |

## 📉 Data Visualizations

The project includes:

- Monthly Customer Churn Trend
- Churn Rate by Plan Type
- Churn Rate by State
- Correlation Heatmap
- Pair Plot
- Categorical Plot (Plan Type, Monthly Charges, Gender, and Churn Risk)

## 💻 Installation and Setup

**Step 1: Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2: Open the project folder**

```bash
cd Customer-Churn-Analysis
```

**Step 3: Install required libraries**

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**Step 4: Start Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5: Open the main notebook**

Open:

```text
Churn_analyses.ipynb
```

**Step 6: Run the notebook**

Execute the notebook cells in order, from top to bottom.

Make sure `customer_churn.db` and `test_database.sqlite` are in the same project folder as the notebook.

## 📌 Expected Outcomes

- Understand customer churn behavior.
- Identify subscription plans with higher cancellation rates.
- Analyze customer complaints and escalations.
- Understand customer retention patterns.
- Identify customers based on churn risk scores.
- Generate meaningful business insights through data visualization.

## 🚀 Future Improvements

- Build an interactive dashboard using Power BI or Streamlit.
- Use Machine Learning models to predict customer churn.
- Develop customer retention strategies.
- Analyze larger customer datasets.
- Generate automated business reports.

## 👩‍💻 Author

**Rohini Kori**

GitHub: Add your GitHub profile URL here.

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.
