# 🟦 MySQL Complete Learning & Interview Preparation

A full end-to-end MySQL preparation guide containing:
- 275+ Full Practice Questions (Concept Mastery)
- 100 Practice Problems (Problem-Solving Skill)
- 50 Quick Revision Questions (Interview Fast Prep)

Use this repository to learn → practice → revise → crack MySQL interviews.

---

## 📚 Table of Contents

1. **Category 1 — Full MySQL Mastery (275 Questions & Answers)**
   - Basics
   - SELECT, WHERE, Functions
   - Joins, Subqueries, GROUP BY, HAVING
   - Views, Indexes, Constraints
   - Stored Procedures & Functions
   - Advanced SQL Scenarios

2. **Category 2 — MySQL Practice Set (100 Questions & Answers)**
   - Real interview-style problems
   - Query logic strengthening
   - Practical use-cases

3. **Category 3 — MySQL Rapid Interview Revision (50 Questions & Answers)**
   - Fast revision questions
   - High-frequency interview topics
   - Last-minute prep

---

---

## 🟩 Category 1 — Full MySQL Mastery (275 Questions)
**End-to-end practice to build strong, deep MySQL knowledge.**  
*(Insert full 275 Q&A content here.)*

---

# SQL Practice — Basics (Questions 1–30)

This file contains SQL questions 1–30 from the full list with complete, end-to-end SQL answers using the EMPLOYEE and DEPARTMENT schema.

## Table Definitions (used in these answers)
```sql
CREATE TABLE employee (
    empno INT,
    ename VARCHAR(30),
    job VARCHAR(20),
    hiredate DATE,
    mgr INT,
    sal DECIMAL(10,2),
    comm DECIMAL(10,2),
    deptno INT
);

CREATE TABLE department (
    department_no INT,
    department_name VARCHAR(30),
    location VARCHAR(30)
);
```

---

### 1. CREATE A TABLE? TABLE NAME EMPLOYEE, THE TABLE CONTAINS 8 COLUMNS?
**Answer:**
```sql
CREATE TABLE employee (
    empno INT,
    ename VARCHAR(30),
    job VARCHAR(20),
    hiredate DATE,
    mgr INT,
    sal DECIMAL(10,2),
    comm DECIMAL(10,2),
    deptno INT
);
```

### 2. ADD PRIMARY KEY TO (EMPNO) COLUMN
**Answer:**
```sql
ALTER TABLE employee
ADD CONSTRAINT pk_employee_empno PRIMARY KEY (empno);
```

### 3. INSERT SOME DATA INTO TABLE
**Answer:** (example inserts — adapt values as needed)
```sql
INSERT INTO employee VALUES (7369, 'SMITH', 'CLERK', '1980-12-17', 7902, 800.00, NULL, 20);
INSERT INTO employee VALUES (7499, 'ALLEN', 'SALESMAN', '1981-02-20', 7698, 1600.00, 300.00, 30);
INSERT INTO employee VALUES (7521, 'WARD', 'SALESMAN', '1981-02-22', 7698, 1250.00, 500.00, 30);
INSERT INTO employee VALUES (7566, 'JONES', 'MANAGER', '1981-04-02', 7839, 2975.00, NULL, 20);
INSERT INTO employee VALUES (7654, 'MARTIN', 'SALESMAN', '1981-09-28', 7698, 1250.00, 1400.00, 30);
INSERT INTO employee VALUES (7698, 'BLAKE', 'MANAGER', '1981-05-01', 7839, 2850.00, NULL, 30);
INSERT INTO employee VALUES (7782, 'CLARK', 'MANAGER', '1981-06-09', 7839, 2450.00, NULL, 10);
INSERT INTO employee VALUES (7788, 'SCOTT', 'ANALYST', '1987-07-13', 7566, 3000.00, NULL, 20);
INSERT INTO employee VALUES (7839, 'KING', 'PRESIDENT', '1981-11-17', NULL, 5000.00, NULL, 10);
INSERT INTO employee VALUES (7844, 'TURNER', 'SALESMAN', '1981-09-08', 7698, 1500.00, 0.00, 30);
INSERT INTO employee VALUES (7876, 'ADAMS', 'CLERK', '1983-01-12', 7788, 1100.00, NULL, 20);
INSERT INTO employee VALUES (7900, 'JAMES', 'CLERK', '1981-12-03', 7698, 950.00, NULL, 30);
INSERT INTO employee VALUES (7902, 'FORD', 'ANALYST', '1981-12-03', 7566, 3000.00, NULL, 20);
INSERT INTO employee VALUES (7934, 'MILLER', 'CLERK', '1982-01-23', 7782, 1300.00, NULL, 10);
```

### 4. CREATE A TABLE? TABLE NAME DEPARTMENT, THE TABLE CONTAINS DEPARTMENT_NO, DEPARTMENT_NAME, LOCATION
**Answer:**
```sql
CREATE TABLE department (
    department_no INT PRIMARY KEY,
    department_name VARCHAR(30),
    location VARCHAR(30)
);
```

### 5. INSERT SOME DATA INTO DEPARTMENT TABLE
**Answer:**
```sql
INSERT INTO department VALUES (10,'ACCOUNTING','NEW YORK');
INSERT INTO department VALUES (20,'RESEARCH','DALLAS');
INSERT INTO department VALUES (30,'SALES','CHICAGO');
INSERT INTO department VALUES (40,'OPERATIONS','BOSTON');
```

### 6. WRITE A QUERY TO DISPLAY ALL THE EMPLOYEE DETAILS FROM THE EMPLOYEE TABLE?
**Answer:**
```sql
SELECT * FROM employee;
```

### 7. WRITE A QUERY TO DISPLAY ALL THE EMPLOYEE NAMES AND SALARY DETAILS FROM THE EMPLOYEE TABLE?
**Answer:**
```sql
SELECT ename, sal FROM employee;
```

### 8. WRITE A QUERY TO DISPLAY ONLY EMPLOYEE NAMES AND HIREDATE FROM THE EMPLOYEE TABLE?
**Answer:**
```sql
SELECT ename, hiredate FROM employee;
```

### 9. WAQTD NAMES OF ALL THE EMPLOYEES.
**Answer:**
```sql
SELECT ename FROM employee;
```

### 10. WAQTD NAME AND SALARY GIVEN TO ALL THE EMPLOYEES.
**Answer:**
```sql
SELECT ename, sal FROM employee;
```

### 11. WAQTD NAME AND COMMISSION GIVEN TO ALL THE EMPLOYEES.
**Answer:**
```sql
SELECT ename, comm FROM employee;
```

### 12. WAQTD EMPLOYEE ID AND DEPARTMENT NUMBER OF ALL THE EMPLOYEES IN EMP TABLE.
**Answer:**
```sql
SELECT empno, deptno FROM employee;
```

### 13. WAQTD ENAME AND HIREDATE OF ALL THE EMPLOYEES.
**Answer:**
```sql
SELECT ename, hiredate FROM employee;
```

### 14. WAQTD NAME AND DESIGNATION OF ALL THE EMPLOYEES.
**Answer:**
```sql
SELECT ename, job FROM employee;
```

### 15. WAQTD NAME, JOB AND SALARY GIVEN ALL THE EMPLOYEES.
**Answer:**
```sql
SELECT ename, job, sal FROM employee;
```

### 16. WAQTD DNAMES PRESENT IN DEPARTMENT TABLE.
**Answer:**
```sql
SELECT department_name FROM department;
```

### 17. WAQTD DNAME AND LOCATION PRESENT IN DEPT TABLE.
**Answer:**
```sql
SELECT department_name, location FROM department;
```

### 18. WAQTD NAME AND ANNUAL SALARY OF THE EMPLOYEES
**Answer:**
```sql
SELECT ename, sal * 12 AS annual_salary FROM employee;
```

### 19. WAQTD ALL THE DETAILS OF THE EMPLOYEE ALONG WITH ANNUAL SALARY
**Answer:**
```sql
SELECT e.*, (e.sal * 12) AS annual_salary
FROM employee e;
```

### 20. WAQTD NAME AND SALARY OF AN EMPLOYEE WITH A DEDUCTION OF 10%.
**Answer:**
```sql
SELECT ename, sal, sal * 0.90 AS salary_after_10pct_deduction
FROM employee;
```

### 21. WAQTD ENAME AND JOB FOR ALL THE EMPLOYEE WITH THEIR HALF TERM SALARY.
**Answer:**
```sql
SELECT ename, job, sal / 2 AS half_term_salary FROM employee;
```

### 22. WAQTD ALL THE DETAILS OF THE EMPLOYEES ALONG WITH AN ANNUAL BONUS OF 2000.
**Answer:**
```sql
SELECT e.*, (e.sal * 12) + 2000 AS annual_with_bonus
FROM employee e;
```

### 23. WAQTD NAME SALARY AND SALARY WITH A HIKE OF 10%.
**Answer:**
```sql
SELECT ename, sal, sal * 1.10 AS salary_after_10pct_hike
FROM employee;
```

### 24. WAQTD NAME AND SALARY WITH DEDUCTION OF 25%.
**Answer:**
```sql
SELECT ename, sal, sal * 0.75 AS salary_after_25pct_deduction
FROM employee;
```

### 25. WAQTD NAME AND SALARY WITH MONTHLY HIKE OF 50.
**Answer:**
```sql
SELECT ename, sal, sal + 50 AS salary_after_monthly_hike
FROM employee;
```

### 26. WAQTD NAME AND ANNUAL SALARY WITH DEDUCTION OF 10%.
**Answer:**
```sql
SELECT ename, (sal * 12) AS annual_salary, (sal * 12) * 0.90 AS annual_after_10pct_deduction
FROM employee;
```

### 27. WAQTD TOTAL SALARY GIVEN TO EACH EMPLOYEE (SAL+COMM).
**Answer:**
```sql
SELECT ename, sal, COALESCE(comm,0) AS comm, (sal + COALESCE(comm,0)) AS total_monthly_comp
FROM employee;
```

### 28. WAQTD DETAILS OF ALL THE EMPLOYEES ALONG WITH ANNUAL SALARY.
**Answer:**
```sql
SELECT e.*, (e.sal * 12) AS annual_salary
FROM employee e;
```

### 29. WAQTD NAME AND DESIGNATION ALONG WITH 100 PENALTY IN SALARY.
**Answer:**
```sql
SELECT ename, job, sal - 100 AS salary_after_penalty
FROM employee;
```

### 30. (END OF BASICS) — Ready for next section (WHERE Clause / Logical Operators / etc.)



---

# SQL Practice — WHERE Clause (Questions 31–45)

This file contains **complete SQL answers** for questions 31–45 (WHERE clause section).

## 31. WAQTD THE ANNUAL SALARY OF THE EMPLOYEE WHOS NAME IS SMITH
**Answer:**
```sql
SELECT ename, sal*12 AS annual_salary FROM employee WHERE ename='SMITH';
```

## 32. WAQTD NAME OF THE EMPLOYEES WORKING AS CLERK
**Answer:**
```sql
SELECT ename FROM employee WHERE job='CLERK';
```

## 33. WAQTD SALARY OF THE EMPLOYEES WHO ARE WORKING AS SALESMAN
**Answer:**
```sql
SELECT ename, sal FROM employee WHERE job='SALESMAN';
```

## 34. WAQTD DETAILS OF THE EMP WHO EARNS MORE THAN 2000
**Answer:**
```sql
SELECT * FROM employee WHERE sal > 2000;
```

