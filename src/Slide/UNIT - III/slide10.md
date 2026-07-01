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

<Slide2 topic="Indexing and B+ Tree">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">Indexing</span> and B+ Tree</div>

<div v-click class="category-banner" style="background:linear-gradient(90deg,rgba(49,130,206,0.2),rgba(49,130,206,0.05));border:1px solid #3182ce;">
  <div style="font-size:1.8rem;">📑</div>
  <div>
    <div class="cat-label" style="color:#63b3ed;">What is an Index?</div>
    <div class="cat-desc">A data structure that <strong>speeds up data retrieval</strong> at the cost of extra storage and slower writes — similar to a book's index pointing to page numbers.</div>
  </div>
</div>

<div class="tab-strip" style="margin-bottom:8px;">

  <div v-click class="tab-item" style="background:rgba(239,80,80,0.1);border-left:3px solid #ef5050;">
    <div class="tab-key" style="color:#fc8181;">Primary Index</div>
    <div class="tab-val">Built on the primary key. The data file itself is sorted by this key — also called a clustering index.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(49,130,206,0.1);border-left:3px solid #3182ce;">
    <div class="tab-key" style="color:#63b3ed;">Secondary Index</div>
    <div class="tab-val">Built on a non-key (non-ordering) field. Data file is NOT sorted by this field — requires an extra level of indirection.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(56,161,105,0.1);border-left:3px solid #38a169;">
    <div class="tab-key" style="color:#68d391;">Dense Index</div>
    <div class="tab-val">An index entry exists for EVERY search key value in the data file — larger but always finds a direct pointer.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(221,107,32,0.1);border-left:3px solid #dd6b20;">
    <div class="tab-key" style="color:#f6ad55;">Sparse Index</div>
    <div class="tab-val">An index entry exists only for SOME records (e.g., one per block). Smaller index, but requires a scan within the block.</div>
  </div>

</div>

<div v-click style="margin-bottom:8px;">
  <div class="step-flow">
    <div class="step-box" style="background:rgba(159,122,234,0.15);border-radius:8px;">
      <div class="step-num">🌳</div>
      <div class="step-label">B+ Tree</div>
      <div class="step-desc">Balanced multi-way tree</div>
    </div>
    <div class="step-box" style="background:rgba(214,158,46,0.15);border-radius:8px;">
      <div class="step-num">📂</div>
      <div class="step-label">Internal Nodes</div>
      <div class="step-desc">Only routing keys, no data</div>
    </div>
    <div class="step-box" style="background:rgba(56,161,105,0.15);border-radius:8px;">
      <div class="step-num">🍃</div>
      <div class="step-label">Leaf Nodes</div>
      <div class="step-desc">Hold actual data pointers</div>
    </div>
    <div class="step-box" style="background:rgba(239,80,80,0.15);border-radius:8px;">
      <div class="step-num">🔗</div>
      <div class="step-label">Linked Leaves</div>
      <div class="step-desc">Sequential range scans</div>
    </div>
  </div>
</div>

<div class="icon-list">

  <div v-click class="icon-row" style="background:rgba(159,122,234,0.08);">
    <div class="ico">⚖️</div>
    <div class="body">
      <div class="ttl">B+ Tree — Always Balanced</div>
      <div class="dsc">All leaf nodes are at the <strong>same depth</strong>, guaranteeing O(log n) search, insertion, and deletion — regardless of which key is searched.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(56,161,105,0.08);">
    <div class="ico">🍃</div>
    <div class="body">
      <div class="ttl">Data Only in Leaves</div>
      <div class="dsc">Unlike B-Tree, B+ Tree stores actual records (or pointers) <strong>only in leaf nodes</strong>. Internal nodes only guide the search — making range queries fast via linked leaves.</div>
    </div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>B+ Trees are the <strong>default index structure in almost all RDBMS</strong> (MySQL InnoDB, PostgreSQL, Oracle) — optimized for both equality and range queries.</div>
</div>

  </template>
</Slide2>
