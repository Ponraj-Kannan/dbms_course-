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

<Slide2 topic="Null Values in SQL">
  <template #content>
<div class="slide-h1" style="margin-bottom:10px;">Handling <span class="highlight">Null Values</span> in SQL</div>

<div class="two-col" style="margin-bottom:10px;">

  <div v-click class="col-block" style="background:rgba(239,80,80,0.1);border:1px solid #ef5050;">
    <div class="tl-title" style="color:#fc8181;"> What is NULL?</div>
    <div class="tl-desc" style="margin-top:5px;">NULL = unknown, missing, or inapplicable. It is <strong>NOT</strong> the same as 0, an empty string, or false. It represents absence of a value.</div>
  </div>

  <div v-click class="col-block" style="background:rgba(49,130,206,0.1);border:1px solid #3182ce;">
    <div class="tl-title" style="color:#63b3ed;"> Three-Valued Logic</div>
    <div class="tl-desc" style="margin-top:5px;">SQL evaluates to <strong>TRUE, FALSE, or UNKNOWN</strong>. Any comparison involving NULL → UNKNOWN. Rows with UNKNOWN in WHERE are excluded.</div>
  </div>

  <div v-click class="col-block" style="background:rgba(56,161,105,0.1);border:1px solid #38a169;">
    <div class="tl-title" style="color:#68d391;"> NULL in Arithmetic</div>
    <div class="tl-desc" style="margin-top:5px;">Any arithmetic involving NULL returns NULL. 5 + NULL = NULL. This can silently nullify entire calculations if unhandled.</div>
  </div>

  <div v-click class="col-block" style="background:rgba(221,107,32,0.1);border:1px solid #dd6b20;">
    <div class="tl-title" style="color:#f6ad55;"> NULL in Aggregates</div>
    <div class="tl-desc" style="margin-top:5px;">SUM, AVG, MAX, MIN all ignore NULLs. Only COUNT(*) counts rows that contain NULLs. GROUP BY groups all NULLs together.</div>
  </div>

</div>

<div v-click>
  <div class="code-label" style="color:#black;">Useful NULL-handling Functions</div>
  <div class="code-strip" style="border-color:#9f7aea;color:#black;">
    <span style="opacity:0.6;">-- COALESCE: returns first non-NULL</span><br>
    SELECT COALESCE(phone, email, 'N/A') FROM contacts;<br><br>
    <span style="opacity:0.6;">-- NULLIF: returns NULL if both values equal</span><br>
    SELECT NULLIF(score, 0) FROM results;<br><br>
    <span style="opacity:0.6;">-- IS NULL check (never use = NULL)</span><br>
    SELECT * FROM emp WHERE manager_id IS NULL;
  </div>
</div>

<div v-click style="margin-top:8px;" class="callout callout-info">
  <div>NULL means <strong>"value unknown"</strong> — not zero or empty. Always handle NULLs explicitly using IS NULL, COALESCE, or CASE to avoid subtle bugs.</div>
</div>

  </template>
</Slide2>

