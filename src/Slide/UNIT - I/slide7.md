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

<Slide2 topic="Codd's Rules & RDBMS">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;">Codd's Rules & <span class="highlight">RDBMS</span></div>

<div class="num-list" style="margin-bottom:10px;">

  <div v-click class="num-item" style="background:rgba(239,80,80,0.08);">
    <div class="num-badge" style="background:#ef5050;color:#fff;">0</div>
    <div><div class="tl-title">Foundation Rule</div><div class="tl-desc">A relational system must manage databases entirely through its relational capabilities — no exceptions permitted.</div></div>
  </div>

  <div v-click class="num-item" style="background:rgba(49,130,206,0.08);">
    <div class="num-badge" style="background:#3182ce;color:#fff;">1</div>
    <div><div class="tl-title">Information Rule</div><div class="tl-desc">All data is represented exclusively as values in tables. No other logical representation is allowed.</div></div>
  </div>

  <div v-click class="num-item" style="background:rgba(56,161,105,0.08);">
    <div class="num-badge" style="background:#38a169;color:#fff;">2</div>
    <div><div class="tl-title">Guaranteed Access</div><div class="tl-desc">Every data element accessible by table name + primary key + column name — nothing else required.</div></div>
  </div>

  <div v-click class="num-item" style="background:rgba(221,107,32,0.08);">
    <div class="num-badge" style="background:#dd6b20;color:#fff;">3</div>
    <div><div class="tl-title">Null Support</div><div class="tl-desc">NULLs represent missing/inapplicable data — distinct from zero, empty string, or any other value.</div></div>
  </div>

  <div v-click class="num-item" style="background:rgba(159,122,234,0.08);">
    <div class="num-badge" style="background:#9f7aea;color:#fff;">4</div>
    <div><div class="tl-title">Active Catalog</div><div class="tl-desc">The schema (data dictionary) is stored as relations and is queryable using the same SQL language.</div></div>
  </div>

  <div v-click class="num-item" style="background:rgba(214,158,46,0.08);">
    <div class="num-badge" style="background:#d69e2e;color:#fff;">5–12</div>
    <div><div class="tl-title">Language, Views, Independence & Integrity</div><div class="tl-desc">Rules cover: comprehensive language, updatable views, physical/logical data independence, integrity constraints, and non-subversion.</div></div>
  </div>

</div>

<div v-click>
  <table class="cmp-table">
    <thead><tr style="background:rgba(255,255,255,0.07);">
      <th>RDBMS</th><th>Key Feature</th><th>Common Use</th>
    </tr></thead>
    <tbody>
      <tr><td>MySQL</td><td>Open-source, fast reads</td><td>Web apps</td></tr>
      <tr><td>PostgreSQL</td><td>Advanced SQL, JSONB</td><td>Analytics, APIs</td></tr>
      <tr><td>Oracle</td><td>Enterprise, partitioning</td><td>Banking, ERP</td></tr>
      <tr><td>SQLite</td><td>Serverless, file-based</td><td>Mobile, embedded</td></tr>
    </tbody>
  </table>
</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>E.F. Codd introduced <strong>12 rules (0–12)</strong> in 1985. Most real-world systems satisfy the majority but not all — especially Rule 6 (updatable views).</div>
</div>

  </template>
</Slide2>
