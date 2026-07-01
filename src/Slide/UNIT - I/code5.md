---
transition: slide-up
---

<script setup>
const contents = [
  { text: "<b>Create the table:</b> CREATE TABLE Employees (emp_id INT PRIMARY KEY,name VARCHAR(50) NOT NULL,age INT,gender VARCHAR(10),department VARCHAR(30),salary DECIMAL(10,2),city VARCHAR(30),experience INT,active BOOLEAN); " },
  { text: "<b>Insert this values in employees table:</b> INSERT INTO Employees (emp_id, name, age, gender, department, salary, city, experience, active) VALUES (101, 'Arun', 25, 'Male', 'IT', 45000, 'Chennai', 3, TRUE), (102, 'Priya', 28, 'Female', 'HR', 55000, 'Bangalore', 5, TRUE), (103, 'Rahul', 32, 'Male', 'IT', 75000, 'Mumbai', 8, TRUE); " },
  { text: "<b>Find :</b> i) Insert employee 111. If emp_id already exists, update salary. ii) Insert a new employee or update city if employee already exists. " },
]
</script>

<Slide
  topic="SQL DML Functions"
  sub-topic="Upsert - Practice Problem"
  :contents="contents"
/>
