# Data-Analysis-on-CSV-Files
Analyze sales data using Pandas
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Generate sample sales data (replace with your actual data if available)
data = {
    'Date': pd.date_range(start='2024-01-01', periods=100, freq='D'),
    'Product': np.random.choice(['A', 'B', 'C'], 100),
    'Quantity': np.random.randint(1, 10, 100),
    'Price': np.random.uniform(10, 100, 100)
}
df = pd.DataFrame(data)
df['Sales'] = df['Quantity'] * df['Price']

# Step 2: Data Overview
print("Data Overview:")
display(df.head())  # Use display() in notebook for better formatting

# Step 3: Descriptive Statistics
print("\nDescriptive Statistics:")
display(df.describe())

# Step 4: Total Sales
total_sales = df['Sales'].sum()
print(f"\nTotal Sales: {total_sales:.2f}")

# Step 5: Sales by Product
sales_by_product = df.groupby('Product')['Sales'].sum().sort_values(ascending=False)
print("\nSales by Product:")
display(sales_by_product)

# Chart: Bar chart for sales by product
plt.figure(figsize=(8, 5))
sales_by_product.plot(kind='bar', color='skyblue')
plt.title('Sales by Product')
plt.xlabel('Product')
plt.ylabel('Total Sales')
plt.xticks(rotation=0)
plt.show()

# Step 6: Monthly Sales
df['Month'] = df['Date'].dt.to_period('M')
monthly_sales = df.groupby('Month')['Sales'].sum()
print("\nMonthly Sales:")
display(monthly_sales)

# Chart: Line chart for monthly sales trends
plt.figure(figsize=(10, 5))
monthly_sales.plot(kind='line', marker='o', color='green')
plt.title('Monthly Sales Trend')
plt.xlabel('Month')
plt.ylabel('Total Sales')
plt.grid(True)
plt.show()

# Step 7: Additional Insights
top_product = sales_by_product.index[0]
top_sales = sales_by_product.iloc[0]
print(f"\nTop Selling Product: {top_product} with {top_sales:.2f} sales")

avg_daily_sales = df['Sales'].mean()
print(f"Average Daily Sales: {avg_daily_sales:.2f}")

# Chart: Pie chart for sales distribution by product
plt.figure(figsize=(7, 7))
sales_by_product.plot(kind='pie', autopct='%1.1f%%', colors=['lightblue', 'lightgreen', 'lightcoral'])
plt.title('Sales Distribution by Product')
plt.ylabel('')  # Remove y-label for pie chart
plt.show()
