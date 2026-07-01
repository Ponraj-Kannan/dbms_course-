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

<Slide2 topic="PL/SQL – Triggers">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;">PL/SQL <span class="highlight">Triggers</span></div>

<div v-click class="category-banner" style="background:linear-gradient(90deg,rgba(239,80,80,0.2),rgba(239,80,80,0.05));border:1px solid #ef5050;">
  <div style="font-size:1.8rem;"></div>
  <div>
    <div class="cat-label" style="color:#fc8181;">What is a Trigger?</div>
    <div class="cat-desc">A PL/SQL block that <strong>fires automatically</strong> in response to a DML event (INSERT/UPDATE/DELETE) on a table — no explicit call needed.</div>
  </div>
</div>

<div v-click style="margin-bottom:8px;">
  <div class="code-label" style="color:#black;">Trigger Syntax Example</div>
  <div class="code-strip" style="border-color:#ef5050;color:#black;">
    CREATE OR REPLACE TRIGGER salary_audit<br>
    BEFORE UPDATE ON employee<br>
    FOR EACH ROW<br>
    BEGIN<br>
    &nbsp;&nbsp;INSERT INTO audit_log(emp_id, old_sal, new_sal, changed_on)<br>
    &nbsp;&nbsp;VALUES(:OLD.id, :OLD.salary, :NEW.salary, SYSDATE);<br>
    END;
  </div>
</div>

<div class="badge-grid" style="margin-bottom:8px;">

  <div v-click class="badge-item" style="background:rgba(239,80,80,0.12);border:1px solid #ef5050;">
    <div class="badge-icon"></div>
    <div class="badge-title" style="color:#fc8181;">BEFORE Trigger</div>
    <div class="badge-text">Fires before the DML operation. Can validate or modify :NEW values before they are written.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(49,130,206,0.12);border:1px solid #3182ce;">
    <div class="badge-icon"></div>
    <div class="badge-title" style="color:#63b3ed;">AFTER Trigger</div>
    <div class="badge-text">Fires after the DML completes. Ideal for logging, auditing, or cascading changes to other tables.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(56,161,105,0.12);border:1px solid #38a169;">
    <div class="badge-icon"></div>
    <div class="badge-title" style="color:#68d391;">FOR EACH ROW</div>
    <div class="badge-text">Row-level trigger — fires once per affected row. Gives access to :OLD and :NEW pseudo-records.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(221,107,32,0.12);border:1px solid #dd6b20;">
    <div class="badge-icon"></div>
    <div class="badge-title" style="color:#f6ad55;">Statement-Level</div>
    <div class="badge-text">Fires once per DML statement regardless of rows affected. No :OLD/:NEW access. Default type.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(159,122,234,0.12);border:1px solid #9f7aea;">
    <div class="badge-icon"></div>
    <div class="badge-title" style="color:#b794f4;">:OLD and :NEW</div>
    <div class="badge-text">Pseudo-records in row triggers. :OLD = value before change. :NEW = value after change. :OLD unavailable in INSERT.</div>
  </div>

  <div v-click class="badge-item" style="background:rgba(214,158,46,0.12);border:1px solid #d69e2e;">
    <div class="badge-icon"></div>
    <div class="badge-title" style="color:#ecc94b;">INSTEAD OF</div>
    <div class="badge-text">Fires instead of the DML on a view. Used to make non-updatable views support INSERT/UPDATE/DELETE.</div>
  </div>

</div>

<div v-click class="icon-row" style="background:rgba(56,161,105,0.08);border-radius:8px;padding:8px 12px;">
  <div class="ico"></div>
  <div class="body">
    <div class="ttl">Common Use Cases</div>
    <div class="dsc">Audit logging, auto-generating IDs (sequence), enforcing complex business rules, preventing invalid data, maintaining derived columns automatically.</div>
  </div>
</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Triggers are <strong>event-driven</strong> — they execute automatically. Avoid complex logic inside triggers as they can silently slow down every INSERT/UPDATE/DELETE.</div>
</div>

  </template>
</Slide2>
