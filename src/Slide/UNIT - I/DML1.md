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

<Slide2 topic="DML – Data Manipulation Language">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">DML</span> – Data Manipulation Language</div>

<div v-click class="category-banner" style="background:linear-gradient(90deg,rgba(239,80,80,0.2),rgba(239,80,80,0.05));border:1px solid #ef5050;">
  <div style="font-size:1.8rem;"></div>
  <div>
    <div class="cat-label" style="color:#fc8181;">What is DML?</div>
    <div class="cat-desc">DML commands manipulate the actual <strong>data</strong> inside tables — inserting, updating, deleting, and merging records. They can be rolled back within a transaction.</div>
  </div>
</div>

<div class="two-col" style="margin-bottom:8px;">

  <div v-click>
    <div class="code-label" style="color:#black;">INSERT — Add Rows</div>
    <div class="code-strip" style="border-color:#ef5050;color:#black;">
      INSERT INTO employee<br>
      (emp_id, name, dept, salary)<br>
      VALUES (201, 'Arun', 'CSE', 55000);<br><br>
      <span style="opacity:0.55;">-- Insert from another table</span><br>
      INSERT INTO emp_backup<br>
      SELECT * FROM employee<br>
      WHERE dept = 'CSE';
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#black;">UPDATE — Modify Rows</div>
    <div class="code-strip" style="border-color:#3182ce;color:#black;">
      UPDATE employee<br>
      SET salary = salary * 1.10,<br>
      &nbsp;&nbsp;&nbsp;&nbsp;dept = 'IT'<br>
      WHERE emp_id = 201;<br><br>
      <span style="opacity:0.55;">-- Updates multiple columns at once</span>
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#black;">DELETE — Remove Rows</div>
    <div class="code-strip" style="border-color:#38a169;color:#black;">
      DELETE FROM employee<br>
      WHERE salary &lt; 20000;<br><br>
      <span style="opacity:0.55;">-- Omitting WHERE deletes ALL rows</span><br>
      <span style="opacity:0.55;">-- Use TRUNCATE for full wipe</span>
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#black;">MERGE — Upsert (Insert+Update)</div>
    <div class="code-strip" style="border-color:#dd6b20;color:#black;">
      MERGE INTO employee AS target<br>
      USING new_data AS src<br>
      ON target.id = src.id<br>
      WHEN MATCHED THEN UPDATE ...<br>
      WHEN NOT MATCHED THEN INSERT ...;
    </div>
  </div>

</div>

<div v-click>
  <table class="cmp-table">
    <thead><tr style="background:rgba(255,255,255,0.07);">
      <th>Command</th><th>Operation</th><th>Rollback?</th><th>Affects</th>
    </tr></thead>
    <tbody>
      <tr><td><strong style="color:#fc8181;">INSERT</strong></td><td>Add new rows</td><td>✅ Yes</td><td>Specific / all rows</td></tr>
      <tr><td><strong style="color:#63b3ed;">UPDATE</strong></td><td>Modify existing rows</td><td>✅ Yes</td><td>Filtered rows</td></tr>
      <tr><td><strong style="color:#68d391;">DELETE</strong></td><td>Remove rows</td><td>✅ Yes</td><td>Filtered rows</td></tr>
      <tr><td><strong style="color:#f6ad55;">MERGE</strong></td><td>Insert OR update</td><td>✅ Yes</td><td>Source-matched rows</td></tr>
    </tbody>
  </table>
</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>DML commands <strong>do not auto-commit</strong> — they operate inside a transaction and can be rolled back using <code>ROLLBACK</code> before a <code>COMMIT</code> is issued.</div>
</div>

  </template>
</Slide2>
