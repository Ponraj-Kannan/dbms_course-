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

<Slide2 topic="Database Architecture">
  <template #content>
<div class="slide-h1" style="margin-bottom:12px;">Database <span class="highlight">Architecture</span></div>

<div v-click class="step-flow" style="margin-bottom:12px;">
  <div class="step-box" style="background:rgba(239,80,80,0.15);border-radius:8px;">
    <div class="step-num">🖥️</div>
    <div class="step-label">Client / UI</div>
    <div class="step-desc">User sends SQL query</div>
  </div>
  <div class="step-box" style="background:rgba(49,130,206,0.15);border-radius:8px;">
    <div class="step-num">⚙️</div>
    <div class="step-label">App Server</div>
    <div class="step-desc">Business logic layer</div>
  </div>
  <div class="step-box" style="background:rgba(56,161,105,0.15);border-radius:8px;">
    <div class="step-num">🔍</div>
    <div class="step-label">Query Processor</div>
    <div class="step-desc">Parse & optimize</div>
  </div>
  <div class="step-box" style="background:rgba(159,122,234,0.15);border-radius:8px;">
    <div class="step-num">🔄</div>
    <div class="step-label">Transaction Mgr</div>
    <div class="step-desc">ACID enforcement</div>
  </div>
  <div class="step-box" style="background:rgba(214,158,46,0.15);border-radius:8px;">
    <div class="step-num">💾</div>
    <div class="step-label">Storage Mgr</div>
    <div class="step-desc">Disk I/O & buffers</div>
  </div>
</div>

<div class="icon-list">

  <div v-click class="icon-row" style="background:rgba(239,80,80,0.08);">
    <div class="ico">🏛️</div>
    <div class="body">
      <div class="ttl">Two-Tier Architecture</div>
      <div class="dsc">Client communicates directly with the DB server. Fast but tightly coupled — limited scalability for large apps.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(49,130,206,0.08);">
    <div class="ico">🔗</div>
    <div class="body">
      <div class="ttl">Three-Tier Architecture</div>
      <div class="dsc">Client → App Server → DB Server. Separates presentation, business logic, and data — the modern enterprise standard.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(56,161,105,0.08);">
    <div class="ico">📡</div>
    <div class="body">
      <div class="ttl">Distributed & Cloud Architecture</div>
      <div class="dsc">Data spans multiple machines or cloud nodes (AWS RDS, Google Cloud SQL). Improves availability, fault tolerance, and global reach.</div>
    </div>
  </div>

</div>

<div v-click style="margin-top:10px;" class="callout callout-info">
  <div>Most enterprise systems today use a <strong>three-tier architecture</strong> to separate concerns and enable independent scaling of each layer.</div>
</div>

  </template>
</Slide2>
