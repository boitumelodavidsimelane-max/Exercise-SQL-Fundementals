1. SELECT Statement
Write a SQL query to retrieve all columns from the employees table.

SELECT *

FROM empoyees

2. SELECT DISTINCT Statement
Write a SQL query to find all the unique departments in the employees table.

SELECT DISTINCT department

FROM employees

3.  ORDER BY Statement
Write a SQL query to retrieve all employees' first and last names, ordered by salary in 
descending order.

SELECT first_name,
                last_name

ORDER BY DESC salary;

FROM employees;

4. LIMIT Statement
Write a SQL query to retrieve the top 5 highest-paid employees.

SELECT first_name,
                last_name,
               salary

LIMIT MAX '5'

FROM employees;

5. WHERE Statement
Write a SQL query to find employees who work in the IT department.

SELECT first_name,
                last_name,
                department

WHERE 'IT'

FROM employees

6. AND Statement
Write a SQL query to find employees who work in the Finance department AND have a 
salary greater than 58,000.

SELECT first_name,
                last_name,
                department,
                salary

WHERE 'IT' AND '58,000' 

FROM employees

7. OR Statement
Write a SQL query to find employees who work in the HR department OR the Marketing 
department.

SELECT first_name,
               last_name,
               salary, 
               department 
 WHERE 'HR' OR Marketing

FROM employees

8. NOT Statement
Write a SQL query to find employees who do not work in the IT department.

SELECT first_name,
                last_name,
                Department

WHERE NOT 'IT'

FROM employees

9. IN Statement
Write a SQL query to find employees who are in the HR, IT, or Finance departments.

SELECT first_name,
                last_name,
                department
           
WHERE IN 'HR' OR 'IT' OR 'Finace'

FROM employees;

10. Combining Conditions
Write a SQL query to find employees who are in the IT department, have a salary greater 
than 50,000, and are located in New York.

SELECT  first_name,
                 last_name,
                 salary,
                 department
                
WHERE  > 50,000 AND 'New York'

FROM employees;

11. Combining WHERE, AND, and ORDER BY
Write a SQL query to retrieve the first and last names of employees who work in the 
Finance or Marketing department, earn more than 52,000, and order the results by 
salary in descending order.

SELECT first_name,
                last_name,
                department, 
                salary 

WHERE > 52,000 ORDER BY DESC

FROM employees; 

12. Combining SELECT DISTINCT, WHERE, and IN
Write a SQL query to find all the unique cities where employees work, excluding those 
in the IT and HR departments.

13. Combining WHERE, NOT, AND, and ORDER BY
Write a SQL query to retrieve employees who are NOT in the Finance department, 
have a salary greater than 50,000, and order the results by hire date in ascending 
order.

14. Combining WHERE, OR, IN, and LIMIT
Write a SQL query to find the first 3 employees who work in either Chicago or Los 
Angeles and belong to the IT or Marketing department.
