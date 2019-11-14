# **Read**
  * Essential: [Database Normalization Explained in Simple English](https://www.essentialsql.com/get-ready-to-learn-sql-database-normalization-explained-in-simple-english/)

Databased are normalized to minimize duplicate data, avoid data modification issues, and simplify queries.

There are some anomalies that occur due to databases that are not normalized.
### Duplicate Data Anomalies 
- Insert Anomalies
- Update Anomalies
- Delete Anomalies

Search and Sort Issues

Definition of Database Normalization
there are 3 stages of normalization to reach each each you must meet the requirements of those before it.
- First Normal Form (1NF) – The information is stored in a relational table with each column containing atomic values. There are no repeating groups of columns.
- Second Normal Form (2NF) – The table is in first normal form and all the columns depend on the table’s primary key.
- Third Normal Form (3NF) – The table is in second normal form and all of its columns are not transitively dependent on the primary key.
