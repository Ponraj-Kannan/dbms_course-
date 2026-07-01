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

<Slide2 topic="File Organization">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">File Organization</span></div>

<div v-click class="category-banner" style="background:linear-gradient(90deg,rgba(56,161,105,0.2),rgba(56,161,105,0.05));border:1px solid #38a169;">
  <div style="font-size:1.8rem;">🗄️</div>
  <div>
    <div class="cat-label" style="color:#68d391;">What is File Organization?</div>
    <div class="cat-desc">The method of <strong>physically arranging records</strong> in storage (disk blocks/pages) — directly impacts how efficiently records can be accessed, inserted, and deleted.</div>
  </div>
</div>

<div class="badge-grid" style="margin-bottom:10px;">

  <div v-click class="badge-item" style="background:rgba(239,80,80,0.12);border:1px solid #ef5050;">
    <div class="badge-icon">📋</div>
    <div class="badge-title" style="color:#fc8181;">Heap (Pile) File</div>
    <div class="badge-text">Records placed wherever there's space — insertion is fast (append), but search requires a full scan.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(49,130,206,0.12);border:1px solid #3182ce;">
    <div class="badge-icon">📊</div>
    <div class="badge-title" style="color:#63b3ed;">Sequential (Sorted) File</div>
    <div class="badge-text">Records stored in sorted order by a key field. Fast range queries, but insertion/deletion requires reorganization.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(56,161,105,0.12);border:1px solid #38a169;">
    <div class="badge-icon">🔢</div>
    <div class="badge-title" style="color:#68d391;">Hash File</div>
    <div class="badge-text">A hash function maps key values to specific buckets/blocks. Very fast equality search (O(1)), but poor for range queries.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(221,107,32,0.12);border:1px solid #dd6b20;">
    <div class="badge-icon">🌳</div>
    <div class="badge-title" style="color:#f6ad55;">Clustered File</div>
    <div class="badge-text">Records from related tables stored physically near each other based on a clustering attribute — speeds up join operations.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(159,122,234,0.12);border:1px solid #9f7aea;">
    <div class="badge-icon">📐</div>
    <div class="badge-title" style="color:#b794f4;">Fixed vs Variable Length Records</div>
    <div class="badge-text">Fixed-length records simplify addressing (offset = record_no × size). Variable-length need special markers/pointers for boundaries.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(214,158,46,0.12);border:1px solid #d69e2e;">
    <div class="badge-icon">🧱</div>
    <div class="badge-title" style="color:#ecc94b;">Blocks / Pages</div>
    <div class="badge-text">The basic unit of disk I/O. Records are packed into fixed-size blocks (e.g., 4KB/8KB) — minimizing block reads is key to performance.</div>
  </div>

</div>

<div class="icon-list">

  <div v-click class="icon-row" style="background:rgba(239,80,80,0.08);">
    <div class="ico">⚡</div>
    <div class="body">
      <div class="ttl">Choosing a File Organization</div>
      <div class="dsc">Depends on the dominant access pattern: <strong>point queries</strong> → hashing, <strong>range queries</strong> → sequential/sorted, <strong>frequent inserts</strong> → heap.</div>
    </div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>File organization is the <strong>physical layer of a DBMS</strong> — it directly determines the cost (I/O operations) of every query the optimizer needs to estimate.</div>
</div>

  </template>
</Slide2>
