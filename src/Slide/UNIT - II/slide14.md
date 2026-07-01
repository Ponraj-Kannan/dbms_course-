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

<Slide2 topic="Query Processing">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">Query Processing</span></div>

<div v-click class="step-flow" style="margin-bottom:12px;">
  <div class="step-box" style="background:rgba(239,80,80,0.15);border-radius:8px;">
    <div class="step-num">📝</div>
    <div class="step-label">SQL Query</div>
    <div class="step-desc">User writes SELECT statement</div>
  </div>
  <div class="step-box" style="background:rgba(49,130,206,0.15);border-radius:8px;">
    <div class="step-num">🔍</div>
    <div class="step-label">Parser</div>
    <div class="step-desc">Syntax check & parse tree</div>
  </div>
  <div class="step-box" style="background:rgba(56,161,105,0.15);border-radius:8px;">
    <div class="step-num">🔄</div>
    <div class="step-label">Translator</div>
    <div class="step-desc">Convert to Rel. Algebra</div>
  </div>
  <div class="step-box" style="background:rgba(221,107,32,0.15);border-radius:8px;">
    <div class="step-num">⚡</div>
    <div class="step-label">Optimizer</div>
    <div class="step-desc">Choose cheapest plan</div>
  </div>
  <div class="step-box" style="background:rgba(159,122,234,0.15);border-radius:8px;">
    <div class="step-num">▶️</div>
    <div class="step-label">Evaluator</div>
    <div class="step-desc">Execute & return result</div>
  </div>
</div>

<div class="icon-list">

  <div v-click class="icon-row" style="background:rgba(239,80,80,0.08);">
    <div class="ico">🔍</div>
    <div class="body">
      <div class="ttl">Parsing & Translation</div>
      <div class="dsc">The parser checks SQL syntax and converts the query into an internal representation — a <strong>parse tree</strong> or relational algebra expression.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(49,130,206,0.08);">
    <div class="ico">⚡</div>
    <div class="body">
      <div class="ttl">Query Optimization</div>
      <div class="dsc">The optimizer generates multiple equivalent query plans (using relational algebra equivalences) and selects the one with the <strong>lowest estimated cost</strong>.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(56,161,105,0.08);">
    <div class="ico">📊</div>
    <div class="body">
      <div class="ttl">Cost Estimation</div>
      <div class="dsc">Cost = disk I/Os + CPU time + memory. The optimizer uses <strong>statistics</strong> (table size, index info, cardinality) to estimate the cost of each plan.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(221,107,32,0.08);">
    <div class="ico">▶️</div>
    <div class="body">
      <div class="ttl">Query Evaluation</div>
      <div class="dsc">The chosen plan is executed by the evaluation engine. Each operator (SELECT, JOIN, SORT) is implemented using specific algorithms (nested loop, hash join, merge sort).</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(159,122,234,0.08);">
    <div class="ico">🗂️</div>
    <div class="body">
      <div class="ttl">Evaluation Plan</div>
      <div class="dsc">An annotated relational algebra expression showing which algorithm to use for each operation — e.g., "use index scan on salary, hash join with dept."</div>
    </div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>The optimizer's goal: find the <strong>cheapest execution plan</strong> — not necessarily the first or most obvious one. The difference can be seconds vs hours for large tables.</div>
</div>

  </template>
</Slide2>
