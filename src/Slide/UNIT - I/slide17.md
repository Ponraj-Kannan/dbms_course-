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


<Slide2 topic="Joined Relations in SQL">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">Joined Relations</span> in SQL</div>

<div v-click style="margin-bottom:8px;">
  <div class="code-label" style="color:#black;">JOIN Syntax</div>
  <div class="code-strip" style="border-color:#3182ce;color:#black;">
    SELECT e.name, d.dept_name<br>
    FROM emp e<br>
    INNER JOIN dept d ON e.dept_id = d.id;<br>
    
  </div>
</div>

<div v-click style="margin-bottom:8px;">
  <table class="cmp-table">
    <thead><tr style="background:rgba(255,255,255,0.07);">
      <th>Join Type</th><th>Returns</th><th>Unmatched Rows</th>
    </tr></thead>
    <tbody>
      <tr><td><strong style="color:#fc8181;">INNER JOIN</strong></td><td>Matching rows from both tables</td><td>Excluded entirely</td></tr>
      <tr><td><strong style="color:#63b3ed;">LEFT OUTER JOIN</strong></td><td>All left + matched right rows</td><td>Right side → NULL</td></tr>
      <tr><td><strong style="color:#68d391;">RIGHT OUTER JOIN</strong></td><td>All right + matched left rows</td><td>Left side → NULL</td></tr>
      <tr><td><strong style="color:#f6ad55;">FULL OUTER JOIN</strong></td><td>All rows from both tables</td><td>Both sides → NULL</td></tr>
      <tr><td><strong style="color:#b794f4;">CROSS JOIN</strong></td><td>Cartesian product (every × every)</td><td>No condition needed</td></tr>
      <tr><td><strong style="color:#ecc94b;">NATURAL JOIN</strong></td><td>Auto-join on same-named columns</td><td>Duplicate cols removed</td></tr>
    </tbody>
  </table>
</div>

<div class="icon-list">

  <div v-click class="icon-row" style="background:rgba(239,80,80,0.08);">
    <div class="ico"></div>
    <div class="body">
      <div class="ttl">Self Join</div>
      <div class="dsc">A table joined to itself using different aliases: FROM emp e1, emp e2 WHERE e1.mgr_id = e2.emp_id Used for org charts and hierarchical data.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(56,161,105,0.08);">
    <div class="ico"></div>
    <div class="body">
      <div class="ttl">ON vs USING</div>
      <div class="dsc">ON emp.dept_id = dept.id for different column names. USING (dept_id) when both tables share the exact same column name.</div>
    </div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Most common: <strong>INNER JOIN</strong> for matching rows only, <strong>LEFT JOIN</strong> when you want all left-side records regardless of a match on the right.</div>
</div>

  </template>
</Slide2>
