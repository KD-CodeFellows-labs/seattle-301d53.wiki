**Read**

- [Complete SQLBolt (Intro, Lessons 1-4, 13-18)](http://sqlbolt.com/)
The below is a simple SQL query that query's a table called mytable and returns all of the table.
```SQL
SELECT * 
FROM mytable;
```
The above selects all of the columns from the mytable Table.

A WHERE clause allows us filter in a SQL Query.  Along with an operator you can filter queries to a group.  

| Operator                | Condition                                            | SQL Example |
|-------------------------|------------------------------------------------------|---------------------|
| =, !=, < <=, >, >=      | Standard numerical operators                         | col_name != 4 |
| BETWEEN ... AND ...     | Number is within range of two values (inclusive)     | col_name BETWEEN 1.5 AND 10.5 |
| NOT BETWEEN ... AND ... | Number is not within range of two values (inclusive) | col_name NOT BETWEEN 1 AND 10 |
| IN (...)                | Number exists in a list                              | col_name IN (2, 4, 6) |
| NOT IN (...)            | Number does not exist in a list                      | col_name NOT IN (1, 3, 5) |
| = | Case sensitive exact string comparison (notice the single equals) | col_name = "abc" |
| != or <> | Case sensitive exact string inequality comparison | col_name != "abcd" |
| LIKE | Case insensitive exact string comparison | col_name LIKE "ABC" |
| NOT LIKE | Case insensitive exact string inequality comparison | col_name NOT LIKE "ABCD" |
| % | Used anywhere in a string to match a sequence of zero or more characters (only with LIKE or NOT LIKE) | col_name LIKE "%AT%"\
(matches "AT", "ATTIC", "CAT" or even "BATS") |
| _ | Used anywhere in a string to match a single character (only with LIKE or NOT LIKE) | col_name LIKE "AN_"\
(matches "AND", but not "AN") |
| IN (...) | String exists in a list | col_name IN ("A", "B", "C") |
| NOT IN (...) | String does not exist in a list | col_name NOT IN ("D", "E", "F") |

- Practice SQL on [W3 Schools](https://www.w3schools.com/sql/trysql.asp?filename=trysql_select_all) - This resource has sample databases you can use to practice writing SQL queries.

**Reference**
- [A Primer on SQL](https://openlibra.com/en/book/a-primer-on-sql-3rd-edition) - Click the blue Download button
- [SQL Cheat Sheet](http://www.cheat-sheets.org/sites/sql.su/)