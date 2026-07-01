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

<Slide2 topic="Armstrong's Axioms for Functional Dependencies">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">Armstrong's Axioms</span> for FDs</div>

<div v-click class="category-banner" style="background:linear-gradient(90deg,rgba(56,161,105,0.2),rgba(56,161,105,0.05));border:1px solid #38a169;">
  <div style="font-size:1.8rem;">📏</div>
  <div>
    <div class="cat-label" style="color:#68d391;">What are Armstrong's Axioms?</div>
    <div class="cat-desc">A set of <strong>sound and complete inference rules</strong> used to derive (infer) all functional dependencies logically implied by a given set of FDs.</div>
  </div>
</div>

<div class="num-list" style="margin-bottom:10px;">

  <div v-click class="num-item" style="background:rgba(239,80,80,0.08);">
    <div class="num-badge" style="background:#ef5050;color:#fff;">R1</div>
    <div><div class="tl-title">Reflexivity (Trivial Rule)</div><div class="tl-desc">If Y ⊆ X, then X → Y. Example: {Roll_No, Name} → Roll_No. Always holds true trivially.</div></div>
  </div>

  <div v-click class="num-item" style="background:rgba(49,130,206,0.08);">
    <div class="num-badge" style="background:#3182ce;color:#fff;">R2</div>
    <div><div class="tl-title">Augmentation</div><div class="tl-desc">If X → Y, then XZ → YZ for any Z. Example: if Roll_No → Name, then {Roll_No, Dept} → {Name, Dept}.</div></div>
  </div>

  <div v-click class="num-item" style="background:rgba(56,161,105,0.08);">
    <div class="num-badge" style="background:#38a169;color:#fff;">R3</div>
    <div><div class="tl-title">Transitivity</div><div class="tl-desc">If X → Y and Y → Z, then X → Z. Example: if Roll_No → Dept and Dept → HOD, then Roll_No → HOD.</div></div>
  </div>

  <div v-click class="num-item" style="background:rgba(221,107,32,0.08);">
    <div class="num-badge" style="background:#dd6b20;color:#fff;">D1</div>
    <div><div class="tl-title">Union (Derived)</div><div class="tl-desc">If X → Y and X → Z, then X → YZ. Combines two dependencies with the same determinant into one.</div></div>
  </div>

  <div v-click class="num-item" style="background:rgba(159,122,234,0.08);">
    <div class="num-badge" style="background:#9f7aea;color:#fff;">D2</div>
    <div><div class="tl-title">Decomposition (Derived)</div><div class="tl-desc">If X → YZ, then X → Y and X → Z. The reverse of union — splits a combined dependency into parts.</div></div>
  </div>

  <div v-click class="num-item" style="background:rgba(214,158,46,0.08);">
    <div class="num-badge" style="background:#d69e2e;color:#fff;">D3</div>
    <div><div class="tl-title">Pseudo-transitivity (Derived)</div><div class="tl-desc">If X → Y and YZ → W, then XZ → W. Useful for proving more complex FD implications.</div></div>
  </div>

</div>

<div v-click>
  <table class="cmp-table">
    <thead><tr style="background:rgba(255,255,255,0.07);">
      <th>Term</th><th>Meaning</th>
    </tr></thead>
    <tbody>
      <tr><td>Attribute Closure (X⁺)</td><td>Set of all attributes functionally determined by X using the axioms</td></tr>
      <tr><td>Sound</td><td>Rules never derive a false/incorrect FD</td></tr>
      <tr><td>Complete</td><td>Rules can derive every FD logically implied by the original set</td></tr>
    </tbody>
  </table>
</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>The 3 basic rules (<strong>Reflexivity, Augmentation, Transitivity</strong>) are sufficient — Union, Decomposition, and Pseudo-transitivity can all be derived from them.</div>
</div>

  </template>
</Slide2>
