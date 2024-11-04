CREATE TABLE college ( student_id INT PRIMARY KEY, student_name VARCHAR(50), department VARCHAR(50), age INT, marks INT ); INSERT INTO college (student_id, student_name, department, age, marks) VALUES (1, 'Sankar', 'CIVIL', 35, 50), (2, 'Varun', 'CSBS', 27, 60), (3, 'Arun', 'IT', 22, 70), (4, 'Ajay', 'AIML', 25, 80), (5, 'John', 'AIDS', 29, 90);
select * from college;
![Screenshot (54)](https://github.com/user-attachments/assets/d7c71067-56e3-4529-8a01-c33c0562f80a)
AGGREGATE FUNCTION
COUNT
SELECT COUNT(*) AS student_count FROM college;

![Screenshot (56)](https://github.com/user-attachments/assets/bded80f0-3bf0-4a54-9444-4bfe057777b1)
SUM
SELECT SUM(marks) AS total_marks FROM college;
![Screenshot (58)](https://github.com/user-attachments/assets/c50d82cc-2139-4d2c-9299-a5d278fce69e)
AVG
SELECT AVG(marks) AS average_marks FROM college;

![Screenshot (62)](https://github.com/user-attachments/assets/6ad61961-e20b-4664-ad1d-c3d1c701d94b)
MAX AND MIN
SELECT MAX(marks) AS highest_marks, MIN(marks) AS lowest_marks FROM college;
![Screenshot (64)](https://github.com/user-attachments/assets/53c27622-fdf0-41d9-8c09-3085eafd8010)
STRING FUNCTIONS
UPPER
SELECT UPPER(student_name) AS name_upper FROM college;

![Screenshot (66)](https://github.com/user-attachments/assets/a6f305a0-517b-41d7-8881-3df43fbbba6c)
CONCAT
SELECT student_name || ' - ' || department AS name_department FROM college;

![Screenshot (68)](https://github.com/user-attachments/assets/6bdbee22-e703-4494-ad5a-e2706e30e397)
EXPLANATION
COUNT(): Returns the total number of rows that match a condition.
SUM(): Calculates the total sum of a numeric column.
AVG(): Computes the average value of a numeric column.
MAX(): Finds the highest value in a column.
MIN(): Finds the lowest value in a column.
UPPER(): Converts a string to uppercase.
CONCAT(): Joins two or more strings into a single string (use || for SQLite).



