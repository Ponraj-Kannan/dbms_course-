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

<Slide2 topic="Functional Dependencies">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">Functional Dependencies</span></div>

<div v-click style="margin-bottom:8px;">
  <div class="code-label" style="color:#63b3ed;">Notation & Example</div>
  <div class="code-strip" style="border-color:#3182ce;color:#fbd38d;">
    X → Y &nbsp;&nbsp;<span style="opacity:0.6;">("X determines Y" / "Y is functionally dependent on X")</span><br><br>
    <span style="opacity:0.6;">-- Example: Student table</span><br>
    Roll_No → Name, Dept &nbsp;&nbsp;<span style="opacity:0.6;">-- Roll_No uniquely determines Name & Dept</span><br>
    {Roll_No, Course_ID} → Grade &nbsp;&nbsp;<span style="opacity:0.6;">-- Composite determinant</span>
  </div>
</div>

<div class="badge-grid" style="margin-bottom:10px;">

  <div v-click class="badge-item" style="background:rgba(239,80,80,0.12);border:1px solid #ef5050;">
    <div class="badge-icon">🔑</div>
    <div class="badge-title" style="color:#fc8181;">Trivial FD</div>
    <div class="badge-text">Y is a subset of X. e.g. {Roll_No, Name} → Name. Always true, adds no information.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(49,130,206,0.12);border:1px solid #3182ce;">
    <div class="badge-icon">➕</div>
    <div class="badge-title" style="color:#63b3ed;">Non-Trivial FD</div>
    <div class="badge-text">Y is NOT a subset of X. e.g. Roll_No → Name. The useful, meaningful kind of dependency.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(56,161,105,0.12);border:1px solid #38a169;">
    <div class="badge-icon">🧩</div>
    <div class="badge-title" style="color:#68d391;">Full Functional Dependency</div>
    <div class="badge-text">Y depends on the WHOLE of X, not on any proper subset. Required for 2NF.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(221,107,32,0.12);border:1px solid #dd6b20;">
    <div class="badge-icon">🧷</div>
    <div class="badge-title" style="color:#f6ad55;">Partial Dependency</div>
    <div class="badge-text">Y depends on only PART of a composite key X. This violates 2NF.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(159,122,234,0.12);border:1px solid #9f7aea;">
    <div class="badge-icon">🔗</div>
    <div class="badge-title" style="color:#b794f4;">Transitive Dependency</div>
    <div class="badge-text">X → Y and Y → Z implies X → Z, where Y is not a key. This violates 3NF.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(214,158,46,0.12);border:1px solid #d69e2e;">
    <div class="badge-icon">🔄</div>
    <div class="badge-title" style="color:#ecc94b;">Multivalued Dependency</div>
    <div class="badge-text">X →→ Y means a value of X determines a SET of Y values, independent of other attributes. Relevant for 4NF.</div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Functional Dependencies are the <strong>core building block</strong> for normalization — every normal form (2NF, 3NF, BCNF, 4NF) is defined in terms of FDs.</div>
</div>

  </template>
</Slide2>

