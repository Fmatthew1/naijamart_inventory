# naijamart_inventory

# NaijaMart Inventory Management Database

## Project Overview

NaijaMart Inventory Management Database is a basic MySQL database project designed to manage supermarket inventory.

The database stores product information, including product names, descriptions, categories, prices, available quantities and creation dates.

## Technologies Used

- MySQL
- MySQL Workbench
- SQL
- Git and GitHub

## Database Information

**Database:** `naijamart_db`

**Table:** `products`

### Table Columns

| Column | Data Type |
|---|---|
| id | INT |
| name | VARCHAR(100) |
| description | TEXT |
| category | VARCHAR(100) |
| price | DECIMAL(10,2) |
| quantity | INT |
| created_at | TIMESTAMP |

## Features

1. Create database and products table.
2. Insert inventory records.
3. Retrieve all products.
4. Filter products using WHERE.
5. Sort records using ORDER BY.
6. Limit displayed records using LIMIT.
7. Update product information.
8. Delete individual products.

## How to Run

1. Install MySQL Server and MySQL Workbench.
2. Open MySQL Workbench.
3. Open `naijamart_inventory.sql`.
4. Execute the SQL commands in order.
5. Inspect the products table and query results.

## Project Structure

- `naijamart_inventory.sql` – Complete SQL queries.
- `screenshots/` – Evidence of database operations.

## Learning Objectives

This project demonstrates fundamental MySQL database operations, SQL constraints, data retrieval, filtering, sorting, updating and deleting records.

## Author

Matthew Fekumoh
