#Data Collection

The project scrapes book information from multiple book categories.

At least 60 book records are collected across at least 3 categories.

For each book, the following fields are collected:

title
price_gbp
rating
in_stock
category

The scraper uses:

import requests
from bs4 import BeautifulSoup

The scraping process runs automatically without manual copy-pasting of data.

#Data Cleaning

The scraped data is cleaned before inserting it into the database.

Price Cleaning

The original price is available in GBP and contains the currency symbol £.

Example:

£51.77

The currency symbol is removed and the value is converted into a floating-point number:

51.77

The cleaned column is:

price_gbp

Data type:

float
Rating Cleaning

The website provides ratings as text.

Examples:

One
Two
Three
Four
Five

These values are converted into integers:

One   → 1
Two   → 2
Three → 3
Four  → 4
Five  → 5

The final column is:

rating

Data type:

integer

The valid rating range is:

1 to 5
Availability Cleaning

The availability information is converted into a boolean value.

Example:

In stock → True
Out of stock → False

The final column is:

in_stock

Data type:

boolean

When stored in SQLite, the boolean value is represented using SQLite's integer convention:

True  → 1
False → 0
Handling Parsing Errors

The scraping pipeline is designed to handle unexpected or malformed values without crashing.

For numeric fields such as:

price_gbp
rating

if a value cannot be parsed correctly, the pipeline handles the invalid value using median imputation.

For example, if a numeric value is missing or cannot be converted, the median of the valid values in that column is used.

This approach prevents the complete pipeline from failing because of a single malformed record.

For categorical or text fields where a required value cannot be reliably extracted, the affected row may be dropped rather than inserting incorrect data.

The cleaning process ensures that the final dataset contains valid values for all required fields before database insertion.

Currency Conversion

The project uses a fixed project-defined currency conversion rate.

1 GBP = 105.50 INR

This is an artificial fixed baseline required for this assignment.

It is not a live or historical market exchange rate.

No external currency API is required or used for the required submission.

The INR price is calculated using:

price_inr = price_gbp * 105.50

For example:

price_gbp = 10.00

price_inr = 10.00 × 105.50

price_inr = 1055.00

The final price columns are:

price_gbp
price_inr
Database Design

The project uses SQLite as the relational database.

The database is normalized into two tables:

categories
books

The tables are connected using a primary key and foreign key relationship.

Categories Table
categories
-------------------------
category_id    INTEGER PRIMARY KEY
category_name  TEXT UNIQUE
Books Table
books
-------------------------
book_id        INTEGER PRIMARY KEY
title          TEXT
price_gbp      REAL
price_inr      REAL
rating         INTEGER
in_stock       INTEGER
category_id    INTEGER

The category_id column in the books table is a foreign key referencing the categories table.

Relationship:

categories
    |
    | category_id
    |
    v
books

This design avoids storing the category name repeatedly for every book and provides a normalized relational structure.

Database Schema

The conceptual schema is:

CREATE TABLE categories (
    category_id INTEGER PRIMARY KEY,
    category_name TEXT UNIQUE NOT NULL
);

CREATE TABLE books (
    book_id INTEGER PRIMARY KEY,
    title TEXT NOT NULL,
    price_gbp REAL,
    price_inr REAL,
    rating INTEGER,
    in_stock INTEGER,
    category_id INTEGER,
    FOREIGN KEY (category_id)
        REFERENCES categories(category_id)
);
#SQL Queries

The project includes SQL queries that demonstrate:

SELECT
WHERE
ORDER BY
LIMIT
DISTINCT
BETWEEN or IN
JOIN
Query 1: SELECT and WHERE

Find books with a price greater than 40 GBP.

SELECT title, price_gbp
FROM books
WHERE price_gbp > 40;
Query 2: ORDER BY

Display books sorted by rating from highest to lowest.

SELECT title, rating
FROM books
ORDER BY rating DESC;
Query 3: LIMIT

Display the 10 most expensive books.

SELECT title, price_gbp
FROM books
ORDER BY price_gbp DESC
LIMIT 10;
Query 4: DISTINCT

Display all unique book categories.

SELECT DISTINCT category_name
FROM categories;
Query 5: BETWEEN

Find books with prices between 20 GBP and 40 GBP.

SELECT title, price_gbp
FROM books
WHERE price_gbp BETWEEN 20 AND 40;
Query 6: JOIN

Join the books and categories tables to display book information along with category names.

SELECT
    books.title,
    books.rating,
    books.price_gbp,
    categories.category_name
FROM books
JOIN categories
    ON books.category_id = categories.category_id
ORDER BY books.rating DESC
LIMIT 10;

The query results are printed and/or saved as part of the project output.

Pandas SQL Analysis

SQL query results are read into pandas DataFrames using:

pd.read_sql()

Example:

sql_result = pd.read_sql(
    """
    SELECT
        books.title,
        books.rating,
        categories.category_name
    FROM books
    JOIN categories
        ON books.category_id = categories.category_id
    """,
    conn
)

At least two SQL query results are loaded into pandas DataFrames using pd.read_sql().

Reproducing the JOIN Using pandas

The same JOIN operation is reproduced using pandas without executing the SQL JOIN.

The two database tables are first loaded separately:

books_df = pd.read_sql(
    "SELECT * FROM books",
    conn
)

categories_df = pd.read_sql(
    "SELECT * FROM categories",
    conn
)

The JOIN is then reproduced using:

merge_result = pd.merge(
    books_df,
    categories_df,
    on="category_id",
    how="inner"
)

The required columns are selected:

merge_result = merge_result[
    ["title", "rating", "category_name"]
]

The SQL JOIN result and pandas pd.merge() result are then compared.

The outputs are shown side by side to demonstrate that both approaches produce equivalent results.
