SQL Index Performance Report

1. Project Information

Project Name: SQL Index Performance Analysis

Database: PostgreSQL 19

Tool: pgAdmin 4

Dataset: 1 Million Employee Records

2. Objective

The main objective of this project is to analyze SQL query performance before and after creating a B-Tree index.

3. Database Details

Table Name: employees

Total Records: 1,000,000

Columns:

- id
- employee_name
- department
- salary
- city
- joining_date

4. Query Before Index

EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM employees
WHERE salary = 45000;

Execution Plan: Parallel Sequential Scan

Execution Time: 3564.035 ms

5. B-Tree Index Creation

CREATE INDEX idx_employees_salary
ON employees USING BTREE (salary);

6. Query After Index

EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM employees
WHERE salary = 45000;

Execution Plan: Bitmap Heap Scan with Bitmap Index Scan

Execution Time: 2.614 ms

7. Performance Comparison

Metric| Before Index| After Index
Scan Type| Parallel Seq Scan| Bitmap Heap Scan
Execution Time| 3564.035 ms| 2.614 ms
Index Used| No| Yes

8. Performance Improvement

Execution time reduction:

99.93%

The observed query execution time was significantly reduced after creating the B-Tree index.

9. Conclusion

This project demonstrates how B-Tree indexing improves SQL query performance in PostgreSQL.

The EXPLAIN ANALYZE command was used to compare execution plans and execution times before and after indexing.

The experiment shows that indexing can improve database query performance when searching selective data.

10. Project Status

- [x] Created employee table
- [x] Inserted 1 million records
- [x] Tested query without index
- [x] Created B-Tree index
- [x] Tested query with index
- [x] Compared execution times
