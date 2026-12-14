Assignment 2 – MongoDB Business Analysis Using E-commerce Data
1. Project Overview
This assignment uses MongoDB queries and aggregation pipelines to analyse business problems in an e-commerce dataset. The analysis focuses on delivery performance, customer behaviour, and payment patterns.

Database: Olist_Ecommerce_Assignment

Dataset: Brazilian Olist e-commerce public dataset.

Currency: Brazilian real (BRL / R$).

The dataset contains records related to orders, customers, products, sellers, payments, reviews, order items, geolocation, and product-category translations.
2. Data Source and Record Meaning
The project uses the Olist public e-commerce dataset. Each row/document represents a business record, such as an order, customer, payment, review, seller, product, or order item. Different collections are connected using identifiers such as order_id, customer_id, product_id, and seller_id.

Before publishing the dataset or including copies in this repository, check the source download page for its current licence and redistribution conditions. Include the source URL and the exact licence/permission information in this README or a separate data-source note. Do not redistribute files if the applicable terms do not permit it.

Period covered: The analysis queries use the available order data from 2016-09-04 (inclusive) to 2018-10-18 (exclusive), where that date filter is applied. Confirm this against the imported dataset and describe it as the analysis period rather than assuming every collection has records across the entire period.
3. Collections
Raw collections
The imported source collections include:
- orders_raw
- customers_raw
- geolocation_raw
- order_items_raw
- payments_raw
- reviews_raw
- products_raw
- sellers_raw
- category_translation_raw
Clean collections
The analysis uses cleaned collections, including:
- orders_clean
- customers_clean
- payments_clean
Other collections may also have cleaned versions if they were prepared as part of the data-cleaning workflow. List the exact additional clean collection names here if they are included in your database.
4. Important Fields and Relationships
Collection	Important fields	Meaning
orders_clean	order_id, customer_id, order_status, order_purchase_timestamp, order_delivered_customer_date, order_estimated_delivery_date	Order identity, customer, status, purchase date, actual delivery date, and estimated delivery date
customers_clean	customer_id, customer_unique_id, customer_city, customer_state	Customer record, customer-level identifier, city, and state
payments_clean	order_id, payment_type, payment_value, payment_installments	Order linked to a payment, payment method, value in BRL, and number of instalments
order_items collection	order_id, product_id, seller_id, price, freight_value	Products and sellers associated with an order, item price, and freight value


Use the exact field names present in your imported collections. Field availability can differ between raw and cleaned versions.
Main relationships
- orders_clean.customer_id links to customers_clean.customer_id.
- payments_clean.order_id links to orders_clean.order_id.
- order_items.order_id links to the order collection.
- order_items.product_id links to the product collection.
- order_items.seller_id links to the seller collection.
- Reviews are associated with orders using order_id.
These relationships are used with $lookup when information from more than one collection is needed.
5. Data Preparation and Cleaning
The data-preparation workflow includes checking and handling:
- Missing values in important fields.
- Duplicate identifiers.
- Incorrect or inconsistent data types.
- Date fields that need conversion to BSON Date values.
- Invalid or inconsistent values.
- Broken references between related collections.
The order date fields used for date calculations should be stored as BSON Date values in orders_clean. The cleaning workflow uses date conversion with error handling so that invalid or missing date strings do not stop the conversion process. In MongoDB Compass, $addFields can be used to create or convert fields; it performs the same general field-addition role as $set.

Keep screenshots or other evidence showing the original data, cleaning stages, and validation results. Record the before-and-after record counts from your actual database rather than inserting assumed counts.
6. Query Execution and Reproducibility
Requirements
- MongoDB Community Server or MongoDB Atlas.
- MongoDB Compass.
- The Olist dataset files and the cleaned collections created during the project.
Steps
1. Connect to MongoDB Compass.
2. Create or select the database Olist_Ecommerce_Assignment.
3. Import the raw collections using the collection names listed above.
4. Complete the cleaning and date-conversion steps.
5. Confirm that date fields in orders_clean are BSON Date values before running delivery date calculations.
6. Open Assignment2_All_MongoDB_Queries.txt.
7. Select the collection named in each query section.
8. For an aggregation query, open Aggregations, switch to Text View, and paste only the pipeline array ([ ... ]).
9. Run delivery queries against orders_clean; run customer queries against the relevant customer collection; run payment queries against payments_clean.
10. Run reconciliation and validation queries, and save screenshots of the results.
Performance note: To reduce execution time, filter the main collection with $match before using $lookup, and avoid joining collections when the question can be answered from one collection. Payment summaries should be calculated directly from payments_clean when order details are not required.
7. Limitations and Assumptions
- The dataset represents a particular Brazilian e-commerce platform and historical period; findings should not be generalised to all e-commerce businesses.
- The delivery analysis includes only orders with the required delivery dates and statuses. Missing dates are excluded from date-based calculations.
- A state-level rate can be unstable when based on a small number of orders. The project uses a minimum eligible-order threshold where specified; report that threshold alongside the result.
- Customer repeat behaviour is inferred using the available customer identifiers and the query's counting method. It is a proxy, not proof of a person's full purchase history.
- Payment documents may represent more than one payment record for an order. Payment transaction counts should not be described as order counts.
- The analysis identifies associations and patterns; it does not establish that a particular factor caused a delivery delay or payment choice.
8 . Conclusion
This assignment demonstrates how MongoDB filters, grouping, multi-stage aggregation pipelines, date calculations, and $lookup can be used to investigate delivery performance, customer behaviour, and payment patterns. The results support descriptive business analysis while recognising the limits of the available data.
