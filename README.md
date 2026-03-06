# customer-churn-prediction
End-to-end data science project to predict B2B customer churn using transactional and behavioral data.

# B2B Customer Churn Prediction

## Project Overview

This project aims to predict **customer churn in a B2B transactional environment** using historical order data, customer profiles, and financial information.

The objective is to identify early signals of disengagement and support proactive retention strategies.

The dataset includes multiple relational tables such as:

* Orders
* Customers
* Invoices
* Delinquency records

Because the company does not explicitly store churn events, this project also focuses on **defining churn behaviorally based on purchasing patterns**.

---

## Business Problem

Customer churn is one of the most important metrics for companies that operate on recurring purchasing behavior.

However, in many operational databases, churn is **not directly recorded**, requiring analytical approaches to infer it.

This project investigates:

* Customer purchase frequency
* Time between orders
* Behavioral patterns by customer segment
* Financial signals such as delayed payments

The final goal is to build a **machine learning model capable of predicting churn risk**.

---

## Project Structure

```
customer-churn-prediction
│
├── data
│   ├── raw
│   ├── processed
│
├── notebooks
│   ├── 01_orders_EDA.ipynb
│   ├── 02_customers_EDA.ipynb
│
├── src
│   ├── features
│   ├── utils
│
├── reports
│   ├── figures
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Data Sources

The analysis is based on the following tables:

* **Orders** – historical purchase records
* **Customers** – customer attributes and segmentation
* **Invoices** – billing and financial information
* **Delinquency** – payment delay history

The analysis window currently focuses on **2023–2026**, which reflects the most reliable operational records.

---

## Analytical Approach

The project follows a structured data science workflow:

1. Data extraction and validation
2. Data quality checks and anomaly detection
3. Exploratory Data Analysis (EDA)
4. Feature engineering
5. Churn definition
6. Model development
7. Model evaluation

---

## Technologies Used

* Python
* Pandas
* Scikit-learn
* SQL
* Power BI
* Jupyter Notebook

---

## Status

Project currently in **Exploratory Data Analysis phase**.

Initial work focuses on understanding:

* customer purchase cycles
* churn definition
* segmentation behavior

