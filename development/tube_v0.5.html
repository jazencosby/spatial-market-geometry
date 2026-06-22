<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>The Bitcoin Tube — v0.5 (Multi-Timeframe)</title>
<style>
  :root{
    --gold:#f5c542; --blue:#4ea8ff; --bg0:#05070d; --bg1:#0a0f1c;
    --ink:#e7eefc; --muted:#8aa0c4;
  }
  *{box-sizing:border-box;}
  html,body{margin:0;height:100%;overflow:hidden;background:var(--bg0);
    font-family:"Segoe UI",system-ui,sans-serif;color:var(--ink);}
  #app{position:fixed;inset:0;}
  canvas{display:block;}

  .panel{
    position:absolute;background:rgba(10,15,28,0.72);
    border:1px solid rgba(120,150,200,0.18);border-radius:12px;
    backdrop-filter:blur(8px);padding:14px 16px;
    box-shadow:0 8px 40px rgba(0,0,0,0.45);
  }
  #title{top:18px;left:18px;max-width:340px;}
  #title h1{margin:0;font-size:18px;letter-spacing:0.5px;font-weight:600;}
  #title .sub{color:var(--muted);font-size:12px;margin-top:4px;line-height:1.5;}
  #title .status{margin-top:8px;font-size:11px;color:var(--muted);}
  #title .dot{display:inline-block;width:8px;height:8px;border-radius:50%;
    background:#999;margin-right:6px;vertical-align:middle;}

  #legend{bottom:18px;left:18px;font-size:12px;line-height:1.9;}
  #legend .row{display:flex;align-items:center;gap:8px;}
  #legend .swatch{width:14px;height:14px;border-radius:3px;flex:none;}
  #legend h3{margin:0 0 8px;font-size:12px;color:var(--muted);
    text-transform:uppercase;letter-spacing:1px;font-weight:600;}

  #controls{bottom:18px;left:50%;transform:translateX(-50%);
    display:flex;align-items:center;gap:14px;min-width:520px;}
  #controls button{
    background:rgba(78,168,255,0.14);border:1px solid rgba(78,168,255,0.4);
    color:var(--ink);border-radius:8px;padding:7px 14px;cursor:pointer;
    font-size:13px;font-weight:600;transition:.15s;}
  #controls button:hover{background:rgba(78,168,255,0.28);}
  #scrub{flex:1;accent-color:var(--blue);cursor:pointer;}
  #controls .clock{font-variant-numeric:tabular-nums;font-size:12px;
    color:var(--muted);min-width:96px;text-align:right;}
  #controls .speed{font-size:11px;color:var(--muted);cursor:pointer;
    border:1px solid rgba(120,150,200,0.2);border-radius:6px;padding:4px 8px;}

  #tooltip{pointer-events:none;position:absolute;display:none;z-index:10;
    background:rgba(8,12,22,0.92);border:1px solid rgba(120,150,200,0.3);
    border-radius:10px;padding:10px 12px;font-size:12px;line-height:1.7;
    transform:translate(14px,14px);min-width:180px;}
  #tooltip .d{color:var(--gold);font-weight:600;margin-bottom:4px;}
  #tooltip .k{color:var(--muted);}
  #tooltip .v{float:right;font-variant-numeric:tabular-nums;}
  #tooltip .regime{margin-top:6px;padding-top:6px;
    border-top:1px solid rgba(120,150,200,0.18);}

  #loader{position:fixed;inset:0;display:flex;align-items:center;
    justify-content:center;background:var(--bg0);z-index:50;
    flex-direction:column;gap:14px;color:var(--muted);font-size:14px;}
  .spin{width:34px;height:34px;border:3px solid rgba(120,150,200,0.2);
    border-top-color:var(--blue);border-radius:50%;animation:s 0.9s linear infinite;}
  @keyframes s{to{transform:rotate(360deg);}}
</style>
</head>
<body>
<div id="app"></div>

<div id="loader"><div class="spin"></div><div id="loadmsg">Fetching historical BTC data…</div></div>

<div id="title" class="panel">
  <h1>The Bitcoin Tube</h1>
  <div class="sub">v0.5 — Multi-timeframe. The daily structure now nests inside a higher-timeframe envelope (SMA-50 ±2σ), sharing one NOW plane. See when price pushes the daily wall yet still rests inside the larger structure — or breaks both. Toggle HTF. Not a chart. Not a prediction.</div>
  <div class="status"><span class="dot" id="srcdot"></span><span id="srctxt">connecting…</span></div>
</div>

