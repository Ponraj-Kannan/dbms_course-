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

<Slide2 topic="Keys in Database">
  <template #content>
<div class="slide-h1" style="margin-bottom:12px;">Types of <span class="highlight">Keys</span> in DBMS</div>

<div class="badge-grid">

  <div v-click class="badge-item" style="background:rgba(239,80,80,0.12);border:1px solid #ef5050;">
    <div class="badge-icon">🔑</div>
    <div class="badge-title" style="color:#fc8181;">Super Key</div>
    <div class="badge-text">Any attribute set that uniquely identifies a tuple. May contain extra redundant attributes.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(49,130,206,0.12);border:1px solid #3182ce;">
    <div class="badge-icon">🗝️</div>
    <div class="badge-title" style="color:#63b3ed;">Candidate Key</div>
    <div class="badge-text">Minimal super key — no subset alone can identify a tuple. Multiple can exist per table.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(56,161,105,0.12);border:1px solid #38a169;">
    <div class="badge-icon">👑</div>
    <div class="badge-title" style="color:#68d391;">Primary Key</div>
    <div class="badge-text">Chosen candidate key. Must be UNIQUE and NOT NULL. Exactly one per table.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(221,107,32,0.12);border:1px solid #dd6b20;">
    <div class="badge-icon">🔗</div>
    <div class="badge-title" style="color:#f6ad55;">Foreign Key</div>
    <div class="badge-text">References another table's primary key. Enforces referential integrity between relations.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(159,122,234,0.12);border:1px solid #9f7aea;">
    <div class="badge-icon">🌿</div>
    <div class="badge-title" style="color:#b794f4;">Alternate Key</div>
    <div class="badge-text">Candidate keys not chosen as primary. Still unique identifiers — ignored but valid.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(214,158,46,0.12);border:1px solid #d69e2e;">
    <div class="badge-icon">🧩</div>
    <div class="badge-title" style="color:#ecc94b;">Composite Key</div>
    <div class="badge-text">Two or more attributes together form the key. Neither attribute alone is sufficient.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(239,80,80,0.12);border:1px solid #ef5050;">
    <div class="badge-icon">🆔</div>
    <div class="badge-title" style="color:#fc8181;">Surrogate Key</div>
    <div class="badge-text">System-generated artificial key (auto-increment ID). No real-world meaning. Very common.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(49,130,206,0.12);border:1px solid #3182ce;">
    <div class="badge-icon">✅</div>
    <div class="badge-title" style="color:#63b3ed;">Unique Key</div>
    <div class="badge-text">Ensures column uniqueness but allows one NULL. Like a primary key with relaxed null rules.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(56,161,105,0.12);border:1px solid #38a169;">
    <div class="badge-icon">🔍</div>
    <div class="badge-title" style="color:#68d391;">Entity Integrity</div>
    <div class="badge-text">Rule: primary key attributes must never be NULL. Every row must be fully and uniquely identifiable.</div>
  </div>

</div>

<div v-click style="margin-top:10px;" class="callout callout-info">
  <div>Key hierarchy: <strong>Super Key ⊇ Candidate Key ⊇ Primary Key</strong>. Foreign keys are the glue that connects related tables in a relational database.</div>
</div>

  </template>
</Slide2>
