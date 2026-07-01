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

<Slide2 topic="Closure for a Set of Functional Dependencies">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">Closure</span> for a Set of FDs</div>

<div v-click class="category-banner" style="background:linear-gradient(90deg,rgba(49,130,206,0.2),rgba(49,130,206,0.05));border:1px solid #3182ce;">
  <div style="font-size:1.8rem;">🔁</div>
  <div>
    <div class="cat-label" style="color:#63b3ed;">What is Closure?</div>
    <div class="cat-desc"><strong>Attribute closure X⁺</strong> = the set of all attributes that can be functionally determined from X using Armstrong's Axioms.</div>
  </div>
</div>

<div v-click style="margin-bottom:8px;">
  <div class="code-label" style="color:#63b3ed;">Algorithm: Computing X⁺</div>
  <div class="code-strip" style="border-color:#3182ce;color:#fbd38d;">
    result := X<br>
    repeat<br>
    &nbsp;&nbsp;for each FD (A → B) in the given set F:<br>
    &nbsp;&nbsp;&nbsp;&nbsp;if A ⊆ result then result := result ∪ B<br>
    until result does not change<br>
    return result &nbsp;&nbsp;<span style="opacity:0.55;">-- this is X⁺</span>
  </div>
</div>

<div v-click class="step-flow" style="margin-bottom:10px;">
  <div class="step-box" style="background:rgba(239,80,80,0.15);border-radius:8px;">
    <div class="step-num">1️⃣</div>
    <div class="step-label">Start</div>
    <div class="step-desc">result = X</div>
  </div>
  <div class="step-box" style="background:rgba(49,130,206,0.15);border-radius:8px;">
    <div class="step-num">2️⃣</div>
    <div class="step-label">Scan FDs</div>
    <div class="step-desc">Find A → B where A ⊆ result</div>
  </div>
  <div class="step-box" style="background:rgba(56,161,105,0.15);border-radius:8px;">
    <div class="step-num">3️⃣</div>
    <div class="step-label">Add B</div>
    <div class="step-desc">result = result ∪ B</div>
  </div>
  <div class="step-box" style="background:rgba(221,107,32,0.15);border-radius:8px;">
    <div class="step-num">4️⃣</div>
    <div class="step-label">Repeat</div>
    <div class="step-desc">Until no change</div>
  </div>
  <div class="step-box" style="background:rgba(159,122,234,0.15);border-radius:8px;">
    <div class="step-num">✅</div>
    <div class="step-label">Done</div>
    <div class="step-desc">result = X⁺</div>
  </div>
</div>

<div class="icon-list">

  <div v-click class="icon-row" style="background:rgba(56,161,105,0.08);">
    <div class="ico">🔑</div>
    <div class="body">
      <div class="ttl">Candidate Key Test</div>
      <div class="dsc">X is a <strong>super key</strong> if X⁺ = all attributes of R. X is a <strong>candidate key</strong> if X⁺ = R AND no proper subset of X has this property.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(214,158,46,0.08);">
    <div class="ico">📐</div>
    <div class="body">
      <div class="ttl">Minimal Cover (Canonical Cover)</div>
      <div class="dsc">A simplified equivalent set of FDs with no redundant FDs and no extraneous attributes — used to simplify normalization and dependency checking.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(239,80,80,0.08);">
    <div class="ico">⚖️</div>
    <div class="body">
      <div class="ttl">FD Equivalence</div>
      <div class="dsc">Two FD sets F and G are equivalent if F⁺ = G⁺ — i.e., every FD derivable from F is derivable from G and vice versa.</div>
    </div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Closure (X⁺) is used to: <strong>find candidate keys, check if an FD is implied, and compute minimal covers</strong> — it's the computational backbone of normalization theory.</div>
</div>

  </template>
</Slide2>