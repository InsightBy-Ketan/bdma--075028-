Assignment 1 – MongoDB Basics and Data Preparation
1. Project Overview
This assignment demonstrates how MongoDB can be used to create, clean, validate, query, and analyse a small retail dataset.

The project uses a fictional electronics retailer called TechMart. The data is synthetic and was created for academic practice; it does not represent real customers, orders, or sales.

Database: TechMartDB
2. Dataset and Collections
The database contains raw collections and cleaned collections.
Raw collection	Clean collection	Expected records after cleaning
raw_customers	customers	30
raw_products	products	20
raw_orders	orders	99


Expected raw-to-clean counts:
- Customers: 31 raw records → 30 clean records
- Products: 20 raw records → 20 clean records
- Orders: 101 raw records → 99 clean records
These are the expected counts for this project dataset. If the imported source files differ, record the actual counts in the submission and explain the difference.
3. Data Meaning and Main Fields
Customers
Each document represents one customer.
Field	Meaning
customer_id	Unique customer identifier
name	Customer name
email	Customer email address
phone	Customer phone number
city	Customer city
created_at	Customer creation date (YYYY-MM-DD)
is_active	Whether the customer account is active


Products
Each document represents one product sold by TechMart.
Field	Meaning
product_id	Unique product identifier
name	Product name
category	Product category
unit_price_inr	Product price in Indian rupees (INR)
stock_quantity	Available stock quantity
brand	Product brand
is_available	Whether the product is available


Orders
Each document represents one customer order. The items field is an array containing the products included in the order.
Field	Meaning
order_id	Unique order identifier
customer_id	Customer who placed the order
order_date	Date of the order (YYYY-MM-DD)
items	Array of ordered product items
items.product_id	Product identifier for an item
items.product_name	Product name recorded in the order
items.quantity	Number of units ordered
items.unit_price_inr	Unit price in INR
total_amount_inr	Total order amount in INR
order_status	Delivered, Shipped, Processing, or Cancelled
payment_status	Paid, Pending, or Refunded


4. Relationships Between Collections
- orders.customer_id references customers.customer_id.
- orders.items[].product_id references products.product_id.
- One customer can place multiple orders.
- One order can contain multiple products.
- A product can appear in multiple orders.
The order-item information is embedded in the orders document as an array. Customer and product details are connected using identifiers and can be combined with $lookup.
5. Data Cleaning and Validation
The raw data was checked for common data-quality problems, including:
- Duplicate customer, product, and order identifiers.
- Inconsistent category spelling or extra spaces, such as audio .
- Negative stock quantities.
- Zero or negative product prices.
- Missing customer identifiers in orders.
- References to customers or products that do not exist.
- Inconsistent date formats.
- Differences between the recorded order total and the calculated item total.
The cleaned collections are intended to contain unique identifiers, valid stock and price values, standardised categories, consistent dates, and valid references. The validation queries in the query file should be run to verify these conditions.
6. Business Questions Analysed
The queries explore questions such as:
1. How many customers are in each city?
2. Which products have prices above a selected amount?
3. Which product categories contain the most products?
4. What is the average product price by category?
5. How many orders are in each order status?
6. What is the total and average recorded order value?
7. Which orders have the highest value?
8. Which cities generate the most orders?
9. Which customers place the most orders or spend the most?
10. Which product categories contribute the most order value?
The query file also contains data-cleaning checks, validation queries, and relationship queries.
7. How to Run the Project
Requirements
- MongoDB Community Server or a MongoDB Atlas cluster.
- MongoDB Compass (recommended for this submission).
- The raw and cleaned dataset files used in the project.
Import and run
1. Open MongoDB Compass and connect to your MongoDB deployment.
2. Create or select the database TechMartDB.
3. Import the raw dataset files into raw_customers, raw_products, and raw_orders.
4. Perform the cleaning steps and create the customers, products, and orders collections.
5. Open Assignment1_All_MongoDB_Queries.txt.
6. For a basic query, select the relevant collection and paste the filter into the Documents → Filter box. Enter projection and sort documents in their respective boxes when provided.
7. For an aggregation query, select the collection, open Aggregations, switch to Text View, and paste the pipeline array ([ ... ]).
8. Run the cleaning and validation queries on the raw or cleaned collections as labelled in the query file.
9. Save screenshots of the cleaning process, validation results, basic queries, aggregation results, and relationship queries in the relevant folders.
Important: The .txt query file is a reference file for MongoDB Compass. Do not paste section headings or explanatory notes into the query editor. For aggregation pipelines, paste the pipeline array only. For find-style queries, use the filter, projection, sort, and limit fields in the Compass Documents tab.

Only include dataset files if you are permitted to share them. Since this assignment uses synthetic data, include the generated files if they are part of your submission.
8. Limitations
- The dataset is synthetic and relatively small; results are for demonstration and learning.
- The analysis describes patterns in the generated data and should not be treated as evidence about a real retailer.
- The order total checks compare recorded totals with the values available in the order items; any rounding or data-generation rules should be considered when interpreting differences.
- The project demonstrates MongoDB querying and data preparation, not a production retail system.

This assignment demonstrates document design, embedded and referenced data, data cleaning, validation, basic MongoDB queries, aggregation pipelines, and relationship-aware analysis using a retail example.
