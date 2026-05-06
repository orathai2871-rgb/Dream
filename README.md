<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>System</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=VT323&display=swap');

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: #000;
    color: #00ff41;
    font-family: 'Share Tech Mono', monospace;
    overflow: hidden;
    height: 100vh;
    width: 100vw;
    cursor: none;
  }

  /* Scanlines overlay */
  body::before {
    content: '';
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    background: repeating-linear-gradient(
      0deg,
      rgba(0,0,0,0.15) 0px,
      rgba(0,0,0,0.15) 1px,
      transparent 1px,
      transparent 2px
    );
    pointer-events: none;
    z-index: 9999;
  }

  /* Screen flicker */
  body::after {
    content: '';
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    background: rgba(0, 255, 65, 0.03);
    pointer-events: none;
    z-index: 9998;
    animation: flicker 0.15s infinite;
  }

  @keyframes flicker {
    0%   { opacity: 1; }
    92%  { opacity: 1; }
    93%  { opacity: 0.4; }
    94%  { opacity: 1; }
    96%  { opacity: 0.6; }
    100% { opacity: 1; }
  }

  #matrix-bg {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    opacity: 0.12;
    z-index: 0;
  }

  #main {
    position: relative;
    z-index: 10;
    height: 100vh;
    display: flex;
    flex-direction: column;
    padding: 30px;
    gap: 16px;
  }

  .skull {
    font-family: 'VT323', monospace;
    font-size: clamp(60px, 10vw, 120px);
    color: #ff0033;
    text-shadow: 0 0 20px #ff0033, 0 0 40px #ff0033;
    text-align: center;
    animation: pulse-red 1.2s ease-in-out infinite;
    letter-spacing: 10px;
    line-height: 1;
  }

  @keyframes pulse-red {
    0%, 100% { text-shadow: 0 0 20px #ff0033, 0 0 40px #ff0033; }
    50%       { text-shadow: 0 0 40px #ff0033, 0 0 80px #ff0033, 0 0 120px #ff0033; }
  }

  .warning-banner {
    background: #ff0033;
    color: #000;
    font-family: 'VT323', monospace;
    font-size: clamp(22px, 4vw, 40px);
    text-align: center;
    padding: 8px;
    letter-spacing: 6px;
    animation: blink-banner 0.8s step-end infinite;
  }

  @keyframes blink-banner {
    0%, 100% { background: #ff0033; color: #000; }
    50%       { background: #000; color: #ff0033; border: 1px solid #ff0033; }
  }

  .terminal {
    flex: 1;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 16px;
    overflow: hidden;
  }

  .panel {
    border: 1px solid #00ff41;
    padding: 14px;
    overflow: hidden;
    position: relative;
    box-shadow: 0 0 10px rgba(0,255,65,0.2), inset 0 0 10px rgba(0,255,65,0.05);
  }

  .panel-title {
    font-size: 11px;
    color: #00ff41;
    letter-spacing: 3px;
    text-transform: uppercase;
    margin-bottom: 10px;
    padding-bottom: 6px;
    border-bottom: 1px solid #003d0f;
  }

  .log-area {
    font-size: 11px;
    line-height: 1.7;
    color: #00cc34;
    overflow: hidden;
    height: calc(100% - 36px);
  }

  .log-line { display: block; white-space: nowrap; overflow: hidden; }
  .log-line.red   { color: #ff0033; }
  .log-line.yellow{ color: #ffcc00; }
  .log-line.dim   { color: #005510; }

  .progress-section {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .prog-label {
    display: flex;
    justify-content: space-between;
    font-size: 11px;
    letter-spacing: 1px;
    color: #00cc34;
    margin-bottom: 3px;
  }

  .prog-bar-outer {
    height: 12px;
    background: #001a05;
    border: 1px solid #003d0f;
    position: relative;
  }

  .prog-bar-inner {
    height: 100%;
    background: linear-gradient(90deg, #003d0f, #00ff41);
    box-shadow: 0 0 8px #00ff41;
    width: 0%;
    transition: width 0.3s linear;
  }

  .prog-bar-inner.red-bar {
    background: linear-gradient(90deg, #3d0000, #ff0033);
    box-shadow: 0 0 8px #ff0033;
  }

  .big-counter {
    text-align: center;
    padding: 10px;
  }

  .counter-label {
    font-size: 11px;
    letter-spacing: 4px;
    color: #ff0033;
    margin-bottom: 6px;
  }

  .counter-value {
    font-family: 'VT323', monospace;
    font-size: clamp(50px, 9vw, 100px);
    color: #ff0033;
    text-shadow: 0 0 20px #ff0033;
    line-height: 1;
    animation: counter-glitch 3s infinite;
  }

  @keyframes counter-glitch {
    0%, 90%, 100% { transform: none; filter: none; }
    91% { transform: skewX(10deg); filter: hue-rotate(90deg); }
    92% { transform: skewX(-6deg) translateX(4px); }
    93% { transform: none; }
  }

  .ip-grid {
    display: grid;
    grid-template-columns: auto 1fr;
    gap: 4px 12px;
    font-size: 11px;
  }

  .ip-key  { color: #005510; }
  .ip-val  { color: #00ff41; }
  .ip-val.blink { animation: text-blink 1s step-end infinite; }

  @keyframes text-blink {
    0%, 100% { opacity: 1; }
    50%       { opacity: 0; }
  }

  .map-ascii {
    font-size: 8px;
    line-height: 1.3;
    color: #003d0f;
    margin-top: 10px;
    overflow: hidden;
    max-height: 80px;
    white-space: pre;
  }

  .status-bar {
    border: 1px solid #003d0f;
    padding: 8px 14px;
    display: flex;
    justify-content: space-between;
    font-size: 10px;
    color: #005510;
    letter-spacing: 2px;
  }

  .status-bar span { color: #00ff41; }
  .status-bar .alert-txt { color: #ff0033; animation: text-blink 0.6s step-end infinite; }

  /* Glitch on the whole screen occasionally */
  @keyframes screen-glitch {
    0%, 95%, 100% { transform: none; }
    96% { transform: translateX(4px) skewX(1deg); }
    97% { transform: translateX(-4px); }
    98% { transform: translateX(2px); }
    99% { transform: none; }
  }

  #main { animation: screen-glitch 6s infinite; }
</style>
</head>
<body>

<canvas id="matrix-bg"></canvas>

<div id="main">
  <div class="warning-banner">⚠ WARNING: SYSTEM COMPROMISED ⚠</div>
  <div class="skull">☠ YOU HAVE BEEN HACKED ☠</div>

  <div class="terminal">

    <!-- LEFT TOP: Log feed -->
    <div class="panel">
      <div class="panel-title">▶ INTRUSION LOG</div>
      <div class="log-area" id="log-feed"></div>
    </div>

    <!-- RIGHT TOP: Victim info -->
    <div class="panel">
      <div class="panel-title">▶ TARGET ACQUIRED</div>
      <div class="ip-grid" id="ip-grid">
        <span class="ip-key">IP ADDRESS</span>   <span class="ip-val blink" id="ip-val">Scanning...</span>
        <span class="ip-key">LOCATION</span>     <span class="ip-val" id="loc-val">—</span>
        <span class="ip-key">ISP</span>          <span class="ip-val" id="isp-val">—</span>
        <span class="ip-key">DEVICE</span>       <span class="ip-val" id="dev-val">—</span>
        <span class="ip-key">OS</span>           <span class="ip-val" id="os-val">—</span>
        <span class="ip-key">BROWSER</span>      <span class="ip-val" id="br-val">—</span>
        <span class="ip-key">COOKIES</span>      <span class="ip-val" id="ck-val">—</span>
        <span class="ip-key">PASSWORDS</span>    <span class="ip-val blink" id="pw-val">Extracting...</span>
      </div>
      <div class="map-ascii" id="map-ascii"></div>
    </div>

    <!-- LEFT BOTTOM: Progress bars -->
    <div class="panel">
      <div class="panel-title">▶ EXFILTRATION STATUS</div>
      <div class="progress-section" id="prog-section"></div>
    </div>

    <!-- RIGHT BOTTOM: Counter -->
    <div class="panel">
      <div class="panel-title">▶ FILES ENCRYPTED</div>
      <div class="big-counter">
        <div class="counter-label">FILES DESTROYED</div>
        <div class="counter-value" id="file-counter">0</div>
        <div style="font-size:10px;color:#005510;margin-top:8px;letter-spacing:2px;">RECOVERY IMPOSSIBLE</div>
      </div>
    </div>

  </div>

  <div class="status-bar">
    <span>SYS: <span>BREACHED</span></span>
    <span class="alert-txt">⚡ FIREWALL DISABLED</span>
    <span>UPLINK: <span>ACTIVE</span></span>
    <span>ENCRYPT: <span>AES-256</span></span>
    <span>NODE: <span id="node-id">0x4F2A</span></span>
  </div>
</div>

<script>
// ─── Matrix rain ───────────────────────────────────────────────
const canvas = document.getElementById('matrix-bg');
const ctx = canvas.getContext('2d');
canvas.width  = window.innerWidth;
canvas.height = window.innerHeight;
const cols = Math.floor(canvas.width / 14);
const drops = Array(cols).fill(1);
function drawMatrix() {
  ctx.fillStyle = 'rgba(0,0,0,0.05)';
  ctx.fillRect(0, 0, canvas.width, canvas.height);
  ctx.fillStyle = '#00ff41';
  ctx.font = '13px Share Tech Mono';
  for (let i = 0; i < drops.length; i++) {
    const ch = String.fromCharCode(0x30A0 + Math.random() * 96);
    ctx.fillText(ch, i * 14, drops[i] * 14);
    if (drops[i] * 14 > canvas.height && Math.random() > 0.975) drops[i] = 0;
    drops[i]++;
  }
}
setInterval(drawMatrix, 50);

// ─── Log feed ──────────────────────────────────────────────────
const logMessages = [
  ['dim', 'Initializing intrusion vector...'],
  ['', 'Bypassing firewall... OK'],
  ['', 'Port scan complete: 65535 ports open'],
  ['red', 'ADMIN CREDENTIALS FOUND'],
  ['', 'Accessing /etc/shadow... done'],
  ['yellow', 'Privilege escalation: ROOT obtained'],
  ['', 'Mounting remote filesystem...'],
  ['red', 'Uploading keylogger module'],
  ['', 'Extracting browser history...'],
  ['yellow', 'Downloading contacts... 1,284 found'],
  ['red', 'Webcam access: ENABLED'],
  ['', 'Disabling antivirus... done'],
  ['dim', 'Establishing C2 tunnel...'],
  ['', 'Exfiltrating ~/Documents...'],
  ['red', 'ENCRYPTION KEY GENERATED'],
  ['yellow', 'Sending data to remote server...'],
  ['', 'Accessing iCloud backup...'],
  ['red', 'BANKING SESSIONS DETECTED'],
  ['', 'Harvesting cookies: 2,047 found'],
  ['dim', 'Wiping system logs...'],
  ['red', '⚠ RANSOMWARE DEPLOYED'],
  ['yellow', 'All files encrypted. Goodbye.'],
];
const logEl = document.getElementById('log-feed');
let li = 0;
function addLog() {
  if (li >= logMessages.length) li = 0;
  const [cls, msg] = logMessages[li++];
  const line = document.createElement('span');
  line.className = 'log-line' + (cls ? ' ' + cls : '');
  const ts = new Date().toTimeString().slice(0,8);
  line.textContent = `[${ts}] ${msg}`;
  logEl.appendChild(line);
  logEl.scrollTop = logEl.scrollHeight;
  if (logEl.children.length > 30) logEl.removeChild(logEl.firstChild);
}
addLog();
setInterval(addLog, 900 + Math.random() * 600);

// ─── Progress bars ─────────────────────────────────────────────
const progs = [
  { label: 'PASSWORDS',   red: true  },
  { label: 'DOCUMENTS',   red: false },
  { label: 'PHOTOS',      red: false },
  { label: 'KEYSTROKES',  red: true  },
  { label: 'CONTACTS',    red: false },
];
const progSection = document.getElementById('prog-section');
const barEls = [];
progs.forEach(p => {
  const wrap = document.createElement('div');
  const lbl  = document.createElement('div');
  lbl.className = 'prog-label';
  const pct = document.createElement('span');
  pct.textContent = '0%';
  lbl.innerHTML = `<span>${p.label}</span>`;
  lbl.appendChild(pct);
  const outer = document.createElement('div');
  outer.className = 'prog-bar-outer';
  const inner = document.createElement('div');
  inner.className = 'prog-bar-inner' + (p.red ? ' red-bar' : '');
  outer.appendChild(inner);
  wrap.appendChild(lbl);
  wrap.appendChild(outer);
  progSection.appendChild(wrap);
  barEls.push({ inner, pct, val: Math.random() * 30 });
});
function tickBars() {
  barEls.forEach(b => {
    b.val = Math.min(100, b.val + Math.random() * 3);
    b.inner.style.width = b.val + '%';
    b.pct.textContent = Math.floor(b.val) + '%';
  });
}
setInterval(tickBars, 250);

// ─── File counter ──────────────────────────────────────────────
let fileCount = 0;
const fileEl = document.getElementById('file-counter');
function tickFiles() {
  fileCount += Math.floor(Math.random() * 47 + 3);
  fileEl.textContent = fileCount.toLocaleString();
}
setInterval(tickFiles, 180);

// ─── Fake system info ─────────────────────────────────────────
function fakeIP() {
  return [
    Math.floor(Math.random()*220+10),
    Math.floor(Math.random()*254),
    Math.floor(Math.random()*254),
    Math.floor(Math.random()*254)
  ].join('.');
}
const agents = navigator.userAgent;
const osMap = [['Windows NT 10','Windows 10'],['Windows NT 11','Windows 11'],['Mac OS X','macOS'],['iPhone','iOS'],['Android','Android'],['Linux','Linux']];
let detectedOS = 'Unknown OS';
for (const [k,v] of osMap) { if (agents.includes(k)) { detectedOS = v; break; } }
const brMap = [['Chrome','Chrome'],['Firefox','Firefox'],['Safari','Safari'],['Edg','Edge'],['OPR','Opera']];
let detectedBR = 'Unknown';
for (const [k,v] of brMap) { if (agents.includes(k)) { detectedBR = v; break; } }

setTimeout(() => {
  document.getElementById('ip-val').textContent = fakeIP();
  document.getElementById('ip-val').classList.remove('blink');
  document.getElementById('loc-val').textContent = 'Resolving...';
  document.getElementById('isp-val').textContent = 'Comcast / AT&T';
  document.getElementById('dev-val').textContent = navigator.platform || 'x86_64';
  document.getElementById('os-val').textContent  = detectedOS;
  document.getElementById('br-val').textContent  = detectedBR;
  document.getElementById('ck-val').textContent  = document.cookie.length + ' bytes detected';
}, 1800);
setTimeout(() => {
  document.getElementById('loc-val').textContent = 'Your City, Your State 🎯';
  document.getElementById('pw-val').textContent  = '🔓 23 passwords found';
  document.getElementById('pw-val').classList.remove('blink');
}, 3500);

// ─── Node ID flicker ───────────────────────────────────────────
const nodeEl = document.getElementById('node-id');
setInterval(() => {
  nodeEl.textContent = '0x' + Math.floor(Math.random()*0xFFFF).toString(16).toUpperCase().padStart(4,'0');
}, 1500);

// ─── ASCII map (decorative) ────────────────────────────────────
const asciiMap = `
  .......::::::::.......
  ..:::####**####:::..
  .::##          ##::
  .:## YOU ARE   ##:.
  .:##   HERE >> ##:.
  .::##  [●]    ##::
  ..:::####**####:::..
  .......::::::::.......`.trim();
document.getElementById('map-ascii').textContent = asciiMap;
</script>
</body>
</html>
