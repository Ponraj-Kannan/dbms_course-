---
transition: slide-up
---

<script setup>
const contents = [
  { text: "<b>Create the table:</b> CREATE TABLE Employees (emp_id INT PRIMARY KEY,name VARCHAR(50) NOT NULL,age INT,gender VARCHAR(10),department VARCHAR(30),salary DECIMAL(10,2),city VARCHAR(30),experience INT,active BOOLEAN); " },
  { text: "<b>Insert this values in employees table:</b> INSERT INTO Employees (emp_id, name, age, gender, department, salary, city, experience, active) VALUES (101, 'Arun', 25, 'Male', 'IT', 45000, 'Chennai', 3, TRUE), (102, 'Priya', 28, 'Female', 'HR', 55000, 'Bangalore', 5, TRUE), (103, 'Rahul', 32, 'Male', 'IT', 75000, 'Mumbai', 8, TRUE); " },
  { text: "<b>Find :</b> i) Delete employee with Employee ID 104. ii) Delete all inactive employees. iii) Delete employees whose experience is less than 3 years. iv) Delete employees working in the Marketing department. v) Delete employees whose salary is below ₹45,000. " },
]
</script>

<Slide
  topic="SQL DML Functions"
  sub-topic=" Delete - Practice Problem"
  :contents="contents"
/>
