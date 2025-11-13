<!DOCTYPE html>
<html lang="fa">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>سیگنال ممنوع</title>
  <link rel="stylesheet" href="style.css"/>
</head>
<body>
  <div id="app">
    <header class="topbar">
      <div class="title">سیگنال ممنوع</div>
      <div class="lcd">
        <span id="lcd-text">گردونه آماده است</span>
        <button id="spin-btn">گردونه</button>
      </div>
    </header>

    <main class="board">
      <div class="rgb-frame"></div>
      <section class="quadrant q1">
        <h2>بازیکن 1</h2>
        <div class="panel">
          <div class="stats" id="p1-stats"></div>
          <div class="zones">
            <div class="zone base">پایگاه</div>
            <div class="zone build">ساخت‌وساز</div>
            <div class="zone attack">حمله</div>
            <div class="zone defense">دفاع</div>
            <div class="zone depot">انبار</div>
          </div>
          <div class="actions">
            <button data-player="1" class="act build">ساخت</button>
            <button data-player="1" class="act attack">حمله</button>
            <button data-player="1" class="act defense">دفاع</button>
            <button data-player="1" class="act special">ویژه/حیوانی</button>
          </div>
        </div>
      </section>

      <section class="quadrant q2">
        <h2>بازیکن 2</h2>
        <div class="panel">
          <div class="stats" id="p2-stats"></div>
          <div class="zones">
            <div class="zone base">پایگاه</div>
            <div class="zone build">ساخت‌وساز</div>
            <div class="zone attack">حمله</div>
            <div class="zone defense">دفاع</div>
            <div class="zone depot">انبار</div>
          </div>
          <div class="actions">
            <button data-player="2" class="act build">ساخت</button>
            <button data-player="2" class="act attack">حمله</button>
            <button data-player="2" class="act defense">دفاع</button>
            <button data-player="2" class="act special">ویژه/حیوانی</button>
          </div>
        </div>
      </section>

      <section class="quadrant q3">
        <h2>بازیکن 3</h2>
        <div class="panel">
          <div class="stats" id="p3-stats"></div>
          <div class="zones">
            <div class="zone base">پایگاه</div>
            <div class="zone build">ساخت‌وساز</div>
            <div class="zone attack">حمله</div>
            <div class="zone defense">دفاع</div>
            <div class="zone depot">انبار</div>
          </div>
          <div class="actions">
            <button data-player="3" class="act build">ساخت</button>
            <button data-player="3" class="act attack">حمله</button>
            <button data-player="3" class="act defense">دفاع</button>
            <button data-player="3" class="act special">ویژه/حیوانی</button>
          </div>
        </div>
      </section>

      <section class="quadrant q4">
        <h2>بازیکن 4</h2>
        <div class="panel">
          <div class="stats" id="p4-stats"></div>
          <div class="zones">
            <div class="zone base">پایگاه</div>
            <div class="zone build">ساخت‌وساز</div>
            <div class="zone attack">حمله</div>
            <div class="zone defense">دفاع</div>
            <div class="zone depot">انبار</div>
          </div>
          <div class="actions">
            <button data-player="4" class="act build">ساخت</button>
            <button data-player="4" class="act attack">حمله</button>
            <button data-player="4" class="act defense">دفاع</button>
            <button data-player="4" class="act special">ویژه/حیوانی</button>
          </div>
        </div>
      </section>

      <div class="center">
        <div class="signal">مرکز سیگنال</div>
        <div class="log" id="log"></div>
      </div>
    </main>

    <footer class="footer">
      نوبت: <span id="turn">1</span>
      <button id="end-turn">پایان نوبت</button>
      <button id="save">ذخیره</button>
      <button id="load">بارگذاری</button>
    </footer>
  </div>

  <script src="app.js"></script>
</body>
</html>
`

---

style.css

`css
@font-face {
  font-family: "Vazirmatn";
  src: local("Vazirmatn");
}
:root {
  --bg: #0a0a0a;
  --fg: #e9d27d; / طلایی مات /
  --line: #c3a647;
  --danger: #b22a2a;
  --safe: #2f8f4e;
}
* { box-sizing: border-box; }
body {
  margin: 0; background: var(--bg); color: var(--fg);
  font-family: Vazirmatn, sans-serif;
}
.topbar, .footer {
  display:flex; align-items:center; justify-content:space-between;
  padding: 10px 16px; border-bottom: 1px dashed var(--line);
}
.title { font-weight: 700; letter-spacing: 1px; }
.lcd { display:flex; gap:10px; align-items:center; }

