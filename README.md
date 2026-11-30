 Customer Behavior, Retention, and Churn Statistical Analysis

## Project Overview
This project uses statistical and mathematical analysis in Python to examine customer purchasing behavior and identify key factors influencing customer retention and churn. Using descriptive statistics, hypothesis testing, probability distributions, and confidence intervals, the analysis evaluates spending patterns across demographics, regions, product categories, and marketing campaigns.

---

## Dataset Description
The analysis is performed on `customer_behavior.csv`, which contains customer transaction and engagement records across seven attributes:

| Column Name | Description |
| :--- | :--- |
| **`CustomerID`** | Unique identifier for each customer |
| **`Gender`** | Customer gender (`Male` / `Female`) |
| **`Region`** | Geographic region of the customer |
| **`PurchaseAmount`** | Total monetary amount spent by the customer |
| **`ProductCategory`** | Category of the purchased product |
| **`Churn`** | Customer retention status (`Yes` = Churned, `No` = Retained) |
| **`CampaignGroup`** | Marketing email campaign group (`A` or `B`) |

---

## Statistical Methodology & Key Questions Addressed

1. **Central Tendency (`PurchaseAmount`):** Calculated the **Mean** (`[insert value]`), **Median** (`[insert value]`), and **Mode** (`[insert value]`) to establish baseline customer spending.
2. **Outlier Detection:** Applied the **Interquartile Range (IQR) method** ($Q_1 - 1.5 \times IQR$ to $Q_3 + 1.5 \times IQR$), identifying `[insert count]` outlier transactions.
3. **Distribution Shape:** Measured **Skewness** (`[insert value]`) and **Kurtosis** (`[insert value]`) to evaluate asymmetry and tail heaviness in spending.
4. **Gender Spending Comparison:** Conducted **Welch’s Two-Sample T-Test** ($p = \text{[insert p-value]}$) to determine whether spending differs significantly between male and female customers.
5. **Product Category vs. Churn:** Performed a **Chi-Square Test of Independence** ($\chi^2 = \text{[insert value]}$, $p = \text{[insert p-value]}$) to test whether customer churn depends on product category.
6. **Regional Spending Differences:** Applied **One-Way ANOVA** ($F = \text{[insert value]}$, $p = \text{[insert p-value]}$) to compare average spending across geographic regions.
7. **Email Campaign Performance (A vs. B):** Used a **Two-Sample T-Test** ($p = \text{[insert p-value]}$) to evaluate which campaign generated higher average spending.
8. **Normality Assessment:** Conducted the **Shapiro-Wilk Test** ($W = \text{[insert value]}$, $p = \text{[insert p-value]}$) to verify whether `PurchaseAmount` follows a normal distribution.
9. **Central Limit Theorem (CLT):** Simulated 1,000 random samples ($n = 50$) to demonstrate how sample means converge to a normal distribution centered near the population mean (`[insert CLT mean]`).
10. **95% Confidence Interval:** Estimated that the true population mean of `PurchaseAmount` lies between **`[insert lower bound]`** and **`[insert upper bound]`** with 95% confidence.

---

## Technologies & Libraries Used
* **Python 3**
* **Pandas & NumPy:** Data cleaning, aggregation, cross-tabulation, and random sampling.
* **SciPy (`scipy.stats`):** T-tests, Chi-Square test, One-Way ANOVA, Shapiro-Wilk test, and confidence intervals.
* **Matplotlib:** Visual dashboard displaying spending distributions, boxplots for outliers, category-wise churn counts, and CLT sampling distributions.

---

## How to Run the Project

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd customer-behavior-statistics
   ```

2. **Install required dependencies:**
   ```bash
   pip install pandas numpy scipy matplotlib
   ```

3. **Run the analysis:**
   * Ensure `customer_behavior.csv` is in the same directory as the script or Jupyter Notebook.
   * Execute `customer_behavior_analysis.py` or run all cells inside the `.ipynb` notebook to generate the statistical summary and 4-panel visualization dashboard.
