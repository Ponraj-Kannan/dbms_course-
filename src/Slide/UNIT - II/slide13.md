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

<Slide2 topic="Mapping ER Model to Relational Model">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">Mapping ER</span> to Relational Model</div>

<div class="timeline" style="margin-bottom:10px;">

  <div v-click class="tl-item">
    <div class="tl-dot" style="background:#ef5050;">1</div>
    <div class="tl-body">
      <div class="tl-title">Strong Entity → Table</div>
      <div class="tl-desc">Each strong entity becomes a table. Attributes become columns. Key attribute becomes the primary key.</div>
    </div>
  </div>
  <div class="tl-line"></div>

  <div v-click class="tl-item">
    <div class="tl-dot" style="background:#3182ce;">2</div>
    <div class="tl-body">
      <div class="tl-title">Weak Entity → Table with FK</div>
      <div class="tl-desc">Weak entity becomes a table. Its primary key = partial key + foreign key of the owner (strong entity) table.</div>
    </div>
  </div>
  <div class="tl-line"></div>

  <div v-click class="tl-item">
    <div class="tl-dot" style="background:#38a169;">3</div>
    <div class="tl-body">
      <div class="tl-title">1:1 Relationship → FK in either table</div>
      <div class="tl-desc">Add foreign key in the table with total participation. Or merge both into one table if both are totally participating.</div>
    </div>
  </div>
  <div class="tl-line"></div>

  <div v-click class="tl-item">
    <div class="tl-dot" style="background:#dd6b20;">4</div>
    <div class="tl-body">
      <div class="tl-title">1:N Relationship → FK on N-side</div>
      <div class="tl-desc">Add foreign key in the table on the "many" side that references the primary key on the "one" side.</div>
    </div>
  </div>
  <div class="tl-line"></div>

  <div v-click class="tl-item">
    <div class="tl-dot" style="background:#9f7aea;">5</div>
    <div class="tl-body">
      <div class="tl-title">M:N Relationship → Junction Table</div>
      <div class="tl-desc">Create a new bridge/junction table with foreign keys from both entities as composite primary key. Relationship attributes go here too.</div>
    </div>
  </div>
  <div class="tl-line"></div>

  <div v-click class="tl-item">
    <div class="tl-dot" style="background:#d69e2e;">6</div>
    <div class="tl-body">
      <div class="tl-title">Multivalued Attribute → Separate Table</div>
      <div class="tl-desc">Create a separate table with the multivalued attribute + FK to the original entity. Composite PK = FK + attribute value.</div>
    </div>
  </div>

</div>

<div v-click>
  <table class="cmp-table">
    <thead><tr style="background:rgba(255,255,255,0.07);">
      <th>ER Concept</th><th>Maps To</th>
    </tr></thead>
    <tbody>
      <tr><td>Strong Entity</td><td>Table with PK</td></tr>
      <tr><td>Weak Entity</td><td>Table with composite PK (partial key + owner FK)</td></tr>
      <tr><td>Composite Attribute</td><td>Separate columns for each component</td></tr>
      <tr><td>Derived Attribute</td><td>Not stored — computed in queries</td></tr>
      <tr><td>Specialization (disjoint)</td><td>One table per subclass OR one merged table with type column</td></tr>
    </tbody>
  </table>
</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Mapping is a <strong>systematic, rule-based process</strong>. Follow the 7 steps in order — every ER construct has a well-defined relational equivalent.</div>
</div>

  </template>
</Slide2>
