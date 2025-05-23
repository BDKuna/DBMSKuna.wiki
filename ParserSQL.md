# SQL Parser

We implemented a custom parser for SQL-like queries that supports:

- Table creation with index definitions
- Selection queries with filtering by key or range
- Insert and delete commands

Example:

```sql
CREATE TABLE Customer (
    ID INT PRIMARY KEY INDEX HASH,
    Name TEXT INDEX BTree,
    Address TEXT,
    Location POINT INDEX RTree
);

SELECT * FROM Customer WHERE ID = 101;