## 35. WAQTD DETAILS OF THE EMP WHOS NAME IS JONES
**Answer:**
```sql
SELECT * FROM employee WHERE ename='JONES';
```

## 36. WAQTD DETAILS OF THE EMP WHO WAS HIRED AFTER 01-JAN-81
**Answer:**
```sql
SELECT * FROM employee WHERE hiredate > '1981-01-01';
```

## 37. WAQTD NAME AND SAL ALONG WITH HIS ANNUAL SALARY IF THE ANNUAL SALARY IS MORE THAN 12000
**Answer:**
```sql
SELECT ename, sal, sal*12 AS annual_salary FROM employee WHERE sal*12 > 12000;
```

## 38. WAQTD EMPNO OF THE EMPLOYEES WHO ARE WORKING IN DEPT 30
**Answer:**
```sql
SELECT empno FROM employee WHERE deptno = 30;
```

## 39. WAQTD ENAME AND HIREDATE IF THEY ARE HIRED BEFORE 1981
**Answer:**
```sql
SELECT ename, hiredate FROM employee WHERE hiredate < '1981-01-01';
```

## 40. WAQTD DETAILS OF THE EMPLOYEES WORKING AS MANAGER
**Answer:**
```sql
SELECT * FROM employee WHERE job='MANAGER';
```

## 41. WAQTD NAME AND SALARY GIVEN TO AN EMPLOYEE IF EMPLOYEE EARNS A COMMISSION OF RUPEES 1400
**Answer:**
```sql
SELECT ename, sal FROM employee WHERE comm = 1400;
```

## 42. WAQTD DETAILS OF EMPLOYEES HAVING COMMISSION MORE THAN SALARY
**Answer:**
```sql
SELECT * FROM employee WHERE comm > sal;
```

## 43. WAQTD EMPNO OF EMPLOYEES HIRED BEFORE THE YEAR 87
**Answer:**
```sql
SELECT empno FROM employee WHERE hiredate < '1987-01-01';
```

## 44. WAQTD DETAILS OF EMPLOYEES WORKING AS AN ANALYST
**Answer:**
```sql
SELECT * FROM employee WHERE job='ANALYST';
```

## 45. WAQTD DETAILS OF EMPS EARNING MORE THAN 2000 RUPEES PER MONTH
**Answer:**
```sql
SELECT * FROM employee WHERE sal > 2000;
```



---

# SQL Practice — Logical Operators (Questions 46–60)

This file contains **complete SQL answers** for questions 46–60 (Logical Operators section).

## 46. WAQTD NAME AND DEPTNO ALONG WITH JOB FOR THE EMPLOYEE WORKING IN DEPT 10
**Answer:**
```sql
SELECT ename, deptno, job FROM employee WHERE deptno = 10;
```

## 47. WAQTD NAME AND DEPTNO ALONG WITH JOB FOR THE EMPLOYEE WORKING AS MANAGER IN DEPT 10
**Answer:**
```sql
SELECT ename, deptno, job FROM employee WHERE deptno = 10 AND job = 'MANAGER';
```

## 48. WAQTD NAME , DEPTNO , SALARY OF THE EMPLOYEE WORKING IN DEPT 20 AND EARNING LESS THAN 3000
**Answer:**
```sql
SELECT ename, deptno, sal FROM employee WHERE deptno = 20 AND sal < 3000;
```

## 49. WAQTD NAME AND SALARY OF THE EMPLOYEE IF EMP EARNS MORE THAN 1250 BUT LESS THAN 3000
**Answer:**
```sql
SELECT ename, sal FROM employee WHERE sal > 1250 AND sal < 3000;
```

## 50. WAQTD NAME AND DEPTNO OF THE EMPLOYEES IF THEY WORK IN DEPT 10 OR 20
**Answer:**
```sql
SELECT ename, deptno FROM employee WHERE deptno IN (10,20);
```

## 51. WAQTD NAME AND SAL AND DEPTNO OF THE EMPLOYEES IF EMP GETS MORE THAN 1250 BUT LESS THAN 4000 AND WORKS IN DEPT 20
**Answer:**
```sql
SELECT ename, sal, deptno FROM employee WHERE deptno = 20 AND sal > 1250 AND sal < 4000;
```

## 52. WAQTD NAME , JOB , DEPTNO OF THE EMPLOYEES WORKING AS A MANAGER IN DEPT 10 OR 30
**Answer:**
```sql
SELECT ename, job, deptno FROM employee WHERE job='MANAGER' AND deptno IN (10,30);
```

## 53. WAQTD NAME , DEPTNO , JOB OF THE EMPLOYEES WORKING IN DEPT 10 OR 20 OR 30 AS A CLERK
**Answer:**
```sql
SELECT ename, deptno, job FROM employee WHERE job='CLERK' AND deptno IN (10,20,30);
```

## 54. WAQTD NAME , JOB AND DEPTNO OF THE EMPLOYEES WORKING AS CLERK OR MANAGER IN DEPT 10
**Answer:**
```sql
SELECT ename, job, deptno FROM employee WHERE deptno = 10 AND job IN ('CLERK','MANAGER');
```

## 55. WAQTD NAME , JOB , DEPTNO , SAL OF THE EMPLOYEES WORKING AS CLERK OR SALESMAN IN DEPT 10 OR 30 AND EARNING MORE THAN 1800
**Answer:**
```sql
SELECT ename, job, deptno, sal FROM employee WHERE job IN ('CLERK','SALESMAN') AND deptno IN (10,30) AND sal > 1800;
```

## 56. WAQTD DETAILS OF THE EMPLOYEES WORKING AS CLERK AND EARNING LESS THAN 1500
**Answer:**
```sql
SELECT * FROM employee WHERE job='CLERK' AND sal < 1500;
```

## 57. WAQTD NAME AND HIREDATE OF THE EMPLOYEES WORKING AS MANAGER IN DEPT 30
**Answer:**
```sql
SELECT ename, hiredate FROM employee WHERE job='MANAGER' AND deptno = 30;
```

## 58. WAQTD DETAILS OF THE EMP ALONG WITH ANNUAL SALARY IF THEY ARE WORKING IN DEPT 30 AS SALESMAN AND THEIR ANNUAL SALARY GREATER THAN 14000
**Answer:**
```sql
SELECT e.*, (sal*12) AS annual_salary FROM employee e WHERE deptno=30 AND job='SALESMAN' AND (sal*12) > 14000;
```

## 59. WAQTD ALL THE DETAILS OF THE EMP WORKING IN DEPT 30 OR AS ANALYST
**Answer:**
```sql
SELECT * FROM employee WHERE deptno = 30 OR job = 'ANALYST';
```

## 60. WAQTD NAMES OF THE EMPLOYEES WHOS SALARY IS LESS THAN 1100 AND THEIR DESIGNATION IS CLERK
**Answer:**
```sql
SELECT ename FROM employee WHERE job='CLERK' AND sal < 1100;
```



---

# SQL Practice — Logical Operators (Questions 61–75)

This file contains **complete SQL answers** for questions 61–75.

## 61. WAQTD NAME AND SAL , ANNUAL SAL AND DEPTNO IF DEPTNO IS 20 EARNING MORE THAN 1100 AND ANNUAL SALARY EXCEEDS 12000
**Answer:**
```sql
SELECT ename, sal, sal*12 AS annual_sal, deptno FROM employee WHERE deptno = 20 AND sal > 1100 AND sal*12 > 12000;
```

## 62. WAQTD EMPNO AND NAMES OF THE EMPLOYEES WORKING AS MANAGER IN DEPT 20
**Answer:**
```sql
SELECT empno, ename FROM employee WHERE deptno = 20 AND job='MANAGER';
```

## 63. WAQTD DETAILS OF EMPLOYEES WORKING IN DEPT 20 OR 30
**Answer:**
```sql
SELECT * FROM employee WHERE deptno IN (20,30);
```

## 64. WAQTD DETAILS OF EMPLOYEES WORKING AS ANALYST IN DEPT 10
**Answer:**
```sql
SELECT * FROM employee WHERE job='ANALYST' AND deptno = 10;
```

## 65. WAQTD DETAILS OF EMPLOYEE WORKING AS PRESIDENT WITH SALARY OF RUPEES 4000
**Answer:**
```sql
SELECT * FROM employee WHERE job='PRESIDENT' AND sal = 4000;
```

## 66. WAQTD NAMES AND DEPTNO , JOB OF EMPS WORKING AS CLERK IN DEPT 10 OR 20
**Answer:**
```sql
SELECT ename, deptno, job FROM employee WHERE job='CLERK' AND deptno IN (10,20);
```

## 67. WAQTD DETAILS OF EMPLOYEES WORKING AS CLERK OR MANAGER IN DEPT 10
**Answer:**
```sql
SELECT * FROM employee WHERE deptno = 10 AND job IN ('CLERK','MANAGER');
```

## 68. WAQTD NAMES OF EMPLOYEES WORKING IN DEPT 10 , 20 , 30 , 40
**Answer:**
```sql
SELECT ename FROM employee WHERE deptno IN (10,20,30,40);
```

## 69. WAQTD DETAILS OF EMPLOYEES WITH EMPNO 7902,7839
**Answer:**
```sql
SELECT * FROM employee WHERE empno IN (7902,7839);
```

## 70. WAQTD DETAILS OF EMPLOYEES WORKING AS MANAGER OR SALESMAN OR CLERK
**Answer:**
```sql
SELECT * FROM employee WHERE job IN ('MANAGER','SALESMAN','CLERK');
```

## 71. WAQTD NAMES OF EMPLOYEES HIRED AFTER 81 AND BEFORE 87
**Answer:**
```sql
SELECT ename FROM employee WHERE hiredate > '1981-12-31' AND hiredate < '1987-01-01';
```

## 72. WAQTD DETAILS OF EMPLOYEES EARNING MORE THAN 1250 BUT LESS THAN 3000
**Answer:**
```sql
SELECT * FROM employee WHERE sal > 1250 AND sal < 3000;
```

## 73. WAQTD NAMES OF EMPLOYEES HIRED AFTER 81 INTO DEPT 10 OR 30
**Answer:**
```sql
SELECT ename FROM employee WHERE hiredate > '1981-12-31' AND deptno IN (10,30);
```

## 74. WAQTD NAMES OF EMPLOYEES ALONG WITH ANNUAL SALARY FOR MANAGER OR CLERK INTO DEPT 10 OR 30
**Answer:**
```sql
SELECT ename, sal*12 AS annual_sal FROM employee WHERE job IN ('MANAGER','CLERK') AND deptno IN (10,30);
```

## 75. WAQTD ALL DETAILS ALONG WITH ANNUAL SAL IF SAL BETWEEN 1000 AND 4000 AND ANNUAL SALARY MORE THAN 15000
**Answer:**
```sql
SELECT e.*, sal*12 AS annual_sal FROM employee e WHERE sal BETWEEN 1000 AND 4000 AND sal*12 > 15000;
```



---

# SQL Practice — Logical Operators (Questions 76–90)

This file contains **complete SQL answers** for questions 76–90.

## 76. WAQTD NAME AND DEPTNO OF THE EMPLOYEES WORKING IN DEPT 10 OR 30
**Answer:**
```sql
SELECT ename, deptno FROM employee WHERE deptno IN (10,30);
```

## 77. WAQTD NAME AND JOB OF THE EMPLOYEE WORKING AS A CLERK OR MANAGER OR SALESMAN
**Answer:**
```sql
SELECT ename, job FROM employee WHERE job IN ('CLERK','MANAGER','SALESMAN');
```

