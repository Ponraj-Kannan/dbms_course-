---
transition: slide-up
---

<script setup>
const contents = [
  { text: "<b>Create the table:</b> CREATE TABLE Employees (emp_id INT PRIMARY KEY,name VARCHAR(50) NOT NULL,age INT,gender VARCHAR(10),department VARCHAR(30),salary DECIMAL(10,2),city VARCHAR(30),experience INT,active BOOLEAN); " },
  { text: "<b>Insert this values in employees table:</b> INSERT INTO Employees (emp_id, name, age, gender, department, salary, city, experience, active) VALUES (101, 'Arun', 25, 'Male', 'IT', 45000, 'Chennai', 3, TRUE), (102, 'Priya', 28, 'Female', 'HR', 55000, 'Bangalore', 5, TRUE), (103, 'Rahul', 32, 'Male', 'IT', 75000, 'Mumbai', 8, TRUE); " },
  { text: "<b>Find :</b> i) Increase the salary of all IT employees by ₹5,000. ii) Update the city of employee 'Arun' to 'Coimbatore'. iii) Increase salary by 10% for employees with more than 5 years of experience. iv) Change the department of employee 106 from Marketing to IT. " },
]
</script>

<Slide
  topic="SQL DML Functions"
  sub-topic="Update - Practice Problem"
  :contents="contents"
/>
