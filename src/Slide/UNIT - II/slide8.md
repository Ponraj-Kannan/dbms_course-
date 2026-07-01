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

<Slide2 topic="Domain Relational Calculus">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">Domain Relational Calculus</span></div>

<div v-click class="category-banner" style="background:linear-gradient(90deg,rgba(221,107,32,0.2),rgba(221,107,32,0.05));border:1px solid #dd6b20;">
  <div style="font-size:1.8rem;">🔣</div>
  <div>
    <div class="cat-label" style="color:#f6ad55;">What is DRC?</div>
    <div class="cat-desc">Like TRC but uses <strong>domain variables</strong> ranging over attribute values (not entire tuples). Basis for QBE (Query-by-Example).</div>
  </div>
</div>

<div class="two-col" style="margin-bottom:8px;">

  <div v-click>
    <div class="code-label" style="color:#f6ad55;">DRC Notation</div>
    <div class="code-strip" style="border-color:#dd6b20;color:#fbd38d;">
      { &lt;x1, x2, ..., xn&gt; | P(x1,...,xn) }<br><br>
      x1..xn = domain variables<br>
      P = predicate formula<br><br>
      <span style="opacity:0.55;">-- Find name, dept of employees</span><br>
      <span style="opacity:0.55;">-- earning more than 50000</span><br>
      { &lt;n, d&gt; | ∃s (&lt;n,d,s&gt; ∈ Emp<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;∧ s > 50000) }
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#63b3ed;">TRC vs DRC Comparison</div>
    <div class="code-strip" style="border-color:#3182ce;color:#fbd38d;">
      <span style="opacity:0.7;">-- TRC (tuple variable)</span><br>
      { t | t ∈ Emp ∧ t.sal > 50000 }<br><br>
      <span style="opacity:0.7;">-- DRC (domain variables)</span><br>
      { &lt;n,d,s&gt; | &lt;n,d,s&gt; ∈ Emp<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;∧ s > 50000 }<br><br>
      <span style="opacity:0.55;">-- Same result, different style</span>
    </div>
  </div>

</div>

<div class="tab-strip">

  <div v-click class="tab-item" style="background:rgba(239,80,80,0.1);border-left:3px solid #ef5050;">
    <div class="tab-key" style="color:#fc8181;">🔣 Domain Variable</div>
    <div class="tab-val">Ranges over the domain (possible values) of a single attribute — not an entire tuple. Each variable maps to one column.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(49,130,206,0.1);border-left:3px solid #3182ce;">
    <div class="tab-key" style="color:#63b3ed;">∃ Existential</div>
    <div class="tab-val">∃x means "there exists a value x" that satisfies the predicate. Used to express joins and conditions on related attributes.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(56,161,105,0.1);border-left:3px solid #38a169;">
    <div class="tab-key" style="color:#68d391;">∀ Universal</div>
    <div class="tab-val">∀x means "for every value x." Used for "for all" queries — equivalent to double NOT EXISTS in SQL.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(159,122,234,0.1);border-left:3px solid #9f7aea;">
    <div class="tab-key" style="color:#b794f4;">📊 QBE</div>
    <div class="tab-val">Query-by-Example (QBE), implemented in MS Access and early IBM systems, is directly based on Domain Relational Calculus.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(214,158,46,0.1);border-left:3px solid #d69e2e;">
    <div class="tab-key" style="color:#ecc94b;">⚖️ Equivalence</div>
    <div class="tab-val">TRC, DRC, and Relational Algebra are all equivalent in expressive power — any query in one can be expressed in the others.</div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>DRC uses <strong>attribute-level variables</strong> (one per column) while TRC uses <strong>tuple-level variables</strong> (one per row). Both are declarative and equally expressive.</div>
</div>

  </template>
</Slide2>
