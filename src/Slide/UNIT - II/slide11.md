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

<Slide2 topic="Design Issues of ER Model">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;">Design Issues of <span class="highlight">ER Model</span></div>

<div class="two-col" style="margin-bottom:10px;">

  <div v-click class="col-block" style="background:rgba(239,80,80,0.1);border:1px solid #ef5050;">
    <div class="tl-title" style="color:#fc8181;margin-bottom:6px;">⚠️ Entity vs Attribute</div>
    <div class="tl-desc">Should "phone number" be an attribute or an entity? If it has its own properties or multiple values, model it as an entity or multivalued attribute.</div>
  </div>

  <div v-click class="col-block" style="background:rgba(49,130,206,0.1);border:1px solid #3182ce;">
    <div class="tl-title" style="color:#63b3ed;margin-bottom:6px;">⚠️ Entity vs Relationship</div>
    <div class="tl-desc">If a relationship has its own attributes (e.g., Enrollment has grade, date), it may be better modelled as an entity — called an <strong>associative entity</strong>.</div>
  </div>

</div>

<div class="num-list">

  <div v-click class="num-item" style="background:rgba(56,161,105,0.08);">
    <div class="num-badge" style="background:#38a169;color:#fff;">1</div>
    <div><div class="tl-title">Binary vs Ternary Relationships</div><div class="tl-desc">Binary relationships involve 2 entities. Ternary involve 3 (e.g., Doctor prescribes Medicine to Patient). Avoid higher-arity when binary suffices.</div></div>
  </div>

  <div v-click class="num-item" style="background:rgba(221,107,32,0.08);">
    <div class="num-badge" style="background:#dd6b20;color:#fff;">2</div>
    <div><div class="tl-title">Placement of Attributes in Relationships</div><div class="tl-desc">Relationship attributes (like "grade" in Enrollment) should be in the relationship, not in either entity — they describe the association itself.</div></div>
  </div>

  <div v-click class="num-item" style="background:rgba(159,122,234,0.08);">
    <div class="num-badge" style="background:#9f7aea;color:#fff;">3</div>
    <div><div class="tl-title">Weak Entities — When to Use</div><div class="tl-desc">Use weak entities only when the object truly cannot exist without its owner (e.g., Loan_Payment depends on Loan). Avoid overusing them.</div></div>
  </div>

  <div v-click class="num-item" style="background:rgba(214,158,46,0.08);">
    <div class="num-badge" style="background:#d69e2e;color:#fff;">4</div>
    <div><div class="tl-title">Avoiding Redundancy</div><div class="tl-desc">Don't repeat the same information across entities or relationships. Redundancy leads to update anomalies and inconsistency in the relational model.</div></div>
  </div>

  <div v-click class="num-item" style="background:rgba(239,80,80,0.08);">
    <div class="num-badge" style="background:#ef5050;color:#fff;">5</div>
    <div><div class="tl-title">Self-Referencing Relationships</div><div class="tl-desc">An entity can relate to itself — called a recursive relationship. Example: Employee <em>manages</em> Employee (manager–subordinate hierarchy).</div></div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Good ER design = <strong>minimal redundancy + accurate cardinality + correct entity/attribute distinction</strong>. Mistakes here propagate into every table in your database.</div>
</div>

  </template>
</Slide2>

