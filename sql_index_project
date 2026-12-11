-- SQL Index Performance Analysis
-- Database: PostgreSQL
-- Dataset: 1 Million Employee Records

-- 1. Create employees table
CREATE TABLE employees (
    id BIGINT PRIMARY KEY,
    employee_name VARCHAR(100),
    department VARCHAR(50),
    salary INTEGER,
    city VARCHAR(50),
    joining_date DATE
);

-- 2. Insert 1 million records
INSERT INTO employees (
    id, employee_name, department,
    salary, city, joining_date
)
SELECT
    n,
    'Employee_' || n,
    CASE
        WHEN n % 4 = 0 THEN 'IT'
        WHEN n % 4 = 1 THEN 'HR'
        WHEN n % 4 = 2 THEN 'Finance'
        ELSE 'Sales'
    END,
    20000 + (n % 50000),
    CASE
        WHEN n % 3 = 0 THEN 'Chennai'
        WHEN n % 3 = 1 THEN 'Salem'
        ELSE 'Coimbatore'
    END,
    DATE '2020-01-01' + (n % 2000)::INTEGER
FROM generate_series(1, 1000000) AS n;

-- 3. Verify records
SELECT COUNT(*) FROM employees;

-- 4. Query performance BEFORE index
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM employees
WHERE salary = 45000;

-- 5. Create B-Tree index
CREATE INDEX idx_employees_salary
ON employees USING BTREE (salary);

-- 6. Update table statistics
ANALYZE employees;

-- 7. Query performance AFTER index
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM employees
WHERE salary = 45000;

-- 8. Verify index
SELECT indexname, indexdef
FROM pg_indexes
WHERE tablename = 'employees';
