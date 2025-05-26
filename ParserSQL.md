# SQL Parser

We implemented a custom parser for SQL-like queries that supports:

- Table creation with index definitions
- Selection queries with filtering by key or range
- Insert and delete commands

Examples:

- Table creation and data insertion
```sql
CREATE TABLE Customer (
    ID INT PRIMARY KEY INDEX HASH,
    Name VARCHAR(20) INDEX BTree,
    Address VARCHAR(70),
    Balance FLOAT INDEX AVL,
    Location POINT INDEX RTree
);

INSERT INTO Customer VALUES(735289, 'Quenta', '742 Evergreen Terrace, Springfield, IL, USA', (39.791555, -89.650422));
```
- Data selection
```sql
SELECT * FROM Customer WHERE ID = 735289;
SELECT * FROM Customer WHERE Balance >= 300.00;
SELECT Name, Address FROM Customer WHERE Location WITHIN CIRCLE (38.538254, -87.682953, 5.0) ORDER BY Name;
SELECT Name, Address FROM Customer WHERE Location WITHIN RECTANGLE (35.739125, -89.925284, 42.681854, -85.276781) LIMIT 5;
SELECT Name, Address FROM Customer WHERE Location KNN (2.624, 6.525, 3);

SELECT * FROM Customer WHERE
 ID != 735289 AND Name > 'C' AND
 (Location KNN (2.624, 6.525, 3) OR Location WITHIN RECTANGLE (35.739125, -89.925284, 42.681854, -85.276781))
 ORDER BY Name
 LIMIT 10;
```
- Data deletion
```sql
DELETE FROM Customer WHERE ID = 735289;
DELETE FROM Customer WHERE Location WITHIN CIRCLE (38.538254, -87.682953, 5.0);
```
- Index creation and deletion
```sql
CREATE INDEX idx_address_avl ON Customer USING ISAM (Address);
DROP INDEX idx_address_avl ON Customer;
```