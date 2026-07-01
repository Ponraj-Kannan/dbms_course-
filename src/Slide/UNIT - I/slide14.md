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

<Slide2 topic="Aggregate Functions in SQL">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;">SQL <span class="highlight">Aggregate Functions</span></div>

<div v-click style="margin-bottom:8px;">
  <div class="code-label" style="color:#black;">Classic Aggregate Example</div>
  <div class="code-strip" style="border-color:#9f7aea;color:#black;">
    SELECT dept, COUNT(*) AS total, AVG(salary) AS avg_sal,<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MAX(salary) AS top_pay, MIN(salary) AS base_pay<br>
    FROM employee<br>
    GROUP BY dept<br>
    HAVING AVG(salary) > 40000<br>
    ORDER BY avg_sal DESC;
  </div>
</div>

<div class="icon-list">

  <div v-click class="icon-row" style="background:rgba(239,80,80,0.08);">
    <div class="ico"></div>
    <div class="body">
      <div class="ttl">COUNT(*) vs COUNT(col)</div>
      <div class="dsc"> COUNT(*) counts all rows including NULLs.  COUNT(col) skips NULL values. COUNT(DISTINCT col) counts only unique non-null values.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(49,130,206,0.08);">
    <div class="ico"></div>
    <div class="body">
      <div class="ttl">SUM, AVG — NULL Handling</div>
      <div class="dsc">Both ignore NULL values. AVG = SUM / COUNT(non-null). If all values are NULL, both return NULL — not zero.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(56,161,105,0.08);">
    <div class="ico"></div>
    <div class="body">
      <div class="ttl">MAX and MIN</div>
      <div class="dsc">Work on numeric, date, and string types. For strings, uses alphabetical order. NULLs are always ignored in both.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(221,107,32,0.08);">
    <div class="ico"></div>
    <div class="body">
      <div class="ttl">SELECT Rule with GROUP BY</div>
      <div class="dsc">Every column in SELECT must either appear in GROUP BY or be inside an aggregate function. Violating this is an error in strict SQL.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(159,122,234,0.08);">
    <div class="ico"></div>
    <div class="body">
      <div class="ttl">WHERE vs HAVING</div>
      <div class="dsc">WHERE filters individual rows before grouping. HAVING filters groups after aggregation. You cannot use aggregate functions inside a WHERE clause.</div>
    </div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Remember: <strong>WHERE filters rows before grouping</strong>; <strong>HAVING filters groups after aggregation</strong>. You cannot use aggregate functions in a WHERE clause.</div>
</div>

  </template>
</Slide2>
