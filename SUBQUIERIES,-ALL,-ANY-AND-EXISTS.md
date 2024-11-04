CREATE TABLE home ( id INT, name VARCHAR(50), city VARCHAR(50) );

CREATE TABLE orders ( order_id INT, home_id INT, amount DECIMAL(10, 3) ); INSERT INTO home (id, name, city) VALUES (1, 'Sam', 'London'), (2, 'Bhavan', 'Chennai'), (3, 'Nithin', 'UAE'); 

INSERT INTO orders (order_id, home_id, amount) VALUES (1, 1, 500), (2, 1, 1500), (3, 2, 200), (4, 3, 800);
ALL
SELECT name FROM home WHERE id = ALL (SELECT home_id FROM orders WHERE amount > 100);
![Screenshot (93)](https://github.com/user-attachments/assets/8e607ede-d78a-4efc-9381-4f6e54bafb05)
ANY
SELECT name FROM home WHERE id = ANY (SELECT home_id FROM orders WHERE amount > 1000);

EXISTS
SELECT name FROM home WHERE EXISTS (SELECT 1 FROM orders WHERE home.id = orders.home_id);
![Screenshot (97)](https://github.com/user-attachments/assets/8fbe39ed-b94c-42cd-b04c-fab6959d0356)
EXPLANATION
ALL: Requires a match with all values returned by the subquery. ANY: Requires a match with at least one value returned by the subquery. EXISTS: Checks for the existence of any records in the subquery that satisfy the condition

