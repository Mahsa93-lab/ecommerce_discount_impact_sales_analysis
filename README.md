# ecommerce_discount_impact_sales_analysis
Analyzing the impact of discounts on sales using Python and data analysis techniques
Project Overview
This project analyzes whether applying discounts leads to increased sales.

Tools Used:
- Python
- Pandas
- Matplotlib / Seaborn

Steps:
1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis
4. Discount Impact Analysis
5. Visualization

Key Insight:
- Discount depth has a weak impact on revenue.  
  The correlation between discount size and revenue is low (**r = 0.26**), indicating that larger discounts do not consistently drive higher revenue.

- Most discounts are concentrated in a narrow range.  
  The majority of discounts fall between 10% and 25%, with:
  - Median discount: 19.4% (typical order)
  - Mean discount: 22.4% (slightly higher due to a skewed distribution)

- High discounts are rare but influence the average.  
  A small number of large discounts create a right-skewed distribution, pulling the mean above the median.

- Seasonality plays a major role in revenue.  
  In November 2017, revenue reached 3× the monthly average, despite having a similar average discount (**21.9%**).

- Order volume is the primary revenue driver.  
  The November spike was driven by 6,573 orders, showing that volume — not discount depth — is the key lever for revenue growth.

Business Recommendation:
- Focus on increasing order volume rather than offering deeper discounts.
- Maintain discounts within the 10–25% range to avoid unnecessary margin loss.
- Leverage seasonal peaks (e.g., November) with marketing campaigns instead of aggressive discounting.
