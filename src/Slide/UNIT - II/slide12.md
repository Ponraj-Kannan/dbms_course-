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

<Slide2 topic="Extended ER Features">
  <template #content>
<div class="slide-h1" style="margin-bottom:12px;"><span class="highlight">Extended ER</span> Features</div>

<div class="badge-grid" style="margin-bottom:10px;">

  <div v-click class="badge-item" style="background:rgba(239,80,80,0.12);border:1px solid #ef5050;">
    <div class="badge-icon">🔼</div>
    <div class="badge-title" style="color:#fc8181;">Generalization</div>
    <div class="badge-text">Bottom-up: combine similar entities into a higher-level superclass. e.g. Car + Truck → Vehicle.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(49,130,206,0.12);border:1px solid #3182ce;">
    <div class="badge-icon">🔽</div>
    <div class="badge-title" style="color:#63b3ed;">Specialization</div>
    <div class="badge-text">Top-down: split a general entity into specialized subclasses with extra attributes. e.g. Person → Student, Employee.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(56,161,105,0.12);border:1px solid #38a169;">
    <div class="badge-icon">🧬</div>
    <div class="badge-title" style="color:#68d391;">Inheritance</div>
    <div class="badge-text">Subclass inherits all attributes and relationships of the superclass. Subclass adds its own specific attributes.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(221,107,32,0.12);border:1px solid #dd6b20;">
    <div class="badge-icon">🔀</div>
    <div class="badge-title" style="color:#f6ad55;">Disjoint Constraint</div>
    <div class="badge-text">An entity can belong to only ONE subclass at a time (disjoint). Shown as "d" in the ISA triangle.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(159,122,234,0.12);border:1px solid #9f7aea;">
    <div class="badge-icon">🔗</div>
    <div class="badge-title" style="color:#b794f4;">Overlapping</div>
    <div class="badge-text">An entity can belong to MULTIPLE subclasses simultaneously. Shown as "o" in the ISA triangle.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(214,158,46,0.12);border:1px solid #d69e2e;">
    <div class="badge-icon">📦</div>
    <div class="badge-title" style="color:#ecc94b;">Aggregation</div>
    <div class="badge-text">Treats a relationship as a higher-level entity. Used when a relationship needs to participate in another relationship.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(239,80,80,0.12);border:1px solid #ef5050;">
    <div class="badge-icon">✅</div>
    <div class="badge-title" style="color:#fc8181;">Total Specialization</div>
    <div class="badge-text">Every superclass entity MUST belong to at least one subclass. Shown with a double line from entity to ISA.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(49,130,206,0.12);border:1px solid #3182ce;">
    <div class="badge-icon">❓</div>
    <div class="badge-title" style="color:#63b3ed;">Partial Specialization</div>
    <div class="badge-text">Some superclass entities may not belong to any subclass. Shown with a single line — optional subclass membership.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(56,161,105,0.12);border:1px solid #38a169;">
    <div class="badge-icon">🔺</div>
    <div class="badge-title" style="color:#68d391;">ISA Hierarchy</div>
    <div class="badge-text">The "is-a" triangle symbol in EER diagrams represents the specialization/generalization link between superclass and subclasses.</div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Extended ER adds <strong>OOP-style concepts</strong> (inheritance, specialization) to the basic ER model, making it suitable for modelling complex real-world hierarchies.</div>
</div>

  </template>
</Slide2>