## 78. WAQTD EMPNO , ENAME AND SALARY OF EMPLOYEES WHOSE EMPNO IS 7902 OR 7839 AND GETTING SALARY MORE THAN 2925
**Answer:**
```sql
SELECT empno, ename, sal FROM employee WHERE empno IN (7902,7839) AND sal > 2925;
```

## 79. WAQTD NAME AND DEPTNO OF ALL EMPLOYEES EXCEPT THOSE WORKING IN DEPT 10 OR 40
**Answer:**
```sql
SELECT ename, deptno FROM employee WHERE deptno NOT IN (10,40);
```

## 80. WAQTD NAME , DEPTNO AND JOB OF EMPLOYEES WORKING IN DEPT 20 BUT NOT AS A CLERK OR MANAGER
**Answer:**
```sql
SELECT ename, deptno, job FROM employee WHERE deptno=20 AND job NOT IN ('CLERK','MANAGER');
```

## 81. WAQTD NAME AND SALARY OF EMPLOYEES IF SALARY IN RANGE 1000 TO 3000
**Answer:**
```sql
SELECT ename, sal FROM employee WHERE sal BETWEEN 1000 AND 3000;
```

## 82. WAQTD NAME AND DEPTNO OF EMPLOYEES WORKING IN DEPT 10 AND HIRED DURING 2019
**Answer:**
```sql
SELECT ename, deptno FROM employee WHERE deptno=10 AND hiredate BETWEEN '2019-01-01' AND '2019-12-31';
```

## 83. WAQTD NAME , SAL AND HIREDATE OF EMPLOYEES HIRED DURING 2017 INTO DEPT 20 WITH SALARY GREATER THAN 2000
**Answer:**
```sql
SELECT ename, sal, hiredate FROM employee WHERE deptno=20 AND hiredate BETWEEN '2017-01-01' AND '2017-12-31' AND sal > 2000;
```

## 84. WAQTD NAME AND DEPTNO ALONG WITH JOB FOR EMPLOYEE WORKING IN DEPT 10
**Answer:**
```sql
SELECT ename, deptno, job FROM employee WHERE deptno = 10;
```

## 85. WAQTD NAME AND SALARY OF EMPLOYEES NOT EARNING SALARY IN RANGE 1000 TO 3000
**Answer:**
```sql
SELECT ename, sal FROM employee WHERE sal NOT BETWEEN 1000 AND 3000;
```

## 86. WAQTD NAME AND DEPTNO OF EMPLOYEES WORKING IN DEPT 10 AND NOT HIRED DURING 2019
**Answer:**
```sql
SELECT ename, deptno FROM employee WHERE deptno=10 AND (hiredate < '2019-01-01' OR hiredate > '2019-12-31');
```

## 87. WAQTD NAME , SAL AND HIREDATE OF EMPLOYEES WHO WERE NOT HIRED DURING 2017 INTO DEPT 20 WITH SAL > 2000
**Answer:**
```sql
SELECT ename, sal, hiredate FROM employee WHERE deptno=20 AND sal>2000 AND (hiredate < '2017-01-01' OR hiredate > '2017-12-31');
```

## 88. WAQTD NAME OF THE EMPLOYEE WHO IS NOT GETTING SALARY
**Answer:**
```sql
SELECT ename FROM employee WHERE sal IS NULL;
```

## 89. WAQTD NAME OF THE EMP WHO DOESN’T GET COMMISSION
**Answer:**
```sql
SELECT ename FROM employee WHERE comm IS NULL;
```

## 90. WAQTD NAME , SAL AND COMM OF EMP IF EMP DOESN’T EARN BOTH
**Answer:**
```sql
SELECT ename, sal, comm FROM employee WHERE sal IS NULL AND comm IS NULL;
```



---

# SQL Practice — WHERE + Pattern Matching (Questions 91–110)

This file contains **complete SQL answers** for questions 91–110.

## 91. WAQTD NAME OF THE EMPLOYEE WHO IS GETTING SALARY.
**Answer:**
```sql
SELECT ename FROM employee WHERE sal IS NOT NULL;
```

## 92. WAQTD NAME OF THE EMP WHO GETS COMMISSION.
**Answer:**
```sql
SELECT ename FROM employee WHERE comm IS NOT NULL;
```

## 93. WAQTD NAME , SAL AND COMM OF THE EMP IF THE EMP DOESN’T EARN COMMISSION BUT GETS SALARY.
**Answer:**
```sql
SELECT ename, sal, comm FROM employee WHERE comm IS NULL AND sal IS NOT NULL;
```

## 94. WAQTD DETAILS OF AN EMPLOYEE WHOSE NAME IS SMITH.
**Answer:**
```sql
SELECT * FROM employee WHERE ename='SMITH';
```

## 95. WAQTD DETAILS OF THE EMPLOYEE WHO'S NAME STARTS WITH 'S'.
**Answer:**
```sql
SELECT * FROM employee WHERE ename LIKE 'S%';
```

## 96. WAQTD DETAILS OF THE EMPLOYEE WHO'S NAME ENDS WITH 'S'.
**Answer:**
```sql
SELECT * FROM employee WHERE ename LIKE '%S';
```

## 97. WAQTD NAMES OF THE EMPLOYEES WHO HAVE CHARACTER 'S' IN THEIR NAMES.
**Answer:**
```sql
SELECT ename FROM employee WHERE ename LIKE '%S%';
```

## 98. WAQTD NAMES THAT STARTS WITH 'J' AND ENDS WITH 'S'.
**Answer:**
```sql
SELECT ename FROM employee WHERE ename LIKE 'J%S';
```

## 99. WAQTD NAMES OF THE EMPLOYEE IF THE EMP HAS CHAR 'A' AS HIS SECOND CHARACTER.
**Answer:**
```sql
SELECT ename FROM employee WHERE ename LIKE '_A%';
```

## 100. WAQTD NAMES OF THE EMPLOYEE IF THE EMP HAS CHAR 'A' AS HIS THIRD CHARACTER.
**Answer:**
```sql
SELECT ename FROM employee WHERE ename LIKE '__A%';
```

## 101. WAQTD NAMES OF THE EMPLOYEE IF THE EMP HAS CHAR 'A' AS SECOND CHARACTER AND 'S' AS LAST CHARACTER.
**Answer:**
```sql
SELECT ename FROM employee WHERE ename LIKE '_A%S';
```

## 102. WAQTD NAMES OF THE EMPLOYEE IF THE EMP HAS CHAR 'A' PRESENT AT LEAST 2 TIMES.
**Answer:**
```sql
SELECT ename FROM employee WHERE ename LIKE '%A%A%';
```

## 103. WAQTD NAMES OF THE EMPLOYEE IF THE EMP NAME STARTS WITH 'A' AND ENDS WITH 'A'.
**Answer:**
```sql
SELECT ename FROM employee WHERE ename LIKE 'A%A';
```

## 104. WAQTD NAMES OF THE EMPLOYEE IF THE EMP'S SALARY'S LAST 2 DIGIT IS 50.
**Answer:**
```sql
SELECT ename FROM employee WHERE sal LIKE '%50';
```

## 105. WAQTD NAMES OF THE EMPLOYEES HIRED IN NOVEMBER.
**Answer:**
```sql
SELECT ename FROM employee WHERE MONTH(hiredate)=11;
```

## 106. LIST ALL THE EMPLOYEES WHOSE COMMISSION IS NULL.
**Answer:**
```sql
SELECT * FROM employee WHERE comm IS NULL;
```

## 107. LIST ALL THE EMPLOYEES WHO DON’T HAVE A REPORTING MANAGER.
**Answer:**
```sql
SELECT * FROM employee WHERE mgr IS NULL;
```

## 108. LIST ALL THE SALESMEN IN DEPT 30.
**Answer:**
```sql
SELECT * FROM employee WHERE job='SALESMAN' AND deptno=30;
```

## 109. LIST ALL THE SALESMEN IN DEPT NUMBER 30 AND HAVING SALARY GREATER THAN 1500.
**Answer:**
```sql
SELECT * FROM employee WHERE job='SALESMAN' AND deptno=30 AND sal > 1500;
```

## 110. LIST ALL THE EMPLOYEES WHOSE NAME STARTS WITH ‘S’ OR ‘A’.
**Answer:**
```sql
SELECT * FROM employee WHERE ename LIKE 'S%' OR ename LIKE 'A%';
```



---

# SQL Practice — WHERE / Logical / Filters (Questions 111–130)

This file contains **complete SQL answers** for questions 111–130.

## 111. LIST ALL THE EMPLOYEES EXCEPT THOSE WHO ARE WORKING IN DEPT 10 & 20.
**Answer:**
```sql
SELECT * FROM employee WHERE deptno NOT IN (10,20);
```

## 112. LIST THE EMPLOYEES WHOSE NAME DOES NOT START WITH ‘S’.
**Answer:**
```sql
SELECT * FROM employee WHERE ename NOT LIKE 'S%';
```

## 113. LIST ALL THE EMPLOYEES WHO ARE HAVING REPORTING MANAGERS IN DEPT 10.
**Answer:**
```sql
SELECT * FROM employee WHERE mgr IN (SELECT empno FROM employee WHERE deptno=10);
```

## 114. LIST ALL THE EMPLOYEES WHOSE COMMISSION IS NULL AND WORKING AS CLERK.
**Answer:**
```sql
SELECT * FROM employee WHERE comm IS NULL AND job='CLERK';
```

## 115. LIST ALL THE EMPLOYEES WHO DON’T HAVE A REPORTING MANAGER IN DEPTNO 10 OR 30.
**Answer:**
```sql
SELECT * FROM employee WHERE mgr IS NULL AND deptno IN (10,30);
```

## 116. LIST ALL THE SALESMEN IN DEPT 30 WITH SAL MORE THAN 2450.
**Answer:**
```sql
SELECT * FROM employee WHERE job='SALESMAN' AND deptno=30 AND sal > 2450;
```

## 117. LIST ALL THE ANALYST IN DEPT NUMBER 20 AND HAVING SALARY GREATER THAN 2500.
**Answer:**
```sql
SELECT * FROM employee WHERE job='ANALYST' AND deptno=20 AND sal > 2500;
```

## 118. LIST ALL THE EMPLOYEES WHOSE NAME STARTS WITH ‘M’ OR ‘J’.
**Answer:**
```sql
SELECT * FROM employee WHERE ename LIKE 'M%' OR ename LIKE 'J%';
```

## 119. LIST ALL THE EMPLOYEES WITH ANNUAL SALARY EXCEPT THOSE WHO ARE WORKING IN DEPT 30.
**Answer:**
```sql
SELECT ename, sal*12 AS annual_salary FROM employee WHERE deptno <> 30;
```

## 120. LIST THE EMPLOYEES WHOSE NAME DOES NOT END WITH ‘ES’ OR ‘R’.
**Answer:**
```sql
SELECT * FROM employee WHERE ename NOT LIKE '%ES' AND ename NOT LIKE '%R';
```

## 121. LIST ALL THE EMPLOYEES WHO ARE HAVING REPORTING MANAGERS IN DEPT 10 ALONG WITH 10% HIKE IN SALARY.
**Answer:**
```sql
SELECT e.*, sal*1.10 AS hiked_sal FROM employee e WHERE mgr IN (SELECT empno FROM employee WHERE deptno=10);
```

## 122. DISPLAY ALL THE SALESMAN HAVING 'E' AS LAST BUT ONE CHARACTER IN ENAME AND SALARY HAVING EXACTLY 4 DIGITS.
**Answer:**
```sql
SELECT * FROM employee WHERE job='SALESMAN' AND ename LIKE '%E_' AND sal BETWEEN 1000 AND 9999;
```

