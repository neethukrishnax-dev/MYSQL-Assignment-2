1)SELECT DISTINCT salary
  FROM employees;

2)SELECT
  age AS Employee_Age,
  salary AS Employee_Salary
  FROM employees;
  
3)SELECT *
  FROM employees
  WHERE salary > 50000
  AND hire_date < '2016-01-01';

4)UPDATE employees
  SET designation = 'Data Scientist'
  WHERE designation IS NULL;\

5)SELECT *
 FROM employees
 WHERE designation = 'Data Scientist';
 
6)SELECT *
  FROM employees
  ORDER BY department_id ASC, salary DESC;

7)SELECT * 
  FROM employees
  LIMIT 5;

8)SELECT COUNT(*) AS Total_Employees
  FROM employees;

9)SELECT SUM(salary) AS Total_Salary
  FROM employees;

10)SELECT AVG(salary) AS Average_Salary
   FROM employees;

11)SELECT MAX(salary) AS Highest_Salary
   FROM employees;

12)SELECT MIN(salary) AS Lowest_Salary
   FROM employees;

13)SELECT department_id,
  COUNT(*) AS Total_Employees
  FROM employees
  GROUP BY department_id;

14) SELECT
    employees.employee_name,
    employees.designation,
    departments.department_name
    FROM employees
    INNER JOIN departments
    ON employees.department_id = departments.department_id;
  
 15)SELECT
    employees.employee_name,
    employees.designation,
    departments.department_name
    FROM employees
    LEFT JOIN departments
    ON employees.department_id = departments.department_id;
    
16)SELECT
   employees.employee_name,
  employees.designation,
  departments.department_name
  FROM employees
  RIGHT JOIN departments
  ON employees.department_id = departments.department_id;
