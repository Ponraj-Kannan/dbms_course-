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

<Slide2 topic="SQL Nested Subqueries">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;">SQL <span class="highlight">Nested Subqueries</span></div>

<div class="two-col" style="margin-bottom:8px;">

  <div v-click>
    <div class="code-label" style="color:#black;">Subquery in WHERE</div>
    <div class="code-strip" style="border-color:#ef5050;color:#black;">
      SELECT name FROM emp<br>
      WHERE salary > (<br>
      &nbsp;&nbsp;SELECT AVG(salary) FROM emp<br>
      );
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#black;">IN with Subquery</div>
    <div class="code-strip" style="border-color:#3182ce;color:#black;">
      SELECT name FROM emp<br>
      WHERE dept_id IN (<br>
      &nbsp;&nbsp;SELECT id FROM dept<br>
      &nbsp;&nbsp;WHERE loc = 'Chennai'<br>
      );
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#black;">EXISTS Operator</div>
    <div class="code-strip" style="border-color:#38a169;color:#black;">
      SELECT name FROM customers c<br>
      WHERE EXISTS (<br>
      &nbsp;&nbsp;SELECT 1 FROM orders o<br>
      &nbsp;&nbsp;WHERE o.cid = c.id<br>
      );
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#black;">Subquery as Derived Table</div>
    <div class="code-strip" style="border-color:#dd6b20;color:#black;">
      SELECT * FROM (<br>
      &nbsp;&nbsp;SELECT dept, AVG(sal) avg_sal<br>
      &nbsp;&nbsp;FROM emp GROUP BY dept<br>
      ) AS dept_avg<br>
      WHERE avg_sal > 50000;
    </div>
  </div>

</div>

<div class="icon-list">

  <div v-click class="icon-row" style="background:rgba(159,122,234,0.08);">
    <div class="ico"></div>
    <div class="body">
      <div class="ttl">Correlated Subquery</div>
      <div class="dsc">References columns from the outer query — re-evaluated for each outer row. More flexible but slower than non-correlated subqueries.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(214,158,46,0.08);">
    <div class="ico"></div>
    <div class="body">
      <div class="ttl">ALL / ANY / SOME</div>
      <div class="dsc">&gt; ALL(subquery) = greater than every value returned. &gt; ANY(subquery) = greater than at least one value. SOME is a synonym for ANY.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(239,80,80,0.08);">
    <div class="ico"></div>
    <div class="body">
      <div class="ttl">NOT IN vs NOT EXISTS</div>
      <div class="dsc">NOT IN returns no rows if the subquery contains any NULL. Always prefer NOT EXISTS for safety and better performance on large datasets.</div>
    </div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Prefer <strong>EXISTS over IN</strong> for large datasets — EXISTS short-circuits on first match, while IN evaluates the full subquery result before comparing.</div>
</div>

  </template>
</Slide2>

