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

<Slide2 topic="SQL Command Categories – DDL, DML, DQL, DCL, TCL">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;">SQL <span class="highlight">Command Categories</span> at a Glance</div>

<div v-click style="margin-bottom:10px;">
  <table class="cmp-table">
    <thead><tr style="background:rgba(255,255,255,0.07);">
      <th>Category</th><th>Full Form</th><th>Commands</th><th>Auto-Commit?</th><th>Purpose</th>
    </tr></thead>
    <tbody>
      <tr>
        <td><strong style="color:#fc8181;">DDL</strong></td>
        <td>Data Definition Language</td>
        <td>CREATE, ALTER, DROP, TRUNCATE, RENAME</td>
        <td> Yes</td>
        <td>Define/modify schema structure</td>
      </tr>
      <tr>
        <td><strong style="color:#63b3ed;">DML</strong></td>
        <td>Data Manipulation Language</td>
        <td>INSERT, UPDATE, DELETE, MERGE</td>
        <td> No</td>
        <td>Manipulate data in tables</td>
      </tr>
      <tr>
        <td><strong style="color:#68d391;">DQL</strong></td>
        <td>Data Query Language</td>
        <td>SELECT</td>
        <td>N/A</td>
        <td>Retrieve / query data</td>
      </tr>
      <tr>
        <td><strong style="color:#f6ad55;">DCL</strong></td>
        <td>Data Control Language</td>
        <td>GRANT, REVOKE</td>
        <td> Yes</td>
        <td>Control access &amp; permissions</td>
      </tr>
      <tr>
        <td><strong style="color:#b794f4;">TCL</strong></td>
        <td>Transaction Control Language</td>
        <td>COMMIT, ROLLBACK, SAVEPOINT, SET TRANSACTION</td>
        <td>Manual</td>
        <td>Manage transaction lifecycle</td>
      </tr>
    </tbody>
  </table>
</div>

<div class="two-col" style="margin-bottom:8px;">

  <div v-click class="col-block" style="background:rgba(239,80,80,0.1);border:1px solid #ef5050;">
    <div class="tl-title" style="color:#fc8181;margin-bottom:6px;"> DML — Write Operations</div>
    <div class="tl-desc">INSERT adds rows. UPDATE changes values. DELETE removes rows. MERGE does insert-or-update. All are reversible via ROLLBACK before COMMIT.</div>
  </div>

  <div v-click class="col-block" style="background:rgba(49,130,206,0.1);border:1px solid #3182ce;">
    <div class="tl-title" style="color:#63b3ed;margin-bottom:6px;"> DQL — Read Operations</div>
    <div class="tl-desc">SELECT is the only DQL command. It retrieves data using FROM, WHERE, GROUP BY, HAVING, ORDER BY. Read-only — no modification, no commit needed.</div>
  </div>

  <div v-click class="col-block" style="background:rgba(56,161,105,0.1);border:1px solid #38a169;">
    <div class="tl-title" style="color:#68d391;margin-bottom:6px;"> TCL — Transaction Safety</div>
    <div class="tl-desc">COMMIT saves all pending DML changes permanently. ROLLBACK undoes all changes since the last COMMIT. SAVEPOINT creates a rollback bookmark mid-transaction.</div>
  </div>

  <div v-click class="col-block" style="background:rgba(159,122,234,0.1);border:1px solid #9f7aea;">
    <div class="tl-title" style="color:#b794f4;margin-bottom:6px;"> DCL — Access Control</div>
    <div class="tl-desc">GRANT gives a user permission (SELECT, INSERT, etc.) on an object. REVOKE takes it away. Enforces the principle of least privilege in a multi-user DB.</div>
  </div>

</div>

<div v-click class="icon-row" style="background:rgba(214,158,46,0.08);border-radius:8px;padding:8px 12px;">
  <div class="ico"></div>
  <div class="body">
    <div class="ttl">Key Relationship: DML + TCL Work Together</div>
    <div class="dsc">DML changes are <strong>not permanent</strong> until TCL's COMMIT is called. This allows grouping multiple DML operations into a single atomic unit of work.</div>
  </div>
</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>Memory tip: <strong>DDL = Structure</strong> | <strong>DML = Data</strong> | <strong>DQL = Query</strong> | <strong>DCL = Permissions</strong> | <strong>TCL = Transactions</strong>. Every SQL statement belongs to one of these five categories.</div>
</div>

  </template>
</Slide2>