<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ramadan Kareem - Jumah</title>
<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700&family=EB+Garamond:ital,wght@0,400;1,400&family=Amiri:wght@400;700&display=swap" rel="stylesheet">
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    width: 100vw; min-height: 100vh;
    background: #03080f;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    gap: 20px; padding: 24px 16px;
    overflow-x: hidden;
  }

  canvas#canvas {
    position: fixed; inset: 0; z-index: 0; pointer-events: none;
  }

  /* ── Switcher ── */
  .switcher {
    position: relative; z-index: 20;
    display: flex; gap: 6px;
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(212,175,55,0.2);
    border-radius: 50px; padding: 5px;
  }
  .switcher button {
    background: none; border: none;
    color: rgba(212,175,55,0.5);
    font-family: 'Cinzel', serif;
    font-size: 0.7rem; letter-spacing: 1.5px;
    padding: 7px 14px; border-radius: 50px;
    cursor: pointer; transition: all 0.3s ease;
  }
  .switcher button.active {
    background: linear-gradient(135deg,#c8922a,#d4af37);
    color: #0a0a1a; font-weight: 700;
  }

  /* ── Card wrap ── */
  .card-wrap {
    position: relative; z-index: 10;
    transition: all 0.5s cubic-bezier(0.4,0,0.2,1);
  }
  .card-wrap.story  { width: min(390px, 92vw); }
  .card-wrap.story  .card { aspect-ratio: 9/16; }
  .card-wrap.square { width: min(440px, 92vw); }
  .card-wrap.square .card { aspect-ratio: 1/1; }

  /* ── Card ── */
  .card {
    width: 100%; position: relative;
    border-radius: 26px;
    border: 1px solid rgba(212,175,55,0.22);
    box-shadow: 0 0 0 1px rgba(255,255,255,0.03), 0 10px 70px rgba(0,0,0,0.75);
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    overflow: hidden; transition: all 0.5s ease;
    background: #060f1c;
  }
  .card-wrap.story  .card { padding: 36px 28px; gap: 0; }
  .card-wrap.square .card { padding: 28px 32px; gap: 0; }

  /* Animated sky gradient background */
  .card-bg {
    position: absolute; inset: 0; z-index: 0;
    background:
      radial-gradient(ellipse 80% 55% at 50% 5%,  rgba(130,85,15,0.38) 0%, transparent 65%),
      radial-gradient(ellipse 60% 40% at 50% 95%, rgba(55,25,100,0.38) 0%, transparent 65%),
      linear-gradient(165deg, #0d1525 0%, #060f1c 55%, #0f0919 100%);
    animation: bgPulse 8s ease-in-out infinite alternate;
  }
  @keyframes bgPulse {
    from { opacity: 1; }
    to   { opacity: 0.75; filter: brightness(1.1); }
  }

  /* Sparkle particles inside card */
  canvas#cardCanvas {
    position: absolute; inset: 0; z-index: 1; pointer-events: none;
    border-radius: 26px;
  }

  /* All content above canvas */
  .card > *:not(.card-bg):not(canvas) { position: relative; z-index: 2; }

  /* ── Arch ── */
  .arch {
    position: absolute; z-index: 2;
    top: 0; left: 50%; transform: translateX(-50%);
    width: 200px; height: 100px;
    border: 1px solid rgba(212,175,55,0.18);
    border-bottom: none; border-radius: 100px 100px 0 0;
    animation: archGlow 4s ease-in-out infinite alternate;
  }
  .arch::before {
    content: ''; position: absolute;
    top: 11px; left: 11px; right: 11px; bottom: 0;
    border: 1px solid rgba(212,175,55,0.08);
    border-bottom: none; border-radius: 90px 90px 0 0;
  }
  @keyframes archGlow {
    from { border-color: rgba(212,175,55,0.12); }
    to   { border-color: rgba(212,175,55,0.35); box-shadow: 0 0 20px rgba(212,175,55,0.08) inset; }
  }

  /* ── Corners ── */
  .corner { position: absolute; z-index: 2; width: 44px; height: 44px; }
  .c-tl { top: 14px; right: 14px; }
  .c-tr { top: 14px; left: 14px;   transform: rotate(90deg); }
  .c-bl { bottom: 14px; right: 14px; transform: rotate(270deg); }
  .c-br { bottom: 14px; left: 14px;  transform: rotate(180deg); }
  .corner::before, .corner::after { content: ''; position: absolute; background: #d4af37; transition: all 0.3s; }
  .corner::before { top:0; right:0; width:0; height:1px; animation: drawCornerH 1.2s 0.5s forwards; }
  .corner::after  { top:0; right:0; width:1px; height:0; animation: drawCornerV 1.2s 0.5s forwards; }
  @keyframes drawCornerH { to { width: 100%; opacity: 0.38; } }
  @keyframes drawCornerV { to { height: 100%; opacity: 0.38; } }

  /* ── Lanterns ── */
  .lanterns {
    position: absolute; z-index: 3; top:0; left:0; right:0;
    display: flex; justify-content: space-between;
    padding: 0 28px; pointer-events: none;
  }
  .lantern {
    font-size: 1.45rem;
    animation: swing var(--s) ease-in-out infinite alternate, lanternAppear 1s var(--d) both;
    transform-origin: top center; display: inline-block;
  }
  @keyframes swing { from { transform: rotate(-9deg); } to { transform: rotate(9deg); } }
  @keyframes lanternAppear {
    from { opacity: 0; transform: translateY(-30px) rotate(0deg); }
    to   { opacity: 0.5; }
  }

  /* ── Moon ── */
  .moon-wrap {
    animation: floatMoon 5s ease-in-out infinite, moonAppear 1.2s 0.3s both;
    flex-shrink: 0;
  }
  @keyframes floatMoon {
    0%,100% { transform: translateY(0) rotate(-2deg); }
    50%      { transform: translateY(-9px) rotate(2deg); }
  }
  @keyframes moonAppear {
    from { opacity: 0; transform: scale(0.3) translateY(-40px); }
    to   { opacity: 1; transform: scale(1) translateY(0); }
  }
  .moon { display: block; text-align: center; animation: moonGlow 3s ease-in-out infinite alternate; }
  .card-wrap.story  .moon { font-size: 3rem; }
  .card-wrap.square .moon { font-size: 2.6rem; }
  @keyframes moonGlow {
    from { filter: drop-shadow(0 0 10px rgba(212,175,55,0.5)); }
    to   { filter: drop-shadow(0 0 26px rgba(255,215,0,.9)) drop-shadow(0 0 50px rgba(212,175,55,.4)); }
  }

  /* ── Titles ── */
  .title-ar {
    font-family: 'Amiri', serif; font-weight: 700;
    background: linear-gradient(135deg, #c8922a 0%, #f5e07a 38%, #d4af37 65%, #a07020 100%);
    -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
    line-height: 1.1; text-align: center; direction: rtl;
    animation: titleReveal 1.2s 0.6s both;
    background-size: 200% 200%;
    animation: titleReveal 1.2s 0.6s both, shimmer 4s 2s linear infinite;
  }
  .card-wrap.story  .title-ar { font-size: clamp(2rem, 9vw, 2.8rem); }
  .card-wrap.square .title-ar { font-size: clamp(1.8rem, 7vw, 2.4rem); }

  @keyframes titleReveal {
    from { opacity:0; transform: scale(0.8) translateY(20px); letter-spacing: 8px; }
    to   { opacity:1; transform: scale(1) translateY(0); }
  }
  @keyframes shimmer {
    0%   { background-position: 0% 50%; }
    50%  { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
  }

  .title-en {
    font-family: 'Cinzel', serif; font-weight: 400;
    color: rgba(212,175,55,0.6); letter-spacing: 4px;
    text-align: center; direction: ltr; margin-top: 2px;
    animation: fadeUp 1s 0.8s both;
  }
  .card-wrap.story  .title-en { font-size: clamp(0.8rem, 3.5vw, 1.1rem); }
  .card-wrap.square .title-en { font-size: clamp(0.75rem, 3vw, 0.95rem); }

  /* ── Dividers ── */
  .divider {
    display: flex; align-items: center; gap: 8px; width: 82%;
    animation: fadeUp 1s 1s both;
  }
  .card-wrap.story  .divider { margin: 13px auto; }
  .card-wrap.square .divider { margin: 10px auto; }
  .divider-line {
    flex: 1; height: 1px;
    background: linear-gradient(to var(--dir,right), transparent, rgba(212,175,55,.6), transparent);
    transform: scaleX(0); transform-origin: var(--origin, right);
    animation: drawLine 1s 1.1s forwards;
  }
  .divider-line:last-child { --dir: left; --origin: left; }
  @keyframes drawLine { to { transform: scaleX(1); } }
  .divider-gem {
    width: 6px; height: 6px; background: #d4af37;
    transform: rotate(45deg) scale(0); box-shadow: 0 0 8px #d4af37;
    animation: gemPop 0.5s 1.3s cubic-bezier(0.34,1.56,0.64,1) forwards;
  }
  @keyframes gemPop { to { transform: rotate(45deg) scale(1); } }

  /* ── Date badge ── */
  .date-badge {
    display: flex; align-items: center; gap: 8px;
    background: rgba(212,175,55,0.08);
    border: 1px solid rgba(212,175,55,0.22);
    border-radius: 50px; padding: 5px 16px;
    animation: fadeUp 1s 1.1s both; flex-shrink: 0;
    position: relative; overflow: hidden;
  }
  .date-badge::before {
    content: '';
    position: absolute; top: 0; left: -100%; width: 60%; height: 100%;
    background: linear-gradient(90deg, transparent, rgba(212,175,55,0.15), transparent);
    animation: badgeSweep 3s 2s ease-in-out infinite;
  }
  @keyframes badgeSweep {
    0%   { left: -100%; }
    60%  { left: 150%; }
    100% { left: 150%; }
  }
  .card-wrap.story  .date-badge { margin-bottom: 13px; }
  .card-wrap.square .date-badge { margin-bottom: 9px; }
  .date-ar {
    font-family: 'Amiri', serif; color: rgba(212,175,55,0.85);
    font-size: clamp(0.78rem, 2.8vw, 0.9rem); direction: rtl;
  }
  .date-sep { color: rgba(212,175,55,0.35); font-size: 0.7rem; }
  .date-en {
    font-family: 'Cinzel', serif; color: rgba(212,175,55,0.6);
    font-size: clamp(0.65rem, 2.4vw, 0.75rem); letter-spacing: 1px; direction: ltr;
  }

  /* ── Body text ── */
  .body-ar {
    font-family: 'Amiri', serif;
    color: rgba(220,210,185,0.92); line-height: 2;
    text-align: center; direction: rtl; padding: 0 4px;
    animation: fadeUp 1s 1.2s both;
  }
  .card-wrap.story  .body-ar { font-size: clamp(0.95rem, 3.6vw, 1.12rem); }
  .card-wrap.square .body-ar { font-size: clamp(0.88rem, 3.2vw, 1rem); }

  .lang-divider {
    display: flex; align-items: center; gap: 10px; width: 65%;
    animation: fadeUp 1s 1.3s both;
  }
  .card-wrap.story  .lang-divider { margin: 11px 0; }
  .card-wrap.square .lang-divider { margin: 8px 0; }
  .lang-divider-line { flex:1; height:1px; background: rgba(212,175,55,0.18); }
  .lang-divider-icon {
    color: rgba(212,175,55,0.45); font-size: 0.8rem;
    animation: spinGem 6s linear infinite;
  }
  @keyframes spinGem {
    from { transform: rotate(0deg); }
    to   { transform: rotate(360deg); }
  }

  .body-en {
    font-family: 'EB Garamond', serif; font-style: italic;
    color: rgba(200,192,170,0.82); line-height: 1.85;
    text-align: center; direction: ltr; padding: 0 4px;
    animation: fadeUp 1s 1.4s both;
  }
  .card-wrap.story  .body-en { font-size: clamp(0.9rem, 3.3vw, 1.05rem); }
  .card-wrap.square .body-en { font-size: clamp(0.85rem, 3vw, 0.97rem); }

  /* ── Signature ── */
  .signature {
    display: flex; flex-direction: column; align-items: center; gap: 5px;
    animation: fadeUp 1s 1.5s both;
  }
  .card-wrap.story  .signature { margin-top: 14px; }
  .card-wrap.square .signature { margin-top: 10px; }
  .sig-line { width:55px; height:1px; background: linear-gradient(to right, transparent, rgba(212,175,55,.5), transparent); }
  .sig-wrap  { display:flex; flex-direction:column; align-items:center; gap:1px; }
  .sig-ar {
    font-family: 'Amiri', serif; font-weight:700; color: #d4af37;
    direction: rtl;
    text-shadow: 0 0 16px rgba(212,175,55,0.4);
    animation: sigPulse 3s 2s ease-in-out infinite alternate;
  }
  @keyframes sigPulse {
    from { text-shadow: 0 0 10px rgba(212,175,55,0.3); }
    to   { text-shadow: 0 0 25px rgba(255,215,0,0.7), 0 0 50px rgba(212,175,55,0.3); }
  }
  .card-wrap.story  .sig-ar { font-size: 1.2rem; }
  .card-wrap.square .sig-ar { font-size: 1.05rem; }
  .sig-en {
    font-family: 'Cinzel', serif; color: rgba(212,175,55,0.55);
    letter-spacing: 4px; direction: ltr;
  }
  .card-wrap.story  .sig-en { font-size: 0.78rem; }
  .card-wrap.square .sig-en { font-size: 0.7rem; }

  /* ── Stars row ── */
  .stars-row { display:flex; gap:10px; animation: fadeUp 1s 1.6s both; }
  .card-wrap.story  .stars-row { margin-top: 12px; }
  .card-wrap.square .stars-row { margin-top: 9px; }
  .stars-row span {
    color: rgba(212,175,55,0.45); font-size: 0.85rem;
    animation: starPulse 2s infinite alternate;
  }
  .stars-row span:nth-child(2) { animation-delay:.6s; }
  .stars-row span:nth-child(3) { animation-delay:1.2s; }
  @keyframes starPulse {
    from { opacity:.2; transform: scale(0.8); }
    to   { opacity:1; color:#d4af37; transform: scale(1.3); }
  }

  /* ── Border glow animation ── */
  .card::after {
    content: '';
    position: absolute; inset: -1px;
    border-radius: 26px;
    background: linear-gradient(45deg,
      rgba(212,175,55,0) 0%,
      rgba(212,175,55,0.4) 25%,
      rgba(212,175,55,0) 50%,
      rgba(212,175,55,0.4) 75%,
      rgba(212,175,55,0) 100%
    );
    background-size: 400% 400%;
    animation: borderFlow 6s linear infinite;
    z-index: 0; pointer-events: none;
    mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
    mask-composite: exclude;
    padding: 1px;
  }
  @keyframes borderFlow {
    0%   { background-position: 0% 50%; }
    100% { background-position: 400% 50%; }
  }

  @keyframes fadeUp {
    from { opacity:0; transform:translateY(16px); }
    to   { opacity:1; transform:translateY(0); }
  }

  /* ── Hint ── */
  .hint {
    position: relative; z-index: 20;
    font-family: 'Cinzel', serif;
    font-size: 0.68rem; letter-spacing: 2px;
    color: rgba(212,175,55,0.35); text-align: center;
  }
</style>
</head>
<body>

<!-- Background starfield -->
<canvas id="canvas"></canvas>

<!-- Switcher -->
<div class="switcher">
  <button onclick="setFormat('story')"  id="btn-story"  class="active">STORY / STATUS</button>
  <button onclick="setFormat('square')" id="btn-square">SQUARE POST</button>
</div>

<!-- Card -->
<div class="card-wrap story" id="cardWrap">
  <div class="card" id="theCard">
    <div class="card-bg"></div>
    <!-- Inner sparkle canvas -->
    <canvas id="cardCanvas"></canvas>

    <div class="arch"></div>
    <div class="corner c-tl"></div>
    <div class="corner c-tr"></div>
    <div class="corner c-bl"></div>
    <div class="corner c-br"></div>

    <div class="lanterns">
      <div class="lantern" style="--s:3s;--d:0.2s">🏮</div>
      <div class="lantern" style="--s:2.6s;--d:0.5s;opacity:.28">🏮</div>
      <div class="lantern" style="--s:3.4s;--d:0.3s">🏮</div>
    </div>

    <div class="moon-wrap"><span class="moon">🌙</span></div>

    <div class="title-ar">رمضان كريم</div>
    <div class="title-en">RAMADAN KAREEM</div>

    <div class="divider">
      <div class="divider-line"></div>
      <div class="divider-gem"></div>
      <div class="divider-line"></div>
    </div>

    <div class="date-badge">
      <span class="date-ar">الأربعاء ١ رمضان ١٤٤٧</span>
      <span class="date-sep">·</span>
      <span class="date-en">Wed, 18 Feb 2026</span>
    </div>

    <div class="body-ar">
      أسأل الله أن يبلّغكم هذا الشهر المبارك<br>
      بصحة وسعادة، وأن يتقبل منا ومنكم.<br>
      كل عام وأنتم بألف خير ✨
    </div>

    <div class="lang-divider">
      <div class="lang-divider-line"></div>
      <div class="lang-divider-icon">✦</div>
      <div class="lang-divider-line"></div>
    </div>

    <div class="body-en">
      Wishing everyone a blessed month<br>
      full of peace, light & love ✨
    </div>

    <div class="signature">
      <div class="sig-line"></div>
      <div class="sig-wrap">
        <div class="sig-ar">جمعة</div>
        <div class="sig-en">JUMAH</div>
      </div>
    </div>

    <div class="stars-row">
      <span>✦</span><span>✦</span><span>✦</span>
    </div>
  </div>
</div>

<div class="hint" id="hint">📱 واتس · إنستقرام · سناب — خذ Screenshot وارفعه</div>

<script>
// ── Format toggle ──
function setFormat(f) {
  const wrap = document.getElementById('cardWrap');
  const hint = document.getElementById('hint');
  wrap.className = 'card-wrap ' + f;
  document.getElementById('btn-story').classList.toggle('active', f==='story');
  document.getElementById('btn-square').classList.toggle('active', f==='square');
  hint.textContent = f === 'story'
    ? '📱 واتس · إنستقرام · سناب — خذ Screenshot وارفعه'
    : '📷 منشور إنستقرام مربع — خذ Screenshot وارفعه';
  setTimeout(syncCardCanvas, 100);
}

// ── Background starfield ──
const bgCanvas = document.getElementById('canvas');
const bgCtx = bgCanvas.getContext('2d');

function resizeBg() {
  bgCanvas.width  = window.innerWidth;
  bgCanvas.height = window.innerHeight;
}
resizeBg();
window.addEventListener('resize', resizeBg);

const bgParticles = Array.from({length:200}, () => ({
  x: Math.random() * window.innerWidth,
  y: Math.random() * window.innerHeight,
  r: Math.random() * 1.4 + 0.2,
  speed: Math.random() * 0.007 + 0.002,
  phase: Math.random() * Math.PI * 2
}));

let lastShot = 0;
function drawBg(t) {
  bgCtx.clearRect(0,0,bgCanvas.width,bgCanvas.height);

  // Stars
  bgParticles.forEach(p => {
    const a = 0.12 + 0.75*(0.5 + 0.5*Math.sin(p.phase + t*p.speed));
    bgCtx.beginPath();
    bgCtx.arc(p.x, p.y, p.r, 0, Math.PI*2);
    bgCtx.fillStyle = `rgba(255,245,200,${a})`;
    bgCtx.fill();
  });

  // Shooting star
  if (t - lastShot > 4500 + Math.random()*4000) {
    lastShot = t;
    const sx = Math.random()*bgCanvas.width*0.7;
    const sy = Math.random()*bgCanvas.height*0.4;
    let p2 = 0; const len = 140; const angle = Math.PI/6;
    (function shot() {
      if (p2>1) return; p2+=0.035;
      bgCtx.save(); bgCtx.beginPath();
      bgCtx.moveTo(sx+Math.cos(angle)*len*(p2-.12), sy+Math.sin(angle)*len*(p2-.12));
      bgCtx.lineTo(sx+Math.cos(angle)*len*p2, sy+Math.sin(angle)*len*p2);
      const g = bgCtx.createLinearGradient(
        sx+Math.cos(angle)*len*(p2-.12), sy+Math.sin(angle)*len*(p2-.12),
        sx+Math.cos(angle)*len*p2, sy+Math.sin(angle)*len*p2);
      g.addColorStop(0,'rgba(212,175,55,0)');
      g.addColorStop(1,'rgba(255,240,150,0.95)');
      bgCtx.strokeStyle=g; bgCtx.lineWidth=2; bgCtx.stroke(); bgCtx.restore();
      requestAnimationFrame(shot);
    })();
  }

  requestAnimationFrame(drawBg);
}
requestAnimationFrame(drawBg);

// ── Inner card sparkles ──
const cc = document.getElementById('cardCanvas');
const cctx = cc.getContext('2d');

function syncCardCanvas() {
  const card = document.getElementById('theCard');
  const r = card.getBoundingClientRect();
  cc.width  = r.width;
  cc.height = r.height;
}
syncCardCanvas();
window.addEventListener('resize', syncCardCanvas);

// Floating golden dust particles inside card
const dust = Array.from({length:55}, () => ({
  x: Math.random(),
  y: Math.random(),
  r: Math.random() * 1.2 + 0.3,
  vx: (Math.random()-.5)*0.0003,
  vy: -Math.random()*0.0006 - 0.0002,
  phase: Math.random()*Math.PI*2,
  speed: Math.random()*0.004+0.002
}));

// Firefly sparkles that pop in random positions
const flies = [];
function addFly() {
  flies.push({
    x: Math.random(),
    y: Math.random()*0.8 + 0.1,
    life: 0,
    maxLife: 60 + Math.random()*60,
    r: Math.random()*2+1
  });
}
setInterval(addFly, 300);

function drawCard(t) {
  cctx.clearRect(0,0,cc.width,cc.height);

  // Dust
  dust.forEach(d => {
    d.y += d.vy;
    d.x += d.vx;
    if (d.y < -0.05) d.y = 1.05;
    if (d.x < -0.05 || d.x > 1.05) d.vx *= -1;
    const a = 0.1 + 0.5*(0.5+0.5*Math.sin(d.phase + t*d.speed));
    cctx.beginPath();
    cctx.arc(d.x*cc.width, d.y*cc.height, d.r, 0, Math.PI*2);
    cctx.fillStyle = `rgba(255,220,100,${a})`;
    cctx.fill();
  });

  // Flies
  for (let i = flies.length-1; i >= 0; i--) {
    const f = flies[i];
    f.life++;
    if (f.life > f.maxLife) { flies.splice(i,1); continue; }
    const progress = f.life / f.maxLife;
    const a = progress < 0.3 ? progress/0.3 : 1 - (progress-0.3)/0.7;
    const scale = 1 + Math.sin(progress*Math.PI)*0.5;
    cctx.save();
    cctx.globalAlpha = a * 0.6;
    // Draw 4-point star
    const cx2 = f.x*cc.width, cy2 = f.y*cc.height;
    const sz = f.r * scale;
    cctx.beginPath();
    for (let pt=0; pt<8; pt++) {
      const angle = (pt/8)*Math.PI*2 - Math.PI/2;
      const rad = pt%2===0 ? sz*2 : sz*0.5;
      const px = cx2 + Math.cos(angle)*rad;
      const py = cy2 + Math.sin(angle)*rad;
      pt===0 ? cctx.moveTo(px,py) : cctx.lineTo(px,py);
    }
    cctx.closePath();
    cctx.fillStyle = '#ffd700';
    cctx.shadowColor = '#ffd700';
    cctx.shadowBlur = 8;
    cctx.fill();
    cctx.restore();
  }

  requestAnimationFrame(drawCard);
}
requestAnimationFrame(drawCard);
</script>
</body>
</html>