<div id="legend" class="panel">
  <h3>Reading the geometry</h3>
  <div class="row"><span class="swatch" style="background:#f5c542"></span>Attractor spine — moving mean (SMA-20)</div>
  <div class="row"><span class="swatch" style="background:#4ea8ff;opacity:.6"></span>Volatility envelope — Bollinger width (±2σ)</div>
  <div class="row"><span class="swatch" style="background:#9b7fe0;opacity:.6"></span>Higher-timeframe envelope — SMA-50 ±2σ (nested)</div>
  <div class="row"><span class="swatch" style="background:linear-gradient(90deg,#4ea8ff,#aaff9e,#ff7a59)"></span>Lead orb — NOW · color=regime · size=mass · glow=energy</div>
  <div class="row"><span class="swatch" style="background:radial-gradient(circle,#fff,transparent)"></span>Corona — its colored field; bigger = more uncertainty</div>
  <div class="row"><span class="swatch" style="background:linear-gradient(90deg,#4ea8ff,#aaff9e,#ff7a59)"></span>Tail orbs — vivid=decisive · muted=indecisive</div>
  <div class="row" style="color:var(--muted);margin-top:6px;">Left-drag=pan · right-drag=rotate · scroll=zoom · hover any orb</div>
</div>

<div id="controls" class="panel">
  <button id="play">⏸ Pause</button>
  <button id="htf">HTF: on</button>
  <input id="scrub" type="range" min="0" max="100" value="100" step="0.1" />
  <span class="clock" id="clock">—</span>
  <span class="speed" id="speed">1×</span>
</div>

<div id="tooltip"></div>

<script type="importmap">
{
  "imports": {
    "three": "https://unpkg.com/three@0.160.0/build/three.module.js",
    "three/addons/": "https://unpkg.com/three@0.160.0/examples/jsm/"
  }
}
</script>

<script type="module">
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

/* ============================================================
   LAYER 1 — DATA
   Real historical BTC daily closes via CoinGecko.
   Falls back to clearly-labeled simulated data if offline.
   ============================================================ */
const DAYS = 365;
async function loadData(){
  // Primary: Binance daily klines (real OHLCV -> enables wick/corona).
  try{
    const u = `https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&limit=${DAYS}`;
    const r = await fetch(u);
    if(!r.ok) throw new Error('HTTP '+r.status);
    const k = await r.json();
    const rows = k.map(c => ({ t:c[0], open:+c[1], high:+c[2], low:+c[3],
      close:+c[4], vol:+c[5] }));
    if(rows.length < 40) throw new Error('too few points');
    return { rows, simulated:false, source:'Binance OHLCV' };
  }catch(e1){
    console.warn('Binance failed:', e1.message);
    // Fallback: CoinGecko closes + volume (no wicks -> coherence unknown).
    try{
      const u = `https://api.coingecko.com/api/v3/coins/bitcoin/market_chart?vs_currency=usd&days=${DAYS}&interval=daily`;
      const r = await fetch(u);
      if(!r.ok) throw new Error('HTTP '+r.status);
      const j = await r.json();
      const vols = j.total_volumes || [];
      const rows = j.prices.map((p,i)=>({ t:p[0], open:p[1], high:p[1],
        low:p[1], close:p[1], vol: vols[i]?vols[i][1]:0 }));
      if(rows.length < 40) throw new Error('too few points');
      return { rows, simulated:false, source:'CoinGecko (no wicks)' };
    }catch(e2){
      console.warn('CoinGecko failed, simulating:', e2.message);
      return { rows: simulate(), simulated:true, source:'SIMULATED' };
    }
  }
}
function simulate(){
  // Geometric random walk with volatility regimes + synthetic wicks.
  const rows=[]; let price=42000; const now=Date.now();
  let vol=0.02;
  for(let i=DAYS;i>=0;i--){
    if(Math.random()<0.04) vol = 0.01 + Math.random()*0.05; // regime shift
    const open = price;
    price *= (1 + 0.0006 + (Math.random()*2-1)*vol);
    price = Math.max(8000, price);
    const close = price;
    const span = Math.abs(close-open) + open*vol*(0.3+Math.random());
    const high = Math.max(open,close) + span*Math.random();
    const low  = Math.min(open,close) - span*Math.random();
    const volume = close * (8000 + Math.random()*20000) * (1 + vol*15);
    rows.push({ t: now - i*86400000, open, high, low, close, vol: volume });
  }
  return rows;
}

/* ============================================================
   LAYER 2 — TRANSLATION
   close -> SMA / std / Bollinger bands / %B / bandwidth.
   ============================================================ */
