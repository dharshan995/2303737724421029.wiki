CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Headphone', 1300.00, '2024-10-10'), (2, 'Headphone', 1500.00, '2024-10-12'), (3, 'Laptop', 600.00, '2022-11-15'), (4, 'Laptop', 800.00, '2022-11-15'), (5, 'Power banks', 400.00, '2024-10-13'); SELECT * FROM SalesData;
![Screenshot (70)](https://github.com/user-attachments/assets/7c4aa76b-a4ed-4062-9cb3-8dc7b525ae93)
CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Headphone', 1300.00, '2024-10-10'), (2, 'Headphone', 1500.00, '2024-10-12'), (3, 'Laptop', 600.00, '2022-11-15'), (4, 'Laptop', 800.00, '2022-11-15'), (5, 'Power banks', 400.00, '2024-10-13'); SELECT * FROM SalesData;SELECT product_name, COUNT(*) AS total_sales FROM SalesData GROUP BY product_name;

![Screenshot (72)](https://github.com/user-attachments/assets/49e6d04e-2dcf-4593-8642-e14e1a110a9d)
HAVING
CREATE TABLE SalesData ( sale_id INT PRIMARY KEY, product_name VARCHAR(100), sale_amount DECIMAL(10, 2), sale_date DATE ); INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) VALUES (1, 'Headphone', 1300.00, '2024-10-10'), (2, 'Headphone', 1500.00, '2024-10-12'), (3, 'Laptop', 600.00, '2022-11-15'), (4, 'Laptop', 800.00, '2022-11-15'), (5, 'Power banks', 400.00, '2024-10-13');
![Screenshot (75)](https://github.com/user-attachments/assets/943fac25-e343-408f-8fdc-1d24f7b6fb69)
EXPLANATION
GROUP BY organizes rows into groups based on a column, while HAVING filters those groups based on an aggregate condition.


