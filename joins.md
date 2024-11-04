CREATE TABLE Departments (
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(50)
);
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(50),
    DeptID INT,
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
);
INSERT INTO Departments (DeptID, DeptName) VALUES 
(1, 'HR'), 
(2, 'Engineering'), 
(3, 'Marketing');

INSERT INTO Employees (EmpID, Name, DeptID) VALUES 
(1, 'Virat', 1), 
(2, 'Rohit', 2), 
(3, 'Deepak', NULL), 
(4, 'Praveen', 1);

SELECT * FROM Employees;

SELECT * FROM Departments;

![Screenshot (17)](https://github.com/user-attachments/assets/bf3bf9cc-d10b-47c8-9ba2-e3449290b03b)
SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees INNER JOIN Departments ON Employees.DeptID = Departments.DeptID;
![Screenshot (19)](https://github.com/user-attachments/assets/652da6ae-89c5-4882-99d0-9ccc6a9df129)
LEFT JOIN

SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees LEFT JOIN Departments ON Employees.DeptID = Departments.DeptID;
![Screenshot (21)](https://github.com/user-attachments/assets/9ad26b42-ede0-4cd5-9812-0b67151f4c0d)
RIGHT JOIN

SELECT Employees.Name AS Employee, Departments.DeptName AS Department FROM Employees RIGHT JOIN Departments ON Employees.DeptID = Departments.DeptID;
![Screenshot (23)](https://github.com/user-attachments/assets/6b2c95ac-7105-4b8a-9436-7f92222a5ce7)
