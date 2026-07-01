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

<Slide2 topic="Introduction – Purpose of Database Systems">
  <template #content>
<div class="slide-h1" style="margin-bottom:12px;">What is a <span class="highlight">Database System?</span></div>

<div class="timeline">

  <div v-click class="tl-item">
    <div class="tl-dot" style="background:#ef5050;">1</div>
    <div class="tl-body">
      <div class="tl-title">Organized Storage</div>
      <div class="tl-desc">A database is a structured collection of interrelated data, managed to serve multiple applications efficiently without chaos.</div>
    </div>
  </div>
  <div class="tl-line"></div>

  <div v-click class="tl-item">
    <div class="tl-dot" style="background:#3182ce;">2</div>
    <div class="tl-body">
      <div class="tl-title">Avoid Redundancy</div>
      <div class="tl-desc">Eliminates data duplication by storing each piece of information exactly once, reducing inconsistency across records.</div>
    </div>
  </div>
  <div class="tl-line"></div>

  <div v-click class="tl-item">
    <div class="tl-dot" style="background:#38a169;">3</div>
    <div class="tl-body">
      <div class="tl-title">Data Security & Integrity</div>
      <div class="tl-desc">Restricts unauthorized access via roles/permissions and enforces constraints guaranteeing accuracy of stored data at all times.</div>
    </div>
  </div>
  <div class="tl-line"></div>

  <div v-click class="tl-item">
    <div class="tl-dot" style="background:#dd6b20;">4</div>
    <div class="tl-body">
      <div class="tl-title">Efficient & Concurrent Access</div>
      <div class="tl-desc">SQL provides fast retrieval; transaction control lets multiple users read/write simultaneously without conflict.</div>
    </div>
  </div>
  <div class="tl-line"></div>

  <div v-click class="tl-item">
    <div class="tl-dot" style="background:#9f7aea;">5</div>
    <div class="tl-body">
      <div class="tl-title">Crash Recovery</div>
      <div class="tl-desc">Ensures data remains consistent and recoverable even after system failures, using logs and checkpoints.</div>
    </div>
  </div>
  <div class="tl-line"></div>

  <div v-click class="tl-item">
    <div class="tl-dot" style="background:#d69e2e;">6</div>
    <div class="tl-body">
      <div class="tl-title">DBMS Software & Real-World Use</div>
      <div class="tl-desc">A DBMS manages, defines, and manipulates data. Banks, airlines, hospitals, and e-commerce all rely on it as their core backbone.</div>
    </div>
  </div>

</div>

<div v-click style="margin-top:10px;" class="callout callout-info">
  <div>Key idea: A DBMS separates <strong>physical data storage</strong> from <strong>logical data representation</strong>, shielding users from hardware-level complexity.</div>
</div>

  </template>
</Slide2>
