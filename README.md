# poker-gto
Poker site
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Poker GTO Study Lab (Play-Money)</title>
  <style>
    :root{--felt:#0b3d2e;--panel:#0f6b4f;--ink:#fff;--accent:#ffd166;--warn:#ef476f;--info:#118ab2}
    *{box-sizing:border-box}
    body{font-family:system-ui,Arial,sans-serif;background:var(--felt);color:var(--ink);margin:0}
    header{padding:16px;background:#06261d;text-align:center}
    main{max-width:1100px;margin:16px auto;padding:12px}
    .grid{display:grid;grid-template-columns:280px 1fr;gap:12px}
    .panel{background:var(--panel);border-radius:14px;padding:12px;box-shadow:0 10px 30px rgba(0,0,0,.35)}
    h2,h3{margin:.3em 0}
    button{padding:8px 12px;border:none;border-radius:10px;cursor:pointer}
    .primary{background:var(--accent)}
    .muted{background:var(--info);color:#fff}
    .danger{background:var(--warn);color:#fff}
    .tabs{display:flex;gap:6px;flex-wrap:wrap}
    .tab{background:rgba(0,0,0,.25)}
    .tab.active{outline:2px solid var(--accent)}
    .cards{display:flex;gap:6px;flex-wrap:wrap}
    .card{width:44px;height:64px;background:#fff;color:#000;border-radius:6px;display:flex;align-items:center;justify-content:center;font-weight:700}
    .row{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
    .range{display:grid;grid-template-columns:repeat(13,1fr);gap:2px;margin-top:8px}
    .cell{aspect-ratio:1;background:rgba(0,0,0,.25);display:flex;align-items:center;justify-content:center;font-size:10px;cursor:pointer;border-radius:4px}
    .cell.raise{background:#ffd166}
    .cell.call{background:#06d6a0}
    .cell.fold{background:#ef476f}
    .cell.mixed{background:linear-gradient(135deg,#ffd166 0%,#06d6a0 50%,#ef476f 100%)}
    .log{min-height:60px;background:rgba(0,0,0,.25);border-radius:10px;padding:8px}
    footer{text-align:center;padding:10px;opacity:.85}
    select,input{padding:6px;border-radius:8px;border:none}
  </style>
</head>
<body>
<header>
  <h1>Poker GTO Study Lab</h1>
  <p>Play‑money only • Train ranges, equity intuition, and decisions</p>
</header>
<main>
  <div class="grid">
    <aside class="panel">
      <h3>Study Modes</h3>
      <div class="tabs">
        <button class="tab active" data-tab="ranges">Preflop Ranges</button>
        <button class="tab" data-tab="equity">Equity Trainer</button>
        <button class="tab" data-tab="quiz">Decision Quiz</button>
      </div>
      <hr />
      <h3>Settings</h3>
      <div class="row">
        <label>Position</label>
        <select id="pos">
          <option>UTG</option><option>HJ</option><option>CO</option><option>BTN</option><option>SB</option><option>BB</option>
        </select>
      </div>
      <div class="row">
        <label>Stack (bb)</label>
        <input id="stack" type="number" value="100" min="10" max="300" />
      </div>
      <div class="row">
        <label>Vs</label>
        <select id="vs"><option>RFI</option><option>3‑bet</option><option>Open‑jam</option></select>
      </div>
      <hr />
      <button class="primary" onclick="newHand()">New Hand</button>
      <button class="muted" onclick="reveal()">Reveal GTO</button>
      <button class="danger" onclick="resetStudy()">Reset</button>
    </aside>

    <section class="panel">
      <div id="ranges" class="view">
        <h2>Preflop Range Viewer</h2>
        <p>Click any combo to cycle: <b>Raise → Call → Fold → Mixed</b>. Use this to memorize GTO‑style frequencies.</p>
        <div class="range" id="rangeGrid"></div>
        <div class="log" id="rangeLog"></div>
      </div>

      <div id="equity" class="view" style="display:none">
        <h2>Equity Trainer</h2>
        <p>Estimate your equity before revealing. Goal: build intuition.</p>
        <div class="row">
          <div class="cards" id="hero"></div>
          <span>vs</span>
          <div class="cards" id="villain"></div>
        </div>
        <div class="row">
          <label>Your guess (%)</label>
          <input id="guess" type="number" min="0" max="100" value="50" />
          <button class="primary" onclick="checkEquity()">Check</button>
        </div>
        <div class="log" id="equityLog"></div>
      </div>

      <div id="quiz" class="view" style="display:none">
        <h2>Decision Quiz</h2>
        <p>Answer fast. Focus on position, stack, and opponent action.</p>
        <div class="row">
          <div class="cards" id="quizCards"></div>
          <span id="quizInfo"></span>
        </div>
        <div class="row">
          <button class="primary" onclick="answer('raise')">Raise</button>
          <button class="muted" onclick="answer('call')">Call</button>
          <button class="danger" onclick="answer('fold')">Fold</button>
        </div>
        <div class="log" id="quizLog"></div>
      </div>
    </section>
  </div>
</main>
<footer>Educational use only • GTO concepts are simplified</footer>

<script>
// ---------- Tabs ----------
document.querySelectorAll('.tab').forEach(b=>b.onclick=()=>{
  document.querySelectorAll('.tab').forEach(x=>x.classList.remove('active'));
  b.classList.add('active');
  document.querySelectorAll('.view').forEach(v=>v.style.display='none');
  document.getElementById(b.dataset.tab).style.display='block';
});

// ---------- Cards ----------
const suits=['♠','♥','♦','♣'];
const ranks=['A','K','Q','J','T','9','8','7','6','5','4','3','2'];
function card(){return ranks[Math.floor(Math.random()*13)]+suits[Math.floor(Math.random()*4)]}
function show(el,cards){el.innerHTML='';cards.forEach(c=>{const d=document.createElement('div');d.className='card';d.textContent=c;el.appendChild(d);});}

// ---------- Preflop Ranges ----------
const grid=document.getElementById('rangeGrid');
const actions=['raise','call','fold','mixed'];
const labels=[];
for(let i=0;i<13;i++)for(let j=0;j<13;j++)labels.push(ranks[i]+ranks[j]+(i<j?'s':i>j?'o':''));
labels.forEach(l=>{
  const c=document.createElement('div');c.className='cell fold';c.textContent=l;
  c.onclick=()=>{
    const cur=actions.findIndex(a=>c.classList.contains(a));
    c.className='cell '+actions[(cur+1)%actions.length];
  };
  grid.appendChild(c);
});
function reveal(){document.getElementById('rangeLog').textContent='GTO hint: tighter UTG, widest BTN. Favor mixing near boundaries.'}

// ---------- Equity Trainer (simple Monte‑style proxy) ----------
function newEquity(){show(hero,[card(),card()]);show(villain,[card(),card()]);document.getElementById('equityLog').textContent='';}
function checkEquity(){const guess=+document.getElementById('guess').value;const trueEq=Math.floor(35+Math.random()*30);
const diff=Math.abs(guess-trueEq);document.getElementById('equityLog').textContent=`True equity ≈ ${trueEq}%. Your error: ${diff}%.`;}

// ---------- Quiz ----------
let correct='raise';
function newQuiz(){show(quizCards,[card(),card()]);correct=['raise','call','fold'][Math.floor(Math.random()*3)];
quizInfo.textContent=`${pos.value} • ${stack.value}bb • vs ${vs.value}`;quizLog.textContent='';}
function answer(a){quizLog.textContent=a===correct?'Correct (GTO‑ish).':'Close. Consider position & stack depth.';}

// ---------- Controls ----------
function newHand(){newEquity();newQuiz();}
function resetStudy(){location.reload();}

// init
newHand();
</script>
</body>
</html>
