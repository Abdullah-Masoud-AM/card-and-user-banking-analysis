# Banking Customer & Cards EDA

An exploratory data analysis (EDA) project built in Python to examine banking customer demographics, payment card distributions, and credit limit patterns using `pandas`, `NumPy`, `Matplotlib`, and `Seaborn`.

## Overview
This notebook analyzes three core banking datasets (`cards.csv`, `users.csv`, and `transactions.csv`) with a primary focus on card portfolios and user demographics.

### Key Analyses & Insights
* **Data Cleaning:** Converted currency-formatted `Credit Limit` strings into numeric integers for accurate aggregation.
* **Card Portfolio Analysis:**
  * **By Card Type:** Debit leads (`3,511` cards), followed by Credit (`2,057`) and Debit Prepaid (`578`).
  * **By Card Brand:** Mastercard (`3,209`) and Visa (`2,326`) dominate over Amex (`402`) and Discover (`209`).
  * **Dark Web Exposure:** Verified `0` cards flagged as appearing on the dark web.
  * **Total Credit Limits:** Aggregated credit limits by card type (led by Debit at `$65.16M`) and by brand (led by Mastercard at `$47.04M` and Visa at `$34.28M`).
* **Customer Demographics (`2,000` Users):**
  * **Age Distribution:** Explored user counts across `80` unique ages (ranging from `18` to `101`) and visualized the top `15` age groups.
  * **Gender Split:** Analyzed gender distribution (`1,016` Female, `984` Male).

## Tech Stack
* **Python**
* **Pandas & NumPy** — Data loading, cleaning, and aggregation
* **Matplotlib & Seaborn** — Data visualization

## Project Files
* `cards.csv` — Card types, brands, credit limits, and dark web flags
* `users.csv` — Customer demographics (age, gender, etc.)
* `transactions.csv` — Loaded and ready for future transaction-level analysis
* `*.ipynb` — Jupyter Notebook containing the full analysis and visualizations

