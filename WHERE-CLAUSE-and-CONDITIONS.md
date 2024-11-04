CREATE TABLE employes ( id INT PRIMARY KEY, name VARCHAR(50), jobdesp VARCHAR(100), salary DECIMAL(10, 2) );

INSERT INTO employes (id, name, jobdesp, salary) VALUES (1,'Dharun', 'Mechanical Engineer', 70000.00), (2, 'Mitesh', 'Data Analyst', 65000.00), (3, 'Koushik', 'HR Manager', 60000.00), (4, 'Dhanush', 'Marketing Specialist', 55000.00), (5, 'Jithesh', 'Project Manager', 80000.00); select * from employes;
![Screenshot (77)](https://github.com/user-attachments/assets/17f2ff37-4c81-464c-b7cf-7301291f4884)
WHERE
SELECT * FROM employes WHERE salary > 60000;
![Screenshot (79)](https://github.com/user-attachments/assets/320ff080-3ca9-4b2d-9c8e-0bc8283bb7bc)
AND
SELECT * FROM employes WHERE jobdesp = 'Mechanical Engineer' AND salary > 65000;
![Screenshot (83)](https://github.com/user-attachments/assets/7a0e00be-f39e-4780-9210-2380beca07cc)
OR
SELECT * FROM employees WHERE jobdesp = 'Data Analyst' OR jobdesp = 'HR Manager';
![Screenshot (81)](https://github.com/user-attachments/assets/7091caea-512e-4c20-a797-9867efe9b1f7)
N
SELECT * FROM employees WHERE name IN ('Dharun', 'Mitesh', 'Dhanush');
![Screenshot (85)](https://github.com/user-attachments/assets/3ffc9b4f-0a9c-446c-8394-1c41aa40268c)
NOT IN
SELECT * FROM employees WHERE jobdesp NOT IN ('Project Manager', 'HR Manager');
LIKE
SELECT * FROM employees WHERE name LIKE 'D%';
![Screenshot (89)](https://github.com/user-attachments/assets/d0b330a7-4873-4440-83f3-d6f641a2103b)
UPDATE
UPDATE employes SET salary = 75000.00 WHERE name = 'Dharun';
![Screenshot (91)](https://github.com/user-attachments/assets/1c043e55-af7c-4ab4-8c6c-ceafd4626ca2)
EXPLANATION
WHERE Clause: Retrieves employees with a salary greater than 60,000.

AND Clause: Retrieves employees who are Software Engineers and earn more than 65,000.

OR Clause: Retrieves employees who are either Data Analysts or HR Managers.

IN Clause: Retrieves employees whose names are Dharun, Mitesh, or Dhanush.

NOT IN Clause: Retrieves employees whose job description is not Project Manager or HR Manager.

LIKE Clause: Retrieves employees whose names start with the letter 'D'.

** UPDATE Clause:** Updates the salary of the employee 'Dharun' to 75,000