## 123. DISPLAY ALL THE EMPLOYEE WHO ARE JOINED AFTER YEAR 81.
**Answer:**
```sql
SELECT * FROM employee WHERE hiredate > '1981-12-31';
```

## 124. DISPLAY ALL THE EMPLOYEE WHO ARE JOINED IN FEB.
**Answer:**
```sql
SELECT * FROM employee WHERE MONTH(hiredate)=2;
```

## 125. LIST EMPLOYEES NOT WORKING AS MANAGERS OR CLERKS IN DEPT 10 AND 20 WITH SAL 1000 TO 3000.
**Answer:**
```sql
SELECT * FROM employee WHERE deptno IN (10,20) AND job NOT IN ('MANAGER','CLERK') AND sal BETWEEN 1000 AND 3000;
```

## 126. FUNCTIONS — WAQTD MAXIMUM SALARY GIVEN TO A MANAGER.
**Answer:**
```sql
SELECT MAX(sal) AS max_manager_sal FROM employee WHERE job='MANAGER';
```

## 127. WAQTD TOTAL SALARY GIVEN TO DEPT 10.
**Answer:**
```sql
SELECT SUM(sal) AS total_salary FROM employee WHERE deptno=10;
```

## 128. WAQTD NUMBER OF EMPLOYEES EARNING MORE THAN 1500 IN DEPT 20.
**Answer:**
```sql
SELECT COUNT(*) FROM employee WHERE deptno=20 AND sal > 1500;
```

## 129. WAQTD NUMBER OF EMPLOYEES HAVING 'E' IN THEIR NAMES.
**Answer:**
```sql
SELECT COUNT(*) FROM employee WHERE ename LIKE '%E%';
```

## 130. WAQTD MINIMUM SALARY GIVEN TO CLERKS IN DEPT 10 OR 20.
**Answer:**
```sql
SELECT MIN(sal) FROM employee WHERE job='CLERK' AND deptno IN (10,20);
```



---

# SQL Practice — Functions & Filters (Questions 131–150)

This file contains **complete SQL answers** for questions 131–150.

## 131. WAQTD MINIMUM SALARY GIVEN TO THE EMPLOYEES WORKING AS CLERK IN DEPT 10 OR 20
**Answer:**
```sql
SELECT MIN(sal) FROM employee WHERE job='CLERK' AND deptno IN (10,20);
```

## 132. WAQTD NUMBER OF EMPLOYEES HIRED AFTER 1982 AND BEFORE 1985 INTO DEPT 10 OR 30
**Answer:**
```sql
SELECT COUNT(*) FROM employee WHERE hiredate BETWEEN '1983-01-01' AND '1984-12-31' AND deptno IN (10,30);
```

## 133. WAQTD NUMBER OF EMPLOYEES GETTING COMMISSION
**Answer:**
```sql
SELECT COUNT(*) FROM employee WHERE comm IS NOT NULL;
```

## 134. WAQTD MAX SALARY IF EMP HAS CHARACTER 'S' IN NAME AND WORKS AS MANAGER IN DEPT 10 WITH SAL MORE THAN 1800
**Answer:**
```sql
SELECT MAX(sal) FROM employee WHERE ename LIKE '%S%' AND job='MANAGER' AND deptno=10 AND sal > 1800;
```

## 135. WAQTD NUMBER OF EMPLOYEES WORKING IN DEPT 10 OR 30 AND GETTING COMMISSION WITHOUT SALARY
**Answer:**
```sql
SELECT COUNT(*) FROM employee WHERE deptno IN (10,30) AND comm IS NOT NULL AND sal IS NULL;
```

## 136. WAQTD MAXIMUM SALARY FOR MANAGER IN DEPT 20 WHOSE COMM > SAL
**Answer:**
```sql
SELECT MAX(sal) FROM employee WHERE job='MANAGER' AND deptno=20 AND comm > sal;
```

## 137. WAQTD NUMBER OF EMPLOYEES GETTING SAL LESS THAN 2000 IN DEPTNO 10
**Answer:**
```sql
SELECT COUNT(*) FROM employee WHERE deptno=10 AND sal < 2000;
```

## 138. WAQTD TOTAL SALARY NEEDED TO PAY EMPLOYEES WORKING AS CLERK
**Answer:**
```sql
SELECT SUM(sal) FROM employee WHERE job='CLERK';
```

## 139. WAQTD AVERAGE SALARY NEEDED TO PAY ALL EMPLOYEES
**Answer:**
```sql
SELECT AVG(sal) FROM employee;
```

## 140. WAQTD NUMBER OF EMPLOYEES HAVING 'A' AS THEIR FIRST CHARACTER
**Answer:**
```sql
SELECT COUNT(*) FROM employee WHERE ename LIKE 'A%';
```

## 141. WAQTD NUMBER OF EMPLOYEES WORKING AS CLERK OR MANAGER
**Answer:**
```sql
SELECT COUNT(*) FROM employee WHERE job IN ('CLERK','MANAGER');
```

## 142. WAQTD TOTAL SALARY NEEDED TO PAY EMPLOYEES HIRED IN FEB
**Answer:**
```sql
SELECT SUM(sal) FROM employee WHERE MONTH(hiredate)=2;
```

## 143. WAQTD NUMBER OF EMPLOYEES REPORTING TO 7839 (MGR)
**Answer:**
```sql
SELECT COUNT(*) FROM employee WHERE mgr = 7839;
```

## 144. WAQTD NUMBER OF EMPLOYEES GETTING COMMISSION IN DEPTNO 30
**Answer:**
```sql
SELECT COUNT(*) FROM employee WHERE deptno=30 AND comm IS NOT NULL;
```

## 145. WAQTD AVG SAL , TOTAL SAL , COUNT AND MAX SAL FOR PRESIDENT JOB
**Answer:**
```sql
SELECT AVG(sal), SUM(sal), COUNT(*), MAX(sal) FROM employee WHERE job='PRESIDENT';
```

## 146. WAQTD NUMBER OF EMPLOYEES HAVING 'A' IN THEIR NAMES
**Answer:**
```sql
SELECT COUNT(*) FROM employee WHERE ename LIKE '%A%';
```

## 147. WAQTD NUMBER OF EMPS AND TOTAL SALARY NEEDED TO PAY EMPS WHO HAVE 2 CONSECUTIVE L's IN NAME
**Answer:**
```sql
SELECT COUNT(*), SUM(sal) FROM employee WHERE ename LIKE '%LL%';
```

## 148. WAQTD NUMBER OF DEPARTMENTS PRESENT IN EMPLOYEE TABLE
**Answer:**
```sql
SELECT COUNT(DISTINCT deptno) FROM employee;
```

## 149. WAQTD NUMBER OF EMPLOYEES HAVING CHARACTER 'Z' IN THEIR NAMES
**Answer:**
```sql
SELECT COUNT(*) FROM employee WHERE ename LIKE '%Z%';
```

## 150. WAQTD NUMBER OF EMPLOYEES HAVING '$' IN THEIR NAMES
**Answer:**
```sql
SELECT COUNT(*) FROM employee WHERE ename LIKE '%$%';
```



---

# SQL Practice — Functions, GROUP BY, HAVING (Questions 151–170)

This file contains **complete SQL answers** for questions 151–170.

## 151. WAQTD NUMBER OF DISTINCT SALARIES PRESENT IN EMPLOYEE TABLE
**Answer:**
```sql
SELECT COUNT(DISTINCT sal) FROM employee;
```

## 152. WATQD AVG SALARY GIVEN TO THE CLERK
**Answer:**
```sql
SELECT AVG(sal) FROM employee WHERE job='CLERK';
```

## 153. WAQTD MINIMUM SALARY GIVEN TO EMPLOYEES WHO WORK IN DEPT 10 AS MANAGER OR CLERK
**Answer:**
```sql
SELECT MIN(sal) FROM employee WHERE deptno=10 AND job IN ('MANAGER','CLERK');
```

## 154. WAQTD NUMBER OF EMPLOYEES WORKING IN EACH DEPT EXCEPT THE EMPLOYEE WORKING AS ANALYST
**Answer:**
```sql
SELECT deptno, COUNT(*) FROM employee WHERE job <> 'ANALYST' GROUP BY deptno;
```

## 155. WAQTD MAXIMUM SALARY GIVEN TO EACH JOB
**Answer:**
```sql
SELECT job, MAX(sal) FROM employee GROUP BY job;
```

## 156. WAQTD NUMBER OF EMPLOYEES WORKING IN EACH JOB IF EMPLOYEES HAVE CHARACTER 'A' IN THEIR NAMES
**Answer:**
```sql
SELECT job, COUNT(*) FROM employee WHERE ename LIKE '%A%' GROUP BY job;
```

## 157. WAQTD NUMBER OF EMPLOYEES GETTING COMMISSION IN EACH DEPT
**Answer:**
```sql
SELECT deptno, COUNT(*) FROM employee WHERE comm IS NOT NULL GROUP BY deptno;
```

## 158. WAQTD NUMBER OF EMPLOYEES WORKING IN EACH DEPARTMENT EXCEPT PRESIDENT
**Answer:**
```sql
SELECT deptno, COUNT(*) FROM employee WHERE job <> 'PRESIDENT' GROUP BY deptno;
```

## 159. WAQTD TOTAL SALARY NEEDED TO PAY ALL EMPLOYEES IN EACH JOB
**Answer:**
```sql
SELECT job, SUM(sal) FROM employee GROUP BY job;
```

## 160. WAQTD NUMBER OF EMPLOYEES WORKING AS MANAGER IN EACH DEPARTMENT
**Answer:**
```sql
SELECT deptno, COUNT(*) FROM employee WHERE job='MANAGER' GROUP BY deptno;
```

## 161. WAQTD AVG SALARY FOR EACH DEPT EXCLUDING DEPTNO 20
**Answer:**
```sql
SELECT deptno, AVG(sal) FROM employee WHERE deptno <> 20 GROUP BY deptno;
```

## 162. WAQTD NUMBER OF EMPLOYEES HAVING CHARACTER 'A' IN THEIR NAMES IN EACH JOB
**Answer:**
```sql
SELECT job, COUNT(*) FROM employee WHERE ename LIKE '%A%' GROUP BY job;
```

## 163. WAQTD NUMBER OF EMPLOYEES AND AVG SALARY FOR EMPLOYEES WITH SAL > 2000 IN EACH DEPT
**Answer:**
```sql
SELECT deptno, COUNT(*), AVG(sal) FROM employee WHERE sal > 2000 GROUP BY deptno;
```

## 164. WAQTD TOTAL SALARY AND NUMBER OF SALESMAN IN EACH DEPT
**Answer:**
```sql
SELECT deptno, SUM(sal), COUNT(*) FROM employee WHERE job='SALESMAN' GROUP BY deptno;
```

## 165. WAQTD NUMBER OF EMPLOYEES WITH THEIR MAXIMUM SALARIES IN EACH JOB
**Answer:**
```sql
SELECT job, MAX(sal) FROM employee GROUP BY job;
```

## 166. WAQTD MAXIMUM SALARIES GIVEN TO AN EMPLOYEE WORKING IN EACH DEPT
**Answer:**
```sql
SELECT deptno, MAX(sal) FROM employee GROUP BY deptno;
```

## 167. WAQTD NUMBER OF TIMES EACH SALARY IS PRESENT IN EMPLOYEE TABLE
**Answer:**
```sql
SELECT sal, COUNT(*) FROM employee GROUP BY sal;
```

