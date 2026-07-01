---
transition: slide-up
---

<script setup>
const contents = [
  { text: '<b>Task 1:</b> Create the database using "CREATE DATABASE" keyword' },
   { text: '<b>Task 2:</b> Create the tables using "CREATE TABLE" keyword' },
   { text: '<b>Task 3:</b> Create table student with 3 columns id, name, and age ' },
   { text: '<b>Task 4:</b> Create table department with 3 columns id, name, and age ' },


]
</script>

<Slide
  topic="MYSQL DDL Language"
  sub-topic="DDL Commands - CREATE"
  :contents="contents"
/>
