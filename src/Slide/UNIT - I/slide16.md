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

<Slide2 topic="Views in SQL">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;">SQL <span class="highlight">Views</span></div>

<div v-click style="margin-bottom:10px;">
  <div class="code-label" style="color:black;">CREATE VIEW Example</div>
  <div class="code-strip" style="border-color:#38a169;color:#black;">
    CREATE VIEW cs_faculty AS<br>
    &nbsp;&nbsp;SELECT name, salary FROM instructor<br>
    &nbsp;&nbsp;WHERE dept = 'CS';<br><br>
    <span style="opacity:0.6;">-- Query it like a table:</span><br>
    SELECT * FROM cs_faculty WHERE salary > 80000;
  </div>
</div>

<div class="tab-strip" style="margin-bottom:8px;">

  <div v-click class="tab-item" style="background:rgba(239,80,80,0.1);border-left:3px solid #ef5050;">
    <div class="tab-key" style="color:#fc8181;"> Virtual Table</div>
    <div class="tab-val">A view stores no data — it's a saved SELECT query. Data is fetched from base tables each time the view is queried.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(49,130,206,0.1);border-left:3px solid #3182ce;">
    <div class="tab-key" style="color:#63b3ed;"> Security</div>
    <div class="tab-val">Grant users access to a view instead of the base table — hides sensitive columns like salary, SSN, or passwords from certain roles.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(56,161,105,0.1);border-left:3px solid #38a169;">
    <div class="tab-key" style="color:#68d391;"> Updatable</div>
    <div class="tab-val">Simple views (single table, no aggregates/DISTINCT) support INSERT/UPDATE/DELETE that modify the underlying base table directly.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(221,107,32,0.1);border-left:3px solid #dd6b20;">
    <div class="tab-key" style="color:#f6ad55;"> Non-Updatable</div>
    <div class="tab-val">Views with GROUP BY, aggregates, DISTINCT, or multiple joins cannot be updated — the DBMS can't map the change back to a single row.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(159,122,234,0.1);border-left:3px solid #9f7aea;">
    <div class="tab-key" style="color:#b794f4;">Materialized</div>
    <div class="tab-val">Stores query results physically on disk. Much faster to query but requires periodic refresh to stay in sync with base table changes.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(214,158,46,0.1);border-left:3px solid #d69e2e;">
    <div class="tab-key" style="color:#ecc94b;">View Expansion</div>
    <div class="tab-val">When queried, the DBMS replaces the view name with its defining SELECT — called view expansion or unfolding. Transparent to the user.</div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Views are powerful for <strong>abstraction, security, and simplification</strong> — they let you present a clean interface without changing the underlying table structure.</div>
</div>

  </template>
</Slide2>
