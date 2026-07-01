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

<Slide2 topic="Dynamic SQL in PL/SQL">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">Dynamic SQL</span> in PL/SQL</div>

<div v-click class="category-banner" style="background:linear-gradient(90deg,rgba(159,122,234,0.2),rgba(159,122,234,0.05));border:1px solid #9f7aea;">
  <div style="font-size:1.8rem;">🔀</div>
  <div>
    <div class="cat-label" style="color:#b794f4;">What is Dynamic SQL?</div>
    <div class="cat-desc">SQL statements <strong>constructed and executed at runtime</strong> — table names, column names, or conditions are not known at compile time.</div>
  </div>
</div>

<div class="two-col" style="margin-bottom:8px;">

  <div v-click>
    <div class="code-label" style="color:#b794f4;">EXECUTE IMMEDIATE</div>
    <div class="code-strip" style="border-color:#9f7aea;color:#fbd38d;">
      DECLARE<br>
      &nbsp;&nbsp;sql_stmt VARCHAR2(200);<br>
      &nbsp;&nbsp;tbl_name VARCHAR2(30) := 'employee';<br>
      &nbsp;&nbsp;cnt NUMBER;<br>
      BEGIN<br>
      &nbsp;&nbsp;sql_stmt := 'SELECT COUNT(*) FROM '<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|| tbl_name;<br>
      &nbsp;&nbsp;EXECUTE IMMEDIATE sql_stmt<br>
      &nbsp;&nbsp;&nbsp;&nbsp;INTO cnt;<br>
      &nbsp;&nbsp;DBMS_OUTPUT.PUT_LINE(cnt);<br>
      END;
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#f6ad55;">Bind Variables (Safe)</div>
    <div class="code-strip" style="border-color:#dd6b20;color:#fbd38d;">
      DECLARE<br>
      &nbsp;&nbsp;stmt VARCHAR2(200);<br>
      &nbsp;&nbsp;dept_val VARCHAR2(20) := 'CSE';<br>
      BEGIN<br>
      &nbsp;&nbsp;stmt := 'DELETE FROM emp '<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|| 'WHERE dept = :d';<br>
      &nbsp;&nbsp;EXECUTE IMMEDIATE stmt<br>
      &nbsp;&nbsp;&nbsp;&nbsp;USING dept_val;<br>
      END;<br>
      <span style="opacity:0.55;">-- :d is a bind variable</span>
    </div>
  </div>

</div>

<div class="icon-list">

  <div v-click class="icon-row" style="background:rgba(239,80,80,0.08);">
    <div class="ico">🏗️</div>
    <div class="body">
      <div class="ttl">DDL via Dynamic SQL</div>
      <div class="dsc">You cannot run DDL (CREATE, DROP) in static PL/SQL — you must use <code>EXECUTE IMMEDIATE 'DROP TABLE ...'</code> to do it dynamically at runtime.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(49,130,206,0.08);">
    <div class="ico">📦</div>
    <div class="body">
      <div class="ttl">DBMS_SQL Package</div>
      <div class="dsc">An older, more verbose alternative to EXECUTE IMMEDIATE. Required when column count or types are unknown at compile time — offers more control.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(56,161,105,0.08);">
    <div class="ico">🛡️</div>
    <div class="body">
      <div class="ttl">SQL Injection Risk</div>
      <div class="dsc">Never concatenate user input directly into SQL strings. Always use <strong>bind variables</strong> (<code>USING</code> clause) to prevent SQL injection attacks.</div>
    </div>
  </div>

  <div v-click class="icon-row" style="background:rgba(214,158,46,0.08);">
    <div class="ico">⚡</div>
    <div class="body">
      <div class="ttl">When to Use Dynamic SQL</div>
      <div class="dsc">Dynamic table/column names, building search filters at runtime, generating reports, executing DDL, or generic utility procedures.</div>
    </div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Golden rule: <strong>Use bind variables, not string concatenation</strong>. Bind variables prevent SQL injection and improve performance through query plan reuse.</div>
</div>

  </template>
</Slide2>
