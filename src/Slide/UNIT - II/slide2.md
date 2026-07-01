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

<Slide2 topic="PL/SQL – Procedures">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;">PL/SQL <span class="highlight">Procedures</span></div>

<div v-click class="category-banner" style="background:linear-gradient(90deg,rgba(221,107,32,0.2),rgba(221,107,32,0.05));border:1px solid #dd6b20;">
  <div style="font-size:1.8rem;"></div>
  <div>
    <div class="cat-label" style="color:#f6ad55;">What is a Procedure?</div>
    <div class="cat-desc">A named PL/SQL block that <strong>performs an action</strong>. Unlike functions, procedures do not return a value — they use OUT parameters for output.</div>
  </div>
</div>

<div class="two-col" style="margin-bottom:8px;">

  <div v-click>
    <div class="code-label" style="color:#black;">Creating a Procedure</div>
    <div class="code-strip" style="border-color:#dd6b20;color:#black;">
      CREATE OR REPLACE PROCEDURE<br>
      update_salary(<br>
      &nbsp;&nbsp;emp_id IN NUMBER,<br>
      &nbsp;&nbsp;new_sal IN NUMBER,<br>
      &nbsp;&nbsp;status OUT VARCHAR2<br>
      ) IS<br>
      BEGIN<br>
      &nbsp;&nbsp;UPDATE employee<br>
      &nbsp;&nbsp;SET salary = new_sal<br>
      &nbsp;&nbsp;WHERE id = emp_id;<br>
      &nbsp;&nbsp;status := 'Updated';<br>
      END;
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#black;">Calling a Procedure</div>
    <div class="code-strip" style="border-color:#3182ce;color:#black;">
      DECLARE<br>
      &nbsp;&nbsp;msg VARCHAR2(20);<br>
      BEGIN<br>
      &nbsp;&nbsp;update_salary(101, 65000, msg);<br>
      &nbsp;&nbsp;DBMS_OUTPUT.PUT_LINE(msg);<br>
      END;<br><br>
      <span style="opacity:0.55;">-- Output: Updated</span>
    </div>
  </div>

</div>

<div class="timeline">

  <div v-click class="tl-item">
    <div class="tl-dot" style="background:#ef5050;">IN</div>
    <div class="tl-body">
      <div class="tl-title">IN Parameter — Input Only</div>
      <div class="tl-desc">Read-only inside the procedure. Passes a value from the caller into the procedure. Default mode if not specified.</div>
    </div>
  </div>
  <div class="tl-line"></div>

  <div v-click class="tl-item">
    <div class="tl-dot" style="background:#3182ce;">OUT</div>
    <div class="tl-body">
      <div class="tl-title">OUT Parameter — Output Only</div>
      <div class="tl-desc">Write-only inside the procedure. Returns a value back to the caller. Initial value is NULL inside the procedure.</div>
    </div>
  </div>
  <div class="tl-line"></div>

  <div v-click class="tl-item">
    <div class="tl-dot" style="background:#38a169;">I/O</div>
    <div class="tl-body">
      <div class="tl-title">IN OUT Parameter — Both Ways</div>
      <div class="tl-desc">Can be read and modified inside the procedure. Passes a value in and sends a (possibly different) value back out.</div>
    </div>
  </div>
  <div class="tl-line"></div>

  <div v-click class="tl-item">
    <div class="tl-dot" style="background:#9f7aea;">VS</div>
    <div class="tl-body">
      <div class="tl-title">Procedure vs Function</div>
      <div class="tl-desc">Procedures: no RETURN, used for actions (DML, logic). Functions: must RETURN a value, callable in SQL expressions.</div>
    </div>
  </div>

</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Use <strong>procedures for actions</strong> (update, delete, business logic) and <strong>functions for computations</strong> that return a single value usable in SQL queries.</div>
</div>

  </template>
</Slide2>

