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

<Slide2 topic="Motivation for Normal Forms">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">Motivation</span> for Normal Forms</div>

<div v-click class="category-banner" style="background:linear-gradient(90deg,rgba(239,80,80,0.2),rgba(239,80,80,0.05));border:1px solid #ef5050;">
  <div style="font-size:1.8rem;">⚠️</div>
  <div>
    <div class="cat-label" style="color:#fc8181;">Why Normalize?</div>
    <div class="cat-desc">Poorly designed tables with redundant data lead to <strong>anomalies</strong> — problems that occur when inserting, updating, or deleting records.</div>
  </div>
</div>

<div class="two-col" style="margin-bottom:10px;">

  <div v-click class="col-block" style="background:rgba(239,80,80,0.1);border:1px solid #ef5050;">
    <div class="tl-title" style="color:#fc8181;">➕ Insertion Anomaly</div>
    <div class="tl-desc" style="margin-top:5px;">Cannot insert data about one entity without also having data about another. Example: can't add a new course unless a student is enrolled in it.</div>
  </div>

  <div v-click class="col-block" style="background:rgba(49,130,206,0.1);border:1px solid #3182ce;">
    <div class="tl-title" style="color:#63b3ed;">🗑️ Deletion Anomaly</div>
    <div class="tl-desc" style="margin-top:5px;">Deleting one piece of information unintentionally removes other useful data. Example: deleting the last student of a dept also deletes dept info.</div>
  </div>

  <div v-click class="col-block" style="background:rgba(56,161,105,0.1);border:1px solid #38a169;">
    <div class="tl-title" style="color:#68d391;">✏️ Update Anomaly</div>
    <div class="tl-desc" style="margin-top:5px;">The same data is stored in multiple rows — updating it requires changing every occurrence. Missing one causes inconsistency.</div>
  </div>

  <div v-click class="col-block" style="background:rgba(221,107,32,0.1);border:1px solid #dd6b20;">
    <div class="tl-title" style="color:#f6ad55;">🔁 Data Redundancy</div>
    <div class="tl-desc" style="margin-top:5px;">Same information repeated unnecessarily across rows — wastes storage and increases the risk of inconsistent data.</div>
  </div>

</div>

<div class="icon-list">

  <div v-click class="icon-row" style="background:rgba(159,122,234,0.08);">
    <div class="ico">🧩</div>
    <div class="body">
      <div class="ttl">What is Normalization?</div>
      <div class="dsc">A step-by-step, reversible process of organizing data into tables to <strong>eliminate redundancy</strong> and ensure data dependencies make sense (each fact stored once).</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(214,158,46,0.08);">
    <div class="ico">📐</div>
    <div class="body">
      <div class="ttl">Normal Forms</div>
      <div class="dsc">A series of progressively stricter rules: <strong>1NF → 2NF → 3NF → BCNF → 4NF → 5NF</strong>. Each level builds on and assumes the previous one.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(56,161,105,0.08);">
    <div class="ico">⚖️</div>
    <div class="body">
      <div class="ttl">Trade-off: Normalization vs Performance</div>
      <div class="dsc">More normalization = less redundancy but more joins. Sometimes <strong>denormalization</strong> is used deliberately for read-heavy reporting systems.</div>
    </div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Normalization is guided by <strong>functional dependencies</strong> — understanding how attributes depend on each other is the foundation for every normal form.</div>
</div>

  </template>
</Slide2>
