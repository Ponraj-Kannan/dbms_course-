---
transition: slide-up
---

<script setup>
const contents = [
  { text: "<b>Create the table 1 :</b> CREATE TABLE Employees (emp_id INT PRIMARY KEY,name VARCHAR(50) NOT NULL,age INT,gender VARCHAR(10),department VARCHAR(30),salary DECIMAL(10,2),city VARCHAR(30),experience INT,active BOOLEAN); " },
  { text: "<b>Insert this values in employees table:</b> INSERT INTO Employees (emp_id, name, age, gender, department, salary, city, experience, active) VALUES (101, 'Arun', 25, 'Male', 'IT', 45000, 'Chennai', 3, TRUE), (102, 'Priya', 28, 'Female', 'HR', 55000, 'Bangalore', 5, TRUE), (103, 'Rahul', 32, 'Male', 'IT', 75000, 'Mumbai', 8, TRUE), (104, 'Sneha', 26, 'Female', 'Finance', 50000, 'Delhi', 4, FALSE), (105, 'Karthik', 30, 'Male', 'IT', 68000, 'Chennai', 7, TRUE), (106, 'Meena', 24, 'Female', 'Marketing', 42000, 'Coimbatore', 2, TRUE),(107, 'Vijay', 35, 'Male', 'Finance', 80000, 'Chennai', 10, TRUE), (108, 'Anitha', 27, 'Female', 'IT', 62000, 'Bangalore', 6, TRUE); " },
   { text: "<b>Create the table 2 :</b> CREATE TABLE Skills (skill_id INT PRIMARY KEY, emp_id INT, skill_name VARCHAR(50), FOREIGN KEY (emp_id) REFERENCES Employees(emp_id)); " },
  { text: "<b>Insert this values in Skills table:</b> INSERT INTO Skills (skill_id, emp_id, skill_name) VALUES (1,101,'Java'),(2,101,'MySQL'),(3,102,'Recruitment'),(4,102,'Training'),(5,103,'Python'),(6,103,'AWS'),(7,103,'MySQL'),(8,104,'Excel'),(9,104,'Taxation'),(10,105,'NodeJS'),(11,105,'MongoDB'),(12,105,'React'),(13,106,'SEO'),(14,106,'Content Writing'),(15,107,'Auditing'),(16,107,'Taxation'),(17,108,'Java'),(18,108,'React'),(19,108,'MongoDB'),(20,109,'Digital Marketing'),(21,109,'SEO'),(22,110,'HR Analytics'),(23,110,'Training'); " },
  { text: "<b>Find :</b> i) Find employees whose salary is greater than the average salary of their department and display their skills. ii) Find the department having the highest average salary and display all employees belonging to that department. iii) Find employees who possess more than one skill and whose salary is above the company average salary. Display employee name, department, salary, and total skills. " },
]
</script>

<Slide
  topic="SQL Complex Queries"
  sub-topic="Practice Problem"
  :contents="contents"
/>
