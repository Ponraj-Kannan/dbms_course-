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

<Slide2 topic="PL/SQL – Functions">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;">PL/SQL <span class="highlight">Functions</span></div>

<div v-click class="category-banner" style="background:linear-gradient(90deg,rgba(49,130,206,0.2),rgba(49,130,206,0.05));border:1px solid #3182ce;">
  <div style="font-size:1.8rem;"></div>
  <div>
    <div class="cat-label" style="color:#63b3ed;">What is a Function?</div>
    <div class="cat-desc">A named PL/SQL block that <strong>always returns a value</strong>. Stored in the database and reusable across queries and programs.</div>
  </div>
</div>

<div class="two-col" style="margin-bottom:8px;">

  <div v-click>
    <div class="code-label" style="color:#black;">Creating a Function</div>
    <div class="code-strip" style="border-color:#3182ce;color:#black;">
      CREATE OR REPLACE FUNCTION<br>
      get_salary(emp_id IN NUMBER)<br>
      RETURN NUMBER IS<br>
      &nbsp;&nbsp;sal NUMBER;<br>
      BEGIN<br>
      &nbsp;&nbsp;SELECT salary INTO sal<br>
      &nbsp;&nbsp;FROM employee<br>
      &nbsp;&nbsp;WHERE id = emp_id;<br>
      &nbsp;&nbsp;RETURN sal;<br>
      END;
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#black;">Calling a Function</div>
    <div class="code-strip" style="border-color:#38a169;color:#black;">
      <span style="opacity:0.55;">-- Inside SQL query</span><br>
      SELECT get_salary(101)<br>
      FROM dual;<br><br>
      <span style="opacity:0.55;">-- Inside PL/SQL block</span><br>
      DECLARE<br>
      &nbsp;&nbsp;s NUMBER;<br>
      BEGIN<br>
      &nbsp;&nbsp;s := get_salary(101);<br>
      END;
    </div>
  </div>

</div>

<div class="tab-strip">

  <div v-click class="tab-item" style="background:rgba(239,80,80,0.1);border-left:3px solid #ef5050;">
    <div class="tab-key" style="color:#fc8181;"> Parameters</div>
    <div class="tab-val">Functions accept <strong>IN</strong> parameters only (read-only input). Cannot use OUT or IN OUT — those are for procedures.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(159,122,234,0.1);border-left:3px solid #9f7aea;">
    <div class="tab-key" style="color:#b794f4;"> RETURN</div>
    <div class="tab-val">Must include a RETURN clause in header (declares type) and at least one RETURN statement in the body to send the value back.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(214,158,46,0.1);border-left:3px solid #d69e2e;">
    <div class="tab-key" style="color:#ecc94b;"> Built-in Types</div>
    <div class="tab-val">Oracle provides built-in functions: <code>NVL()</code>, <code>TO_DATE()</code>, <code>UPPER()</code>, <code>SUBSTR()</code>, <code>ROUND()</code>, <code>COUNT()</code> — all callable in SQL.</div>
  </div>

  <div v-click class="tab-item" style="background:rgba(56,161,105,0.1);border-left:3px solid #38a169;">
    <div class="tab-key" style="color:#68d391;">📋 Purity</div>
    <div class="tab-val">Functions used in SQL must be <strong>pure</strong> — no DML inside them. Side-effect-free functions can be called from SELECT statements directly.</div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Key rule: A function <strong>must return a value</strong> using the RETURN statement. Use a <strong>procedure</strong> when you need multiple outputs or no return value.</div>
</div>

  </template>
</Slide2>
