CREATE TABLE project ( project_id INT PRIMARY KEY , project_name VARCHAR(50) NOT NULL, start_date DATE, end_date DATE );

CREATE TABLE EMP ( emp_id INT PRIMARY KEY , emp_name VARCHAR(30) NOT NULL, job_title VARCHAR(20) DEFAULT 'unassigned', project_id INT, FOREIGN KEY (project_id) REFERENCES project(project_id) );

INSERT INTO project (project_id,project_name, start_date, end_date) VALUES (1,'App devop', '2024-01-01', '2024-06-30'), (2,'Financial management', '2023-04-17', '2023-09-18'); 

INSERT INTO ab (emp_id,emp_name, job_title, project_id) VALUES (1,'Anirudh', 'Developer', 1), (2,'TVijay', 'Manager', 2); 

SELECT * FROM project;

SELECT * FROM EMP;
![Screenshot (50)](https://github.com/user-attachments/assets/734c1e40-1def-4a9c-b361-f8d1f3367aad)
![Screenshot (51)](https://github.com/user-attachments/assets/60baf987-eb3c-4916-b5b7-75f5ab1d9df8)