## 168. WAQTD THE DESIGNATIONS IN WHICH THERE ARE AT LEAST 2 EMPLOYEES PRESENT
**Answer:**
```sql
SELECT job FROM employee GROUP BY job HAVING COUNT(*) >= 2;
```

## 169. WAQTD THE SALARY THAT IS REPEATED
**Answer:**
```sql
SELECT sal FROM employee GROUP BY sal HAVING COUNT(*) > 1;
```

## 170. WAQTD NUMBER OF EMPLOYEES WORKING IN EACH DEPT HAVING AT LEAST 2 EMP'S CHARACTER 'A' OR 'S' IN THEIR NAMES
**Answer:**
```sql
SELECT deptno, COUNT(*) FROM employee WHERE ename LIKE '%A%' OR ename LIKE '%S%' GROUP BY deptno HAVING COUNT(*) >= 2;
```



---

# SQL Practice — GROUP BY, HAVING, JOINS (Questions 171–190)

This file contains **complete SQL answers** for questions 171–190.

## 171. WAQTD NUMBER OF EMP WHO ARE GETTING COMMISSION IN EACH JOB HAVING AT LEAST 2 EMP
**Answer:**
```sql
SELECT job, COUNT(*) FROM employee WHERE comm IS NOT NULL GROUP BY job HAVING COUNT(*) >= 2;
```

## 172. WAQTD DEPT'S WHOSE AVG SAL > 2000 HAVING AT LEAST 2 EMPS
**Answer:**
```sql
SELECT deptno FROM employee GROUP BY deptno HAVING AVG(sal) > 2000 AND COUNT(*) >= 2;
```

## 173. WAQTD TOTAL NUMBER OF EMPLOYEES HIRED IN EACH YEAR
**Answer:**
```sql
SELECT YEAR(hiredate) AS hire_year, COUNT(*) FROM employee GROUP BY YEAR(hiredate);
```

## 174. WAQTD NUMBER OF MANAGERS IN EACH DEPT HAVING AT LEAST 1 ANALYST
**Answer:**
```sql
SELECT deptno, COUNT(*) FROM employee WHERE job='MANAGER' GROUP BY deptno HAVING deptno IN (SELECT DISTINCT deptno FROM employee WHERE job='ANALYST');
```

## 175. WAQTD TOTAL SALARY PAID IN EACH YEAR
**Answer:**
```sql
SELECT YEAR(hiredate) AS year_joined, SUM(sal) FROM employee GROUP BY YEAR(hiredate);
```

## 176. WAQTD DEPTNO WHERE MAX SAL > AVG SALARY OF ENTIRE COMPANY
**Answer:**
```sql
SELECT deptno FROM employee GROUP BY deptno HAVING MAX(sal) > (SELECT AVG(sal) FROM employee);
```

## 177. WAQTD DEPARTMENTS HAVING MORE THAN 1 MANAGER
**Answer:**
```sql
SELECT deptno FROM employee WHERE job='MANAGER' GROUP BY deptno HAVING COUNT(*) > 1;
```

## 178. WAQTD NUMBER OF SALESMAN GETTING COMMISSION HAVING COMM < SAL
**Answer:**
```sql
SELECT COUNT(*) FROM employee WHERE job='SALESMAN' AND comm IS NOT NULL AND comm < sal;
```

## 179. WAQTD NUMBER OF EMPLOYEES WORKING ON EACH JOB EXCEPT CLERK
**Answer:**
```sql
SELECT job, COUNT(*) FROM employee WHERE job <> 'CLERK' GROUP BY job;
```

## 180. WAQTD DEPTS HAVING AT LEAST 1 EMP WHOSE NAME STARTS WITH 'S'
**Answer:**
```sql
SELECT deptno FROM employee WHERE ename LIKE 'S%' GROUP BY deptno HAVING COUNT(*) >= 1;
```

## 181. JOIN — WAQTD ENAME, DNAME, JOB FROM EMP AND DEPT
**Answer:**
```sql
SELECT e.ename, d.dname, e.job FROM employee e JOIN dept d ON e.deptno = d.deptno;
```

## 182. WAQTD ENAME, JOB, SAL, DNAME WHO IS WORKING IN CHICAGO
**Answer:**
```sql
SELECT e.ename, e.job, e.sal, d.dname FROM employee e JOIN dept d ON e.deptno=d.deptno WHERE d.loc='CHICAGO';
```

## 183. WAQTD EMPLOYEES WORKING IN DALLAS WITH THEIR DEPT DETAILS
**Answer:**
```sql
SELECT e.*, d.* FROM employee e JOIN dept d ON e.deptno=d.deptno WHERE d.loc='DALLAS';
```

## 184. WAQTD ALL EMPLOYEES WITH DEPARTMENT NAMES USING LEFT JOIN
**Answer:**
```sql
SELECT e.ename, d.dname FROM employee e LEFT JOIN dept d ON e.deptno = d.deptno;
```

## 185. WAQTD DEPT DETAILS WITH EMP COUNT (LEFT JOIN)
**Answer:**
```sql
SELECT d.deptno, d.dname, COUNT(e.empno) AS emp_count FROM dept d LEFT JOIN employee e ON d.deptno=e.deptno GROUP BY d.deptno, d.dname;
```

## 186. WAQTD ENAME, JOB, DNAME FOR EMPLOYEES WHO DO NOT HAVE MANAGER
**Answer:**
```sql
SELECT e.ename, e.job, d.dname FROM employee e JOIN dept d ON e.deptno=d.deptno WHERE e.mgr IS NULL;
```

## 187. WAQTD EMPLOYEES WHOSE SAL > MAX SAL OF DEPT 20
**Answer:**
```sql
SELECT * FROM employee WHERE sal > (SELECT MAX(sal) FROM employee WHERE deptno=20);
```

## 188. WAQTD EMPLOYEES WORKING IN DEPT WITH MAX AVG SAL
**Answer:**
```sql
SELECT * FROM employee WHERE deptno = (SELECT deptno FROM employee GROUP BY deptno ORDER BY AVG(sal) DESC LIMIT 1);
```

## 189. WAQTD EMP WHO EARN MORE THAN AVG SAL OF THEIR DEPT
**Answer:**
```sql
SELECT e.* FROM employee e WHERE sal > (SELECT AVG(sal) FROM employee WHERE deptno = e.deptno);
```

## 190. WAQTD EMPLOYEES WHOSE SAL IS GREATER THAN SAL OF KING
**Answer:**
```sql
SELECT * FROM employee WHERE sal > (SELECT sal FROM employee WHERE ename='KING');
```



---

# SQL Practice — Advanced Joins & Subqueries (Questions 191–215)

This file contains **complete SQL answers** for questions 191–215.

## 191. WAQTD EMP WHOSE SAL IS GREATER THAN AVG SAL OF ALL MANAGERS
**Answer:**
```sql
SELECT * FROM employee WHERE sal > (SELECT AVG(sal) FROM employee WHERE job='MANAGER');
```

## 192. WAQTD EMP WHOSE HIREDATE IS LATER THAN HIREDATE OF SMITH
**Answer:**
```sql
SELECT * FROM employee WHERE hiredate > (SELECT hiredate FROM employee WHERE ename='SMITH');
```

## 193. WAQTD EMP WHO WORK IN SAME DEPT AS FORD
**Answer:**
```sql
SELECT * FROM employee WHERE deptno = (SELECT deptno FROM employee WHERE ename='FORD');
```

## 194. WAQTD EMP WHO GET MAXIMUM SALARY
**Answer:**
```sql
SELECT * FROM employee WHERE sal = (SELECT MAX(sal) FROM employee);
```

## 195. WAQTD EMP WHO GET MINIMUM SALARY
**Answer:**
```sql
SELECT * FROM employee WHERE sal = (SELECT MIN(sal) FROM employee);
```

## 196. WAQTD EMP WHOSE SAL > AVG SAL OF THEIR JOB
**Answer:**
```sql
SELECT e.* FROM employee e WHERE sal > (SELECT AVG(sal) FROM employee WHERE job = e.job);
```

## 197. WAQTD EMP WHOSE SAL < SAL OF ALL EMPLOYEES IN DEPT 30
**Answer:**
```sql
SELECT * FROM employee WHERE sal < ALL (SELECT sal FROM employee WHERE deptno=30);
```

## 198. WAQTD EMP WHOSE SAL > SAL OF ANY EMP IN DEPT 10
**Answer:**
```sql
SELECT * FROM employee WHERE sal > ANY (SELECT sal FROM employee WHERE deptno=10);
```

## 199. WAQTD EMP WHOSE SAL IS EQUAL TO SECOND HIGHEST SAL
**Answer:**
```sql
SELECT * FROM employee WHERE sal = (SELECT DISTINCT sal FROM employee ORDER BY sal DESC LIMIT 1 OFFSET 1);
```

## 200. WAQTD EMP WHOSE SAL IS EQUAL TO THIRD HIGHEST SAL
**Answer:**
```sql
SELECT * FROM employee WHERE sal = (SELECT DISTINCT sal FROM employee ORDER BY sal DESC LIMIT 1 OFFSET 2);
```

## 201. WAQTD EMP WHO BELONG TO DEPT HAVING MORE THAN 3 EMPLOYEES
**Answer:**
```sql
SELECT * FROM employee WHERE deptno IN (SELECT deptno FROM employee GROUP BY deptno HAVING COUNT(*) > 3);
```

## 202. WAQTD DEPTS WHOSE TOTAL SAL > TOTAL SAL OF DEPT 20
**Answer:**
```sql
SELECT deptno FROM employee GROUP BY deptno HAVING SUM(sal) > (SELECT SUM(sal) FROM employee WHERE deptno=20);
```

## 203. WAQTD EMP WHOSE SAL INCREASED BY 10% WOULD BE > MAX SAL OF DEPT 10
**Answer:**
```sql
SELECT * FROM employee WHERE sal*1.10 > (SELECT MAX(sal) FROM employee WHERE deptno=10);
```

## 204. WAQTD EMP WHOSE COMM > AVG COMM OF ALL EMP
**Answer:**
```sql
SELECT * FROM employee WHERE comm > (SELECT AVG(comm) FROM employee WHERE comm IS NOT NULL);
```

## 205. WAQTD EMP WHO DO NOT HAVE DEPT IN DEPT TABLE
**Answer:**
```sql
SELECT * FROM employee WHERE deptno NOT IN (SELECT deptno FROM dept);
```

## 206. WAQTD EMP WHO HAVE SAME JOB AS ADAMS
**Answer:**
```sql
SELECT * FROM employee WHERE job = (SELECT job FROM employee WHERE ename='ADAMS');
```

## 207. WAQTD EMP WHO ARE WORKING IN SAME LOCATION AS DEPT 10
**Answer:**
```sql
SELECT e.* FROM employee e WHERE e.deptno IN (SELECT deptno FROM dept WHERE loc = (SELECT loc FROM dept WHERE deptno=10));
```

## 208. WAQTD EMP WHO JOINED IN SAME YEAR AS SCOTT
**Answer:**
```sql
SELECT * FROM employee WHERE YEAR(hiredate) = (SELECT YEAR(hiredate) FROM employee WHERE ename='SCOTT');
```

## 209. WAQTD EMP WHOSE SAL IS GREATER THAN SUM OF SAL OF ALL CLERKS
**Answer:**
```sql
SELECT * FROM employee WHERE sal > (SELECT SUM(sal) FROM employee WHERE job='CLERK');
```

