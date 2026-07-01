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

<Slide2 topic="Relational Algebra">
  <template #content>
<div class="slide-h1" style="margin-bottom:12px;"><span class="highlight">Relational Algebra</span></div>

<div class="badge-grid" style="margin-bottom:10px;">

  <div v-click class="badge-item" style="background:rgba(239,80,80,0.12);border:1px solid #ef5050;">
    <div class="badge-icon">σ</div>
    <div class="badge-title" style="color:#fc8181;">Select (σ)</div>
    <div class="badge-text">Filters rows satisfying a condition. <code>σ salary>50000 (Employee)</code> — like SQL WHERE.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(49,130,206,0.12);border:1px solid #3182ce;">
    <div class="badge-icon">π</div>
    <div class="badge-title" style="color:#63b3ed;">Project (π)</div>
    <div class="badge-text">Picks specific columns, removes duplicates. <code>π name,dept (Employee)</code> — like SQL SELECT.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(56,161,105,0.12);border:1px solid #38a169;">
    <div class="badge-icon">⋈</div>
    <div class="badge-title" style="color:#68d391;">Natural Join (⋈)</div>
    <div class="badge-text">Combines two relations on common attribute names. Produces matched tuples — like SQL NATURAL JOIN.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(221,107,32,0.12);border:1px solid #dd6b20;">
    <div class="badge-icon">×</div>
    <div class="badge-title" style="color:#f6ad55;">Cartesian Product (×)</div>
    <div class="badge-text">Pairs every tuple of R with every tuple of S. Result size = |R| × |S| — like SQL CROSS JOIN.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(159,122,234,0.12);border:1px solid #9f7aea;">
    <div class="badge-icon">∪</div>
    <div class="badge-title" style="color:#b794f4;">Union (∪)</div>
    <div class="badge-text">All tuples from R or S (no duplicates). Both relations must be union-compatible (same schema).</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(214,158,46,0.12);border:1px solid #d69e2e;">
    <div class="badge-icon">∩</div>
    <div class="badge-title" style="color:#ecc94b;">Intersection (∩)</div>
    <div class="badge-text">Only tuples that appear in both R and S. Both must be union-compatible.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(239,80,80,0.12);border:1px solid #ef5050;">
    <div class="badge-icon">−</div>
    <div class="badge-title" style="color:#fc8181;">Set Difference (−)</div>
    <div class="badge-text">Tuples in R but not in S. <code>R − S</code> — like SQL EXCEPT. Must be union-compatible.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(49,130,206,0.12);border:1px solid #3182ce;">
    <div class="badge-icon">ρ</div>
    <div class="badge-title" style="color:#63b3ed;">Rename (ρ)</div>
    <div class="badge-text">Renames relation or attributes. <code>ρ Emp(Employee)</code> — used to resolve naming conflicts in self-joins.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(56,161,105,0.12);border:1px solid #38a169;">
    <div class="badge-icon">÷</div>
    <div class="badge-title" style="color:#68d391;">Division (÷)</div>
    <div class="badge-text">Finds tuples in R related to ALL tuples in S. Used for "for all" queries — e.g., students enrolled in all courses.</div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Relational Algebra is <strong>procedural</strong> — you specify how to get the data. SQL is declarative — you specify what you want. Algebra is the mathematical foundation of SQL.</div>
</div>

  </template>
</Slide2>
