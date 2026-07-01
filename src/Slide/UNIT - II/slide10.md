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

<Slide2 topic="ER Constraints & ER Diagram">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;">ER <span class="highlight">Constraints</span> & ER Diagram</div>

<div v-click style="margin-bottom:8px;">
  <table class="cmp-table">
    <thead><tr style="background:rgba(255,255,255,0.07);">
      <th>ER Symbol</th><th>Shape</th><th>Represents</th><th>Example</th>
    </tr></thead>
    <tbody>
      <tr><td><strong style="color:#fc8181;">Entity</strong></td><td>Rectangle □</td><td>Real-world object</td><td>Student, Employee</td></tr>
      <tr><td><strong style="color:#63b3ed;">Attribute</strong></td><td>Ellipse ○</td><td>Property of entity</td><td>Name, Age</td></tr>
      <tr><td><strong style="color:#68d391;">Key Attribute</strong></td><td>Underlined ○</td><td>Unique identifier</td><td>StudentID</td></tr>
      <tr><td><strong style="color:#f6ad55;">Multivalued</strong></td><td>Double ellipse ◎</td><td>Multiple values</td><td>Phone numbers</td></tr>
      <tr><td><strong style="color:#b794f4;">Derived</strong></td><td>Dashed ellipse</td><td>Computed from others</td><td>Age from DOB</td></tr>
      <tr><td><strong style="color:#ecc94b;">Relationship</strong></td><td>Diamond ◇</td><td>Association</td><td>Enrolls, Works_In</td></tr>
      <tr><td><strong style="color:#fc8181;">Weak Entity</strong></td><td>Double rectangle</td><td>Depends on strong entity</td><td>Dependent</td></tr>
    </tbody>
  </table>
</div>

<div class="tab-strip">

  <div v-click class="tab-item" style="background:rgba(239,80,80,0.1);border-left:3px solid #ef5050;">
    <div class="tab-key" style="color:#fc8181;">1:1 Mapping</div>
    <div class="tab-val">One entity in A relates to exactly one in B. Example: Employee ↔ Passport. Rare in practice.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(49,130,206,0.1);border-left:3px solid #3182ce;">
    <div class="tab-key" style="color:#63b3ed;">1:N Mapping</div>
    <div class="tab-val">One entity in A relates to many in B. Example: Department → Employees. Most common relationship type.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(56,161,105,0.1);border-left:3px solid #38a169;">
    <div class="tab-key" style="color:#68d391;">M:N Mapping</div>
    <div class="tab-val">Many in A relate to many in B. Example: Student ↔ Course. Requires a junction/bridge table in relational mapping.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(221,107,32,0.1);border-left:3px solid #dd6b20;">
    <div class="tab-key" style="color:#f6ad55;">Total Participation</div>
    <div class="tab-val">Every entity MUST participate in the relationship (double line). Translates to NOT NULL foreign key constraint.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(159,122,234,0.1);border-left:3px solid #9f7aea;">
    <div class="tab-key" style="color:#b794f4;">Partial Participation</div>
    <div class="tab-val">Some entities may or may not participate (single line). Translates to nullable foreign key in the relational schema.</div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>An ER Diagram is the <strong>blueprint of your database</strong>. Draw it before writing any SQL — it prevents design mistakes that are costly to fix later.</div>
</div>

  </template>
</Slide2>
