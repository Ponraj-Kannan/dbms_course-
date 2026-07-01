<style>
  .card:hover{
    transform: translateY(-5px);
    cursor: pointer;
    box-shadow: var(--shadow-md);
    transition: all 0.3s ease-in-out;
  }
</style>

<script setup>
  import './style.css';
</script>

<Slide2 topic="Complex Queries in SQL">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">Complex Queries</span> in SQL</div>

<div class="two-col" style="margin-bottom:8px;">

  <div v-click>
    <div class="code-label" style="color:#black;">WITH Clause (CTE)</div>
    <div class="code-strip" style="border-color:#ef5050;color:#black;">
      WITH high_sal AS (<br>
      &nbsp;&nbsp;SELECT dept, AVG(salary) avg<br>
      &nbsp;&nbsp;FROM emp GROUP BY dept<br>
      )<br>
      SELECT * FROM high_sal<br>
      WHERE avg > 60000;
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#black;">Window Function</div>
    <div class="code-strip" style="border-color:#3182ce;color:#black;">
      SELECT name, salary,<br>
      RANK() OVER (<br>
      &nbsp;&nbsp;PARTITION BY dept<br>
      &nbsp;&nbsp;ORDER BY salary DESC<br>
      ) AS dept_rank<br>
      FROM emp;
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#black;">CASE Expression</div>
    <div class="code-strip" style="border-color:#38a169;color:#black;">
      SELECT name,<br>
      CASE<br>
      &nbsp;&nbsp;WHEN salary>80000 THEN 'Senior'<br>
      &nbsp;&nbsp;WHEN salary>40000 THEN 'Mid'<br>
      &nbsp;&nbsp;ELSE 'Junior'<br>
      END AS level FROM emp;
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#black;">ROLLUP / CUBE</div>
    <div class="code-strip" style="border-color:#dd6b20;color:#black;">
      SELECT dept, year, SUM(sales)<br>
      FROM sales_data<br>
      GROUP BY ROLLUP(dept, year);<br>
      <span style="opacity:0.5;">-- Generates subtotals & grand total</span>
    </div>
  </div>

</div>

<div class="icon-list">

  <div v-click class="icon-row" style="background:rgba(159,122,234,0.08);">
    <div class="ico"></div>
    <div class="body">
      <div class="ttl">Recursive CTEs</div>
      <div class="dsc">CTEs that reference themselves using UNION ALL — traverse hierarchical data like org charts, category trees, or bill-of-materials.</div>
    </div>
  </div>



  <div v-click class="icon-row" style="background:rgba(214,158,46,0.08);">
    <div class="ico"></div>
    <div class="body">
      <div class="ttl">Query Optimization</div>
      <div class="dsc">Index key columns, avoid SELECT *, filter early with WHERE, prefer JOINs over subqueries. Use EXPLAIN/EXPLAIN ANALYZE to profile slow queries.</div>
    </div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>CTEs and window functions are the backbone of modern analytical SQL. <strong>Mastering OVER() and WITH</strong> unlocks the full power of SQL for data analysis and reporting.</div>
</div>

  </template>
</Slide2>
