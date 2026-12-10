# Amazon Sales Data Analysis & Visualization

## About the Project

This project focuses on analysing and visualizing Amazon sales data using Python. It is developed as an academic class assignment to explore data analysis techniques and understand sales patterns through different types of graphs.

Using **Pandas** for data manipulation and **Matplotlib** for data visualization, the project transforms raw sales data into meaningful visual insights.

## Objectives

- Load and explore Amazon sales data from a CSV file.
- Clean the dataset by handling missing values.
- Analyse sales based on products and categories.
- Understand customer purchasing patterns.
- Examine payment methods and order statuses.
- Create different visualizations to understand sales trends and distributions.

## Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **Matplotlib** – Data visualization

## Dataset Information

The project uses `amazon_sales_data_2025.csv`.

The dataset contains the following columns:

- Order ID
- Date
- Product
- Category
- Price
- Quantity
- Total Sales
- Customer Name
- Customer Location
- Payment Method
- Status

## Data Cleaning

The dataset is loaded using Pandas, and missing values are handled using the `dropna()` function.

```python
import pandas as pd

df = pd.read_csv('amazon_sales_data_2025.csv')

new_df = df.dropna()

print(new_df)
```

## Visualizations

The project explores different types of graphs using Matplotlib:

1. Line Plot – Sales over time
2. Bar Graph – Sales by product
3. Horizontal Bar Graph – Sales by category
4. Pie Chart – Sales distribution by category
5. Histogram – Distribution of product prices
6. Histogram – Distribution of total sales
7. Bar Graph – Orders by status
8. Pie Chart – Payment method distribution
9. Bar Graph – Sales by customer location
10. Bar Graph – Top 5 customers by sales
11. Bar Graph – Number of orders by customer
12. Bar Graph – Quantity sold by product
13. Bar Graph – Category-wise sales comparison
14. Box Plot – Sales distribution by category
15. Scatter Plot – Price vs Quantity
16. Scatter Plot – Quantity vs Total Sales
17. Line Plot – Monthly sales trend
18. Stacked Bar Graph – Order status by category
19. Heatmap – Correlation between numerical columns
20. Bubble Chart – Price vs Quantity vs Total Sales

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/amazon-sales-data-visualization.git
```

### 2. Navigate to the project directory

```bash
cd amazon-sales-data-visualization
```

### 3. Install the required libraries

```bash
pip install pandas matplotlib
```

### 4. Run the project

Open the Python file or Jupyter Notebook in VS Code or Jupyter Notebook and execute the cells.

Make sure the CSV dataset is available in the project directory.

## Learning Outcomes

Through this project, I explored:

- Basic data cleaning and preprocessing.
- Working with Pandas DataFrames.
- Grouping and analysing data.
- Creating different types of visualizations using Matplotlib.
- Understanding sales trends and customer behaviour through data.

## Author

Developed as an academic class assignment using Python, Pandas and Matplotlib.

---

**If you find this project useful, feel free to explore the code and visualizations!**