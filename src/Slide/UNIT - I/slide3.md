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

<Slide2 topic="View of Data">
  <template #content>
<div class="slide-h1" style="margin-bottom:12px;">Three-Level <span class="highlight">View of Data</span></div>

<div class="pyramid" style="margin-bottom:12px;">
  <div v-click class="pyr-level" style="width:55%;background:linear-gradient(90deg,#ef5050,#fc8181);">
     &nbsp; View Level &nbsp;— End-User Perspective
  </div>
  <div v-click class="pyr-level" style="width:75%;background:linear-gradient(90deg,#3182ce,#63b3ed);">
     &nbsp; Logical Level &nbsp;— Tables & Relationships
  </div>
  <div v-click class="pyr-level" style="width:95%;background:linear-gradient(90deg,#2d6a4f,#38a169);">
     &nbsp; Physical Level &nbsp;— Files, Indexes, Blocks on Disk
  </div>
</div>

<div class="two-col">

  <div v-click class="col-block" style="background:rgba(159,122,234,0.12);border:1px solid #9f7aea;">
    <div class="tl-title" style="color:#b794f4;margin-bottom:6px;"> Data Models</div>
    <div class="tl-desc">Formal frameworks describing data structure & constraints: <strong>Relational</strong>, E-R, Object-based, Semi-structured (XML/JSON).</div>
  </div>

  <div v-click class="col-block" style="background:rgba(214,158,46,0.12);border:1px solid #d69e2e;">
    <div class="tl-title" style="color:#ecc94b;margin-bottom:6px;"> Instance vs Schema</div>
    <div class="tl-desc"><strong>Schema</strong> = structure blueprint (rarely changes). <strong>Instance</strong> = actual snapshot of data at a point in time (changes constantly).</div>
  </div>

  <div v-click class="col-block" style="background:rgba(49,130,206,0.12);border:1px solid #3182ce;">
    <div class="tl-title" style="color:#63b3ed;margin-bottom:6px;">Relational Model</div>
    <div class="tl-desc">Most widely used — data in tables (relations) with rows (tuples) and columns (attributes). Foundation of SQL databases.</div>
  </div>

  <div v-click class="col-block" style="background:rgba(239,80,80,0.12);border:1px solid #ef5050;">
    <div class="tl-title" style="color:#fc8181;margin-bottom:6px;">Older Models</div>
    <div class="tl-desc"><strong>Hierarchical</strong> = tree (parent-child). <strong>Network</strong> = graph with pointer links. Both predate the relational model.</div>
  </div>

</div>

<div v-click style="margin-top:10px;" class="callout callout-info">
  <div>Abstraction principle: <strong>Users at the view level need not know</strong> how data is physically stored or even fully structured at the logical level.</div>
</div>

  </template>
</Slide2>
