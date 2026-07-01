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

<Slide2 topic="DQL – Data Query Language">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">DQL</span> – Data Query Language</div>

<div v-click class="category-banner" style="background:linear-gradient(90deg,rgba(49,130,206,0.2),rgba(49,130,206,0.05));border:1px solid #3182ce;">
  <div style="font-size:1.8rem;"></div>
  <div>
    <div class="cat-label" style="color:#63b3ed;">What is DQL?</div>
    <div class="cat-desc">DQL has just <strong>one command — SELECT</strong>. It retrieves data from one or more tables without modifying anything. Pure read-only operations.</div>
  </div>
</div>

<div v-click style="margin-bottom:8px;">
  <div class="code-label" style="color:black;">Complete SELECT Anatomy</div>
  <div class="code-strip" style="border-color:#3182ce;color:black; background-color: #b1a4a4ff;">
    SELECT DISTINCT e.name, d.dept_name,<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;COUNT(*) AS total,<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;AVG(e.salary) AS avg_sal<br>
    FROM employee e<br>
    JOIN department d ON e.dept_id = d.id<br>
    WHERE e.salary > 30000<br>
    GROUP BY e.name, d.dept_name<br>
    HAVING AVG(e.salary) > 40000<br>
    ORDER BY avg_sal DESC<br>
    LIMIT 10;
  </div>
</div>

<div v-click class="step-flow" style="margin-bottom:10px;">
  <div class="step-box" style="background:rgba(56,161,105,0.15);border-radius:8px;">
    <div class="step-num" style="font-size:0.9rem;">FROM</div>
    <div class="step-desc">Source tables &amp; joins</div>
  </div>
  <div class="step-box" style="background:rgba(239,80,80,0.15);border-radius:8px;">
    <div class="step-num" style="font-size:0.9rem;">WHERE</div>
    <div class="step-desc">Row filter</div>
  </div>
  <div class="step-box" style="background:rgba(49,130,206,0.15);border-radius:8px;">
    <div class="step-num" style="font-size:0.9rem;">GROUP BY</div>
    <div class="step-desc">Group rows</div>
  </div>
  <div class="step-box" style="background:rgba(221,107,32,0.15);border-radius:8px;">
    <div class="step-num" style="font-size:0.9rem;">HAVING</div>
    <div class="step-desc">Group filter</div>
  </div>
  <div class="step-box" style="background:rgba(159,122,234,0.15);border-radius:8px;">
    <div class="step-num" style="font-size:0.9rem;">SELECT</div>
    <div class="step-desc">Pick columns</div>
  </div>
  <div class="step-box" style="background:rgba(214,158,46,0.15);border-radius:8px;">
    <div class="step-num" style="font-size:0.9rem;">ORDER BY</div>
    <div class="step-desc">Sort output</div>
  </div>
  <div class="step-box" style="background:rgba(56,161,105,0.15);border-radius:8px;">
    <div class="step-num" style="font-size:0.9rem;">LIMIT</div>
    <div class="step-desc">Restrict rows</div>
  </div>
</div>

<div class="icon-list">

  <div v-click class="icon-row" style="background:rgba(49,130,206,0.08);">
    <div class="ico">🔁</div>
    <div class="body">
      <div class="ttl">DISTINCT & Wildcards</div>
      <div class="dsc">SELECT DISTINCT removes duplicates from output. SELECT * fetches all columns — avoid in production; always name columns explicitly.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(56,161,105,0.08);">
    <div class="ico">🧮</div>
    <div class="body">
      <div class="ttl">Computed Columns & Expressions</div>
      <div class="dsc">SELECT can include expressions: SELECT salary * 12 AS annual_ctc or SELECT UPPER(name) — no table modification happens.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(214,158,46,0.08);">
    <div class="ico">📖</div>
    <div class="body">
      <div class="ttl">Read-Only — No Side Effects</div>
      <div class="dsc">SELECT never modifies data. It is always safe to run in production without fear of data loss. No COMMIT or ROLLBACK is needed.</div>
    </div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>DQL = <strong>SELECT only</strong>. It is the most frequently used SQL command — every report, dashboard, and data fetch relies entirely on SELECT queries.</div>
</div>

  </template>
</Slide2>

