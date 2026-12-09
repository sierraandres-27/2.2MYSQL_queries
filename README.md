

# MySQL - Database Fundamentals

## Project: Online Store Management System

### Objective

Develop a database for an online store using **MySQL**. The system should allow the management of customers, products, orders, and order details. The goal is to practise the most important SQL concepts and database operations.

### 1. Database Creation

- Create a database called `online_store`.
- Create the following tables:
  - `customers`: stores customer information.
  - `products`: stores product information.
  - `orders`: stores customer orders.
  - `order_details`: stores the products included in each order.

### 2. Table Structure and Relationships

Define the necessary columns and data types for each table.

- Use `INT` for identifiers.
- Use `VARCHAR` for names and text fields.
- Use `DECIMAL` for prices.
- Use `DATE` or `DATETIME` for dates.
- Define a **PRIMARY KEY** for each table.
- Define **FOREIGN KEYS** to establish relationships between tables.
- Apply constraints such as `NOT NULL`, `UNIQUE`, and `DEFAULT` where appropriate.

### 3. Data Manipulation (CRUD)

Insert sample data into all tables and practise the following operations:

- **INSERT**: Add new customers, products, and orders.
- **SELECT**: Retrieve information from the database.
- **UPDATE**: Modify customer or product information.
- **DELETE**: Remove records while respecting table relationships.

### 4. Basic SQL Queries

Write queries to:

- Display all customers and products.
- Find products with a price greater than €50.
- Search for customers by name.
- Display products ordered by price.
- Find products with a specific name or category.
- Retrieve orders placed within a specific date range.

### 5. Joins and Relationships

Practise combining information from multiple tables using:

- **INNER JOIN**: Display orders together with customer information.
- **LEFT JOIN**: Display all customers, including those who have not placed any orders.
- **RIGHT JOIN**: Retrieve all products, including those that have never been ordered.

### 6. Aggregate Functions and Grouping

Use SQL aggregate functions to analyse the store's data:

- **COUNT()**: Count the total number of customers or orders.
- **SUM()**: Calculate the total value of orders.
- **AVG()**: Calculate the average product price.
- **MIN() / MAX()**: Find the cheapest and most expensive products.
- **GROUP BY**: Group orders by customer.
- **HAVING**: Filter groups based on aggregate conditions.

### 7. Advanced SQL Queries

Write more complex queries using:

- **Subqueries**: Find products with a price higher than the average product price.
- **CASE**: Classify products into different price categories.
- **DISTINCT**: Retrieve unique values.
- **LIMIT**: Restrict the number of returned records.
- **ORDER BY**: Sort query results.

### 8. Database Management

Practise additional database operations:

- Create and use **INDEXES** to improve query performance.
- Create **VIEWS** to simplify frequently used queries.
- Create **STORED PROCEDURES** to execute reusable SQL operations.
- Use **TRANSACTIONS** with `COMMIT` and `ROLLBACK`.
- Understand the importance of **ACID properties** in database transactions.

---

## Technologies and Tools

- **MySQL**: Relational database management system.
- **MySQL Workbench**: Graphical tool for database design and SQL development.
- **SQL**: Language used to create, manage, and query relational databases.

