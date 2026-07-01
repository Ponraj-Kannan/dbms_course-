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

<Slide2 topic="Tuple Relational Calculus">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">Tuple Relational Calculus</span></div>

<div v-click class="category-banner" style="background:linear-gradient(90deg,rgba(49,130,206,0.2),rgba(49,130,206,0.05));border:1px solid #3182ce;">
  <div style="font-size:1.8rem;">📐</div>
  <div>
    <div class="cat-label" style="color:#63b3ed;">What is TRC?</div>
    <div class="cat-desc">A <strong>non-procedural</strong> query language — describes WHAT to retrieve, not HOW. Uses tuple variables that range over relations.</div>
  </div>
</div>

<div class="two-col" style="margin-bottom:8px;">

  <div v-click>
    <div class="code-label" style="color:#63b3ed;">TRC Notation</div>
    <div class="code-strip" style="border-color:#3182ce;color:#fbd38d;">
      { t | P(t) }<br><br>
      t = tuple variable<br>
      P(t) = predicate (condition)<br><br>
      <span style="opacity:0.55;">-- Find all employees in CSE</span><br>
      { t | t ∈ Employee ∧<br>
      &nbsp;&nbsp;&nbsp;&nbsp;t.dept = 'CSE' }
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#68d391;">With Existential Quantifier</div>
    <div class="code-strip" style="border-color:#38a169;color:#fbd38d;">
      <span style="opacity:0.55;">-- Find employees who work</span><br>
      <span style="opacity:0.55;">-- in a dept located in Chennai</span><br><br>
      { t | ∃ d ∈ Dept (<br>
      &nbsp;&nbsp;t.dept_id = d.id ∧<br>
      &nbsp;&nbsp;d.location = 'Chennai'<br>
      )}
    </div>
  </div>

</div>

<div class="icon-list">

  <div v-click class="icon-row" style="background:rgba(239,80,80,0.08);">
    <div class="ico">∃</div>
    <div class="body">
      <div class="ttl">Existential Quantifier (∃)</div>
      <div class="dsc">"There exists" — at least one tuple satisfies the condition. Equivalent to SQL's EXISTS or IN subquery.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(159,122,234,0.08);">
    <div class="ico">∀</div>
    <div class="body">
      <div class="ttl">Universal Quantifier (∀)</div>
      <div class="dsc">"For all" — condition must hold for every tuple. Equivalent to SQL's NOT EXISTS (NOT EXISTS … NOT …) pattern.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(56,161,105,0.08);">
    <div class="ico">🔒</div>
    <div class="body">
      <div class="ttl">Safety of Expressions</div>
      <div class="dsc">A TRC expression is <strong>safe</strong> if it produces a finite result. Unsafe expressions (like complement of infinite sets) must be avoided.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(214,158,46,0.08);">
    <div class="ico">🔁</div>
    <div class="body">
      <div class="ttl">Equivalence to Relational Algebra</div>
      <div class="dsc">Every safe TRC expression can be converted to an equivalent Relational Algebra expression — both have equal expressive power.</div>
    </div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>TRC is <strong>declarative</strong> like SQL. The predicate { t | P(t) } means "give me all tuples t such that condition P holds." SQL is directly inspired by TRC.</div>
</div>

  </template>
</Slide2>
