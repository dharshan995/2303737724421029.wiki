Constraints in SQL are rules applied to table columns to ensure data accuracy, consistency, and integrity.

CREATE TABLE em ( emp_id INT PRIMARY KEY , ename VARCHAR(30) NOT NULL, job_desc VARCHAR(20) DEFAULT 'unassigned', salary INT, pan VARCHAR(10) UNIQUE );

INSERT INTO em (emp_id,ename, job_desc, salary, pan) VALUES (1,'Deepak', 'Manager', 130000, 'QWERT9876R'), (2,'Amir', 'Developer', 140000, 'FGHIJ5678K'), (3,'Krishna', 'unassigned', 150000, 'KLMNO9876P'); 

SELECT * FROM em;
![image](https://github.com/user-attachments/assets/eceb3060-1283-478c-80dc-a5f3ba3f6f47)
![image](https://github.com/user-attachments/assets/10329e6f-5576-4bb8-a4fa-b192a2929a5b)

ERRORS
CREATE TABLE em ( emp_id INT PRIMARY KEY , ename VARCHAR(30) NOT NULL, job_desc VARCHAR(20) DEFAULT 'unassigned', salary INT, pan VARCHAR(10) UNIQUE );

INSERT INTO em (emp_id,ename, job_desc, salary, pan) VALUES (1,'Deepak', 'Manager', 130000, 'QWERT9876R'), (2,'Amir', 'Developer', 140000, 'FGHIJ5678K'), (3,'Krishna', 'unassigned', 150000, 'KLMNO9876P'); 
![image](https://github.com/user-attachments/assets/8330fb5e-edb5-43aa-b3c4-b5d896b472be)
EXPLANATION
PRIMARY KEY: Uniquely identifies each record in a table and cannot contain null values.
NOT NULL: Ensures that a column cannot have a null value, requiring data entry for that column.
DEFAULT: Specifies a default value for a column when no value is provided during record insertion.
UNIQUE: Ensures all values in a column are distinct, preventing duplicate entries.

