# SQL Basics

[Back to Index](README.md)

## Indexes

Used to speed up data retrieval.

| Type | Description | Storage | Note |
|------|-------------|---------|------|
| **Clustered** | Sorts and stores the data rows in the table or view based on their key values. | Actual Data | Only **1** per table (usually Primary Key). |
| **Non-Clustered** | contains the non-clustered index key values and a pointer to the data row (RID or Clustering Key). | Separate Structure | Multiple allowed. Like a book index. |

## JOIN Types

Combine rows from two or more tables.

- **INNER JOIN**: Returns records that have matching values in both tables.
- **LEFT (OUTER) JOIN**: Returns all records from the left table, and the matched records from the right table.
- **RIGHT (OUTER) JOIN**: Returns all records from the right table, and the matched records from the left table.
- **FULL (OUTER) JOIN**: Returns all records when there is a match in either left or right table.
- **CROSS JOIN**: Returns the Cartesian product of the set of records from the two joined tables.

## Query Optimization Basics

1.  **Select only what you need**: Avoid `SELECT *`.
2.  **Use Indexes**: Filter on indexed columns (`WHERE`, `JOIN` conditions).
3.  **Avoid leading wildcards**: `LIKE '%text'` forces a full table scan. `LIKE 'text%'` can use an index.
4.  **Join Order**: Filter data as early as possible.
5.  **Execution Plan**: Check the query execution plan for "Table Scan" (bad) vs "Index Seek" (good).
