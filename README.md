# 🧠 MySQL Practice – Employee Table Setup

## 📌 Overview
This project creates a simple `employee` table for practicing MySQL commands such as `CREATE`, `ALTER`, `INSERT`, and `SELECT`.

---

## 🚀 Full SQL Script

```sql
-- Step 1: Create a new database
CREATE DATABASE mysqlpractice;
USE mysqlpractice;

-- Step 2: Create employee table
CREATE TABLE employee (
    empno INT,
    ename VARCHAR(20),
    job VARCHAR(20),
    hiredate DATE,
    mgr INT,
    sal INT,
    comm INT,
    deptno INT
);

-- Step 3: Add primary key
ALTER TABLE employee ADD PRIMARY KEY (empno);

-- Step 4: Insert sample data
INSERT INTO employee VALUES 
(7369, 'SMITH', 'CLERK', '1980-12-17', 7902, 800, NULL, 20),
(7499, 'ALLEN', 'SALESMAN', '1981-02-20', 7698, 1600, 300, 30),
(7521, 'WARD', 'SALESMAN', '1981-04-22', 7698, 1250, 500, 30),
(7566, 'JONES', 'MANAGER', '1981-04-02', 7839, 2975, NULL, 20),
(7698, 'MARTIN', 'SALESMAN', '1981-10-28', 7698, 1250, 1400, 30),
(7654, 'BLAKE', 'MANAGER', '1981-05-01', 7839, 2850, NULL, 30);

-- Step 5: View table data
SELECT * FROM employee;

-- Step 6: Commit changes
COMMIT;
