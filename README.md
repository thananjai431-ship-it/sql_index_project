SQL Index Performance Analysis

Project Overview

This project demonstrates how B-Tree indexing improves SQL query performance using PostgreSQL.

A dataset containing 1 million employee records was created to compare query execution time before and after indexing.

Technologies Used

- PostgreSQL
- pgAdmin 4
- SQL
- B-Tree Indexing
- EXPLAIN ANALYZE

Dataset Details

- Table Name: employees
- Total Records: 1,000,000
- Columns: id, employee_name, department, salary, city, joining_date

Performance Analysis

Metric| Before Index| After Index
Scan Type| Parallel Seq Scan| Bitmap Heap Scan
Execution Time| 3564.035 ms| 2.614 ms

Performance Improvement

Observed execution time reduction: 99.93%.

The B-Tree index significantly reduced the execution time for the tested salary query.

Index Created

CREATE INDEX idx_employees_salary
ON employees USING BTREE (salary);

Conclusion

This project demonstrates that B-Tree indexing can significantly improve query performance when searching selective data in a large database.

PostgreSQL's EXPLAIN ANALYZE was used to compare execution plans and execution times before and after indexing.

Author

SQL Index Performance Analysis Project
