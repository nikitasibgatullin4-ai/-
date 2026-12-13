<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Pitbike Stunt Simulator</title>
<style>
  * { box-sizing: border-box; user-select: none; -webkit-user-select: none; touch-action: none; }
  body { margin: 0; overflow: hidden; background: #1a1a2e; font-family: sans-serif; }
  canvas { display: block; width: 100vw; height: 100vh; }
  #dashboard { position: absolute; top: 12px; left: 12px; background: rgba(15,18,25,0.85); border: 1.5px solid #333c4d; border-radius: 12px; padding: 8px 12px; color: #fff; display: flex; align-items: center; gap: 12px; }
  .speed-box { text-align: center; min-width: 55px; }
  #speedVal { font-size: 22px; font-weight: 900; color: #00e676; line-height: 1; }
  .unit { font-size: 10px; color: #90a4ae; text-transform: uppercase; }
  .gear-box { background: #263238; border: 1px solid #455a64; border-radius: 8px; width: 32px; height: 36px; display: flex; align-items: center; justify-content: center; font-size: 18px; font-weight: 900; color: #ffca28; }
  .rpm-box { display: flex; flex-direction: column; gap: 4px; width: 90px; }
  .rpm-header { display: flex; justify-content: space-between; font-size: 10px; color: #b0bec5; }
  .rpm-bar-bg { width: 100%; height: 8px; background: #263238; border-radius: 4px; overflow: hidden; }
  #rpmFill { width: 15%; height: 100%; background: linear-gradient(90deg, #00e676, #ffea00, #ff1744); }
  #stuntHud { position: absolute; top: 12px; left: 50%; transform: translateX(-50%); text-align: center; pointer-events: none; }
  #wheelieTime { font-size: 20px; font-weight: 900; color: #ffca28; text-shadow: 0 2px 6px rgba(0,0,0,0.8); opacity: 0; }
  #bestTime { font-size: 11px; color: rgba(255,255,255,0.8); text-shadow: 0 1px 4px rgba(0,0,0,0.8); }
  #topRightBtns { position: absolute; top: 12px; right: 12px; display: flex; gap: 8px; }
  .icon-btn { background: rgba(15,18,25,0.85); border: 1.5px solid #455a64; color: #fff; padding: 8px 12px; border-radius: 10px; font-size: 13px; font-weight: bold; cursor: pointer; }
  #tuningModal { display: none; position: absolute; top: 56px; right: 12px; width: 270px; background: rgba(18,22,31,0.95); border: 1.5px solid #455a64; border-radius: 14px; padding: 14px; color: #fff; z-index: 20; }
  #tuningModal h3 { margin: 0 0 10px 0; font-size: 15px; color: #ffca28; border-bottom: 1px solid #37474f; padding-bottom: 6px; }
  .tune-row { margin-bottom: 10px; display: flex; justify-content: space-between; align-items: center; font-size: 13px; }
  select, input { background: #263238; color: #fff; border: 1px solid #546e7a; border-radius: 6px; padding: 4px 6px; font-size: 12px; }
  .controls-left { position: absolute; bottom: 18px; left: 18px; display: flex; gap: 12px; align-items: flex-end; }
  .controls-right { position: absolute; bottom: 18px; right: 18px; display: flex; gap: 12px; align-items: flex-end; }
  .touch-btn { background: rgba(255,255,255,0.16); border: 2px solid rgba(255,255,255,0.45); border-radius: 16px; color: #fff; font-weight: 900; display: flex; flex-direction: column; align-items: center; justify-content: center; cursor: pointer; }
  .touch-btn.active { background: rgba(255,255,255,0.38); transform: scale(0.95); }
  #btnBrake { width: 82px; height: 82px; border-color: #ff5252; color: #ff8a80; font-size: 13px; }
  #btnGas { width: 92px; height: 92px; border-color: #00e676; color: #b9f6ca; font-size: 15px; }
  .gear-btns { display: flex; flex-direction: column; gap: 8px; }
  .gear-btn { width: 52px; height: 44px; font-size: 16px; }
  #crashBanner { display: none; position: absolute; top: 45%; left: 50%; transform: translate(-50%, -50%); background: rgba(211,47,47,0.92); color: #fff; padding: 14px 26px; border-radius: 14px; text-align: center; font-weight: bold; }
</style>
</head>
<body>
<div id="dashboard">
  <div class="speed-box"><div id="speedVal">0</div><div class="unit">км/ч</div></div>
  <div class="gear-box" id="gearVal">1</div>
  <div class="rpm-box">
    <div class="rpm-header"><span>RPM</span><span id="rpmNum">1500</span></div>
    <div class="rpm-bar-bg"><div id="rpmFill"></div></div>
  </div>
</div>
<div id="stuntHud">
  <div id="wheelieTime">ВИЛЛИ: 0.0с</div>
  <div id="bestTime">Рекорд: 0.0с</div>
</div>
<div id="topRightBtns">
  <button class="icon-btn" id="soundBtn">🔇 Звук</button>
  <button class="icon-btn" id="tuneBtn">🔧 Тюнинг</button>
</div>
<div id="tuningModal">
  <h3>Тюнинг питбайка</h3>
  <div class="tune-row"><span>Выхлоп:</span><select id="exhaustSelect"><option value="sc" selected>SC-Project (Карбон)</option><option value="stock">Сток (Тихий)</option><option value="akrapovic">Прямоток Pro</option></select></div>
  <div class="tune-row"><span>Цвет пластика:</span><input type="color" id="plasticColor" value="#ff3d00"></div>
  <div class="tune-row"><span>Цвет спиц/ободов:</span><input type="color" id="spokeColor" value="#00e5ff"></div>
  <div class="tune-row"><span>Стант-бугель:</span><input type="checkbox" id="subcageCheck" checked></div>
  <div class="tune-row"><span>Руль Fatbar:</span><input type="checkbox" id="fatbarCheck" checked></div>
  <div class="tune-row"><span>Двигатель:</span><select id="engineSelect"><option value="125">125cc</option><option value="140">140cc</option><option value="190" selected>190cc Daytona</option></select></div>
</div>
<div id="crashBanner"><div style="font-size:20px;margin-bottom:4px;">ПЕРЕВОРОТ!</div><div style="font-size:13px;">Нажмите ГАЗ чтобы продолжить</div></div>
<div class="controls-left">
  <div class="touch-btn" id="btnBrake">ТОРМОЗ<br><span style="font-size:10px;opacity:0.7">(S / ↓)</span></div>
  <div class="gear-btns"><div class="touch-btn gear-btn" id="btnGearUp">+1</div><div class="touch-btn gear-btn" id="btnGearDown">-1</div></div>
</div>
<div class="controls-right"><div class="touch-btn" id="btnGas">ГАЗ<br><span style="font-size:10px;opacity:0.7">(W / ↑)</span></div></div>
<canvas id="gameCanvas"></canvas>
<script>
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
let width, height;
function resize() { width = canvas.width = window.innerWidth; height = canvas.height = window.innerHeight; }
window.addEventListener('resize', resize);
resize();

const tuning = { exhaust: 'sc', plasticColor: '#ff3d00', spokeColor: '#00e5ff', subcage: true, fatbar: true, engine: 190 };
const tuneBtn = document.getElementById('tuneBtn');
const tuningModal = document.getElementById('tuningModal');
tuneBtn.addEventListener('click', () => { tuningModal.style.display = tuningModal.style.display === 'block' ? 'none' : 'block'; });
document.getElementById('exhaustSelect').addEventListener('change', e => tuning.exhaust = e.target.value);
document.getElementById('plasticColor').addEventListener('input', e => tuning.plasticColor = e.target.value);
document.getElementById('spokeColor').addEventListener('input', e => tuning.spokeColor = e.target.value);
document.getElementById('subcageCheck').addEventListener('change', e => tuning.subcage = e.target.checked);
document.getElementById('fatbarCheck').addEventListener('change', e => tuning.fatbar = e.target.checked);
document.getElementById('engineSelect').addEventListener('change', e => tuning.engine = Number(e.target.value));

let audioCtx = null, engineOsc1 = null, engineOsc2 = null, engineGain = null, filterNode = null, soundEnabled = false, prevThrottle = false;
const soundBtn = document.getElementById('soundBtn');
function initAudio() {
  if (audioCtx) return;
  const AC = window.AudioContext || window.webkitAudioContext;
  audioCtx = new AC();
  engineOsc1 = audioCtx.createOscillator();
  engineOsc2 = audioCtx.createOscillator();
  filterNode = audioCtx.createBiquadFilter();
  engineGain = audioCtx.createGain();
  engineOsc1.type = 'sawtooth';
  engineOsc2.type = 'triangle';
  filterNode.type = 'lowpass';
  filterNode.frequency.value = 350;
  engineGain.gain.value = 0.0;
  engineOsc1.connect(filterNode);
  engineOsc2.connect(filterNode);
  filterNode.connect(engineGain);
  engineGain.connect(audioCtx.destination);
  engineOsc1.start();
  engineOsc2.start();
}
function triggerBackfire() {
  if (!soundEnabled || !audioCtx) return;
  const osc = audioCtx.createOscillator();
  const gain = audioCtx.createGain();
  osc.type = 'square';
  osc.frequency.setValueAtTime(140, audioCtx.currentTime);
  osc.frequency.exponentialRampToValueAtTime(35, audioCtx.currentTime + 0.09);
  gain.gain.setValueAtTime(0.22, audioCtx.currentTime);
  gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.1);
  osc.connect(gain);
  gain.connect(audioCtx.destination);
  osc.start();
  osc.stop(audioCtx.currentTime + 0.1);
}
soundBtn.addEventListener('click', () => {
  initAudio();
  if (audioCtx.state === 'suspended') audioCtx.resume();
  soundEnabled = !soundEnabled;
  soundBtn.textContent = soundEnabled ? '🔊 Звук' : '🔇 Звук';
  if (!soundEnabled && engineGain) engineGain.gain.setTargetAtTime(0, audioCtx.currentTime, 0.05);
});

const controls = { gas: false, brake: false };
function bindTouch(id, key) {
  const el = document.getElementById(id);
  const start = (e) => {
    e.preventDefault();
    initAudio();
    if (!soundEnabled && audioCtx) { soundEnabled = true; soundBtn.textContent = '🔊 Звук'; }
    if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume();
    if (key === 'gas') controls.gas = true;
    if (key === 'brake') controls.brake = true;
    el.classList.add('active');
    if (bike.crashed && key === 'gas') resetBike();
  };
  const end = (e) => {
    e.preventDefault();
    if (key === 'gas') controls.gas = false;
    if (key === 'brake') controls.brake = false;
    el.classList.remove('active');
  };
  el.addEventListener('touchstart', start, {passive: false});
  el.addEventListener('touchend', end, {passive: false});
  el.addEventListener('mousedown', start);