## 210. WAQTD DEPT THAT HAS HIGHEST TOTAL SAL
**Answer:**
```sql
SELECT deptno FROM employee GROUP BY deptno ORDER BY SUM(sal) DESC LIMIT 1;
```

## 211. WAQTD EMP WHO WORK IN DEPT THAT HAS MINIMUM AVG SAL
**Answer:**
```sql
SELECT * FROM employee WHERE deptno = (SELECT deptno FROM employee GROUP BY deptno ORDER BY AVG(sal) ASC LIMIT 1);
```

## 212. WAQTD EMP WHO JOINED BEFORE ALL EMP IN DEPT 20
**Answer:**
```sql
SELECT * FROM employee WHERE hiredate < ALL (SELECT hiredate FROM employee WHERE deptno=20);
```

## 213. WAQTD EMP WHO JOINED AFTER ALL EMP IN DEPT 30
**Answer:**
```sql
SELECT * FROM employee WHERE hiredate > ALL (SELECT hiredate FROM employee WHERE deptno=30);
```

## 214. WAQTD EMP WHOSE SAL IS GREATER THAN AVG SAL OF EMP HIRED IN 1981
**Answer:**
```sql
SELECT * FROM employee WHERE sal > (SELECT AVG(sal) FROM employee WHERE YEAR(hiredate)=1981);
```

## 215. WAQTD EMP WHOSE SAL IS LOWER THAN SAL OF KING BUT HIGHER THAN SAL OF SMITH
**Answer:**
```sql
SELECT * FROM employee WHERE sal < (SELECT sal FROM employee WHERE ename='KING') AND sal > (SELECT sal FROM employee WHERE ename='SMITH');
```



---

# SQL Practice — Advanced Subqueries, Joins, Set Ops (Questions 216–240)

This file contains **complete SQL answers** for questions 216–240.

## 216. WAQTD EMP WHO GET SAL MORE THAN AVG SAL OF EMP HIRED AFTER 1985
**Answer:**
```sql
SELECT * FROM employee WHERE sal > (SELECT AVG(sal) FROM employee WHERE hiredate > '1985-12-31');
```

## 217. WAQTD EMP WHO JOINED BEFORE SMITH AND EARN LESS THAN JONES
**Answer:**
```sql
SELECT * FROM employee WHERE hiredate < (SELECT hiredate FROM employee WHERE ename='SMITH') AND sal < (SELECT sal FROM employee WHERE ename='JONES');
```

## 218. WAQTD EMP WHO GET MAX COMMISSION
**Answer:**
```sql
SELECT * FROM employee WHERE comm = (SELECT MAX(comm) FROM employee WHERE comm IS NOT NULL);
```

## 219. WAQTD EMP WHO GET MIN COMMISSION
**Answer:**
```sql
SELECT * FROM employee WHERE comm = (SELECT MIN(comm) FROM employee WHERE comm IS NOT NULL);
```

## 220. WAQTD EMP WHO GET COMMISSION GREATER THAN AVG COMMISSION
**Answer:**
```sql
SELECT * FROM employee WHERE comm > (SELECT AVG(comm) FROM employee WHERE comm IS NOT NULL);
```

## 221. WAQTD EMP WHO WORK IN SAME LOCATION AS EMPNO 7839
**Answer:**
```sql
SELECT * FROM employee WHERE deptno IN (SELECT deptno FROM dept WHERE loc = (SELECT loc FROM dept WHERE deptno = (SELECT deptno FROM employee WHERE empno=7839)));
```

## 222. WAQTD EMP WORKING IN DEPTS WHERE TOTAL SAL > 10000
**Answer:**
```sql
SELECT * FROM employee WHERE deptno IN (SELECT deptno FROM employee GROUP BY deptno HAVING SUM(sal) > 10000);
```

## 223. WAQTD EMP WHO GET SAL GREATER THAN HIGHEST SAL OF SALESMAN
**Answer:**
```sql
SELECT * FROM employee WHERE sal > (SELECT MAX(sal) FROM employee WHERE job='SALESMAN');
```

## 224. WAQTD EMP WHO GET SAL LESS THAN LOWEST SAL OF MANAGER
**Answer:**
```sql
SELECT * FROM employee WHERE sal < (SELECT MIN(sal) FROM employee WHERE job='MANAGER');
```

## 225. WAQTD EMP WHOSE SAL IS IN TOP 5 SALARIES
**Answer:**
```sql
SELECT * FROM employee WHERE sal IN (SELECT DISTINCT sal FROM employee ORDER BY sal DESC LIMIT 5);
```

## 226. WAQTD EMP WHOSE SAL IS NOT IN TOP 5 SALARIES
**Answer:**
```sql
SELECT * FROM employee WHERE sal NOT IN (SELECT DISTINCT sal FROM employee ORDER BY sal DESC LIMIT 5);
```

## 227. WAQTD DEPTNO WHICH HAS LEAST NUMBER OF EMPLOYEES
**Answer:**
```sql
SELECT deptno FROM employee GROUP BY deptno ORDER BY COUNT(*) ASC LIMIT 1;
```

## 228. WAQTD DEPT HAVING MAX COMMISSION PAID
**Answer:**
```sql
SELECT deptno FROM employee GROUP BY deptno ORDER BY SUM(comm) DESC LIMIT 1;
```

## 229. WAQTD EMP WORKING IN DEPTS WHERE NO MANAGER IS PRESENT
**Answer:**
```sql
SELECT * FROM employee WHERE deptno IN (SELECT deptno FROM dept WHERE deptno NOT IN (SELECT DISTINCT deptno FROM employee WHERE job='MANAGER'));
```

## 230. WAQTD EMP WHO GET SAL > SAL OF ANY PRESIDENT
**Answer:**
```sql
SELECT * FROM employee WHERE sal > ANY (SELECT sal FROM employee WHERE job='PRESIDENT');
```

## 231. WAQTD EMP WHO GET SAL < SAL OF ALL ANALYSTS
**Answer:**
```sql
SELECT * FROM employee WHERE sal < ALL (SELECT sal FROM employee WHERE job='ANALYST');
```

## 232. WAQTD EMP WHO JOINED ON SAME DATE AS BLAKE
**Answer:**
```sql
SELECT * FROM employee WHERE hiredate = (SELECT hiredate FROM employee WHERE ename='BLAKE');
```

## 233. WAQTD EMP WORKING IN DEPT WHERE MIN SAL > 1500
**Answer:**
```sql
SELECT * FROM employee WHERE deptno IN (SELECT deptno FROM employee GROUP BY deptno HAVING MIN(sal) > 1500);
```

## 234. WAQTD EMP WORKING IN DEPT HAVING AT LEAST ONE EMP GETTING COMMISSION
**Answer:**
```sql
SELECT * FROM employee WHERE deptno IN (SELECT DISTINCT deptno FROM employee WHERE comm IS NOT NULL);
```

## 235. WAQTD EMP WITH SAL HIGHER THAN SUM OF SAL OF EMP IN DEPT 40
**Answer:**
```sql
SELECT * FROM employee WHERE sal > (SELECT SUM(sal) FROM employee WHERE deptno=40);
```

## 236. WAQTD EMP WHO WORK IN DEPT HAVING MAX EMP COUNT
**Answer:**
```sql
SELECT * FROM employee WHERE deptno = (SELECT deptno FROM employee GROUP BY deptno ORDER BY COUNT(*) DESC LIMIT 1);
```

## 237. WAQTD EMP WHO WORK IN DEPT HAVING MIN EMP COUNT
**Answer:**
```sql
SELECT * FROM employee WHERE deptno = (SELECT deptno FROM employee GROUP BY deptno ORDER BY COUNT(*) ASC LIMIT 1);
```

## 238. WAQTD EMP WHO GET SAL > AVG SAL OF EACH DEPT
**Answer:**
```sql
SELECT e.* FROM employee e WHERE sal > (SELECT AVG(sal) FROM employee WHERE deptno=e.deptno);
```

## 239. WAQTD EMP WHO HAVE SAME SAL AS ANY CLERK
**Answer:**
```sql
SELECT * FROM employee WHERE sal IN (SELECT sal FROM employee WHERE job='CLERK');
```

## 240. WAQTD EMP WHO HAVE SAME SAL AS ALL CLERKS
**Answer:**
```sql
SELECT * FROM employee WHERE sal = ALL (SELECT sal FROM employee WHERE job='CLERK');
```



---

# SQL Practice — Subqueries, Set Ops, Conditional Logic (Questions 241–260)

This file contains **complete SQL answers** for questions 241–260.

## 241. WAQTD EMP WHO GET SAL LESS THAN AVG SAL OF EMP WHO JOINED IN 1987
**Answer:**
```sql
SELECT * FROM employee WHERE sal < (SELECT AVG(sal) FROM employee WHERE YEAR(hiredate)=1987);
```

## 242. WAQTD EMP WHO GET SAL GREATER THAN MAX SAL OF DEPT 40
**Answer:**
```sql
SELECT * FROM employee WHERE sal > (SELECT MAX(sal) FROM employee WHERE deptno=40);
```

## 243. WAQTD EMP WHOSE SAL IS EQUAL TO LOWEST 3 DISTINCT SALARIES
**Answer:**
```sql
SELECT * FROM employee WHERE sal IN (SELECT DISTINCT sal FROM employee ORDER BY sal ASC LIMIT 3);
```

## 244. WAQTD EMP WHO GET SAL GREATER THAN SAL OF EMP HIRED LAST
**Answer:**
```sql
SELECT * FROM employee WHERE sal > (SELECT sal FROM employee ORDER BY hiredate DESC LIMIT 1);
```

## 245. WAQTD EMP WHO GET SAL LESS THAN SAL OF EMP HIRED FIRST
**Answer:**
```sql
SELECT * FROM employee WHERE sal < (SELECT sal FROM employee ORDER BY hiredate ASC LIMIT 1);
```

## 246. WAQTD EMP WHO GET COMM > COMM OF BLAKE
**Answer:**
```sql
SELECT * FROM employee WHERE comm > (SELECT comm FROM employee WHERE ename='BLAKE');
```

## 247. WAQTD EMP WHO HAVE SAME JOB AS ANY EMP IN DEPT 30
**Answer:**
```sql
SELECT * FROM employee WHERE job IN (SELECT job FROM employee WHERE deptno=30);
```

## 248. WAQTD EMP WHO GET SAL IN RANGE OF SAL OF EMP IN DEPT 10
**Answer:**
```sql
SELECT * FROM employee WHERE sal BETWEEN (SELECT MIN(sal) FROM employee WHERE deptno=10) AND (SELECT MAX(sal) FROM employee WHERE deptno=10);
```

## 249. WAQTD EMP WHOSE COMM IS GREATER THAN ANY MANAGER'S COMM
**Answer:**
```sql
SELECT * FROM employee WHERE comm > ANY (SELECT comm FROM employee WHERE job='MANAGER' AND comm IS NOT NULL);
```

## 250. WAQTD EMP WHO JOINED EARLIER THAN ALL EMP WHO WORK IN DALLAS
**Answer:**
```sql
SELECT * FROM employee WHERE hiredate < ALL (SELECT hiredate FROM employee e JOIN dept d ON e.deptno=d.deptno WHERE d.loc='DALLAS');
```

## 251. WAQTD EMP WHO GET SAL > SUM OF SAL OF ALL ANALYSTS
**Answer:**
```sql
SELECT * FROM employee WHERE sal > (SELECT SUM(sal) FROM employee WHERE job='ANALYST');
```