const PERIOD = 20, K = 2;
const HTF_PERIOD = 50;                 // higher-timeframe attractor/channel
// rolling SMA + std over `p` closes ending at index i (null if insufficient)
function band(rows, i, p){
  if(i < p-1) return null;
  let sum=0; for(let j=i-p+1;j<=i;j++) sum += rows[j].close;
  const sma = sum/p;
  let v=0; for(let j=i-p+1;j<=i;j++){ const d=rows[j].close-sma; v+=d*d; }
  const std = Math.sqrt(v/p);
  return { sma, std, upper: sma+K*std, lower: sma-K*std, width: 2*K*std };
}
function translate(rows){
  const out=[];
  for(let i=0;i<rows.length;i++){
    if(i < PERIOD-1) continue;
    const b = band(rows, i, PERIOD);
    const { sma, std, upper, lower, width } = b;
    const close = rows[i].close;
    const pctB = width>0 ? (close-lower)/width : 0.5;     // 0..1 position in band
    const dev = close - sma;                              // signed deviation from attractor
    const o=rows[i].open, h=rows[i].high, l=rows[i].low;
    const range = Math.max(1e-9, h - l), body = Math.abs(close - o);
    const coherence = Math.max(0, Math.min(1, body/range));  // decisive vs wicky
    const uncertainty = 1 - coherence;                       // corona / field expression
    // higher-timeframe envelope (nested structure)
    const H = band(rows, i, HTF_PERIOD);
    out.push({ t: rows[i].t, close, sma, std, upper, lower, width, pctB, dev,
      vol: rows[i].vol, open:o, high:h, low:l, range, coherence, uncertainty,
      htf: H ? { sma:H.sma, upper:H.upper, lower:H.lower, width:H.width } : null });
  }
  // momentum -> rotational phase (honest translation, accumulated, not predicted)
  const PHASE_GAIN = 14, PHASE_CLAMP = 0.55;   // rad per day, clamped
  let phase = 0;
  for(let i=0;i<out.length;i++){
    const prev = i>0 ? out[i-1].close : out[i].close;
    const ret = prev>0 ? (out[i].close - prev)/prev : 0;  // daily return = momentum
    let dPhase = ret * PHASE_GAIN;
    dPhase = Math.max(-PHASE_CLAMP, Math.min(PHASE_CLAMP, dPhase));
    phase += dPhase;
    out[i].ret = ret;
    out[i].phase = phase;
    // energy = |acceleration| = change in momentum (loading/release)
    const prevRet = i>0 ? out[i-1].ret : ret;
    out[i].accel = ret - prevRet;
    out[i].energy = Math.abs(out[i].accel);
  }
  return out;
}

/* ============================================================
   LAYER 3 + 4 — GEOMETRY + RENDERING
   ============================================================ */
const app = document.getElementById('app');
const scene = new THREE.Scene();
scene.fog = new THREE.Fog(0x05070d, 130, 340);
scene.background = makeBackground();
scene.add(makeStarfield());

const renderer = new THREE.WebGLRenderer({ antialias:true });
renderer.setSize(innerWidth, innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio,2));
renderer.localClippingEnabled = true;          // hides un-emerged future
app.appendChild(renderer.domElement);

const camera = new THREE.PerspectiveCamera(55, innerWidth/innerHeight, 0.1, 2000);
camera.position.set(46, 30, 70);

const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;
controls.dampingFactor = 0.07;
controls.enablePan = true;
controls.screenSpacePanning = true;   // pan moves view in screen plane
controls.panSpeed = 0.9;
controls.mouseButtons = {              // left drag pans the channel, right rotates
  LEFT: THREE.MOUSE.PAN,
  MIDDLE: THREE.MOUSE.DOLLY,
  RIGHT: THREE.MOUSE.ROTATE };
controls.touches = { ONE: THREE.TOUCH.PAN, TWO: THREE.TOUCH.DOLLY_ROTATE };

scene.add(new THREE.AmbientLight(0x6677aa, 0.7));
const dir = new THREE.DirectionalLight(0xffffff, 0.9);
dir.position.set(40, 60, 40); scene.add(dir);
const rim = new THREE.DirectionalLight(0x4ea8ff, 0.5);
rim.position.set(-40, 10, -40); scene.add(rim);

// World scale constants
const DZ = 0.9;          // depth units per day
const Y_SPAN = 46;       // vertical units that price range maps to
const PLANE_Z = 0;       // emergence plane (NOW) is fixed here

// Future-clipping plane: keep only world z <= 0 (history side of NOW)
const clip = new THREE.Plane(new THREE.Vector3(0,0,-1), 0);

let data, N, lastIdx, group, particle, halo, corona, spoke, scaleY, minP, maxP, nowRing, htfGroup;
let trailPosArr, trailLen=0;

