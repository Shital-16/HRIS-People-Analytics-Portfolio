//SQL BOLT

From SQL BOLT i learn, 

SQL - Structured Query Language 

Basic SQL syntax and how to fetch data from the table,

-----Select query for all columns

-----Retrieve the records from the table

SELECT * FROM mytable;

-----Using the correct Constraints, find the information from the table,  

SELECT title, year FROM movies
WHERE year BETWEEN 2000 AND 2010;

-----Here, I found the records from the movie table between year 2000 and 2010.

-----for below query i got the which movie title start with Toy story.

SELECT title, director FROM movies 
WHERE title LIKE "Toy Story%";

-----another constraints use it,

Like between ...And ,
Not Between...and,
IN()
NOT IN()
=,<=,>=,!=,<,>,<>	
%
LIKE
NOT LIKE

-----Use the DISTINCT for duplicate values and

-----ASC - ascending and DESC-descending use for order like below,

SELECT DISTINCT director FROM movies
ORDER BY director ASC;

-----Use the WHERE condition for retrieve the whatever data with the condition

SELECT city, population FROM north_american_cities
WHERE country = "Canada";

----JOIN - Now work with the two tables and find the appropriate output.
----So we need PRIMARY KEY that identifies the entity uniquely across the databse.
----PRIMARY KEY type is auto-incrementing integer

----Here, example of INNER JOIN,
----use the INNER JOIN KEYWORD OR only JOIN

SELECT title, domestic_sales, international_sales 
FROM movies
  JOIN boxoffice
    ON movies.id = boxoffice.movie_id;

-----OUTER JOIN 

SELECT DISTINCT building_name, role 
FROM buildings 
  LEFT JOIN employees
    ON building_name = building;

-----NULL values - EMPTY

SELECT name, role FROM employees
WHERE building IS NULL;

------Here, use the query with expressions like - AS keyword, JOIN

SELECT title, (domestic_sales + international_sales) / 1000000 AS gross_sales_millions
FROM movies
  JOIN boxoffice
    ON movies.id = boxoffice.movie_id;

----Queries with Aggregate expression (function) like,

COUNT(),
MIN(),
MAX(),
AVG(),
SUM()...

SELECT title, (domestic_sales + international_sales) / 1000000 AS gross_sales_millions
FROM movies
  JOIN boxoffice
    ON movies.id = boxoffice.movie_id;

..........

SELECT title, (domestic_sales + international_sales) / 1000000 AS gross_sales_millions
FROM movies
  JOIN boxoffice
    ON movies.id = boxoffice.movie_id;

-------------------

-----GROUP BY AGGREGATE FUNCTION

SELECT role, AVG(years_employed) as Average_years_employed
FROM employees
GROUP BY role;

----------------
-------HAVING CLAUSE USE WITH GROUP BY

SELECT role, AVG(years_employed) as Average_years_employed
FROM employees
GROUP BY role;

--------ORDER OF EXECUTION QUERY

SELECT DISTINCT column, AGG_FUNC(column_or_expression), …
FROM mytable
    JOIN another_table
      ON mytable.column = another_table.column
    WHERE constraint_expression
    GROUP BY column
    HAVING constraint_expression
    ORDER BY column ASC/DESC
    LIMIT count OFFSET COUNT;

------INSERTING ROW - LIKE SINGLE ROWS AND MULTIPLE ROWS 

INSERT INTO mytable
VALUES (value_or_expr, another_value_or_expr, …),
       (value_or_expr_2, another_value_or_expr_2, …),
       …;

OR

INSERT INTO mytable
(column, another_column, …)
VALUES (value_or_expr, another_value_or_expr, …),
      (value_or_expr_2, another_value_or_expr_2, …),
      …;

--------UPDATE ROWS WITH COLUMN DATA

UPDATE mytable
SET column = value_or_expr, 
    other_column = another_value_or_expr, 
    …
WHERE condition;

-----DELETING ROWS - which rows we need to delete give the condition with using WHERE clause

DELETE FROM mytable
WHERE condition;

-----CREATE TABLE 

-----WITH THE ENTITY AND CONSTRAINTS

CREATE TABLE movies (
    id INTEGER PRIMARY KEY,
    title TEXT,
    director TEXT,
    year INTEGER, 
    length_minutes INTEGER
);

------ALTER TABLE - update the table like a add, remove or rename column and constraints from the existing table.

ADD, REMOVE,MODIFY COLUMNS AND CONSTRAINTS.
ALTER COLUMN USING FIRST OR AFTER CLAUSE.

FOR, ADD COLUMNS - USE 'ADD',
REMOVE COLUMNS - USE 'DROP',
RENAME COLUMN - USE 'RENAME' 

----DROP TABLE - From the existing table delete the rows an table.
DROP TABLE Movies;
  




