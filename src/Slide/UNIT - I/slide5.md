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

<Slide2 topic="Database Schema">
  <template #content>
<div class="slide-h1" style="margin-bottom:12px;">Understanding <span class="highlight">Database Schema</span></div>

<div class="tab-strip">

  <div v-click class="tab-item" style="background:rgba(239,80,80,0.1);border-left:3px solid #ef5050;">
    <div class="tab-key" style="color:#fc8181;"> Schema</div>
    <div class="tab-val">Overall blueprint of the database — defines tables, columns, data types, and constraints. Like an architect's floor plan.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(49,130,206,0.1);border-left:3px solid #3182ce;">
    <div class="tab-key" style="color:#63b3ed;"> Physical Schema</div>
    <div class="tab-val">How data is actually stored on disk — file organization, indexes, storage structures. Invisible to most developers.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(56,161,105,0.1);border-left:3px solid #38a169;">
    <div class="tab-key" style="color:#68d391;"> Logical Schema</div>
    <div class="tab-val">The overall logical structure — tables and their relationships. This is what application programmers primarily interact with.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(221,107,32,0.1);border-left:3px solid #dd6b20;">
    <div class="tab-key" style="color:#f6ad55;"> Subschema</div>
    <div class="tab-val">A user-specific portion of the logical schema (a view). Different users can be shown only the data relevant to their role.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(159,122,234,0.1);border-left:3px solid #9f7aea;">
    <div class="tab-key" style="color:#b794f4;"> Instance</div>
    <div class="tab-val">The actual snapshot of data at a given moment. Schema is fixed; instances change with every INSERT, UPDATE, or DELETE.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(214,158,46,0.1);border-left:3px solid #d69e2e;">
    <div class="tab-key" style="color:#ecc94b;"> Independence</div>
    <div class="tab-val"><strong>Physical independence:</strong> change storage without touching the app. <strong>Logical independence:</strong> add tables without rewriting queries.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(49,130,206,0.1);border-left:3px solid #3182ce;">
    <div class="tab-key" style="color:#63b3ed;"> DDL Commands</div>
    <div class="tab-val">Schemas are built with Data Definition Language: CREATE TABLE, ALTER TABLE, DROP TABLE.</div>
  </div>

</div>

<div v-click style="margin-top:10px;" class="callout callout-info">
  <div>Remember: <strong>Schema = Structure (blueprint)</strong> | <strong>Instance = Snapshot of data at a point in time</strong>. One schema, many instances over time.</div>
</div>

  </template>
</Slide2>