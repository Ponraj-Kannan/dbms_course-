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

<Slide2 topic="SQL – Data Definition & Domain Types">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;">SQL <span class="highlight">Data Definition</span> & Domain Types</div>

<div class="two-col" style="margin-bottom:8px;">

  <div v-click>
    <div class="code-label" style="color:black;">CREATE TABLE</div>
    <div class="code-strip" style="border-color:#ef5050;color:black;">
      CREATE TABLE student (<br>
      &nbsp;&nbsp;id &nbsp;&nbsp;&nbsp;INT PRIMARY KEY,<br>
      &nbsp;&nbsp;name VARCHAR(50) NOT NULL,<br>
      &nbsp;&nbsp;dept CHAR(10)<br>
      );
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#black;">ALTER TABLE</div>
    <div class="code-strip" style="border-color:#3182ce;color:#black;">
      ALTER TABLE student<br>
      ADD COLUMN email VARCHAR(100);<br><br>
      ALTER TABLE student<br>
      DROP COLUMN dept;
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#black;">DROP TABLE</div>
    <div class="code-strip" style="border-color:#38a169;color:#black;">
      DROP TABLE student;<br>
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#black;">DOMAIN</div>
    <div class="code-strip" style="border-color:#dd6b20;color:#black;">
      CREATE DOMAIN age_type<br>
      AS INT CHECK (<br>
      &nbsp;&nbsp;VALUE >= 0 AND VALUE <= 150<br>
      );
    </div>
  </div>

</div>

<div v-click>
  <table class="cmp-table">
    <thead><tr style="background:rgba(255,255,255,0.07);">
      <th>Category</th><th>Types</th><th>Notes</th>
    </tr></thead>
    <tbody>
      <tr><td>Numeric</td><td>INT, BIGINT, FLOAT, NUMERIC(p,s)</td><td>Use NUMERIC for exact precision</td></tr>
      <tr><td>String</td><td>CHAR(n), VARCHAR(n), TEXT</td><td>VARCHAR saves space over CHAR</td></tr>
      <tr><td>Date/Time</td><td>DATE, TIME, TIMESTAMP, INTERVAL</td><td>TIMESTAMP = date + time</td></tr>
      <tr><td>Other</td><td>BOOLEAN, BLOB, CLOB</td><td>BLOB/CLOB for large binary/text</td></tr>
    </tbody>
  </table>
</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>DDL commands are auto-committed — <strong>there is no ROLLBACK</strong> for DROP or CREATE. Always verify before executing DDL in production!</div>
</div>

  </template>
</Slide2>