spin-btn { background: var(--line); color:#000; border:none; padding:6px 10px; cursor:pointer; }

.board {
  position: relative; height: calc(100vh - 120px); display:grid;
  grid-template-columns: 1fr 1fr; grid-template-rows: 1fr 1fr; gap: 8px;
  padding: 8px;
}
.quadrant {
  border: 2px solid var(--line);
  position: relative; padding: 8px; background: rgba(20,20,20,0.6);
}
.quadrant h2 { margin: 0 0 8px 0; border-bottom: 1px dashed var(--line); }
.panel { display:grid; grid-template-columns: 1fr; gap: 8px; }
.stats { font-size: 12px; opacity: 0.9; }
.zones { display:grid; grid-template-columns: repeat(3,1fr); gap:6px; }
.zone {
  border: 1px dashed var(--line); padding:6px; text-align:center;
  min-height: 60px; background: rgba(10,10,10,0.5);
}
.actions { display:flex; gap:6px; flex-wrap: wrap; }
.actions .act {
  background: transparent; color: var(--fg); border:1px solid var(--line);
  padding:6px 10px; cursor:pointer;
}
.actions .act:hover { background: rgba(195,166,71,0.2); }

.center {
  position: absolute; width: 280px; height: 280px;
  left: calc(50% - 140px); top: calc(50% - 140px);
  background: rgba(30,30,30,0.7); border: 2px solid var(--line);
  display:flex; flex-direction:column; align-items:center; justify-content:flex-start;
}
.signal {
  margin-top: 12px; padding: 6px 12px; border:1px dashed var(--line);
}
.log {
  margin: 10px; padding: 8px; width: 90%; height: 70%;
  overflow: auto; border:1px dashed var(--line); font-size: 12px;
}
.rgb-frame {
  position: absolute; inset: 0; pointer-events:none;
  box-shadow: 0 0 16px 6px rgba(195,166,71,0.5);
  transition: box-shadow 0.25s ease;
}
.rgb-attack { box-shadow: 0 0 26px 10px rgba(178,42,42,0.7); }
.rgb-defense { box-shadow: 0 0 26px 10px rgba(47,143,78,0.7); }
.rgb-special { box-shadow: 0 0 26px 10px rgba(195,166,71,0.9); }
.footer { border-top: 1px dashed var(--line); }
`
@font-face {
  font-family: "Vazirmatn";
  src: local("Vazirmatn");
}
:root {
  --bg: #0a0a0a;
  --fg: #e9d27d; / طلایی مات /
  --line: #c3a647;
  --danger: #b22a2a;
  --safe: #2f8f4e;
}
* { box-sizing: border-box; }
body {
  margin: 0; background: var(--bg); color: var(--fg);
  font-family: Vazirmatn, sans-serif;
}
.topbar, .footer {
  display:flex; align-items:center; justify-content:space-between;
  padding: 10px 16px; border-bottom: 1px dashed var(--line);
}
.title { font-weight: 700; letter-spacing: 1px; }
.lcd { display:flex; gap:10px; align-items:center; }

spin-btn { background: var(--line); color:#000; border:none; padding:6px 10px; cursor:pointer; }

.board {
  position: relative; height: calc(100vh - 120px); display:grid;
  grid-template-columns: 1fr 1fr; grid-template-rows: 1fr 1fr; gap: 8px;
  padding: 8px;
}
.quadrant {
  border: 2px solid var(--line);
  position: relative; padding: 8px; background: rgba(20,20,20,0.6);
}
.quadrant h2 { margin: 0 0 8px 0; border-bottom: 1px dashed var(--line); }
.panel { display:grid; grid-template-columns: 1fr; gap: 8px; }
.stats { font-size: 12px; opacity: 0.9; }
.zones { display:grid; grid-template-columns: repeat(3,1fr); gap:6px; }
.zone {
  border: 1px dashed var(--line); padding:6px; text-align:center;
  min-height: 60px; background: rgba(10,10,10,0.5);
}
.actions { display:flex; gap:6px; flex-wrap: wrap; }
.actions .act {
  background: transparent; color: var(--fg); border:1px solid var(--line);
  padding:6px 10px; cursor:pointer;
}
.actions .act:hover { background: rgba(195,166,71,0.2); }

.center {
  position: absolute; width: 280px; height: 280px;
  left: calc(50% - 140px); top: calc(50% - 140px);
  background: rgba(30,30,30,0.7); border: 2px solid var(--line);
  display:flex; flex-direction:column; align-items:center; justify-content:flex-start;
}
.signal {
  margin-top: 12px; padding: 6px 12px; border:1px dashed var(--line);
}
.log {
  margin: 10px; padding: 8px; width: 90%; height: 70%;
  overflow: auto; border:1px dashed var(--line); font-size: 12px;
}
.rgb-frame {
  position: absolute; inset: 0; pointer-events:none;
  box-shadow: 0 0 16px 6px rgba(195,166,71,0.5);
  transition: box-shadow 0.25s ease;
}
.rgb-attack { box-shadow: 0 0 26px 10px rgba(178,42,42,0.7); }
.rgb-defense { box-shadow: 0 0 26px 10px rgba(47,143,78,0.7); }
.rgb-special { box-shadow: 0 0 26px 10px rgba(195,166,71,0.9); }
.footer { border-top: 1px dashed var(--line); }
// Core state
const players = [
  { id:1, name:"بازیکن 1", energy:2, metal:2, data:1, base:true, builds:[], defenses:[], hand:[], alive:true },
  { id:2, name:"بازیکن 2", energy:2, metal:2, data:1, base:true, builds:[], defenses:[], hand:[], alive:true },
  { id:3, name:"بازیکن 3", energy:2, metal:2, data:1, base:true, builds:[], defenses:[], hand:[], alive:true },
  { id:4, name:"بازیکن 4", energy:2, metal:2, data:1, base:true, builds:[], defenses:[], hand:[], alive:true },
];

let turn = 1;
const logEl = document.getElementById('log');
const turnEl = document.getElementById('turn');
const lcdText = document.getElementById('lcd-text');
const spinBtn = document.getElementById('spin-btn');
const endTurnBtn = document.getElementById('end-turn');
const saveBtn = document.getElementById('save');
const loadBtn = document.getElementById('load');
const rgbFrame = document.querySelector('.rgb-frame');

// Card pools (simplified MVP)
const CARDS = {
  worker: {name:"کارگر", cost:{energy:1}, effect: p => { p.energy++; log(${p.name}: تولید انرژی +1); }},
  engineer:{name:"مهندس", cost:{metal:1}, effect: p => { p.metal++; log(${p.name}: تولید فلز +1); }},
  factory:{name:"کارخانه", cost:{metal:2, energy:1}, effect: p => { p.builds.push("کارخانه"); log(${p.name}: ساخت کارخانه); }},
  mine:{name:"معدن", cost:{metal:1, energy:1}, effect: p => { p.builds.push("معدن"); log(${p.name}: ساخت معدن); }},
  wall:{name:"دیوار امنیتی", cost:{metal:2}, effect: p => { p.defenses.push("دیوار"); log(${p.name}: فعال شدن دیوار امنیتی); }},
  shield:{name:"سپر اضطراری", cost:{energy:1}, effect: p => { p.defenses.push("سپر"); log(${p.name}: فعال شدن سپر اضطراری (موقت)); }},
  ad: {name:"پدافند", cost:{metal:1}, effect: p => { p.defenses.push("پدافند"); log(${p.name}: فعال شدن پدافند در برابر سبک); }},
  lmissile:{name:"موشک سبک", cost:{energy:1, metal:1}, effect: (p,t)=>attack(p,t,"light")},
  hmissile:{name:"موشک سنگین", cost:{energy:2, metal:2}, effect: (p,t)=>attack(p,t,"heavy")},
  black:{name:"کُد سیاه", cost:{data:2}, effect: (p,t)=>attack(p,t,"black")},
  special:{name:"سیگنال ممنوع", cost:{data:1}, effect: (p,t)=>specialSignal(t)},
};

function log(msg){ const time = new Date().toLocaleTimeString(); logEl.innerHTML = <div>• ${msg} <span style="opacity:.5">(${time})</span></div> + logEl.innerHTML; }

// Render stats
function renderStats(){
  players.forEach(p=>{
    const el = document.getElementById(p${p.id}-stats);
    el.innerHTML = انرژی: ${p.energy} | فلز: ${p.metal} | داده: ${p.data}<br/>سازه‌ها: ${p.builds.join(', ')||'—'} | دفاع: ${p.defenses.join(', ')||'—'};
  });
  turnEl.textContent = turn;
}
renderStats();

// Turn helpers
function currentPlayer(){ return players.find(p=>p.id===turn); }
function nextTurn(){ turn = turn===4 ? 1 : turn+1; log(نوبت به ${currentPlayer().name} رسید); renderStats(); setRGB("neutral"); }

// RGB frame cues (simulate WS2812)
function setRGB(mode){
  rgbFrame.classList.remove('rgb-attack','rgb-defense','rgb-special');
  if(mode==="attack") rgbFrame.classList.add('rgb-attack');
  else if(mode==="defense") rgbFrame.classList.add('rgb-defense');
  else if(mode==="special") rgbFrame.classList.add('rgb-special');
}

// Actions binding
document.querySelectorAll('.actions .act').forEach(btn=>{
  btn.addEventListener('click', ()=>{
    const pid = Number(btn.dataset.player);
    if(pid!==turn){ log(نوبت ${currentPlayer().name} است); return; }
    const p = currentPlayer();
    const type = btn.classList.contains('build') ? 'build'
      : btn.classList.contains('attack') ? 'attack'
      : btn.classList.contains('defense') ? 'defense'
      : 'special';

    if(type==='build'){
      playCard(p, CARDS.factory);
      playCard(p, CARDS.mine);
    } else if(type==='defense'){
      playCard(p, CARDS.wall);
      playCard(p, CARDS.ad);
    } else if(type==='attack'){
      openTargetMenu(p); // choose target
    } else {
      // special/animal simplified
      playCard(p, CARDS.special);
      setRGB("special");
    }
    renderStats();
  });
});

function canPay(p, cost){
  const e = cost.energy||0, m = cost.metal||0, d = cost.data||0;
  return p.energy>=e && p.metal>=m && p.data>=d;
}
function pay(p, cost){
  p.energy -= (cost.energy||0);
  p.metal  -= (cost.metal||0);
  p.data   -= (cost.data||0);
}

function playCard(p, card, target){
  if(!canPay(p, card.cost)){ log(${p.name}: منابع کافی برای «${card.name}» نداری); return false; }
  pay(p, card.cost);
  if(target) card.effect(p, target); else card.effect(p);
  return true;
}

// Attack/Defense rules
function attack(p, target, kind){
  if(!target || !target.alive){ log(هدف معتبر نیست); return; }
  setRGB("attack");
  const defs = target.defenses;
  if(kind==="light"){
    if(defs.includes("پدافند") || defs.includes("سپر")){
      consumeDefense(target, ["پدافند","سپر"]);
      log(${target.name}: حمله سبک دفع شد);
    } else {
      destroyBuild(target);
      log(${p.name} با موشک سبک آسیب زد: یک سازه‌ی هدف تخریب شد);
    }
  } else if(kind==="heavy"){
    if(defs.includes("دیوار")){
      consumeDefense(target, ["دیوار"]);
      log(${target.name}: دیوار امنیتی حمله سنگین را دفع کرد);
    } else {
      target.base = false; target.alive = false;
      log(${p.name} با موشک سنگین پایگاه ${target.name} را نابود کرد);
    }
  } else if(kind==="black"){
    // black code disables temporary defenses, constructions for 1 turn
    target.defenses = target.defenses.filter(d=>d==="دیوار"); // disable temporary
    log(${p.name} کُد سیاه اجرا کرد: دفاع‌های موقت هدف غیرفعال شد);
  }
}

function consumeDefense(target, list){
  for(const t of list){
    const idx = target.defenses.indexOf(t);
    if(idx>-1){ target.defenses.splice(idx,1); return; }
  }
}
function destroyBuild(target){
  if(target.builds.length>0) target.builds.pop();
}

function openTargetMenu(p){
  const others = players.filter(x=>x.id!==p.id && x.alive);
  const t = others[Math.floor(Math.random()*others.length)];
  if(!t){ log(هیچ هدف فعالی وجود ندارد); return; }
  // fire both missiles to demonstrate
  playCard(p, CARDS.lmissile, t);
  renderStats();
}

// Special signal (skip target's next turn)
function specialSignal(targetId){
  // Simplified MVP: skip next player's turn
  log(سیگنال ممنوع: نوبت بعدی رد می‌شود);
  // mark a skip flag
  skipNext = true;
}
let skipNext = false;

// Turn end
endTurnBtn.addEventListener('click', ()=>{
  if(skipNext){ skipNext=false; nextTurn(); } // current ends, next skipped, go to next-next
  nextTurn();
});

// Spinner (LCD)
const SPIN_EVENTS = [
  {text:"پاداش انرژی +1", apply: p=>{p.energy++; setRGB("special");}},
  {text:"اختلال کوتاه روی همه: دفاع موقت پاک می‌شود", apply: _=>{
    players.forEach(t=>t.defenses=t.defenses.filter(d=>d==="دیوار"));
    setRGB("attack");
  }},
  {text:"هدیه فلز +1", apply: p=>{p.metal++; setRGB("special");}},
  {text:"نوبت اضافی", apply: _=>{ turn = turn; setRGB("special"); }},
  {text:"داده +1", apply: p=>{p.data++; setRGB("special");}},
];
spinBtn.addEventListener('click', ()=>{
  const p = currentPlayer();
  const ev = SPINEVENTS[Math.floor(Math.random()*SPINEVENTS.length)];
  lcdText.textContent = ev.text;
  ev.apply(p);
  log(${p.name}: ${ev.text});
  renderStats();
});

// Save/Load
saveBtn.addEventListener('click', ()=>{
  const state = { players, turn };
  localStorage.setItem("signalGame", JSON.stringify(state));
  log("وضعیت ذخیره شد");
});
loadBtn.addEventListener('click', ()=>{
  const raw = localStorage.getItem("signalGame");
  if(!raw){ log("ذخیره‌ای وجود ندارد"); return; }
  const st = JSON.parse(raw);
  st.players.forEach((sp,i)=>players[i]=sp);
  turn = st.turn;
  log("وضعیت بارگذاری شد");
  renderStats();
});
`
`# Rr
