# Retail Sales Data Analysis - EDA Project

## Project Overview
This is an **Exploratory Data Analysis (EDA)** project that analyzes retail sales data to uncover insights and trends in customer purchasing behavior, product performance, and revenue generation. The analysis involves comprehensive data cleaning, visualization, and statistical analysis of retail sales datasets.

## Dataset
- **Source**: Retail Sales Dataset (`retail_sales_dataset.csv`)
- **Format**: CSV
- **Key Columns**:
  - `date`: Transaction date
  - `product_category`: Category of the product sold
  - `price_per_unit`: Price per unit of the product
  - `quantity`: Quantity of items sold
  - `total_amount`: Total revenue from the transaction
  - `age`: Customer age (used for demographic analysis)

## Project Structure

### 1. **Data Cleaning**
- Load the retail sales dataset using pandas
- Inspect dataset shape, columns, and data types
- Check for missing values and null entries
- Identify and handle duplicate records
- Standardize column names (lowercase, remove special characters)
- Data quality assessment

### 2. **Data Visualization**
- Box plots for outlier detection
- Histogram plots with KDE for distribution analysis
- Pie charts for category distribution
- Bar plots for revenue analysis
- Line plots for time series trends
- Correlation heatmaps

### 3. **Outlier Analysis**
- Identify outliers in `price_per_unit` using box plots
- Analyze extreme values and their impact
- Calculate skewness metrics
- Statistical summary of numerical columns

### 4. **Revenue Analysis**
- Total revenue generation by product category
- Category-wise revenue comparison
- Revenue trends across different product lines

### 5. **Time Series Analysis**
- Monthly revenue trends over the analysis period
- Identify seasonal patterns in sales
- Track revenue growth/decline patterns
- Convert dates to appropriate datetime format

### 6. **Correlation Analysis**
- Generate correlation matrix for all numerical features
- Visualize correlations using heatmaps
- Identify relationships between variables (price, quantity, amount, age)

### 7. **Quantity Analysis**
- Analyze quantity sold by product category
- Monthly breakdown of quantity sold
- Pivot tables showing category performance across months
- Identify best-performing product categories

## Technologies & Libraries Used
- **Python 3.x**
- **pandas**: Data manipulation and analysis
- **NumPy**: Numerical computations
- **Matplotlib**: Static data visualization
- **Seaborn**: Statistical data visualization
- **Jupyter Notebook**: Interactive code execution and documentation

## Key Findings (Generated from Analysis)
- Distribution of products across different categories
- Price outliers and their statistical significance
- Monthly revenue trends and seasonal patterns
- Correlation between customer age, quantity, and purchase amount
- Category-wise performance metrics
- Quantity sold patterns across different months and categories

## How to Run

1. **Setup Environment**
   ```bash
   # Ensure Python 3.x and Jupyter are installed
   # Install required packages
   pip install pandas numpy matplotlib seaborn
   ```

2. **Open the Notebook**
   ```bash
   jupyter notebook Project1.ipynb
   ```

3. **Update Data Path** (if necessary)
   - Modify the data loading path in the first cell if your dataset location differs
   - Current path: `C:\Users\Mikhil Baby\Downloads\archive (2)\retail_sales_dataset.csv`

4. **Run All Cells**
   - Execute cells sequentially from top to bottom
   - Visualizations will be displayed inline

## Output
The notebook generates:
- Cleaned and standardized dataset
- Statistical summaries and descriptive statistics
- Multiple visualization plots and charts
- Correlation matrices and heatmaps
- Time series analysis results
- Category and monthly performance breakdowns

## Project Learning Outcomes
- **Data Cleaning**: Handling missing values, standardizing data formats
- **Exploratory Analysis**: Understanding data distributions and patterns
- **Visualization**: Creating meaningful visualizations for data insights
- **Statistical Analysis**: Computing correlations and identifying outliers
- **Business Insights**: Deriving actionable insights from raw data

## Notes
- This is an OIBSIP (Oasis Infobyte Internship) Level 1 Data Analytics project
- The analysis focuses on retail sales data at an introductory level
- All visualizations are created using matplotlib and seaborn libraries
- The notebook includes inline outputs for quick reference

## Author
Data Analytics Internship Project - OIBSIP Level 1

---
*Last Updated: 2026*