function buildScene(translated){
  data = translated;
  N = data.length;
  lastIdx = N - 1;

  // price normalization (include HTF envelope so the nested structure fits)
  minP = Infinity; maxP = -Infinity;
  for(const d of data){
    minP=Math.min(minP,d.lower); maxP=Math.max(maxP,d.upper);
    if(d.htf){ minP=Math.min(minP,d.htf.lower); maxP=Math.max(maxP,d.htf.upper); }
  }
  const pad=(maxP-minP)*0.05; minP-=pad; maxP+=pad;
  scaleY = Y_SPAN/(maxP-minP);
  const Y = p => (p - (minP+maxP)/2) * scaleY;     // centered vertical map
  const Zlocal = i => (i - lastIdx) * DZ;          // last point at local z=0

  group = new THREE.Group();
  scene.add(group);

  // ---- spine points (gold attractor = SMA path) ----
  const spinePts = data.map((d,i)=> new THREE.Vector3(0, Y(d.sma), Zlocal(i)));
  const radii   = data.map(d => Math.max(0.25, (d.width*scaleY)/2)); // envelope radius = half band width
  const frames  = computeFrames(spinePts);   // stable normal/binormal per point

  // wake position in cylindrical coords: radial = |deviation|, angle = momentum phase
  const wakePos = (i)=>{
    const r = Math.abs(data[i].dev) * scaleY;        // distance from attractor
    const th = data[i].phase;                        // rotational phase (momentum)
    const c = spinePts[i], f = frames[i];
    return new THREE.Vector3(
      c.x + (Math.cos(th)*f.n.x + Math.sin(th)*f.b.x)*r,
      c.y + (Math.cos(th)*f.n.y + Math.sin(th)*f.b.y)*r,
      c.z + (Math.cos(th)*f.n.z + Math.sin(th)*f.b.z)*r);
  };

  // ---- volatility envelope (blue tube, variable radius) ----
  const tube = buildVariableTube(spinePts, radii, 28);
  const tubeMat = new THREE.MeshPhongMaterial({
    color:0x2f7fd6, emissive:0x0a2745, shininess:30,
    transparent:true, opacity:0.14, side:THREE.DoubleSide,
    depthWrite:false, clippingPlanes:[clip] });
  group.add(new THREE.Mesh(tube, tubeMat));

  const wire = buildVariableTube(spinePts, radii, 28);
  const wireMat = new THREE.MeshBasicMaterial({
    color:0x4ea8ff, wireframe:true, transparent:true, opacity:0.10,
    clippingPlanes:[clip] });
  group.add(new THREE.Mesh(wire, wireMat));

  // ---- attractor spine (thin gold tube) ----
  const spineTube = buildVariableTube(spinePts, spinePts.map(()=>0.32), 10);
  const spineMat = new THREE.MeshStandardMaterial({
    color:0xf5c542, emissive:0x6b4d00, emissiveIntensity:0.6,
    roughness:0.4, metalness:0.3, clippingPlanes:[clip] });
  group.add(new THREE.Mesh(spineTube, spineMat));

  // ---- HIGHER-TIMEFRAME nested structure (SMA-50 ±2σ) ----
  htfGroup = new THREE.Group(); group.add(htfGroup);
  const firstH = data.findIndex(d => d.htf);
  if(firstH >= 0){
    const hPts=[], hRad=[];
    for(let i=firstH;i<N;i++){
      hPts.push(new THREE.Vector3(0, Y(data[i].htf.sma), Zlocal(i)));
      hRad.push(Math.max(0.4, (data[i].htf.width*scaleY)/2));
    }
    // outer ghostly envelope (the larger structure the daily tube rests inside)
    const htfTube = buildVariableTube(hPts, hRad, 26);
    htfGroup.add(new THREE.Mesh(htfTube, new THREE.MeshPhongMaterial({
      color:0x9b7fe0, emissive:0x241a3a, shininess:20,
      transparent:true, opacity:0.07, side:THREE.DoubleSide,
      depthWrite:false, clippingPlanes:[clip] })));
    htfGroup.add(new THREE.Mesh(buildVariableTube(hPts, hRad, 26),
      new THREE.MeshBasicMaterial({ color:0xb39ddb, wireframe:true,
        transparent:true, opacity:0.06, clippingPlanes:[clip] })));
    // dim higher-timeframe attractor spine
    htfGroup.add(new THREE.Mesh(
      buildVariableTube(hPts, hPts.map(()=>0.22), 8),
      new THREE.MeshStandardMaterial({ color:0xc9a227, emissive:0x3a2c00,
        emissiveIntensity:0.4, roughness:0.5, transparent:true, opacity:0.7,
        clippingPlanes:[clip] })));
  }

  // ---- normalize mass (volume) and energy (|acceleration|) ----
  let vMin=Infinity, vMax=-Infinity, eMax=1e-9;
  for(const d of data){ const lv=Math.log(d.vol+1);
    vMin=Math.min(vMin,lv); vMax=Math.max(vMax,lv); eMax=Math.max(eMax,d.energy); }
  const massR  = d => { const lv=Math.log(d.vol+1);
    const t=(lv-vMin)/Math.max(1e-9,(vMax-vMin)); return 0.18 + t*0.62; }; // small radius
  const bright = d => 0.6 + 0.4*Math.min(1, d.energy/(eMax*0.6));          // 0.6..1.0
  // hue=regime(%B), value=energy, saturation=coherence (wicky -> muted, not white)
  const stateColor = (d, out)=>{
    const c = (out||new THREE.Color()).copy(regimeColor(d.pctB));
    const hsl = {}; c.getHSL(hsl);
    c.setHSL(hsl.h, hsl.s*(0.55 + 0.45*d.coherence), hsl.l*bright(d));
    return c;
  };
  scaleMassR = massR; scaleBright = bright; scaleStateColor = stateColor;

  // ---- historical wake: line (continuity) + instanced spheres (mass/energy) ----
  const pricePts=[], colors=[];
  for(let i=0;i<N;i++){
    const p = wakePos(i);
    pricePts.push(p.x, p.y, p.z);
    const c = stateColor(data[i]);
    colors.push(c.r,c.g,c.b);
  }
  trailPosArr = new Float32Array(pricePts);
  const trailGeo = new THREE.BufferGeometry();
  trailGeo.setAttribute('position', new THREE.BufferAttribute(trailPosArr,3));
  trailGeo.setAttribute('color', new THREE.Float32BufferAttribute(colors,3));
  const trailMat = new THREE.LineBasicMaterial({ vertexColors:true,
    transparent:true, opacity:0.55, clippingPlanes:[clip] });
  group.add(new THREE.Line(trailGeo, trailMat));

  const wakeMat = new THREE.MeshBasicMaterial({ transparent:true, opacity:0.7,
    clippingPlanes:[clip], toneMapped:false });
  wakeMesh = new THREE.InstancedMesh(new THREE.SphereGeometry(1,12,10), wakeMat, N);
  const dummy = new THREE.Object3D(), col = new THREE.Color();
  for(let i=0;i<N;i++){
    const p = wakePos(i);
    dummy.position.set(p.x,p.y,p.z);
    dummy.scale.setScalar(massR(data[i]));
    dummy.updateMatrix();
    wakeMesh.setMatrixAt(i, dummy.matrix);
    stateColor(data[i], col);
    wakeMesh.setColorAt(i, col);
  }
  wakeMesh.instanceMatrix.needsUpdate = true;
  if(wakeMesh.instanceColor) wakeMesh.instanceColor.needsUpdate = true;
  group.add(wakeMesh);

  // ---- price particle (NOW) — colored by regime, clearly the lead orb ----
  particle = new THREE.Mesh(
    new THREE.SphereGeometry(1.0, 28, 28),
    new THREE.MeshStandardMaterial({ color:0xffffff, emissive:0xffffff,
      emissiveIntensity:0.9, roughness:0.25, depthTest:false }));
  particle.renderOrder = 999;
  scene.add(particle);
  halo = new THREE.Sprite(new THREE.SpriteMaterial({
    map:makeHalo(), color:0xffffff, transparent:true, opacity:0.55,
    blending:THREE.AdditiveBlending, depthWrite:false, depthTest:false }));
  halo.scale.set(10,10,1); halo.renderOrder = 998;
  scene.add(halo);

  // corona: uncertainty / field expression (wick-dominated -> big diffuse cloud)
  corona = new THREE.Sprite(new THREE.SpriteMaterial({
    map:makeHalo(), color:0x9fd0ff, transparent:true, opacity:0.0,
    blending:THREE.AdditiveBlending, depthWrite:false, depthTest:false }));
  corona.scale.set(6,6,1); corona.renderOrder = 996;
  scene.add(corona);

  // radial spoke: spine center -> particle (makes distance-from-attractor legible)
  const spokeGeo = new THREE.BufferGeometry();
  spokeGeo.setAttribute('position', new THREE.BufferAttribute(new Float32Array(6),3));
  spoke = new THREE.Line(spokeGeo, new THREE.LineBasicMaterial({
    color:0xffffff, transparent:true, opacity:0.35, depthTest:false }));
  spoke.renderOrder = 997;
  scene.add(spoke);

  // ---- emergence plane (NOW), fixed at world z=0 ----
  buildEmergencePlane();

  // initial framing: NOW plane close, history receding to the left/back
  const midZ = -DZ*N*0.42;
  controls.target.set(0, 0, midZ);
  controls.minDistance = 18; controls.maxDistance = 320;
  camera.position.set(58, 34, midZ + 96);

  // store helpers for playback
  scene.userData = { Y, Zlocal, spinePts, frames, wakePos };
}

