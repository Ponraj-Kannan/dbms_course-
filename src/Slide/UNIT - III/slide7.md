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

<Slide2 topic="Multivalued Dependency and 4NF">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">Multivalued Dependency</span> & 4NF</div>

<div v-click class="category-banner" style="background:linear-gradient(90deg,rgba(221,107,32,0.2),rgba(221,107,32,0.05));border:1px solid #dd6b20;">
  <div style="font-size:1.8rem;">🔀</div>
  <div>
    <div class="cat-label" style="color:#f6ad55;">What is a Multivalued Dependency (MVD)?</div>
    <div class="cat-desc">X →→ Y means: for each value of X, there is a set of values of Y, <strong>independent of all other attributes</strong> in the relation.</div>
  </div>
</div>

<div v-click style="margin-bottom:8px;">
  <div class="code-label" style="color:#f6ad55;">MVD Example — The Classic Case</div>
  <div class="code-strip" style="border-color:#dd6b20;color:#fbd38d;">
    Employee(Emp_ID, Skill, Language)<br><br>
    <span style="opacity:0.6;">-- Emp_ID →→ Skill  (skills independent of language)</span><br>
    <span style="opacity:0.6;">-- Emp_ID →→ Language (languages independent of skill)</span><br><br>
    Emp101: Skills={Java, SQL}, Languages={English, Hindi}<br>
    <span style="opacity:0.55;">-- Requires 4 rows: every skill × every language combo!</span>
  </div>
</div>

<div class="badge-grid" style="margin-bottom:8px;">

  <div v-click class="badge-item" style="background:rgba(239,80,80,0.12);border:1px solid #ef5050;">
    <div class="badge-icon">🔄</div>
    <div class="badge-title" style="color:#fc8181;">MVD Definition</div>
    <div class="badge-text">X →→ Y holds if for every value of X, the set of Y values is determined independently of other attributes Z.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(49,130,206,0.12);border:1px solid #3182ce;">
    <div class="badge-icon">4️⃣</div>
    <div class="badge-title" style="color:#63b3ed;">Fourth Normal Form (4NF)</div>
    <div class="badge-text">Must be in BCNF AND have no non-trivial MVD unless the determinant is a super key.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(56,161,105,0.12);border:1px solid #38a169;">
    <div class="badge-icon">✂️</div>
    <div class="badge-title" style="color:#68d391;">4NF Decomposition</div>
    <div class="badge-text">Split into Employee_Skill(Emp_ID, Skill) and Employee_Lang(Emp_ID, Language) — each independent fact gets its own table.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(221,107,32,0.12);border:1px solid #dd6b20;">
    <div class="badge-icon">⚠️</div>
    <div class="badge-title" style="color:#f6ad55;">Why It Matters</div>
    <div class="badge-text">Without 4NF, you get a "fan trap" — combining independent multivalued facts creates spurious row combinations.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(159,122,234,0.12);border:1px solid #9f7aea;">
    <div class="badge-icon">🔁</div>
    <div class="badge-title" style="color:#b794f4;">FD is a special case of MVD</div>
    <div class="badge-text">Every functional dependency X → Y implies X →→ Y. So FDs are a subset of MVDs (trivial MVDs).</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(214,158,46,0.12);border:1px solid #d69e2e;">
    <div class="badge-icon">📋</div>
    <div class="badge-title" style="color:#ecc94b;">Complementation Rule</div>
    <div class="badge-text">If X →→ Y, then X →→ (R − X − Y) also holds — MVDs always come in complementary pairs.</div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>4NF eliminates the problems caused by storing <strong>two or more independent multivalued facts</strong> about an entity in a single table.</div>
</div>

  </template>
</Slide2>
