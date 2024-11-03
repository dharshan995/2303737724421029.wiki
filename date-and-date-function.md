CREATE TABLE EmployeeAttendance (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100),
    attendance_date DATE DEFAULT CURRENT_DATE,
    status VARCHAR(10)
);
INSERT INTO EmployeeAttendance (employee_id, employee_name, status) VALUES (1, 'Dharshan', 'Present');
SELECT * FROM EmployeeAttendance;

![Screenshot (15)](https://github.com/user-attachments/assets/593f8276-3aa6-45a7-8fd4-3b2c43af5340)