let wakeMesh, scaleMassR, scaleBright, scaleStateColor;

/* ----- stable parallel-ish frames along the spine ----- */
function computeFrames(points){
  const up = new THREE.Vector3(0,1,0);
  const n = points.length, out=[];
  const t=new THREE.Vector3(), nrm=new THREE.Vector3(), bin=new THREE.Vector3();
  for(let i=0;i<n;i++){
    const a=points[Math.max(0,i-1)], b=points[Math.min(n-1,i+1)];
    t.subVectors(b,a).normalize();
    bin.crossVectors(t, up); if(bin.lengthSq()<1e-6) bin.set(1,0,0);
    bin.normalize();
    nrm.crossVectors(bin, t).normalize();
    out.push({ n:nrm.clone(), b:bin.clone() });
  }
  return out;
}

function buildEmergencePlane(){
  const R = Y_SPAN*0.7;
  // soft radial membrane (gradient disc) instead of a hard rectangle+grid
  const disc = new THREE.Mesh(
    new THREE.CircleGeometry(R, 96),
    new THREE.MeshBasicMaterial({ map:makeMembrane(), transparent:true,
      opacity:0.5, side:THREE.DoubleSide, depthWrite:false,
      blending:THREE.AdditiveBlending }));
  disc.position.set(0,0,PLANE_Z); scene.add(disc);

  // faint concentric rings for depth reference (graceful, not a grid)
  for(let k=1;k<=3;k++){
    const rr = R*(k/3);
    const ring = new THREE.Mesh(
      new THREE.RingGeometry(rr*0.995, rr, 96),
      new THREE.MeshBasicMaterial({ color:0x4ea8ff, transparent:true,
        opacity:0.12, side:THREE.DoubleSide, depthWrite:false }));
    ring.position.set(0,0,PLANE_Z); scene.add(ring);
  }

  // pulsing NOW ring (the membrane's edge)
  nowRing = new THREE.Mesh(
    new THREE.RingGeometry(R*0.985, R, 128),
    new THREE.MeshBasicMaterial({ color:0x8fd0ff, transparent:true, opacity:0.6,
      side:THREE.DoubleSide, blending:THREE.AdditiveBlending, depthWrite:false }));
  nowRing.position.set(0,0,PLANE_Z); scene.add(nowRing);

  const label = makeLabel('NOW');
  label.position.set(0, R*0.92, 0.2); label.scale.set(10,5,1);
  scene.add(label);
}
function makeMembrane(){
  const cv=document.createElement('canvas'); cv.width=cv.height=256;
  const g=cv.getContext('2d');
  const grd=g.createRadialGradient(128,128,4,128,128,128);
  grd.addColorStop(0,'rgba(120,180,255,0.30)');
  grd.addColorStop(0.5,'rgba(60,120,210,0.10)');
  grd.addColorStop(1,'rgba(40,90,160,0)');
  g.fillStyle=grd; g.fillRect(0,0,256,256);
  return new THREE.CanvasTexture(cv);
}

