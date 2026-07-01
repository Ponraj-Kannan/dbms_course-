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

<Slide2 topic="PL/SQL – Cursors">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;">PL/SQL <span class="highlight">Cursors</span></div>

<div v-click class="category-banner" style="background:linear-gradient(90deg,rgba(56,161,105,0.2),rgba(56,161,105,0.05));border:1px solid #38a169;">
  <div style="font-size:1.8rem;">🖱️</div>
  <div>
    <div class="cat-label" style="color:#68d391;">What is a Cursor?</div>
    <div class="cat-desc">A <strong>pointer to the result set</strong> of a SQL query. Allows row-by-row processing of query results inside PL/SQL blocks.</div>
  </div>
</div>

<div v-click class="step-flow" style="margin-bottom:10px;">
  <div class="step-box" style="background:rgba(239,80,80,0.15);border-radius:8px;">
    <div class="step-num">📝</div>
    <div class="step-label">DECLARE</div>
    <div class="step-desc">Define cursor with SELECT</div>
  </div>
  <div class="step-box" style="background:rgba(49,130,206,0.15);border-radius:8px;">
    <div class="step-num">🔓</div>
    <div class="step-label">OPEN</div>
    <div class="step-desc">Execute the query</div>
  </div>
  <div class="step-box" style="background:rgba(56,161,105,0.15);border-radius:8px;">
    <div class="step-num">📥</div>
    <div class="step-label">FETCH</div>
    <div class="step-desc">Retrieve one row</div>
  </div>
  <div class="step-box" style="background:rgba(221,107,32,0.15);border-radius:8px;">
    <div class="step-num">🔁</div>
    <div class="step-label">LOOP</div>
    <div class="step-desc">Repeat until no rows</div>
  </div>
  <div class="step-box" style="background:rgba(159,122,234,0.15);border-radius:8px;">
    <div class="step-num">🔒</div>
    <div class="step-label">CLOSE</div>
    <div class="step-desc">Release memory</div>
  </div>
</div>

<div class="two-col" style="margin-bottom:8px;">

  <div v-click>
    <div class="code-label" style="color:#68d391;">Explicit Cursor</div>
    <div class="code-strip" style="border-color:#38a169;color:#fbd38d;">
      DECLARE<br>
      &nbsp;&nbsp;CURSOR emp_cur IS<br>
      &nbsp;&nbsp;&nbsp;&nbsp;SELECT name, salary FROM employee;<br>
      &nbsp;&nbsp;v_name VARCHAR2(50);<br>
      &nbsp;&nbsp;v_sal  NUMBER;<br>
      BEGIN<br>
      &nbsp;&nbsp;OPEN emp_cur;<br>
      &nbsp;&nbsp;LOOP<br>
      &nbsp;&nbsp;&nbsp;&nbsp;FETCH emp_cur INTO v_name, v_sal;<br>
      &nbsp;&nbsp;&nbsp;&nbsp;EXIT WHEN emp_cur%NOTFOUND;<br>
      &nbsp;&nbsp;&nbsp;&nbsp;DBMS_OUTPUT.PUT_LINE(v_name);<br>
      &nbsp;&nbsp;END LOOP;<br>
      &nbsp;&nbsp;CLOSE emp_cur;<br>
      END;
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#63b3ed;">Cursor FOR Loop (Shortcut)</div>
    <div class="code-strip" style="border-color:#3182ce;color:#fbd38d;">
      BEGIN<br>
      &nbsp;&nbsp;FOR rec IN (<br>
      &nbsp;&nbsp;&nbsp;&nbsp;SELECT name, salary<br>
      &nbsp;&nbsp;&nbsp;&nbsp;FROM employee<br>
      &nbsp;&nbsp;) LOOP<br>
      &nbsp;&nbsp;&nbsp;&nbsp;DBMS_OUTPUT.PUT_LINE(<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;rec.name || ' ' ||<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;rec.salary<br>
      &nbsp;&nbsp;&nbsp;&nbsp;);<br>
      &nbsp;&nbsp;END LOOP;<br>
      END;<br>
      <span style="opacity:0.55;">-- Auto OPEN, FETCH, CLOSE</span>
    </div>
  </div>

</div>

<div class="tab-strip">
  <div v-click class="tab-item" style="background:rgba(159,122,234,0.1);border-left:3px solid #9f7aea;">
    <div class="tab-key" style="color:#b794f4;">%FOUND</div>
    <div class="tab-val">TRUE if last FETCH returned a row successfully.</div>
  </div>
  <div v-click class="tab-item" style="background:rgba(239,80,80,0.1);border-left:3px solid #ef5050;">
    <div class="tab-key" style="color:#fc8181;">%NOTFOUND</div>
    <div class="tab-val">TRUE if last FETCH returned no row — used to EXIT the loop.</div>
  </div>
  <div v-click class="tab-item" style="background:rgba(56,161,105,0.1);border-left:3px solid #38a169;">
    <div class="tab-key" style="color:#68d391;">%ROWCOUNT</div>
    <div class="tab-val">Number of rows fetched so far by this cursor.</div>
  </div>
</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Prefer <strong>Cursor FOR Loop</strong> over manual OPEN-FETCH-CLOSE — it is cleaner, auto-manages cursor lifecycle, and is less error-prone.</div>
</div>

  </template>
</Slide2>
