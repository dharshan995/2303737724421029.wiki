CREATE TABLE home (
    id INT,
    column1 VARCHAR(50),
    column2 VARCHAR(50),
    status VARCHAR(10)
);
INSERT INTO home (id, column1, column2, status) VALUES 
(1, 'Sanjay', 'London', 'active'), 
(2, 'Kavin', 'Pakistan', 'inactive'), 
(3, 'Jeeva', 'Australia', 'active');
![Screenshot (25)](https://github.com/user-attachments/assets/1028d7e7-5ba7-4e6e-abf1-179fa778c438)
CREATE VIEW active_home_view AS SELECT id, column1, column2 FROM home WHERE status = 'active'; SELECT * FROM active_home_view;
![Screenshot (28)](https://github.com/user-attachments/assets/87270032-eb5f-4ffe-b9e5-c7e7ff611763)
EXPLANATION
A view is a saved SQL query that presents data from one or more tables as a virtual table, allowing simplified access to specific data without storing it physically.use DROP to delete the view of the table.