/* ----- variable-radius tube builder (parallel-frame) ----- */
function buildVariableTube(points, radii, radial){
  const verts=[], idx=[];
  const up = new THREE.Vector3(0,1,0);
  const n = points.length;
  const tangent=new THREE.Vector3(), normal=new THREE.Vector3(), binormal=new THREE.Vector3();
  for(let i=0;i<n;i++){
    // tangent from neighbours
    const a = points[Math.max(0,i-1)], b = points[Math.min(n-1,i+1)];
    tangent.subVectors(b,a).normalize();
    binormal.crossVectors(tangent, up);
    if(binormal.lengthSq()<1e-6) binormal.set(1,0,0);
    binormal.normalize();
    normal.crossVectors(binormal, tangent).normalize();
    for(let s=0;s<=radial;s++){
      const th = (s/radial)*Math.PI*2;
      const r = radii[i];
      const x = points[i].x + (Math.cos(th)*normal.x + Math.sin(th)*binormal.x)*r;
      const y = points[i].y + (Math.cos(th)*normal.y + Math.sin(th)*binormal.y)*r;
      const z = points[i].z + (Math.cos(th)*normal.z + Math.sin(th)*binormal.z)*r;
      verts.push(x,y,z);
    }
  }
  const ring = radial+1;
  for(let i=0;i<n-1;i++){
    for(let s=0;s<radial;s++){
      const a=i*ring+s, b=a+1, c=(i+1)*ring+s, d=c+1;
      idx.push(a,c,b, b,c,d);
    }
  }
  const g=new THREE.BufferGeometry();
  g.setAttribute('position', new THREE.Float32BufferAttribute(verts,3));
  g.setIndex(idx); g.computeVertexNormals();
  return g;
}

/* ----- %B -> qualitative regime color (descriptive, not predictive) ----- */
function regimeColor(pctB){
  // cool (below mean) -> green (mid) -> warm (above mean)
  const c = new THREE.Color();
  const x = Math.max(0, Math.min(1, pctB));
  if(x < 0.5) c.setHSL(0.55 - x*0.2, 0.7, 0.55);   // blue -> green
  else        c.setHSL(0.35 - (x-0.5)*0.35, 0.75, 0.55); // green -> red
  return c;
}

function makeBackground(){
  const cv=document.createElement('canvas'); cv.width=cv.height=512;
  const g=cv.getContext('2d');
  const grd=g.createRadialGradient(256,200,40,256,256,420);
  grd.addColorStop(0,'#0c1426'); grd.addColorStop(0.55,'#070b15');
  grd.addColorStop(1,'#03050a');
  g.fillStyle=grd; g.fillRect(0,0,512,512);
  return new THREE.CanvasTexture(cv);
}
function makeStarfield(){
  const n=600, pos=new Float32Array(n*3);
  for(let i=0;i<n;i++){
    const r=400+Math.random()*500;
    const th=Math.random()*Math.PI*2, ph=Math.acos(2*Math.random()-1);
    pos[i*3]=r*Math.sin(ph)*Math.cos(th);
    pos[i*3+1]=r*Math.sin(ph)*Math.sin(th);
    pos[i*3+2]=r*Math.cos(ph);
  }
  const g=new THREE.BufferGeometry();
  g.setAttribute('position', new THREE.BufferAttribute(pos,3));
  return new THREE.Points(g, new THREE.PointsMaterial({ color:0x99b0d8,
    size:1.1, transparent:true, opacity:0.5, sizeAttenuation:false }));
}
function makeHalo(){
  const cv=document.createElement('canvas'); cv.width=cv.height=128;
  const g=cv.getContext('2d');
  const grd=g.createRadialGradient(64,64,0,64,64,64);
  grd.addColorStop(0,'rgba(255,255,255,1)');
  grd.addColorStop(0.3,'rgba(200,225,255,0.5)');
  grd.addColorStop(1,'rgba(120,170,255,0)');
  g.fillStyle=grd; g.fillRect(0,0,128,128);
  const t=new THREE.CanvasTexture(cv); return t;
}
function makeLabel(text){
  const cv=document.createElement('canvas'); cv.width=256; cv.height=128;
  const g=cv.getContext('2d');
  g.fillStyle='rgba(78,168,255,0.95)'; g.font='bold 52px Segoe UI,sans-serif';
  g.textAlign='center'; g.textBaseline='middle'; g.fillText(text,128,64);
  const t=new THREE.CanvasTexture(cv);
  return new THREE.Sprite(new THREE.SpriteMaterial({ map:t, transparent:true,
    depthWrite:false }));
}

