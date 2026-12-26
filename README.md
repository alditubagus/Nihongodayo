# Nihongodayo
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#0b1120">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Nihongo N2">
<title>Nihongo N2 — 30 Kotoba per Hari</title>
<link rel="manifest" href="manifest.json">
<link rel="icon" href="icon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="icon.svg">
<style>
:root{--bg:#0b1120;--card:#151f33;--card2:#1c2942;--line:#26344f;--text:#e8eefc;--muted:#8ea0c0;--accent:#ff6b9d;--accent2:#ffb3cc;--ok:#34d399;--no:#f87171}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;padding:0;height:100%}
[hidden]{display:none!important}
body{min-height:100vh;font-family:"Segoe UI",system-ui,-apple-system,sans-serif;background:radial-gradient(1200px 600px at 50% -10%,#1e2b47 0%,#0b1120 60%);color:var(--text);display:flex;justify-content:center;padding:16px 14px calc(24px + env(safe-area-inset-bottom,0px))}
.app{width:100%;max-width:620px}
.topbar{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-bottom:14px}
.brand{display:flex;align-items:center;gap:10px}
.logo{width:42px;height:42px;border-radius:13px;display:grid;place-items:center;background:linear-gradient(135deg,var(--accent),#ff9a76);color:#fff;font-size:20px;font-weight:700;font-family:"Noto Sans JP",sans-serif;box-shadow:0 8px 20px rgba(255,107,157,.35)}
.brand h1{margin:0;font-size:16px}
.brand p{margin:2px 0 0;font-size:11px;color:var(--muted)}
.stats{display:flex;gap:6px}
.stat{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:5px 10px;text-align:center;min-width:56px}
.stat .num{display:block;font-size:15px;font-weight:700;color:var(--accent2)}
.stat .lbl{display:block;font-size:9px;color:var(--muted);text-transform:uppercase;letter-spacing:.5px}
h2.sec{font-size:14px;color:var(--muted);text-transform:uppercase;letter-spacing:.8px;margin:14px 0 10px}
.daygrid{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}
@media(min-width:420px){.daygrid{grid-template-columns:repeat(5,1fr)}}
.day{background:linear-gradient(180deg,var(--card2),var(--card));border:1px solid var(--line);border-radius:12px;padding:10px 6px;text-align:center;cursor:pointer;transition:.15s;touch-action:manipulation;color:var(--text);font-family:inherit}
.day:hover{border-color:var(--accent);transform:translateY(-1px)}
.day:active{transform:scale(.97)}
.day .dnum{font-size:15px;font-weight:700}
.day .dsub{font-size:10px;color:var(--muted);margin-top:2px}
.day.done{border-color:var(--ok);background:rgba(52,211,153,.1)}
.day.done .dnum{color:var(--ok)}
.day.partial{border-color:var(--accent)}
.day.partial .dnum{color:var(--accent2)}
.card{background:linear-gradient(180deg,var(--card2),var(--card));border:1px solid var(--line);border-radius:18px;padding:18px;box-shadow:0 20px 50px rgba(0,0,0,.35)}
.quizhead{display:flex;justify-content:space-between;align-items:center;margin-bottom:10px}
.daylabel{font-size:13px;color:var(--muted)}
.daylabel b{color:var(--accent2)}
.badge{font-size:11px;font-weight:600;padding:4px 10px;border-radius:99px;background:rgba(255,107,157,.15);color:var(--accent2);border:1px solid rgba(255,107,157,.3)}
.progress{height:6px;border-radius:99px;background:#0e1626;overflow:hidden;margin-bottom:14px}
.progress .bar{height:100%;width:0;background:linear-gradient(90deg,var(--accent),#ff9a76);transition:width .3s}
.question{margin:4px 0;font-size:32px;line-height:1.2;text-align:center;letter-spacing:1px;font-family:"Noto Sans JP","Hiragino Sans","Yu Gothic",Meiryo,sans-serif;word-break:break-word}
.q-arti{font-size:0.5em;color:var(--muted);font-weight:400;letter-spacing:0;display:inline-block;margin-left:4px;word-break:break-word}
.hint{margin:0 0 16px;text-align:center;font-size:12px;color:var(--muted)}
.options{display:grid;gap:8px}
.option{display:flex;align-items:center;gap:10px;width:100%;text-align:left;cursor:pointer;background:var(--card2);color:var(--text);border:1px solid var(--line);border-radius:12px;padding:12px 14px;font-size:16px;transition:.15s;font-family:"Noto Sans JP","Hiragino Sans","Yu Gothic",Meiryo,sans-serif;touch-action:manipulation}
.option:hover:not(:disabled){border-color:var(--accent);background:#22314f}
.option:disabled{cursor:default;opacity:.9}
.option .key{flex:0 0 24px;height:24px;border-radius:7px;display:grid;place-items:center;font-size:11px;font-weight:700;background:#0e1626;color:var(--muted);font-family:"Segoe UI",sans-serif}
.option.correct{border-color:var(--ok);background:rgba(52,211,153,.14)}
.option.correct .key{background:var(--ok);color:#062a1e}
.option.wrong{border-color:var(--no);background:rgba(248,113,113,.14)}
.option.wrong .key{background:var(--no);color:#3a0a0a}
.feedback{margin-top:12px;font-size:13px;min-height:18px;font-weight:600;text-align:center;font-family:"Noto Sans JP","Segoe UI",sans-serif}
.feedback.ok{color:var(--ok)}
.feedback.no{color:var(--no)}
.btn{margin-top:12px;width:100%;padding:13px;border-radius:12px;border:none;cursor:pointer;font-size:14px;font-weight:700;background:linear-gradient(135deg,var(--accent),#ff9a76);color:#fff;box-shadow:0 10px 24px rgba(255,107,157,.3);touch-action:manipulation}
.btn:active{transform:translateY(1px)}
.btn.ghost{background:transparent;border:1px solid var(--line);color:var(--muted);box-shadow:none;font-weight:600}
.result{text-align:center}
.scorebig{font-size:52px;font-weight:800;margin:4px 0;color:var(--accent2);line-height:1}
.scoresub{color:var(--muted);font-size:13px;margin:0 0 12px}
.chips{display:flex;gap:6px;justify-content:center;flex-wrap:wrap;margin-bottom:14px}
.chip{font-size:11px;padding:5px 10px;border-radius:99px;background:var(--card2);border:1px solid var(--line);color:var(--muted)}
.review{text-align:left;margin-top:14px;border-top:1px dashed var(--line);padding-top:12px}
.review h3{font-size:11px;text-transform:uppercase;letter-spacing:.7px;color:var(--muted);margin:0 0 8px}
.review ul{list-style:none;margin:0;padding:0;display:grid;gap:8px}
.review li{background:var(--card2);border:1px solid var(--line);border-radius:10px;padding:8px 10px;font-size:13px;display:grid;gap:3px;font-family:"Noto Sans JP","Segoe UI",sans-serif}
.review .rq{font-weight:700}
.review .ra{color:var(--ok);font-size:12px}
.review .rc{color:var(--no);font-size:12px}
.perfect{margin-top:14px;padding:12px;border-radius:12px;background:rgba(52,211,153,.12);border:1px solid rgba(52,211,153,.3);color:var(--ok);font-weight:600;font-size:13px}
.footnote{margin-top:12px;text-align:center;font-size:10px;color:#5b6b88}
</style>
</head>
<body>
<div class="app">
  <header class="topbar">
    <div class="brand">
      <div class="logo">N2</div>
      <div>
        <h1>Nihongo N2 Harian</h1>
        <p>30 kotoba per hari</p>
      </div>
    </div>
    <div class="stats">
      <div class="stat"><span class="num" id="streakNum">0</span><span class="lbl">Streak</span></div>
      <div class="stat"><span class="num" id="doneNum">0</span><span class="lbl">Selesai</span></div>
    </div>
  </header>
  <section id="dayList">
    <h2 class="sec">Pilih Hari Belajar</h2>
    <div class="daygrid" id="dayGrid"></div>
    <p class="footnote">Total <span id="totalWords">0</span> kotoba · <span id="totalDays">0</span> hari</p>
  </section>
  <section class="card" id="quiz" hidden>
    <div class="quizhead">
      <span class="daylabel">Hari <b id="dayLabel">1</b> · <span id="counter">1 / 30</span></span>
      <span class="badge" id="badge">Baca Kanji</span>
    </div>
    <div class="progress"><div class="bar" id="bar"></div></div>
    <h2 class="question" id="question">—</h2>
    <p class="hint" id="hint">—</p>
    <div class="options" id="options"></div>
    <div class="feedback" id="feedback"></div>
    <button class="btn" id="nextBtn" hidden>Lanjut →</button>
    <button class="btn ghost" id="backBtn">← Kembali ke Daftar Hari</button>
  </section>
  <section class="card result" id="result" hidden></section>
  <p class="footnote">Tekan A/B/C/D atau 1–4 · Enter untuk lanjut</p>
</div>

<script>
(function(){
'use strict';

/* ============================================================
   TEMPEL DATA KOTOBA DI SINI
   Format: kanji|kana|arti (satu per baris)
   Ambil dari pesan "Bagian 1" sampai "Bagian 4" di chat.
   ============================================================ */
const RAW = `
穴|あな|lubang
雲|くも|awan
畑|はたけ|ladang, kebun
`;

/* ============================================================
   JANGAN UBAH DI BAWAH INI
   ============================================================ */
const VOCAB = RAW.trim().split('\n').map(l=>{
  const p = l.split('|');
  return { kanji:p[0]||'', kana:p[1]||'', arti:p[2]||'' };
}).filter(v=>v.kanji || v.kana || v.arti);

const PER_DAY = 30;
const DAYS = [];
for(let i=0;i<VOCAB.length;i+=PER_DAY) DAYS.push(VOCAB.slice(i, i+PER_DAY));

const $ = id => document.getElementById(id);
const store = {
  get(k,d){ try{ const v=localStorage.getItem(k); return v===null?d:v; }catch(e){ return d; } },
  set(k,v){ try{ localStorage.setItem(k,v); }catch(e){} }
};
const K = { done:'nh_done', streak:'nh_streak', last:'nh_last', best:'nh_best' };

function getDone(){ try{ return JSON.parse(store.get(K.done,'[]')); }catch(e){ return []; } }
function setDone(a){ store.set(K.done, JSON.stringify(a)); }
function pad2(n){ return String(n).padStart(2,'0'); }
function todayStr(){ const d=new Date(); return d.getFullYear()+'-'+pad2(d.getMonth()+1)+'-'+pad2(d.getDate()); }
function yesterdayStr(){ const d=new Date(); d.setDate(d.getDate()-1); return d.getFullYear()+'-'+pad2(d.getMonth()+1)+'-'+pad2(d.getDate()); }
function shuffle(a){ for(let i=a.length-1;i>0;i--){ const j=Math.floor(Math.random()*(i+1)); [a[i],a[j]]=[a[j],a[i]]; } return a; }
function esc(s){ return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])); }

let curDay = 0;
let session = [];
let answers = [];
let locked = false;
let currentOptions = null;

const dayListSec = $('dayList');
const quizSec = $('quiz');
const resultSec = $('result');

function show(sec){
  dayListSec.hidden = sec !== 'list';
  quizSec.hidden = sec !== 'quiz';
  resultSec.hidden = sec !== 'result';
  window.scrollTo({top:0,behavior:'smooth'});
}
function updateStats(){
  $('streakNum').textContent = store.get(K.streak,'0');
  $('doneNum').textContent = getDone().length;
}

function renderDays(){
  const done = getDone();
  const grid = $('dayGrid');
  grid.innerHTML = '';
  DAYS.forEach((d, i) => {
    const dayNum = i + 1;
    const isDone = done.includes(dayNum);
    const b = document.createElement('button');
    b.className = 'day' + (isDone ? ' done' : '') + (d.length < PER_DAY ? ' partial' : '');
    b.innerHTML = '<div class="dnum">' + (isDone ? '✓ ' : '') + dayNum + '</div>' +
                  '<div class="dsub">' + d.length + ' kotoba</div>';
    b.addEventListener('click', () => startDay(i));
    grid.appendChild(b);
  });
  $('totalWords').textContent = VOCAB.length;
  $('totalDays').textContent = DAYS.length;
  updateStats();
}

function startDay(dayIdx){
  curDay = dayIdx;
  const words = DAYS[dayIdx];
  session = shuffle(words.map(w => {
    const hasKanji = /[\u4e00-\u9fff]/.test(w.kanji);
    const hasKana = w.kana && w.kana.trim() !== '' && w.kana !== '—';
    let type;
    if(hasKanji && hasKana){
      const t = ['baca','tulis','arti'];
      type = t[Math.floor(Math.random()*t.length)];
    } else {
      type = 'arti';
    }
    return { word: w, type };
  }));
  answers = [];
  locked = false;
  show('quiz');
  renderQ();
}

function buildOptions(item, pool){
  const w = item.word;
  const type = item.type;
  let q, correct, field;
  if(type === 'baca'){ q = w.kanji; correct = w.kana; field = 'kana'; }
  else if(type === 'tulis'){ q = w.kana; correct = w.kanji; field = 'kanji'; }
  else { q = w.arti; correct = w.kanji; field = 'kanji'; }

  const fromDay = pool.map(x=>x[field]).filter(v=>v && v!==correct);
  const fromAll = VOCAB.map(x=>x[field]).filter(v=>v && v!==correct);
  let poolValues = [...new Set(fromDay)];
  shuffle(poolValues);
  let distractors = poolValues.slice(0,3);
  if(distractors.length < 3){
    const extra = shuffle([...new Set(fromAll)]).filter(v=>!distractors.includes(v));
    while(distractors.length < 3 && extra.length) distractors.push(extra.pop());
  }
  const options = shuffle([correct, ...distractors]);
  return { q, options, correctIndex: options.indexOf(correct) };
}

const TYPE_LABEL = { baca:'Baca Kanji', tulis:'Tulis Kanji', arti:'Arti' };
const TYPE_HINT = { baca:'Pilih cara baca (hiragana) yang benar.', tulis:'Pilih kanji yang tepat.', arti:'Pilih kanji yang sesuai dengan arti berikut.' };

function renderQ(){
  const idx = answers.length;
  if(idx >= session.length){ finish(); return; }
  const item = session[idx];
  currentOptions = buildOptions(item, DAYS[curDay]);
  locked = false;
  $('dayLabel').textContent = curDay + 1;
  $('counter').textContent = (idx+1) + ' / ' + session.length;
  $('badge').textContent = TYPE_LABEL[item.type];

  /* === TERJEMAHAN DI SOAL KANJI/KANA === */
  if(item.type !== 'arti' && item.word.arti){
    $('question').innerHTML = esc(currentOptions.q) +
      ' <span class="q-arti">(' + esc(item.word.arti) + ')</span>';
  } else {
    $('question').textContent = currentOptions.q;
  }
  /* ==================================== */

  $('hint').textContent = TYPE_HINT[item.type];
  $('bar').style.width = (idx / session.length * 100) + '%';
  const wrap = $('options');
  wrap.innerHTML = '';
  currentOptions.options.forEach((text, i) => {
    const b = document.createElement('button');
    b.className = 'option';
    b.innerHTML = '<span class="key">'+'ABCD'[i]+'</span><span class="text"></span>';
    b.querySelector('.text').textContent = text;
    b.addEventListener('click', () => choose(i));
    wrap.appendChild(b);
  });
  const fb = $('feedback');
  fb.textContent = ''; fb.className = 'feedback';
  $('nextBtn').hidden = true;
}

function choose(i){
  if(locked) return;
  locked = true;
  const opt = currentOptions;
  const correct = i === opt.correctIndex;
  answers.push({ q: opt.q, options: opt.options, chosenIndex: i, correctIndex: opt.correctIndex, correct });
  const buttons = Array.from(document.querySelectorAll('.option'));
  buttons.forEach((b, j) => {
    b.disabled = true;
    if(j === opt.correctIndex) b.classList.add('correct');
    else if(j === i) b.classList.add('wrong');
  });
  const fb = $('feedback');
  fb.className = 'feedback ' + (correct ? 'ok' : 'no');
  fb.textContent = correct ? '正解！ Benar!' : 'Jawaban: ' + opt.options[opt.correctIndex];
  $('bar').style.width = (answers.length / session.length * 100) + '%';
  const btn = $('nextBtn');
  btn.hidden = false;
  btn.textContent = (answers.length >= session.length) ? 'Lihat Hasil →' : 'Lanjut →';
}

function next(){
  if(!locked) return;
  if(answers.length >= session.length) finish();
  else renderQ();
}

function finish(){
  const correctCount = answers.filter(a=>a.correct).length;
  const score = Math.round(correctCount / session.length * 100);
  const dayNum = curDay + 1;
  const done = getDone();
  if(!done.includes(dayNum)){ done.push(dayNum); setDone(done); }
  const today = todayStr();
  const last = store.get(K.last,'');
  let streak = parseInt(store.get(K.streak,'0'),10) || 0;
  if(last !== today){
    streak = (last === yesterdayStr()) ? streak + 1 : 1;
    store.set(K.streak, String(streak));
    store.set(K.last, today);
  }
  const best = Math.max(score, parseInt(store.get(K.best,'0'),10) || 0);
  store.set(K.best, String(best));
  updateStats();
  renderResult(score, correctCount, streak, best, dayNum);
  show('result');
}

function renderResult(score, correctCount, streak, best, dayNum){
  const wrong = answers.filter(a=>!a.correct);
  const reviewHTML = wrong.length
    ? '<div class="review"><h3>Perlu diulang ('+wrong.length+')</h3><ul>' +
      wrong.map(a =>
        '<li>' +
          '<span class="rq">'+esc(a.q)+'</span>' +
          '<span class="ra">✓ '+esc(a.options[a.correctIndex])+'</span>' +
          '<span class="rc">✗ Jawabanmu: '+esc(a.options[a.chosenIndex])+'</span>' +
        '</li>'
      ).join('') +
      '</ul></div>'
    : '<div class="perfect">完璧！ Sempurna, tidak ada kesalahan.</div>';
  resultSec.innerHTML =
    '<h2 style="font-size:16px;color:var(--muted);font-weight:600;margin:0">Hari ' + dayNum + ' Selesai!</h2>' +
    '<div class="scorebig">'+score+'</div>' +
    '<p class="scoresub">Benar '+correctCount+' dari '+session.length+' kotoba</p>' +
    '<div class="chips">' +
      '<span class="chip">🔥 Streak '+streak+' hari</span>' +
      '<span class="chip">🏆 Terbaik '+best+'</span>' +
    '</div>' +
    reviewHTML +
    '<button class="btn" id="againBtn">Ulangi Hari Ini</button>' +
    '<button class="btn ghost" id="nextDayBtn">Hari Berikutnya →</button>' +
    '<button class="btn ghost" id="backListBtn">← Kembali ke Daftar Hari</button>';
  $('againBtn').addEventListener('click', () => startDay(curDay));
  $('nextDayBtn').addEventListener('click', () => {
    if(curDay + 1 < DAYS.length) startDay(curDay + 1);
    else { alert('Selamat! Semua hari sudah selesai. 🎉'); show('list'); renderDays(); }
  });
  $('backListBtn').addEventListener('click', () => { renderDays(); show('list'); });
}

$('nextBtn').addEventListener('click', next);
$('backBtn').addEventListener('click', () => {
  if(answers.length > 0 && answers.length < session.length){
    if(!confirm('Keluar dari kuis hari ini? Progres akan hilang.')) return;
  }
  renderDays();
  show('list');
});

document.addEventListener('keydown', e => {
  if(quizSec.hidden) return;
  const k = e.key.toLowerCase();
  const map = { '1':0,'2':1,'3':2,'4':3,'a':0,'b':1,'c':2,'d':3 };
  if(!locked && (k in map)) choose(map[k]);
  else if(locked && k === 'enter'){ e.preventDefault(); next(); }
});

renderDays();
show('list');
})();
</script>
</body>
</html>
