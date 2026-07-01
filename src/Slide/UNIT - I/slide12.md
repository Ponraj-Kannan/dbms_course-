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

<Slide2 topic="Structure of SQL Queries">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;">Structure of <span class="highlight">SQL Queries</span></div>

<div v-click style="margin-bottom:10px;">
  <div class="code-label" style="color:#black;">Complete Query Skeleton</div>
  <div class="code-strip" style="border-color:#9f7aea;color:#black;font-size:0.8rem;">
    SELECT &nbsp;[DISTINCT] col1, col2, AGG(col3) AS alias<br>
    FROM &nbsp;&nbsp;&nbsp;table1 [JOIN table2 ON condition]<br>
    WHERE &nbsp;&nbsp;row_condition<br>
    GROUP BY col1, col2<br>
    HAVING &nbsp;group_condition<br>
    ORDER BY col1 [ASC|DESC];
  </div>
</div>

<div v-click class="step-flow" style="margin-bottom:10px;">
  <div class="step-box" style="background:rgba(56,161,105,0.15);border-radius:8px;">
    <div class="step-num" style="font-size:1rem;">FROM</div>
    <div class="step-desc">Identify tables</div>
  </div>
  <div class="step-box" style="background:rgba(239,80,80,0.15);border-radius:8px;">
    <div class="step-num" style="font-size:1rem;">WHERE</div>
    <div class="step-desc">Filter rows</div>
  </div>
  <div class="step-box" style="background:rgba(49,130,206,0.15);border-radius:8px;">
    <div class="step-num" style="font-size:1rem;">GROUP BY</div>
    <div class="step-desc">Group rows</div>
  </div>
  <div class="step-box" style="background:rgba(221,107,32,0.15);border-radius:8px;">
    <div class="step-num" style="font-size:1rem;">HAVING</div>
    <div class="step-desc">Filter groups</div>
  </div>
  <div class="step-box" style="background:rgba(159,122,234,0.15);border-radius:8px;">
    <div class="step-num" style="font-size:1rem;">SELECT</div>
    <div class="step-desc">Pick columns</div>
  </div>
  <div class="step-box" style="background:rgba(214,158,46,0.15);border-radius:8px;">
    <div class="step-num" style="font-size:1rem;">ORDER BY</div>
    <div class="step-desc">Sort result</div>
  </div>
</div>

<div class="icon-list">

  <div v-click class="icon-row" style="background:rgba(239,80,80,0.08);">
    <div class="ico">🔁</div>
    <div class="body">
      <div class="ttl">DISTINCT &amp; Aliases (AS)</div>
      <div class="dsc">SELECT DISTINCT dept removes duplicates. SELECT salary AS monthly_pay renames output columns for readability.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(56,161,105,0.08);">
    <div class="ico">🔍</div>
    <div class="body">
      <div class="ttl">WHERE Operators</div>
      <div class="dsc">Supports: AND, OR, NOT, BETWEEN, LIKE, IN, IS NULL. Wildcard: % (any chars), _ (single char).</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(159,122,234,0.08);">
    <div class="ico">⚠️</div>
    <div class="body">
      <div class="ttl">Execution Order ≠ Written Order</div>
      <div class="dsc">SQL is evaluated as: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY. Writing it differently doesn't change execution order.</div>
    </div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>SQL query skeleton: <strong>SELECT</strong> cols <strong>FROM</strong> table <strong>WHERE</strong> cond <strong>GROUP BY</strong> col <strong>HAVING</strong> cond <strong>ORDER BY</strong> col — not all clauses are mandatory.</div>
</div>

  </template>
</Slide2>