## 252. WAQTD EMP WHO GET SAL IN TOP 3 OF DEPT 20
**Answer:**
```sql
SELECT * FROM employee WHERE sal IN (SELECT DISTINCT sal FROM employee WHERE deptno=20 ORDER BY sal DESC LIMIT 3);
```

## 253. WAQTD EMP WHO GET SAL IN BOTTOM 3 OF DEPT 30
**Answer:**
```sql
SELECT * FROM employee WHERE sal IN (SELECT DISTINCT sal FROM employee WHERE deptno=30 ORDER BY sal ASC LIMIT 3);
```

## 254. WAQTD EMP WITH SAME COMMISSION AS SCOTT
**Answer:**
```sql
SELECT * FROM employee WHERE comm = (SELECT comm FROM employee WHERE ename='SCOTT');
```

## 255. WAQTD EMP WHO WORK IN A DEPT WHERE TOTAL COMMISSION > 2000
**Answer:**
```sql
SELECT * FROM employee WHERE deptno IN (SELECT deptno FROM employee GROUP BY deptno HAVING SUM(comm) > 2000);
```

## 256. WAQTD EMP WHO GET SAL > AVG SAL OF EMP WHOSE NAME START WITH 'S'
**Answer:**
```sql
SELECT * FROM employee WHERE sal > (SELECT AVG(sal) FROM employee WHERE ename LIKE 'S%');
```

## 257. WAQTD EMP WHO GET SAL < MIN SAL OF EMP WHO JOINED IN 1983
**Answer:**
```sql
SELECT * FROM employee WHERE sal < (SELECT MIN(sal) FROM employee WHERE YEAR(hiredate)=1983);
```

## 258. WAQTD EMP WHO WORK IN SAME DEPT AND SAME JOB AS MARTIN
**Answer:**
```sql
SELECT * FROM employee WHERE deptno=(SELECT deptno FROM employee WHERE ename='MARTIN') AND job=(SELECT job FROM employee WHERE ename='MARTIN');
```

## 259. WAQTD EMP WHO WORK IN DEPTS HAVING AVG SAL < 2000
**Answer:**
```sql
SELECT * FROM employee WHERE deptno IN (SELECT deptno FROM employee GROUP BY deptno HAVING AVG(sal) < 2000);
```

## 260. WAQTD EMP WHO HAVE SAME HIRE YEAR AS KING
**Answer:**
```sql
SELECT * FROM employee WHERE YEAR(hiredate) = (SELECT YEAR(hiredate) FROM employee WHERE ename='KING');
```



---

# SQL Practice — Final Set (Questions 261–275)

This file contains **complete SQL answers** for questions 261–275.

## 261. WAQTD EMP WHO GET SAL MORE THAN AVG SAL OF EMP HIRED IN 1980
**Answer:**
```sql
SELECT * FROM employee WHERE sal > (SELECT AVG(sal) FROM employee WHERE YEAR(hiredate)=1980);
```

## 262. WAQTD EMP WHO GET SAL LESS THAN AVG SAL OF EMP WHO WORK AS ANALYST
**Answer:**
```sql
SELECT * FROM employee WHERE sal < (SELECT AVG(sal) FROM employee WHERE job='ANALYST');
```

## 263. WAQTD EMP WHO JOINED AFTER ALL EMP WHO GET COMMISSION
**Answer:**
```sql
SELECT * FROM employee WHERE hiredate > ALL (SELECT hiredate FROM employee WHERE comm IS NOT NULL);
```

## 264. WAQTD EMP WHO JOINED BEFORE ANY EMP WHO WORK AS MANAGER
**Answer:**
```sql
SELECT * FROM employee WHERE hiredate < ANY (SELECT hiredate FROM employee WHERE job='MANAGER');
```

## 265. WAQTD EMP WHO GET SAL EQUAL TO MAX SAL OF ANALYST
**Answer:**
```sql
SELECT * FROM employee WHERE sal = (SELECT MAX(sal) FROM employee WHERE job='ANALYST');
```

## 266. WAQTD EMP WHO GET SAL EQUAL TO MIN SAL OF SALESMAN
**Answer:**
```sql
SELECT * FROM employee WHERE sal = (SELECT MIN(sal) FROM employee WHERE job='SALESMAN');
```

## 267. WAQTD EMP WHOSE COMM IS EQUAL TO AVG COMM OF DEPT 30
**Answer:**
```sql
SELECT * FROM employee WHERE comm = (SELECT AVG(comm) FROM employee WHERE deptno=30 AND comm IS NOT NULL);
```

## 268. WAQTD EMP WHO WORK IN DEPT WHERE MAX SAL > 3000
**Answer:**
```sql
SELECT * FROM employee WHERE deptno IN (SELECT deptno FROM employee GROUP BY deptno HAVING MAX(sal) > 3000);
```

## 269. WAQTD EMP WHO WORK IN DEPT WHERE MIN SAL < 1000
**Answer:**
```sql
SELECT * FROM employee WHERE deptno IN (SELECT deptno FROM employee GROUP BY deptno HAVING MIN(sal) < 1000);
```

## 270. WAQTD EMP WHO ARE WORKING IN DEPTS HAVING MORE THAN 2 MANAGERS
**Answer:**
```sql
SELECT * FROM employee WHERE deptno IN (SELECT deptno FROM employee WHERE job='MANAGER' GROUP BY deptno HAVING COUNT(*) > 2);
```

## 271. WAQTD EMP WHO WORK IN DEPT HAVING MAX COMMISSION PAID
**Answer:**
```sql
SELECT * FROM employee WHERE deptno = (SELECT deptno FROM employee GROUP BY deptno ORDER BY SUM(comm) DESC LIMIT 1);
```

## 272. WAQTD EMP WHO GET SAL HIGHER THAN AVG SAL OF DEPT 10 AND DEPT 20
**Answer:**
```sql
SELECT * FROM employee WHERE sal > (SELECT AVG(sal) FROM employee WHERE deptno IN (10,20));
```

## 273. WAQTD EMP WHO WORK WITH SAME JOB AND SAME SAL AS TURNER
**Answer:**
```sql
SELECT * FROM employee WHERE job=(SELECT job FROM employee WHERE ename='TURNER') AND sal=(SELECT sal FROM employee WHERE ename='TURNER');
```

## 274. WAQTD EMP WHO WORK IN DEPT HAVING LOWEST TOTAL SAL
**Answer:**
```sql
SELECT * FROM employee WHERE deptno = (SELECT deptno FROM employee GROUP BY deptno ORDER BY SUM(sal) ASC LIMIT 1);
```

## 275. WAQTD EMP WHO GET SAL > ALL EMPS WHOSE NAME STARTS WITH 'A'
**Answer:**
```sql
SELECT * FROM employee WHERE sal > ALL (SELECT sal FROM employee WHERE ename LIKE 'A%');
```



---
---

# 🟨 Category 2 — 100 MySQL Practice Questions
**Convert knowledge into real problem-solving skill.**  

---


## 1. Show all databases
```sql
SHOW DATABASES;
```

## 2. Create a database
```sql
CREATE DATABASE mydb;
```

## 3. Delete a database
```sql
DROP DATABASE mydb;
```

## 4. Select a database
```sql
USE mydb;
```

## 5. Show all tables
```sql
SHOW TABLES;
```

## 6. Create a table
```sql
CREATE TABLE employee(empno INT, ename VARCHAR(50));
```

## 7. Add a primary key
```sql
ALTER TABLE employee ADD PRIMARY KEY(empno);
```

## 8. Add a column
```sql
ALTER TABLE employee ADD sal INT;
```

## 9. Drop a column
```sql
ALTER TABLE employee DROP COLUMN sal;
```

## 10. Rename table
```sql
ALTER TABLE employee RENAME TO emp;
```

## 11. Insert one row
```sql
INSERT INTO emp VALUES (1,'SMITH');
```

## 12. Insert multiple rows
```sql
INSERT INTO emp VALUES (2,'ALLEN'), (3,'WARD');
```

## 13. Select all rows
```sql
SELECT * FROM emp;
```

## 14. Select specific columns
```sql
SELECT empno, ename FROM emp;
```

## 15. Filter rows
```sql
SELECT * FROM emp WHERE empno = 1;
```

## 16. Use AND
```sql
SELECT * FROM emp WHERE empno > 1 AND ename='WARD';
```

## 17. Use OR
```sql
SELECT * FROM emp WHERE empno=1 OR ename='WARD';
```

## 18. NOT operator
```sql
SELECT * FROM emp WHERE empno NOT IN (1,2);
```

## 19. BETWEEN
```sql
SELECT * FROM emp WHERE empno BETWEEN 1 AND 3;
```

## 20. IN operator
```sql
SELECT * FROM emp WHERE empno IN (1,3);
```

## 21. LIKE starts with S
```sql
SELECT * FROM emp WHERE ename LIKE 'S%';
```

## 22. LIKE ends with H
```sql
SELECT * FROM emp WHERE ename LIKE '%H';
```

## 23. LIKE contains A
```sql
SELECT * FROM emp WHERE ename LIKE '%A%';
```

## 24. Second character match
```sql
SELECT * FROM emp WHERE ename LIKE '_A%';
```

## 25. IS NULL
```sql
SELECT * FROM emp WHERE sal IS NULL;
```

## 26. IS NOT NULL
```sql
SELECT * FROM emp WHERE sal IS NOT NULL;
```

## 27. Sorting ascending
```sql
SELECT * FROM emp ORDER BY sal ASC;
```

## 28. Sorting descending
```sql
SELECT * FROM emp ORDER BY sal DESC;
```

## 29. LIMIT
```sql
SELECT * FROM emp LIMIT 5;
```

## 30. Count rows
```sql
SELECT COUNT(*) FROM emp;
```

## 31. Max salary
```sql
SELECT MAX(sal) FROM emp;
```

## 32. Min salary
```sql
SELECT MIN(sal) FROM emp;
```

## 33. Average salary
```sql
SELECT AVG(sal) FROM emp;
```

## 34. Sum salary
```sql
SELECT SUM(sal) FROM emp;
```

## 35. Group by dept
```sql
SELECT deptno, COUNT(*) FROM emp GROUP BY deptno;
```

## 36. Having
```sql
SELECT deptno, AVG(sal) FROM emp GROUP BY deptno HAVING AVG(sal)>2000;
```

## 37. Inner join
```sql
SELECT e.ename, d.dname FROM emp e JOIN dept d ON e.deptno=d.deptno;
```

## 38. Left join
```sql
SELECT e.*, d.dname FROM emp e LEFT JOIN dept d ON e.deptno=d.deptno;
```

## 39. Right join
```sql
SELECT e.*, d.dname FROM emp e RIGHT JOIN dept d ON e.deptno=d.deptno;
```

## 40. Cross join
```sql
SELECT * FROM emp CROSS JOIN dept;
```

## 41. Subquery > avg salary
```sql
SELECT * FROM emp WHERE sal > (SELECT AVG(sal) FROM emp);
```

## 42. Subquery IN
```sql
SELECT * FROM emp WHERE deptno IN (SELECT deptno FROM dept);
```

## 43. EXISTS
```sql
SELECT * FROM emp e WHERE EXISTS (SELECT 1 FROM dept d WHERE d.deptno=e.deptno);
```

## 44. Update salary
```sql
UPDATE emp SET sal=2000 WHERE empno=1;
```

## 45. Delete row
```sql
DELETE FROM emp WHERE empno=3;
```

## 46. Truncate table
```sql
TRUNCATE TABLE emp;
```

## 47. Drop table
```sql
DROP TABLE emp;
```

