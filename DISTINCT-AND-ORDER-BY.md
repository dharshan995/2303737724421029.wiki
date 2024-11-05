CREATE TABLE departments ( dept_id INT PRIMARY KEY, dept_name VARCHAR(50) );

INSERT INTO departments (dept_id, dept_name) VALUES (1, 'Production'), (2, 'Marketing'), (3, 'HR'), (4, 'Designing department'), (5, 'Marketing'), (6, 'Production'); select * from departments;
![image](https://github.com/user-attachments/assets/373a7e89-edf4-4a02-9c5e-b6929fd5ade8)
![image](https://github.com/user-attachments/assets/146de8f1-f009-44bf-8ae7-d83b5dc184d8)
DISTINCT
SELECT DISTINCT dept_name FROM department;
![image](https://github.com/user-attachments/assets/ae5aea06-10f7-49c2-bbaa-9233b4334378)
![image](https://github.com/user-attachments/assets/49a2c9e6-d0ff-4936-a994-30b1d3579b17)
ORDER BY
SELECT * FROM departments ORDER BY dept_name ASC;
![image](https://github.com/user-attachments/assets/005bab8b-71f2-43fe-a057-adef2e3f77c6)
![image](https://github.com/user-attachments/assets/c8f1d4be-2675-42a3-a5f4-5240be727a60)
EXPLANATION
DISTINCT removes duplicate rows from the result set, while ORDER BY arranges the rows in ascending or descending order based on specified columns.
