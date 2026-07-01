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

<Slide2 topic="B-Tree vs B+ Tree">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">B-Tree</span> vs <span class="highlight">B+ Tree</span></div>

<div v-click style="margin-bottom:10px;">
  <table class="cmp-table">
    <thead><tr style="background:rgba(255,255,255,0.07);">
      <th>Feature</th><th>B-Tree</th><th>B+ Tree</th>
    </tr></thead>
    <tbody>
      <tr><td>Data Storage</td><td>In <strong>all nodes</strong> (internal + leaf)</td><td>Only in <strong>leaf nodes</strong></td></tr>
      <tr><td>Internal Nodes</td><td>Contain keys + data pointers</td><td>Contain only routing keys</td></tr>
      <tr><td>Leaf Nodes</td><td>Not linked together</td><td><strong>Linked list</strong> for sequential access</td></tr>
      <tr><td>Range Queries</td><td>Slower — may need tree traversal back and forth</td><td>Fast — just follow leaf links</td></tr>
      <tr><td>Search Time</td><td>Can stop at internal node if key found</td><td>Always traverses to a leaf node</td></tr>
      <tr><td>Storage Efficiency</td><td>Less efficient — data scattered across levels</td><td>More efficient — more keys per internal node</td></tr>
      <tr><td>Usage</td><td>File systems (less common in RDBMS)</td><td><strong>Default RDBMS index</strong> (MySQL, PostgreSQL, Oracle)</td></tr>
    </tbody>
  </table>
</div>

<div class="two-col">

  <div v-click class="col-block" style="background:rgba(239,80,80,0.1);border:1px solid #ef5050;">
    <div class="tl-title" style="color:#fc8181;">🌲 B-Tree Structure</div>
    <div class="tl-desc" style="margin-top:5px;">Every node (internal or leaf) can hold both keys and data pointers/records. A successful search can terminate at any level of the tree, not just the leaves.</div>
  </div>

  <div v-click class="col-block" style="background:rgba(56,161,105,0.1);border:1px solid #38a169;">
    <div class="tl-title" style="color:#68d391;">🌳 B+ Tree Structure</div>
    <div class="tl-desc" style="margin-top:5px;">Internal nodes act purely as a navigation index. All actual data resides in leaves, which are linked sequentially — enabling efficient <code>BETWEEN</code> and range scans.</div>
  </div>

</div>

<div v-click class="icon-row" style="background:rgba(214,158,46,0.08);border-radius:8px;padding:8px 12px;">
  <div class="ico">💡</div>
  <div class="body">
    <div class="ttl">Why B+ Tree Wins in RDBMS</div>
    <div class="dsc">Higher fan-out (more keys per node since no data stored in internal nodes) → shorter tree height → fewer disk I/Os. Combined with linked leaves, B+ Tree is ideal for both point lookups and range scans.</div>
  </div>
</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Memory tip: <strong>B-Tree</strong> = data everywhere, search can end early. <strong>B+ Tree</strong> = data only in leaves, leaves linked — built for range queries and the standard in modern databases.</div>
</div>

  </template>
</Slide2>