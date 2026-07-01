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

<Slide2 topic="Heuristics for Query Optimization">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">Heuristics</span> for Query Optimization</div>

<div v-click class="category-banner" style="background:linear-gradient(90deg,rgba(214,158,46,0.2),rgba(214,158,46,0.05));border:1px solid #d69e2e;">
  <div style="font-size:1.8rem;">🧠</div>
  <div>
    <div class="cat-label" style="color:#ecc94b;">What are Heuristics?</div>
    <div class="cat-desc">Rule-of-thumb transformations on relational algebra expressions that <strong>typically reduce query cost</strong> — applied before cost-based optimization.</div>
  </div>
</div>

<div class="num-list" style="margin-bottom:10px;">

  <div v-click class="num-item" style="background:rgba(239,80,80,0.08);">
    <div class="num-badge" style="background:#ef5050;color:#fff;">1</div>
    <div><div class="tl-title">Push Selections Down (Early Selection)</div><div class="tl-desc">Apply σ (SELECT) as early as possible — reduce the number of tuples before performing expensive joins. Drastically cuts intermediate result sizes.</div></div>
  </div>

  <div v-click class="num-item" style="background:rgba(49,130,206,0.08);">
    <div class="num-badge" style="background:#3182ce;color:#fff;">2</div>
    <div><div class="tl-title">Push Projections Down (Early Projection)</div><div class="tl-desc">Apply π (PROJECT) early to eliminate unnecessary columns before joins — reduces tuple width and memory usage during intermediate operations.</div></div>
  </div>

  <div v-click class="num-item" style="background:rgba(56,161,105,0.08);">
    <div class="num-badge" style="background:#38a169;color:#fff;">3</div>
    <div><div class="tl-title">Combine Selections with Cartesian Product → Join</div><div class="tl-desc">Replace σ condition (R × S) with a JOIN — joins are far cheaper than computing the full Cartesian product then filtering.</div></div>
  </div>

  <div v-click class="num-item" style="background:rgba(221,107,32,0.08);">
    <div class="num-badge" style="background:#dd6b20;color:#fff;">4</div>
    <div><div class="tl-title">Join Ordering — Smallest Result First</div><div class="tl-desc">Order joins so the most selective (smallest result) join is performed first — reduces the size of intermediate relations passed to subsequent joins.</div></div>
  </div>

  <div v-click class="num-item" style="background:rgba(159,122,234,0.08);">
    <div class="num-badge" style="background:#9f7aea;color:#fff;">5</div>
    <div><div class="tl-title">Use Indexes for Selection</div><div class="tl-desc">If an index exists on the selection attribute, use index scan instead of full table scan — reduces disk I/Os from O(n) to O(log n) or better.</div></div>
  </div>

</div>

<div v-click>
  <table class="cmp-table">
    <thead><tr style="background:rgba(255,255,255,0.07);">
      <th>Heuristic</th><th>Benefit</th><th>Algebra Rule</th>
    </tr></thead>
    <tbody>
      <tr><td>Push σ down</td><td>Fewer tuples in joins</td><td>σ commutes with ⋈</td></tr>
      <tr><td>Push π down</td><td>Smaller tuples</td><td>π distributes over ⋈</td></tr>
      <tr><td>Use ⋈ over ×+σ</td><td>Avoid huge intermediates</td><td>σ(R×S) = R⋈S</td></tr>
      <tr><td>Smallest join first</td><td>Reduces pipeline cost</td><td>Associativity of ⋈</td></tr>
    </tbody>
  </table>
</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Most important heuristic: <strong>Push selections down as early as possible</strong>. Filtering rows early is the single biggest win in query optimization.</div>
</div>

</template>
</Slide2>