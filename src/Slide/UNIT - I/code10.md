---
transition: slide-up
---

<script setup>
const contents = [
  { text: "<b>Create the table 1 :</b> CREATE TABLE Employees (emp_id INT PRIMARY KEY,name VARCHAR(50) NOT NULL,age INT,gender VARCHAR(10),department VARCHAR(30),salary DECIMAL(10,2),city VARCHAR(30),experience INT,active BOOLEAN); " },
  { text: "<b>Insert this values in employees table:</b> INSERT INTO Employees (emp_id, name, age, gender, department, salary, city, experience, active) VALUES (101, 'Arun', 25, 'Male', 'IT', 45000, 'Chennai', 3, TRUE), (102, 'Priya', 28, 'Female', 'HR', 55000, 'Bangalore', 5, TRUE), (103, 'Rahul', 32, 'Male', 'IT', 75000, 'Mumbai', 8, TRUE); " },
   { text: "<b>Create the table 2 :</b> CREATE TABLE FormerEmployees ( emp_id INT PRIMARY KEY, name VARCHAR(50), department VARCHAR(30), city VARCHAR(30), salary DECIMAL(10,2)); " },
  { text: "<b>Insert this values in FormerEmployees table:</b> INSERT INTO FormerEmployees VALUES (103,'Rahul','IT','Mumbai',75000), (105,'Karthik','IT','Chennai',68000), (111,'Kumar','HR','Salem',50000), (112,'Ravi','Finance','Madurai',55000), (113,'Deepa','Marketing','Coimbatore',45000)" },
  { text: "<b>Find :</b> i) Display all unique employee names from Employees and FormerEmployees. ii) Display all employee names from both tables including duplicates. iii) Display employees who are present in both Employees and FormerEmployees tables. iv) Display common employee records including duplicate occurrences from both tables. v) Display employees working in IT department from both tables, including duplicates.  " },
]
</script>

<Slide
  topic="SQL Set Functions"
  sub-topic="Practice Problem"
  :contents="contents"
/>