## 48. Create index
```sql
CREATE INDEX idx_ename ON emp(ename);
```

## 49. Drop index
```sql
DROP INDEX idx_ename ON emp;
```

## 50. Unique constraint
```sql
ALTER TABLE emp ADD UNIQUE(ename);
```

## 51. NOT NULL
```sql
ALTER TABLE emp MODIFY ename VARCHAR(50) NOT NULL;
```

## 52. DEFAULT value
```sql
ALTER TABLE emp MODIFY sal INT DEFAULT 1000;
```

## 53. CHECK constraint
```sql
ALTER TABLE emp ADD CONSTRAINT chk_sal CHECK (sal > 0);
```

## 54. Create view
```sql
CREATE VIEW emp_high AS SELECT * FROM emp WHERE sal > 2000;
```

## 55. Drop view
```sql
DROP VIEW emp_high;
```

## 56. Stored function
```sql
CREATE FUNCTION bonus(x INT) RETURNS INT RETURN x + 500;
```

## 57. Call function
```sql
SELECT bonus(sal) FROM emp;
```

## 58. Stored procedure
```sql
CREATE PROCEDURE showEmp() SELECT * FROM emp;
```

## 59. Call procedure
```sql
CALL showEmp();
```

## 60. Add foreign key
```sql
ALTER TABLE emp ADD CONSTRAINT fk_dept FOREIGN KEY(deptno) REFERENCES dept(deptno);
```

## 61. Drop foreign key
```sql
ALTER TABLE emp DROP FOREIGN KEY fk_dept;
```

## 62. Describe table
```sql
DESCRIBE emp;
```

## 63. Alias
```sql
SELECT ename AS employee_name FROM emp;
```

## 64. DISTINCT jobs
```sql
SELECT DISTINCT job FROM emp;
```

## 65. Order by multiple columns
```sql
SELECT * FROM emp ORDER BY deptno, sal DESC;
```

## 66. IN with subquery
```sql
SELECT * FROM emp WHERE sal IN (SELECT sal FROM emp WHERE sal>2000);
```

## 67. NOT IN
```sql
SELECT * FROM emp WHERE deptno NOT IN (10,20);
```

## 68. ANY operator
```sql
SELECT * FROM emp WHERE sal > ANY(SELECT sal FROM emp WHERE deptno=10);
```

## 69. ALL operator
```sql
SELECT * FROM emp WHERE sal > ALL(SELECT sal FROM emp WHERE deptno=10);
```

## 70. Second highest salary
```sql
SELECT sal FROM emp ORDER BY sal DESC LIMIT 1 OFFSET 1;
```

## 71. Third highest salary
```sql
SELECT sal FROM emp ORDER BY sal DESC LIMIT 1 OFFSET 2;
```

## 72. Duplicate salaries
```sql
SELECT sal FROM emp GROUP BY sal HAVING COUNT(*)>1;
```

## 73. Update multiple rows
```sql
UPDATE emp SET sal=sal+200 WHERE deptno=10;
```

## 74. Delete all rows
```sql
DELETE FROM emp;
```

## 75. Replace row
```sql
REPLACE INTO emp VALUES (1,'SMITH',2000,10);
```

## 76. Copy table
```sql
CREATE TABLE emp_copy AS SELECT * FROM emp;
```

## 77. Add auto-increment
```sql
ALTER TABLE emp MODIFY empno INT AUTO_INCREMENT;
```

## 78. Current date
```sql
SELECT CURDATE();
```

## 79. Current time
```sql
SELECT CURTIME();
```

## 80. Current timestamp
```sql
SELECT NOW();
```

## 81. Extract year
```sql
SELECT YEAR(hiredate) FROM emp;
```

## 82. Extract month
```sql
SELECT MONTH(hiredate) FROM emp;
```

## 83. String length
```sql
SELECT LENGTH(ename) FROM emp;
```

## 84. Uppercase
```sql
SELECT UPPER(ename) FROM emp;
```

## 85. Lowercase
```sql
SELECT LOWER(ename) FROM emp;
```

## 86. Substring
```sql
SELECT SUBSTRING(ename,1,3) FROM emp;
```

## 87. Replace character
```sql
SELECT REPLACE(ename,'A','X') FROM emp;
```

## 88. Round number
```sql
SELECT ROUND(sal/3,2) FROM emp;
```

## 89. IFNULL
```sql
SELECT IFNULL(comm,0) FROM emp;
```

## 90. CASE WHEN
```sql
SELECT ename,
CASE WHEN sal > 2000 THEN 'HIGH' ELSE 'LOW' END AS sal_level
FROM emp;
```

## 91. Hired in 1981
```sql
SELECT * FROM emp WHERE YEAR(hiredate)=1981;
```

## 92. No manager
```sql
SELECT * FROM emp WHERE mgr IS NULL;
```

## 93. Commission not null
```sql
SELECT * FROM emp WHERE comm IS NOT NULL;
```

## 94. Salary > dept avg
```sql
SELECT * FROM emp
WHERE sal > (SELECT AVG(sal) FROM emp WHERE deptno=10);
```

## 95. Delete dept 20
```sql
DELETE FROM emp WHERE deptno=20;
```

## 96. Max salary per dept
```sql
SELECT deptno, MAX(sal) FROM emp GROUP BY deptno;
```

## 97. Employees > dept avg
```sql
SELECT e.* FROM emp e
WHERE sal > (SELECT AVG(sal) FROM emp WHERE deptno=e.deptno);
```

## 98. Copy structure
```sql
CREATE TABLE emp2 LIKE emp;
```

## 99. Copy data
```sql
INSERT INTO emp2 SELECT * FROM emp;
```

## 100. MySQL version
```sql
SELECT VERSION();
```



---
---

# 🟦 Category 3 — 50 Quick MySQL Revision Questions
**Final quick revision before interview — fast, sharp, effective.**  
*(Insert 50 Q&A content here.)*

---

## 1. Show tables
```sql
SHOW TABLES;
```

## 2. Describe table
```sql
DESCRIBE emp;
```

## 3. Create table
```sql
CREATE TABLE dept(deptno INT PRIMARY KEY, dname VARCHAR(30));
```

## 4. Insert data
```sql
INSERT INTO dept VALUES (10,'SALES');
```

## 5. Select all
```sql
SELECT * FROM dept;
```

## 6. Filter salary
```sql
SELECT * FROM emp WHERE sal > 2000;
```

## 7. LIKE pattern
```sql
SELECT * FROM emp WHERE ename LIKE 'A%';
```

## 8. Sort data
```sql
SELECT * FROM emp ORDER BY sal DESC;
```

## 9. Count rows
```sql
SELECT COUNT(*) FROM emp;
```

## 10. Max salary
```sql
SELECT MAX(sal) FROM emp;
```

## 11. Min salary
```sql
SELECT MIN(sal) FROM emp;
```

## 12. Average salary
```sql
SELECT AVG(sal) FROM emp;
```

## 13. Total salary per dept
```sql
SELECT deptno, SUM(sal) FROM emp GROUP BY deptno;
```

## 14. HAVING filter
```sql
SELECT deptno, AVG(sal) FROM emp GROUP BY deptno HAVING AVG(sal)>2000;
```

## 15. Inner join
```sql
SELECT e.ename, d.dname FROM emp e JOIN dept d ON e.deptno=d.deptno;
```

## 16. Left join
```sql
SELECT e.*, d.dname FROM emp e LEFT JOIN dept d ON e.deptno=d.deptno;
```

## 17. Subquery (avg salary)
```sql
SELECT * FROM emp WHERE sal > (SELECT AVG(sal) FROM emp);
```

## 18. Update salary
```sql
UPDATE emp SET sal=3000 WHERE empno=7369;
```

## 19. Delete employee
```sql
DELETE FROM emp WHERE empno=7369;
```

## 20. Add column
```sql
ALTER TABLE emp ADD comm INT;
```

## 21. Drop column
```sql
ALTER TABLE emp DROP COLUMN comm;
```

## 22. Create index
```sql
CREATE INDEX idx_sal ON emp(sal);
```

## 23. Distinct job roles
```sql
SELECT DISTINCT job FROM emp;
```

## 24. Top 3 salaries
```sql
SELECT * FROM emp ORDER BY sal DESC LIMIT 3;
```

## 25. Second highest salary
```sql
SELECT sal FROM emp ORDER BY sal DESC LIMIT 1 OFFSET 1;
```

## 26. Hired in 1980
```sql
SELECT * FROM emp WHERE YEAR(hiredate)=1980;
```

## 27. Salary between range
```sql
SELECT * FROM emp WHERE sal BETWEEN 1000 AND 3000;
```

## 28. Name contains S
```sql
SELECT * FROM emp WHERE ename LIKE '%S%';
```

## 29. Manager is NULL
```sql
SELECT * FROM emp WHERE mgr IS NULL;
```

## 30. Commission not null
```sql
SELECT * FROM emp WHERE comm IS NOT NULL;
```

## 31. Department with most employees
```sql
SELECT deptno FROM emp GROUP BY deptno ORDER BY COUNT(*) DESC LIMIT 1;
```

## 32. Salary > dept average
```sql
SELECT e.* FROM emp e WHERE sal > (SELECT AVG(sal) FROM emp WHERE deptno=e.deptno);
```

## 33. Count per job
```sql
SELECT job, COUNT(*) FROM emp GROUP BY job;
```

## 34. Names starting with J
```sql
SELECT * FROM emp WHERE ename LIKE 'J%';
```

## 35. Copy table structure
```sql
CREATE TABLE emp_copy LIKE emp;
```

## 36. Copy table data
```sql
INSERT INTO emp_copy SELECT * FROM emp;
```

## 37. Drop table
```sql
DROP TABLE emp_copy;
```

## 38. Show database name
```sql
SELECT DATABASE();
```

## 39. Show MySQL version
```sql
SELECT VERSION();
```

## 40. Add NOT NULL constraint
```sql
ALTER TABLE emp MODIFY ename VARCHAR(30) NOT NULL;
```

## 41. Add UNIQUE constraint
```sql
ALTER TABLE emp ADD UNIQUE(ename);
```

## 42. Length of string
```sql
SELECT LENGTH(ename) FROM emp;
```

## 43. Uppercase names
```sql
SELECT UPPER(ename) FROM emp;
```

## 44. Lowercase names
```sql
SELECT LOWER(ename) FROM emp;
```

## 45. Substring
```sql
SELECT SUBSTRING(ename,1,3) FROM emp;
```

## 46. Replace characters
```sql
SELECT REPLACE(ename,'A','X') FROM emp;
```

## 47. Current timestamp
```sql
SELECT NOW();
```

## 48. Extract month
```sql
SELECT MONTH(hiredate) FROM emp;
```

## 49. CASE expression
```sql
SELECT ename, CASE WHEN sal > 2000 THEN 'HIGH' ELSE 'LOW' END AS level FROM emp;
```

## 50. Find duplicate salaries
```sql
SELECT sal FROM emp GROUP BY sal HAVING COUNT(*) > 1;
```




-----
## 📌 About This Repository
This repo gives you everything needed to:
- Master SQL concepts from basics to advanced
- Practice real interview questions
- Quickly revise before your interview
- Build confidence to crack SQL rounds

---

## ⭐ How to Use
- Start with **Category 1** → Learn everything  
- Move to **Category 2** → Practice problems  
- Finish with **Category 3** → Fast revision  

---

## 🙌 Contribute
Feel free to submit:
- PRs
- New practice questions
- Tips to improve this resource

---

## 📧 Contact
For improvements or requests, feel free to reach out.


