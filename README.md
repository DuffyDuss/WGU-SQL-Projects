# WGU-SQL-Projects

## Overview
This repository contains SQL practice projects from my Western Governors University (WGU) Data Management course, part of the Full Stack Engineering Certificate Program. It includes a mock `library_db` database with constraints and a Sakila-based Movie Rental Analytics Dashboard, showcasing table creation, views, and data manipulation skills.

## Projects

### Project 1: Movie Rental Analytics Dashboard (Sakila Database)
- **Step 1**: Created `rental_summary` view for top 50 films by revenue (ZyBooks 2.3, Lab 15).
- **Step 2**: Built `top_categories_by_revenue` view for top 5 categories by revenue (2.4, Lab 16).
- **Step 3**: Developed `active_customers` view for top 25 renters in 2005 (2.6, Lab 13).
- **Step 4**: Designed `inactive_films` view for unrented films (2.4.6, Lab 13).
- **Step 5**: Implemented `customer_spending_by_category` view for spending by category (2.3.1, Lab 15).
- **Step 6**: Planned `GenerateRentalSummaryReport` procedure (4.5, Lab 10), deferred due to coursework limits.
- Outputs validated (e.g., `Customer spending by category output.csv`).

### Mock Database Practice (library_db)
- Created schema `library_db` with tables: `books`, `borrowers`, `loans`, etc., using PRIMARY/FOREIGN KEY constraints.
- Inserted sample data (e.g., 10 books, 10 loans).
- Practiced constraints (NOT NULL, UNIQUE, CHECK, DEFAULT) and joins.

## Skills Covered
- Table creation, alteration, and deletion.
- Constraints: PRIMARY KEY, FOREIGN KEY, NOT NULL, UNIQUE, CHECK, DEFAULT.
- Views, joins, aggregation, grouping, subqueries.
- Basic data updates and deletions (ongoing practice).

## Folder Structure
- `library_db/`: Schema (`library_db_schema.sql`) and data (`library_db_data.sql`) scripts.
- `sakila/`: Schema (`sakila-schema.sql`), data (`sakila-data.sql`), and views (`rental_summary_view.sql`).
- `outputs/`: Query result files (e.g., `.csv` outputs).
- `docs/`: Supporting files (e.g., `MySQL_Cheat_Sheet.pdf`, `SQL Practice Summary - July 2025.pdf`).

## Setup
1. Install MySQL.
2. Create databases: `CREATE DATABASE library_db; CREATE DATABASE sakila;`.
3. Run schema scripts (`library_db_schema.sql`, `sakila-schema.sql`) in respective databases.
4. Load data scripts (`library_db_data.sql`, `sakila-data.sql`).
5. Execute view scripts (`rental_summary_view.sql`) in Sakila.

## Next Steps
- Practice updating data in `library_db` (Chapter 2.2, Lab 3).
- Explore advanced filtering and deletion (Chapters 2.1, 2.6; Labs 2, 13).

## Contact
Feel free to reach out for collaboration or questions!

*Last Updated: August 19, 2025*
