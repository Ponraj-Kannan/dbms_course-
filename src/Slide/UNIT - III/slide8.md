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

<Slide2 topic="Join Dependency and 5NF">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">Join Dependency</span> & 5NF</div>

<div v-click class="category-banner" style="background:linear-gradient(90deg,rgba(159,122,234,0.2),rgba(159,122,234,0.05));border:1px solid #9f7aea;">
  <div style="font-size:1.8rem;">🔗</div>
  <div>
    <div class="cat-label" style="color:#b794f4;">What is a Join Dependency (JD)?</div>
    <div class="cat-desc">A relation R satisfies JD <strong>*(R1, R2, ..., Rn)</strong> if R = R1 ⋈ R2 ⋈ ... ⋈ Rn — i.e., R can be reconstructed by joining its projections without loss.</div>
  </div>
</div>

<div v-click style="margin-bottom:8px;">
  <div class="code-label" style="color:#b794f4;">5NF / PJNF Example</div>
  <div class="code-strip" style="border-color:#9f7aea;color:#fbd38d;">
    Supply(Supplier, Part, Project)<br><br>
    <span style="opacity:0.6;">-- Rule: if a supplier supplies a part,</span><br>
    <span style="opacity:0.6;">-- and that part is used in a project,</span><br>
    <span style="opacity:0.6;">-- and the supplier supplies that project,</span><br>
    <span style="opacity:0.6;">-- then supplier supplies that part to that project</span><br><br>
    <span style="opacity:0.6;">-- Decompose into:</span><br>
    SP(Supplier, Part), PJ(Part, Project), SJ(Supplier, Project)
  </div>
</div>

<div class="timeline" style="margin-bottom:8px;">

  <div v-click class="tl-item">
    <div class="tl-dot" style="background:#9f7aea;">5</div>
    <div class="tl-body">
      <div class="tl-title">Fifth Normal Form (5NF) / PJNF</div>
      <div class="tl-desc">Must be in 4NF AND have no join dependency that isn't implied by its candidate keys. Also called Project-Join Normal Form.</div>
    </div>
  </div>
  <div class="tl-line"></div>

  <div v-click class="tl-item">
    <div class="tl-dot" style="background:#dd6b20;">JD</div>
    <div class="tl-body">
      <div class="tl-title">Lossless Join Decomposition</div>
      <div class="tl-desc">A relation can be split into multiple tables and reconstructed exactly via natural joins — without producing extra spurious rows.</div>
    </div>
  </div>
  <div class="tl-line"></div>

  <div v-click class="tl-item">
    <div class="tl-dot" style="background:#3182ce;">3+</div>
    <div class="tl-body">
      <div class="tl-title">Why "Join" (Not Just Binary)</div>
      <div class="tl-desc">Unlike MVD (which leads to binary decomposition), JD may require decomposition into <strong>three or more</strong> relations to avoid redundancy.</div>
    </div>
  </div>
  <div class="tl-line"></div>

  <div v-click class="tl-item">
    <div class="tl-dot" style="background:#38a169;">⭐</div>
    <div class="tl-body">
      <div class="tl-title">5NF = Highest Practical Normal Form</div>
      <div class="tl-desc">Rarely needed in practice — most real-world databases stop at 3NF or BCNF. 5NF is mainly of theoretical and academic importance.</div>
    </div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Normalization journey: <strong>1NF → 2NF → 3NF → BCNF → 4NF → 5NF</strong>. Each level removes a specific type of redundancy/anomaly caused by FDs, MVDs, or JDs.</div>
</div>

  </template>
</Slide2>
