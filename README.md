# 📊 Employee Gender & Salary Analysis using MYSQL

## 🔍 Project Overview

This project analyzes employee data to uncover **gender-based trends** in workforce distribution, management representation, and salary patterns across departments over time. Using MYSQL queries and a stored procedure, the analysis answers real-world HR and business intelligence questions.

The project is built on an employee database containing information about employees, departments, salaries, and managerial roles.

---

## 🎯 Objectives

1. Analyze the **year-wise breakdown of male and female employees** starting from 1990.
2. Compare the **number of male and female managers** across departments for each year.
3. Evaluate the **average salary comparison between genders** across departments until 2002.
4. Create a **stored procedure** to dynamically analyze average salaries by gender and department within a user-defined salary range.

---

## 🗂️ Dataset Description

The project uses the following tables:

* `t_employees` – Employee details (gender, hire date)
* `t_dept_emp` – Employee–department mapping
* `t_departments` – Department information
* `t_dept_manager` – Managerial assignments
* `t_salaries` – Salary history of employees

---

## 📌 Analysis & SQL Queries

### 1️⃣ Gender Distribution of Employees (Year-wise from 1990)

This query provides a yearly count of male and female employees starting from 1990.

```sql
SELECT
    YEAR(d.from_date) AS calendar_year,
    e.gender,    
    COUNT(e.emp_no) AS num_of_employees
FROM t_employees e
JOIN t_dept_emp d ON d.emp_no = e.emp_no
GROUP BY calendar_year, e.gender
HAVING calendar_year >= 1990;
```

📈 **Insight:** Helps identify workforce diversity trends over time.

---

### 2️⃣ Gender Comparison of Managers by Department (Year-wise)

This query compares male and female managers across departments for each calendar year starting from 1990.

```sql
SELECT
    d.dept_name,
    ee.gender,
    dm.emp_no,
    dm.from_date,
    dm.to_date,
    e.calendar_year,
    CASE
        WHEN YEAR(dm.to_date) >= e.calendar_year
         AND YEAR(dm.from_date) <= e.calendar_year THEN 1
        ELSE 0
    END AS active
FROM (
    SELECT YEAR(hire_date) AS calendar_year
    FROM t_employees
    GROUP BY calendar_year
) e
CROSS JOIN t_dept_manager dm
JOIN t_departments d ON dm.dept_no = d.dept_no
JOIN t_employees ee ON dm.emp_no = ee.emp_no
ORDER BY dm.emp_no, calendar_year;
```

📊 **Insight:** Highlights gender representation in leadership roles across years and departments.

---

### 3️⃣ Average Salary Comparison by Gender & Department (Until 2002)

This query compares the average salaries of male and female employees per department, filtered up to the year 2002.

```sql
SELECT
    e.gender,
    d.dept_name,
    ROUND(AVG(s.salary), 2) AS salary,
    YEAR(s.from_date) AS calendar_year
FROM t_salaries s
JOIN t_employees e ON s.emp_no = e.emp_no
JOIN t_dept_emp de ON de.emp_no = e.emp_no
JOIN t_departments d ON d.dept_no = de.dept_no
GROUP BY d.dept_no, e.gender, calendar_year
HAVING calendar_year <= 2002
ORDER BY d.dept_no;
```

💰 **Insight:** Helps identify salary gaps and compensation trends by gender.

---

## ⚙️ Stored Procedure: Salary Range Filter

To make the analysis dynamic, a stored procedure is created that allows users to input a **minimum and maximum salary range** and retrieve the **average salary by gender and department**.

### 📌 Stored Procedure Creation

```sql
DROP PROCEDURE IF EXISTS filter_salary;

DELIMITER $$
CREATE PROCEDURE filter_salary (
    IN p_min_salary FLOAT,
    IN p_max_salary FLOAT
)
BEGIN
    SELECT
        e.gender,
        d.dept_name,
        AVG(s.salary) AS avg_salary
    FROM t_salaries s
    JOIN t_employees e ON s.emp_no = e.emp_no
    JOIN t_dept_emp de ON de.emp_no = e.emp_no
    JOIN t_departments d ON d.dept_no = de.dept_no
    WHERE s.salary BETWEEN p_min_salary AND p_max_salary
    GROUP BY d.dept_no, e.gender;
END$$
DELIMITER ;
```

### ▶️ Procedure Call Example

```sql
CALL filter_salary(50000, 90000);
```

🧩 **Use Case:** Enables HR teams and analysts to study compensation patterns interactively.

---

## 📈 Key Learnings

* Practical use of **JOINs, GROUP BY, HAVING, CASE, and CROSS JOIN**
* Time-based analysis using **YEAR()**
* Writing and executing **stored procedures**
* Applying SQL to real-world HR analytics scenarios

