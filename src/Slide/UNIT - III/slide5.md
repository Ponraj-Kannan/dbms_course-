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

<Slide2 topic="1NF and 2NF">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;">Normal Forms: <span class="highlight">1NF & 2NF</span></div>

<div class="two-col" style="margin-bottom:10px;">

  <div v-click>
    <div class="category-banner" style="background:linear-gradient(90deg,rgba(239,80,80,0.2),rgba(239,80,80,0.05));border:1px solid #ef5050;margin-bottom:6px;">
      <div style="font-size:1.6rem;">1️⃣</div>
      <div>
        <div class="cat-label" style="color:#fc8181;font-size:0.9rem;">First Normal Form (1NF)</div>
        <div class="cat-desc">Every column must hold <strong>atomic (indivisible)</strong> values. No repeating groups or arrays in a single cell.</div>
      </div>
    </div>
    <div class="code-label" style="color:#fc8181;">Violation Example</div>
    <div class="code-strip" style="border-color:#ef5050;color:#fbd38d;font-size:0.72rem;">
      Student(ID, Name, Phones)<br>
      101, Raj, "9876543210, 8765432109"<br>
      <span style="opacity:0.55;">-- Multiple phones in one cell ✗</span>
    </div>
    <div class="code-label" style="color:#68d391;margin-top:4px;">1NF Fix</div>
    <div class="code-strip" style="border-color:#38a169;color:#fbd38d;font-size:0.72rem;">
      Student(ID, Name)<br>
      Phone(Student_ID, Phone_No)<br>
      <span style="opacity:0.55;">-- One phone per row ✓</span>
    </div>
  </div>

  <div v-click>
    <div class="category-banner" style="background:linear-gradient(90deg,rgba(49,130,206,0.2),rgba(49,130,206,0.05));border:1px solid #3182ce;margin-bottom:6px;">
      <div style="font-size:1.6rem;">2️⃣</div>
      <div>
        <div class="cat-label" style="color:#63b3ed;font-size:0.9rem;">Second Normal Form (2NF)</div>
        <div class="cat-desc">Must be in 1NF AND have <strong>no partial dependency</strong> — every non-key attribute depends on the WHOLE primary key.</div>
      </div>
    </div>
    <div class="code-label" style="color:#fc8181;">Violation Example</div>
    <div class="code-strip" style="border-color:#ef5050;color:#fbd38d;font-size:0.72rem;">
      Enroll(Student_ID, Course_ID, S_Name, Grade)<br>
      PK = {Student_ID, Course_ID}<br>
      S_Name depends only on Student_ID ✗
    </div>
    <div class="code-label" style="color:#68d391;margin-top:4px;">2NF Fix</div>
    <div class="code-strip" style="border-color:#38a169;color:#fbd38d;font-size:0.72rem;">
      Student(Student_ID, S_Name)<br>
      Enroll(Student_ID, Course_ID, Grade)<br>
      <span style="opacity:0.55;">-- Split into 2 tables ✓</span>
    </div>
  </div>

</div>

<div class="icon-list">

  <div v-click class="icon-row" style="background:rgba(159,122,234,0.08);">
    <div class="ico">🎯</div>
    <div class="body">
      <div class="ttl">2NF Only Matters for Composite Keys</div>
      <div class="dsc">If the primary key is a single attribute, the relation is automatically in 2NF (no "part of the key" possible). Only composite keys can have partial dependencies.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(214,158,46,0.08);">
    <div class="ico">✅</div>
    <div class="body">
      <div class="ttl">1NF — The Baseline</div>
      <div class="dsc">1NF is the minimum requirement for a relational table. Almost all practical tables satisfy 1NF by default in modern RDBMS design.</div>
    </div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>1NF = <strong>atomic values</strong>. 2NF = 1NF + <strong>no partial dependency on composite keys</strong>. Each form builds directly on the previous one.</div>
</div>

  </template>
</Slide2>
