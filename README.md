# Customer Shopping Behavior Analysis (Python & SQL)

This is a full data analysis project about how customers shop.
Python is used to clean and prepare the data.
SQL is used to answer business questions.


## Overview

This project looks at customer shopping data to understand:

* Who the customers are and how much they spend
* Which products perform best and get good reviews
* How discounts affect spending and revenue
* How subscriptions and repeat purchases affect behavior

The project follows a common data process:

**Load data → explore data → clean data → create new features → load to database → run SQL queries → present results**



## Dataset

* **File:** `customer_shopping_behavior.csv`
* **Records:** 3,900 purchases

### Main Columns

* **Customer info:** age, gender, location
* **Purchase info:** item_purchased, category, purchase_amount
* **Customer behavior:** subscription_status, previous_purchases, frequency_of_purchases
* **Promotions & delivery:** discount_applied, shipping_type
* **Feedback:** review_rating

---

## Tools Used

* Python (pandas)
* PostgreSQL
* SQLAlchemy & psycopg2
* Jupyter Notebook
* Gamma (for slides)

---

## Project Steps

### 1. Data Loading & Exploration

* Loaded the CSV file into pandas
* Checked column types, value ranges, and summary statistics
* Found missing values and extra columns

### 2. Data Cleaning

* Filled missing **review_rating** values using the median rating for each product category
* Made all column names lowercase and used snake_case
* Confirmed **discount_applied** and **promo_code_used** were the same, then removed one

### 3. Feature Engineering

* Created **age_group** using age ranges:

  * Young Adult
  * Adult
  * Middle-aged
  * Senior
* Converted purchase frequency text into numbers (days between purchases)

### 4. Database Loading

* Loaded the cleaned data into a PostgreSQL database
* **Database name:** `customer_behavior`
* **Table name:** `customer`

---

## SQL Analysis

SQL was used to answer business questions such as:

* Total revenue by gender
* Customers who used discounts but spent more than average
* Top 5 products by average review rating
* Average purchase amount by shipping type
* Spending difference between subscribers and non-subscribers
* Products with the highest discount usage
* Customer groups (New, Returning, Loyal) based on purchase history
* Top 3 products in each category
* Subscription behavior of repeat customers
* Revenue by age group

---

## Presentation

The main findings are shown in a Gamma slide deck, focusing on:

* Revenue trends
* Customer groups
* Product performance
* Key business insights

*(Link or file can be added here)*

---

## How to Run the Project

### 1. Install Required Packages

```bash
pip install pandas sqlalchemy psycopg2-binary
```

### 2. Run the Analysis

Open the notebook and run all cells:

```bash
jupyter notebook
```

### 3. Load Data into PostgreSQL

Update your database login details:

```python
engine = create_engine(
    "postgresql+psycopg2://username:password@localhost:5433/customer_behavior"
)
```

### 4. Run SQL Queries

Use any PostgreSQL tool, such as:

* pgAdmin
* DBeaver
* Other PostgreSQL SQL clients

---

## Project Highlights

* Cleaned and organized real customer data
* Created new features for better customer analysis
* Wrote SQL queries based on real business questions
* Easy to understand and ready for recruiters to review

---

## Future Improvements

* Automate the full pipeline
* Add charts and graphs in Python
* Improve database speed with indexes
* Add prediction models (machine learning)


