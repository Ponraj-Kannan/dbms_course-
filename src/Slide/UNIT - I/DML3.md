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

<Slide2 topic="TCL – Transaction Control Language">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;"><span class="highlight">TCL</span> – Transaction Control Language</div>

<div v-click class="category-banner" style="background:linear-gradient(90deg,rgba(56,161,105,0.2),rgba(56,161,105,0.05));border:1px solid #38a169;">
  <div style="font-size:1.8rem;">🔄</div>
  <div>
    <div class="cat-label" style="color:#68d391;">What is TCL?</div>
    <div class="cat-desc">TCL commands manage <strong>transactions</strong> — logical units of work. They ensure data remains consistent even during failures using ACID properties.</div>
  </div>
</div>

<div class="two-col" style="margin-bottom:8px;">

  <div v-click>
    <div class="code-label" style="color:#black;">COMMIT — Save Changes</div>
    <div class="code-strip" style="border-color:#38a169;color:black; background-color: #b1a4a4ff">
      BEGIN TRANSACTION;<br><br>
      UPDATE accounts<br>
      SET balance = balance - 5000<br>
      WHERE acc_id = 101;<br><br>
      UPDATE accounts<br>
      SET balance = balance + 5000<br>
      WHERE acc_id = 202;<br><br>
      COMMIT; <span style="opacity:0.55;">-- Permanently saves both</span>
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#black;">ROLLBACK — Undo Changes</div>
    <div class="code-strip" style="border-color:#ef5050;color:black; background-color: #b1a4a4ff">
      BEGIN TRANSACTION;<br><br>
      DELETE FROM orders<br>
      WHERE order_id = 999;<br><br>
      <span style="opacity:0.55;">-- Oops! Wrong order deleted</span><br>
      ROLLBACK; <span style="opacity:0.55;">-- Undoes the DELETE</span><br><br>
      <span style="opacity:0.55;">-- Data is restored safely</span>
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#black;">SAVEPOINT — Partial Rollback</div>
    <div class="code-strip" style="border-color:#9f7aea;color:black; background-color: #b1a4a4ff">
      BEGIN TRANSACTION;<br>
      INSERT INTO orders ...;<br>
      SAVEPOINT sp1;<br>
      UPDATE inventory ...;<br>
      SAVEPOINT sp2;<br>
      DELETE FROM cart ...;<br><br>
      ROLLBACK TO sp1;<br>
      <span style="opacity:0.55;">-- Only undoes after sp1</span>
    </div>
  </div>

  <div v-click>
    <div class="code-label" style="color:#black;">SET TRANSACTION</div>
    <div class="code-strip" style="border-color:#dd6b20;color:black; background-color: #b1a4a4ff">
      SET TRANSACTION<br>
      ISOLATION LEVEL<br>
      READ COMMITTED;<br><br>
      <span style="opacity:0.55;">-- Levels: READ UNCOMMITTED,</span><br>
      <span style="opacity:0.55;">-- READ COMMITTED,</span><br>
      <span style="opacity:0.55;">-- REPEATABLE READ, SERIALIZABLE</span>
    </div>
  </div>

</div>

<div v-click>
  <div class="badge-grid">
    <div class="badge-item" style="background:rgba(239,80,80,0.12);border:1px solid #ef5050;">
      <div class="badge-icon">⚛️</div>
      <div class="badge-title" style="color:#fc8181;">Atomicity</div>
      <div class="badge-text">All operations in a transaction succeed together or fail together — no partial execution.</div>
    </div>
    <div class="badge-item" style="background:rgba(49,130,206,0.12);border:1px solid #3182ce;">
      <div class="badge-icon">✅</div>
      <div class="badge-title" style="color:#63b3ed;">Consistency</div>
      <div class="badge-text">DB moves from one valid state to another. All integrity rules must hold before and after.</div>
    </div>
    <div class="badge-item" style="background:rgba(56,161,105,0.12);border:1px solid #38a169;">
      <div class="badge-icon">🔒</div>
      <div class="badge-title" style="color:#68d391;">Isolation</div>
      <div class="badge-text">Concurrent transactions don't interfere. Each appears to run alone — controlled by isolation levels.</div>
    </div>
    <div class="badge-item" style="background:rgba(221,107,32,0.12);border:1px solid #dd6b20;">
      <div class="badge-icon">💾</div>
      <div class="badge-title" style="color:#f6ad55;">Durability</div>
      <div class="badge-text">Once committed, data survives crashes and power failures — persisted to non-volatile storage.</div>
    </div>
    <div class="badge-item" style="background:rgba(159,122,234,0.12);border:1px solid #9f7aea;">
      <div class="badge-icon">🏷️</div>
      <div class="badge-title" style="color:#b794f4;">SAVEPOINT</div>
      <div class="badge-text">Named checkpoint inside a transaction. Allows partial rollback without undoing the entire transaction.</div>
    </div>
    <div class="badge-item" style="background:rgba(214,158,46,0.12);border:1px solid #d69e2e;">
      <div class="badge-icon">🔁</div>
      <div class="badge-title" style="color:#ecc94b;">Auto-Commit</div>
      <div class="badge-text">Many clients auto-commit each DML statement. Disable with <code>SET AUTOCOMMIT=0</code> for explicit control.</div>
    </div>
  </div>
</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>TCL is the safety net of SQL — <strong>COMMIT makes changes permanent</strong>, <strong>ROLLBACK undoes them</strong>, and <strong>SAVEPOINT</strong> gives fine-grained rollback control within a transaction.</div>
</div>

  </template>
</Slide2>