/* ============================================================
   PLAYBACK — NOW is fixed; world scrolls so history recedes.
   ============================================================ */
let cursor=0;            // float index of current (NOW) point
let playing=true;
let speed=0.5;           // start slow so motion is observable
const speeds=[0.25,0.5,1,2,4];

function updatePlayback(dt){
  if(playing){
    cursor += dt * 5 * speed;      // ~5 pts/sec at 1x (slow, observable)
    if(cursor >= lastIdx){ cursor = 0; }   // loop
  }
  applyCursor();
}
function applyCursor(){
  const ci = Math.max(0, Math.min(lastIdx, cursor));
  // scroll group so current point sits at world z=0 (emergence plane)
  const localZcur = (ci - lastIdx) * DZ;
  group.position.z = -localZcur;       // brings current point to z=0

  // interpolate particle position along the cylindrical wake (then to world)
  const i0=Math.floor(ci), i1=Math.min(lastIdx,i0+1), f=ci-i0;
  const wp = scene.userData.wakePos;
  const p0=wp(i0), p1=wp(i1);
  particle.position.set(
    THREE.MathUtils.lerp(p0.x,p1.x,f),
    THREE.MathUtils.lerp(p0.y,p1.y,f),
    THREE.MathUtils.lerp(p0.z,p1.z,f) + group.position.z); // local->world
  halo.position.copy(particle.position);

  // spoke from spine center (at NOW) to particle
  const cy = THREE.MathUtils.lerp(scene.userData.spinePts[i0].y,
                                  scene.userData.spinePts[i1].y, f);
  const arr = spoke.geometry.attributes.position.array;
  arr[0]=0; arr[1]=cy; arr[2]=0;
  arr[3]=particle.position.x; arr[4]=particle.position.y; arr[5]=particle.position.z;
  spoke.geometry.attributes.position.needsUpdate = true;

  // lead particle: distinctly larger than the tail; size grows with mass
  const mr = THREE.MathUtils.lerp(scaleMassR(data[i0]), scaleMassR(data[i1]), f);
  particle.scale.setScalar(1.4 + mr*1.4);
  const br = THREE.MathUtils.lerp(scaleBright(data[i0]), scaleBright(data[i1]), f);

  // lead particle COLOR = regime (%B), glow = energy
  const pctB = THREE.MathUtils.lerp(data[i0].pctB, data[i1].pctB, f);
  const lead = regimeColor(pctB);
  particle.material.color.copy(lead);
  particle.material.emissive.copy(lead);
  particle.material.emissiveIntensity = 0.6 + br*1.8;
  halo.material.color.copy(lead);
  halo.scale.setScalar(5 + mr*4);
  halo.material.opacity = 0.25 + br*0.45;

  // corona: effusive colored field; EXTENT = uncertainty (wick-dominated indecision)
  const unc = THREE.MathUtils.lerp(data[i0].uncertainty, data[i1].uncertainty, f);
  corona.position.copy(particle.position);
  corona.material.color.copy(lead);
  corona.scale.setScalar(6 + unc*26);
  corona.material.opacity = 0.06 + unc*0.55;

  // clock + scrub
  const dt = new Date(data[i0].t);
  document.getElementById('clock').textContent =
    dt.toISOString().slice(0,10);
  scrub.value = (ci/lastIdx*100).toFixed(1);
}

/* ============================================================
   LAYER 5 — OBSERVATION (hover inspection)
   ============================================================ */
const ray = new THREE.Raycaster();
ray.params.Points.threshold = 1.6;
const mouse = new THREE.Vector2();
const tooltip = document.getElementById('tooltip');
let mouseX=0, mouseY=0;

