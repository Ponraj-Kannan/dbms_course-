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

<Slide2 topic="Set Operations in SQL">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;">SQL <span class="highlight">Set Operations</span></div>

<div v-click style="margin-bottom:10px;">
  <table class="cmp-table">
    <thead><tr style="background:rgba(255,255,255,0.07);">
      <th>Operator</th><th>What it Returns</th><th>Duplicates?</th><th>Example Use</th>
    </tr></thead>
    <tbody>
      <tr><td><strong style="color:#fc8181;">UNION</strong></td><td>Rows from Q1 OR Q2</td><td>Removed</td><td>All customers from two regions</td></tr>
      <tr><td><strong style="color:#f6ad55;">UNION ALL</strong></td><td>Rows from Q1 OR Q2</td><td>Kept</td><td>Faster union when duplicates are ok</td></tr>
      <tr><td><strong style="color:#68d391;">INTERSECT</strong></td><td>Rows in BOTH Q1 AND Q2</td><td>Removed</td><td>Students enrolled in both courses</td></tr>
      <tr><td><strong style="color:#63b3ed;">INTERSECT ALL</strong></td><td>Rows in BOTH Q1 AND Q2</td><td>Kept</td><td>Preserve multiplicity of common rows</td></tr>
      <tr><td><strong style="color:#b794f4;">EXCEPT / MINUS</strong></td><td>Rows in Q1 NOT in Q2</td><td>Removed</td><td>Employees without a manager</td></tr>
      <tr><td><strong style="color:#ecc94b;">EXCEPT ALL</strong></td><td>Rows in Q1 NOT in Q2</td><td>Counted</td><td>Subtract occurrence-by-occurrence</td></tr>
    </tbody>
  </table>
</div>

<div class="icon-list">

  <div v-click class="icon-row" style="background:rgba(239,80,80,0.08);">
    <div class="ico">📐</div>
    <div class="body">
      <div class="ttl">Compatibility Rule</div>
      <div class="dsc">Both SELECT statements must have the same number of columns and compatible data types. Result column names come from the first SELECT.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(49,130,206,0.08);">
    <div class="ico">↕️</div>
    <div class="body">
      <div class="ttl">Set Ops vs JOIN</div>
      <div class="dsc">Set operations <strong>stack rows vertically</strong> (same structure, different data). JOINs <strong>merge columns horizontally</strong> (related tables, more columns).</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(56,161,105,0.08);">
    <div class="ico">💡</div>
    <div class="body">
      <div class="ttl">Oracle vs Standard SQL</div>
      <div class="dsc">Oracle uses MINUS instead of EXCEPT. PostgreSQL and SQL Server use EXCEPT. MySQL does not natively support INTERSECT / EXCEPT until v8.0.</div>
    </div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Key distinction: <strong>UNION stacks rows</strong>; <strong>JOIN merges columns</strong>. Use set operations when combining results from structurally similar queries.</div>
</div>

  </template>
</Slide2>
