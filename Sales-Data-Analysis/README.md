# Sales Data Analysis Using Python

## Project Overview
This beginner-friendly project analyzes a sample sales dataset using Python, Pandas, and NumPy. It explores revenue, order volume, product performance, category performance, monthly sales, regional sales, and customer spending.

**No Matplotlib or Seaborn is required.** Results are presented as tables and printed business insights.

## Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook
- CSV
- Git and GitHub (for version control and hosting)

## Project Structure
```text
Sales-Data-Analysis/
├── sales_data.csv
├── sales_analysis.ipynb
├── requirements.txt
└── README.md
```

## Setup
1. Install Python.
2. Open this folder in VS Code or a terminal.
3. (Optional but recommended) Create and activate a virtual environment:
   - Windows: `python -m venv .venv`
   - Windows activation: `.venv\\Scripts\\activate`
4. Install dependencies:
   `pip install -r requirements.txt`
5. Start Jupyter:
   `jupyter notebook`
6. Open `sales_analysis.ipynb` and run the cells from top to bottom.

You can also open the notebook in VS Code if the Jupyter extension is installed.

## Dataset
The included `sales_data.csv` is a small, illustrative dataset with 20 orders from January to April 2026. It contains order date, product, category, quantity, unit price, region, and customer.

Revenue is calculated as:
`revenue = quantity * unit_price`

**Note:** The dataset does not contain product costs, so this project calculates revenue, not profit.

## Analysis Performed
- Dataset preview and structure
- Missing-value and duplicate checks
- Data cleaning and type conversion
- Total revenue, order count, units sold, and average order value
- Product-wise quantity and revenue
- Category-wise revenue
- Monthly revenue
- Region-wise revenue
- Customer-wise spending
- Highest and lowest revenue transactions
- Export of cleaned data and summary reports to CSV

## Output Files
When the notebook is run, it creates:
- `cleaned_sales_data.csv`
- `product_revenue.csv`
- `category_sales.csv`
- `monthly_sales.csv`
- `region_sales.csv`
- `customer_sales.csv`

## Limitations and Future Improvements
- The dataset is small and synthetic; it is for learning and demonstration.
- Add more records from a realistic dataset.
- Add cost and discount columns to calculate profit and margin.
- Add interactive visualizations or a dashboard in a future version.

## Resume Description
**Sales Data Analysis Using Python**
- Analyzed sales data using Python, Pandas, and NumPy.
- Performed data cleaning and exploratory data analysis (EDA).
- Identified best-selling products, top-performing categories, and regional sales trends.
- Examined monthly revenue and customer purchasing patterns.
- Generated business insights and exported analytical summaries to CSV.

## Important
Only list tools and technologies you have actually used and can explain in an interview.