addEventListener('pointermove', e=>{
  mouseX=e.clientX; mouseY=e.clientY;
  mouse.x = (e.clientX/innerWidth)*2-1;
  mouse.y = -(e.clientY/innerHeight)*2+1;
});
function checkHover(){
  if(!wakeMesh) return;
  ray.setFromCamera(mouse, camera);
  const hits = ray.intersectObject(wakeMesh);
  // ignore future-clipped instances
  let hit=null;
  for(const h of hits){
    if(h.point.z <= 0.6){ hit=h; break; }
  }
  if(hit){
    const d = data[hit.instanceId];
    const reg = regimeLabel(d.pctB, d.width, d.close);
    tooltip.style.display='block';
    tooltip.style.left=mouseX+'px';
    tooltip.style.top=mouseY+'px';
    tooltip.innerHTML =
      `<div class="d">${new Date(d.t).toISOString().slice(0,10)}</div>`+
      `<div><span class="k">Close</span><span class="v">$${fmt(d.close)}</span></div>`+
      `<div><span class="k">Mean (SMA)</span><span class="v">$${fmt(d.sma)}</span></div>`+
      `<div><span class="k">Upper / Lower</span><span class="v">$${fmt(d.upper)} / $${fmt(d.lower)}</span></div>`+
      `<div><span class="k">Band width</span><span class="v">$${fmt(d.width)}</span></div>`+
      `<div><span class="k">%B (pos in band)</span><span class="v">${(d.pctB*100).toFixed(0)}%</span></div>`+
      `<div><span class="k">Momentum (return)</span><span class="v">${(d.ret*100).toFixed(2)}%</span></div>`+
      `<div><span class="k">Energy (accel)</span><span class="v">${(d.accel*100).toFixed(2)}%</span></div>`+
      `<div><span class="k">Mass (volume)</span><span class="v">$${fmtB(d.vol)}</span></div>`+
      `<div><span class="k">Coherence (body/range)</span><span class="v">${(d.coherence*100).toFixed(0)}%</span></div>`+
      (d.htf ? `<div><span class="k">HTF pos (SMA-50 band)</span><span class="v">${(((d.close-d.htf.lower)/Math.max(1e-9,d.htf.width))*100).toFixed(0)}%</span></div>` : '')+
      `<div><span class="k">Phase</span><span class="v">${(d.phase).toFixed(2)} rad</span></div>`+
      `<div class="regime"><span class="k">State</span><span class="v">${reg}</span></div>`;
  }else{
    tooltip.style.display='none';
  }
}
function regimeLabel(pctB, width, close){
  const w = width/close;
  const tension = w<0.06 ? 'compressed' : w>0.16 ? 'expanded' : 'neutral';
  const pos = pctB>0.85 ? 'upper wall' : pctB<0.15 ? 'lower wall' : 'mid-channel';
  return `${tension} · ${pos}`;
}
const fmt = n => n.toLocaleString('en-US',{maximumFractionDigits:0});
const fmtB = n => n>=1e9 ? (n/1e9).toFixed(1)+'B'
  : n>=1e6 ? (n/1e6).toFixed(1)+'M' : fmt(n);

/* ============================================================
   UI WIRING
   ============================================================ */
const scrub = document.getElementById('scrub');
const playBtn = document.getElementById('play');
const speedBtn = document.getElementById('speed');
playBtn.onclick = ()=>{ playing=!playing;
  playBtn.textContent = playing ? '⏸ Pause' : '▶ Play'; };
scrub.oninput = ()=>{ playing=false; playBtn.textContent='▶ Play';
  cursor = (scrub.value/100)*lastIdx; applyCursor(); };
speedBtn.textContent = speed+'×';
speedBtn.style.cursor = 'pointer';
speedBtn.onclick = ()=>{ let i=speeds.indexOf(speed); i=(i+1)%speeds.length;
  speed=speeds[i]; speedBtn.textContent=speed+'×'; };
const htfBtn = document.getElementById('htf');
htfBtn.onclick = ()=>{ if(!htfGroup) return; htfGroup.visible=!htfGroup.visible;
  htfBtn.textContent = 'HTF: '+(htfGroup.visible?'on':'off'); };

addEventListener('resize', ()=>{
  camera.aspect=innerWidth/innerHeight; camera.updateProjectionMatrix();
  renderer.setSize(innerWidth,innerHeight);
});

/* ============================================================
   BOOT
   ============================================================ */
const clock = new THREE.Clock();
function animate(){
  requestAnimationFrame(animate);
  const dt = Math.min(0.05, clock.getDelta());
  if(group) updatePlayback(dt);
  if(nowRing){ const p=0.5+0.5*Math.sin(clock.elapsedTime*2);
    nowRing.material.opacity=0.35+0.35*p; nowRing.scale.setScalar(1+0.015*p); }
  controls.update();
  checkHover();
  renderer.render(scene, camera);
}

(async ()=>{
  const { rows, simulated, source } = await loadData();
  const translated = translate(rows);
  buildScene(translated);
  // source status
  const dot=document.getElementById('srcdot'), txt=document.getElementById('srctxt');
  if(simulated){ dot.style.background='#ff9f43';
    txt.textContent='SIMULATED data (live fetch unavailable)'; }
  else { dot.style.background='#4ade80';
    txt.textContent=`Live: ${source} · ${translated.length} days BTC/USD`; }
  document.getElementById('loader').style.display='none';
  animate();
})();
</script>
</body>
</html>
