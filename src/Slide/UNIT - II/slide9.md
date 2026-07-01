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

<Slide2 topic="Entity Relationship Model">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">Entity Relationship</span> Model</div>

<div v-click class="category-banner" style="background:linear-gradient(90deg,rgba(56,161,105,0.2),rgba(56,161,105,0.05));border:1px solid #38a169;">
  <div style="font-size:1.8rem;">🗺️</div>
  <div>
    <div class="cat-label" style="color:#68d391;">What is the ER Model?</div>
    <div class="cat-desc">A <strong>high-level conceptual data model</strong> used in database design. Describes real-world objects (entities), their properties (attributes), and how they relate.</div>
  </div>
</div>

<div class="two-col" style="margin-bottom:8px;">

  <div v-click class="col-block" style="background:rgba(239,80,80,0.1);border:1px solid #ef5050;">
    <div class="tl-title" style="color:#fc8181;">🟦 Entity</div>
    <div class="tl-desc" style="margin-top:5px;">A real-world object or concept distinguishable from others. Represented as a <strong>rectangle</strong> in ER diagram. Example: Student, Course, Employee.</div>
  </div>

  <div v-click class="col-block" style="background:rgba(49,130,206,0.1);border:1px solid #3182ce;">
    <div class="tl-title" style="color:#63b3ed;">🔷 Attribute</div>
    <div class="tl-desc" style="margin-top:5px;">Property of an entity. Represented as an <strong>ellipse</strong>. Types: Simple, Composite, Multivalued, Derived. Example: Name, Age, Phone.</div>
  </div>

  <div v-click class="col-block" style="background:rgba(56,161,105,0.1);border:1px solid #38a169;">
    <div class="tl-title" style="color:#68d391;">🔸 Relationship</div>
    <div class="tl-desc" style="margin-top:5px;">Association between entities. Represented as a <strong>diamond</strong>. Example: Student <em>enrolls in</em> Course. Can have attributes too.</div>
  </div>

  <div v-click class="col-block" style="background:rgba(221,107,32,0.1);border:1px solid #dd6b20;">
    <div class="tl-title" style="color:#f6ad55;">🔑 Key Attribute</div>
    <div class="tl-desc" style="margin-top:5px;">Attribute that uniquely identifies an entity. Shown with an <strong>underlined ellipse</strong>. Example: Student_ID, EmpNo. Maps to primary key.</div>
  </div>

</div>

<div class="icon-list">

  <div v-click class="icon-row" style="background:rgba(159,122,234,0.08);">
    <div class="ico">1️⃣</div>
    <div class="body">
      <div class="ttl">Cardinality — 1:1, 1:N, M:N</div>
      <div class="dsc">Defines how many instances of one entity relate to another. 1:1 (one person–one passport), 1:N (dept–many employees), M:N (students–courses).</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(214,158,46,0.08);">
    <div class="ico">👻</div>
    <div class="body">
      <div class="ttl">Weak Entity</div>
      <div class="dsc">An entity that cannot be uniquely identified by its own attributes alone — depends on a strong entity. Shown with a <strong>double rectangle</strong>. Example: Dependent of Employee.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(239,80,80,0.08);">
    <div class="ico">📦</div>
    <div class="body">
      <div class="ttl">Participation Constraint</div>
      <div class="dsc"><strong>Total participation</strong> (double line) — every entity must participate. <strong>Partial participation</strong> (single line) — some may not participate in the relationship.</div>
    </div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>The ER Model is a <strong>design tool, not a storage model</strong>. It is converted to a relational schema (tables) for actual implementation in an RDBMS.</div>
</div>

  </template>
</Slide2>
