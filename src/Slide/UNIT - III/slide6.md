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

<Slide2 topic="3NF and BCNF">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;">Normal Forms: <span class="highlight">3NF & BCNF</span></div>

<div class="two-col" style="margin-bottom:10px;">

  <div v-click>
    <div class="category-banner" style="background:linear-gradient(90deg,rgba(56,161,105,0.2),rgba(56,161,105,0.05));border:1px solid #38a169;margin-bottom:6px;">
      <div style="font-size:1.6rem;">3️⃣</div>
      <div>
        <div class="cat-label" style="color:#68d391;font-size:0.9rem;">Third Normal Form (3NF)</div>
        <div class="cat-desc">Must be in 2NF AND have <strong>no transitive dependency</strong> — non-key attributes must not depend on other non-key attributes.</div>
      </div>
    </div>
    <div class="code-label" style="color:#fc8181;">Violation Example</div>
    <div class="code-strip" style="border-color:#ef5050;color:#fbd38d;font-size:0.72rem;">
      Emp(Emp_ID, Dept_ID, Dept_Name)<br>
      Emp_ID → Dept_ID → Dept_Name<br>
      <span style="opacity:0.55;">-- Transitive! Dept_Name depends</span><br>
      <span style="opacity:0.55;">-- on Dept_ID, not Emp_ID ✗</span>
    </div>
    <div class="code-label" style="color:#68d391;margin-top:4px;">3NF Fix</div>
    <div class="code-strip" style="border-color:#38a169;color:#fbd38d;font-size:0.72rem;">
      Emp(Emp_ID, Dept_ID)<br>
      Dept(Dept_ID, Dept_Name)
    </div>
  </div>

  <div v-click>
    <div class="category-banner" style="background:linear-gradient(90deg,rgba(159,122,234,0.2),rgba(159,122,234,0.05));border:1px solid #9f7aea;margin-bottom:6px;">
      <div style="font-size:1.6rem;">🔒</div>
      <div>
        <div class="cat-label" style="color:#b794f4;font-size:0.9rem;">Boyce-Codd Normal Form (BCNF)</div>
        <div class="cat-desc">Stricter than 3NF: for every FD X → Y, <strong>X must be a super key</strong> (candidate key). No exceptions allowed.</div>
      </div>
    </div>
    <div class="code-label" style="color:#fc8181;">Violation Example</div>
    <div class="code-strip" style="border-color:#ef5050;color:#fbd38d;font-size:0.72rem;">
      Course(Student, Course, Instructor)<br>
      Course → Instructor<br>
      <span style="opacity:0.55;">-- Course is NOT a candidate key</span><br>
      <span style="opacity:0.55;">-- but determines Instructor ✗</span>
    </div>
    <div class="code-label" style="color:#68d391;margin-top:4px;">BCNF Fix</div>
    <div class="code-strip" style="border-color:#38a169;color:#fbd38d;font-size:0.72rem;">
      Enroll(Student, Course)<br>
      CourseInstr(Course, Instructor)
    </div>
  </div>

</div>

<div v-click>
  <table class="cmp-table">
    <thead><tr style="background:rgba(255,255,255,0.07);">
      <th>Normal Form</th><th>Requirement</th><th>Eliminates</th>
    </tr></thead>
    <tbody>
      <tr><td><strong style="color:#fc8181;">1NF</strong></td><td>Atomic values, no repeating groups</td><td>Multivalued columns</td></tr>
      <tr><td><strong style="color:#63b3ed;">2NF</strong></td><td>1NF + no partial dependency</td><td>Partial dependencies</td></tr>
      <tr><td><strong style="color:#68d391;">3NF</strong></td><td>2NF + no transitive dependency</td><td>Transitive dependencies</td></tr>
      <tr><td><strong style="color:#b794f4;">BCNF</strong></td><td>Every determinant is a candidate key</td><td>All anomalies from FDs</td></tr>
    </tbody>
  </table>
</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>BCNF is <strong>stricter than 3NF</strong> — every relation in BCNF is also in 3NF, but not vice versa. Sometimes BCNF decomposition can lose a functional dependency (rare trade-off).</div>
</div>

  </template>
</Slide2>
