# The Bitcoin Tube — Development Log

A perceptual instrument that translates market behavior into navigable spatial
geometry. Built from an **ontology**, not a spec. Guiding order of priority:
**emergence > completeness · visibility > sophistication · observation > prediction.**

Implementation details may be simplified. The ontology may not be simplified
without an explicit, logged explanation.

---

## v0.1 — The Skeleton ("proof of life")
**Status:** built + refined · **File:** `tube_v0.1.html` (single self-contained HTML)
**Date:** 2026-06-08

### Goal
A human can watch the structure move and recognize it is *meaningfully different*
from a candlestick chart.

### What exists
- **Layer 1 — Data:** real BTC daily closes via CoinGecko (365d). Labeled
  simulated fallback (geometric random walk) if the live fetch fails, so
  proof-of-life never breaks.
- **Layer 2 — Translation:** SMA-20, ±2σ Bollinger bands, band width, %B.
  Strictly descriptive — no prediction.
- **Layer 3/4 — Geometry + Render (Three.js):**
  - Fixed **Emergence Plane** (NOW) at world z=0, with grid + pulsing ring + label.
  - **Gold Attractor Spine** = SMA path (thin gold tube).
  - **Blue Volatility Envelope** = variable-radius tube; radius = half band width,
    so squeezes physically pinch and expansions balloon.
  - **White Price Particle** = current close, glow scaled by local volatility,
    rendered on top so it's never lost inside the tube.
  - **Historical Wake** = price line + hoverable points, colored by %B.
  - NOW is fixed; the world scrolls backward so history recedes and the
    un-emerged future is hidden by a clipping plane.
- **Layer 5 — Observation:** orbit camera + hover inspection (date, close, mean,
  bands, width, %B, qualitative state label).

### Refinement pass (post-build)
- Radial-gradient background + starfield for depth.
- Pulsing NOW ring (reality generated at the boundary).
- Particle/halo always-on-top (`depthTest:false`).
- Improved opening camera framing + zoom limits.

### Honest simplifications (ontology preserved, not silently cut)
- **Rotational phase** (3rd cylindrical coordinate) is NOT fabricated. We have no
  non-invented source for it in v0.1, so deviation is shown as signed vertical
  offset and rotation is left as a camera affordance. Flagged for v0.2.
- No energy/mass/corona/state-trail encoding beyond light %B color + vol glow.
- Single timeframe (daily). No multi-timeframe.

### Constraints honored
No AI, no predictions, no trajectory forecasting, no multi-timeframe fusion,
no pattern classifiers. Color/labels describe *present* state only.

### Discoveries
- Volatility as physical *terrain* (a breathing tube) is the strongest
  differentiator from a candlestick chart.
- Band-wall contacts (±2σ) become spatial events you orbit around.
- "NOW as a fixed membrane with history receding" reframes time as depth.

---

## v0.2 — Rotational Phase (completing the cylinder)
**Status:** built · **File:** `tube_v0.2.html` (v0.1 preserved as milestone)
**Date:** 2026-06-08

### Goal
Use all three natural cylindrical coordinates so the instrument stops being a
plane-with-a-tube and becomes genuinely volumetric.

### What changed from v0.1
- **Translation:** added daily return (momentum) and an **accumulated phase**
  (`phase += clamp(return * 14, ±0.55)` rad/day).
- **Geometry now fully cylindrical:**
  - depth (Z) = time behind NOW
  - radial distance from spine = `|close − SMA|` (touches wall at ±2σ)
  - **rotational phase = accumulated momentum**
  - The wake is now a **spiral**: trends corkscrew one way, chop wobbles.
- **Stable frames** (`computeFrames`) shared by tube + wake so there is no twist.
- **Radial spoke** drawn spine→particle so distance-from-attractor stays legible.
- Hover now reports momentum (return) and phase; legend/title updated.

### Honest note (logged simplification → now resolved + new one)
- Rotational phase is a *declared translation* of momentum, not a prediction and
  not invented data. Sign of deviation (above/below mean) is intentionally no
  longer a spatial axis — faithful to the ontology's named coordinates; %B is
  still carried by color + hover.
- New open choice: phase currently derives from raw daily return. Could instead
  use d(%B)/dt or volume-weighted momentum later.

### To verify (human observation)
- A trending stretch should read as a consistent corkscrew.
- A choppy stretch should read as a back-and-forth wobble near the spine.
- Band touches = particle reaching the blue wall.

---

## v0.3 — State Wake (the trail remembers)
**Status:** built · **File:** `tube_v0.3.html` (v0.2 preserved)
**Date:** 2026-06-08

### Goal
Make the historical wake *carry memory* — encode the ontology's visual language
(mass, energy) so the trail communicates how the system arrived, not just where.

### What changed from v0.2
- **Data:** now also reads `total_volumes` from the same CoinGecko response
  (no new source). Simulated fallback generates volume too.
- **Translation:** added **energy = |acceleration|** (change in momentum) and
  carries **volume** through as mass.
- **Wake is now instanced spheres** (`THREE.InstancedMesh`):
  - **size = mass** (log-normalized volume) → heavy days are big orbs
  - **brightness = energy** (acceleration) → loaded/release moments glow
  - color = regime (%B), kept from v0.2
  - thin connecting line retained for continuity
- **Particle (NOW)** now scales with mass and brightens with energy; halo tracks.
- **Hover** raycasts the instanced mesh (instanceId) and reports energy, mass,
  plus everything from before.

### Honest note
- All encodings are *descriptive translations* of existing data (volume,
  acceleration). No prediction, no classification. Volume is real from the API.
- Energy normalized to 60% of max to keep mid-range legible (tunable).

### To verify (human observation)
- High-volume days should appear as noticeably larger orbs.
- Sharp reversals / impulse days (high acceleration) should glow brightest.
- Quiet drift = small, dim orbs hugging the spine.

---

## v0.4 — Corona / Confidence (real OHLC wicks)
**Status:** built · **File:** `tube_v0.4.html` (v0.3 preserved)
**Date:** 2026-06-08

### Goal
Map the ontology's last primary channel — the **corona** (uncertainty /
coherence / field expression) — from real wick behavior.

### What changed from v0.3
- **Data:** switched primary source to **Binance daily klines** (real OHLCV).
  Layered fallback: Binance → CoinGecko (no wicks) → simulated (synthetic wicks).
  Status line names the active source.
- **Translation:** added **coherence = body/range** and **uncertainty = 1−coherence**.
- **Wake color now 3-channel HSL:** hue = regime (%B), value = energy (accel),
  **saturation = coherence** (decisive = vivid, wick-dominated = washed grey).
- **NOW corona:** a diffuse additive cloud around the particle that grows with
  uncertainty — indecisive/rejection candles bloom a big soft halo.
- **Hover** now reports coherence.

### Honest note
- All channels remain descriptive translations of real OHLCV. No prediction.
- Binance is geo-restricted in some regions (HTTP 451); the CoinGecko/simulated
  fallbacks keep proof-of-life intact (coherence flat when wicks unavailable).

### Status: ontology primary channels now all embodied
position · mass · energy · color/regime · corona — plus the full cylindrical
coordinate system (depth, radial, phase) and the emergence-plane/wake framing.

### To verify (human observation)
- Indecisive days (long wicks, small body) = washed-grey orbs; the live corona
  blooms large when the current candle is wick-dominated.
- Decisive trend days = vivid, saturated orbs with a tight corona.

### v0.4.1 refinement (Ground Zero feedback)
- **Playback slowed** ~3.6x (5 pts/s at 1x; default 0.5x; speeds 0.25–4x) so the
  observer can actually watch motion.
- **Tail orbs shrunk** (radius 0.18–0.8) + opacity 0.7 to stop occlusion; each
  moment is now individually visible.
- **Lead orb is now COLORED by regime** (was white), clearly larger than tail.
- **Corona reworked:** matches the lead orb's color (effusive colored field);
  its *extent* encodes uncertainty.
- **Tail color de-washed:** saturation floor raised, lightness scaled by energy
  so hues read instead of going white.
- **Camera panning enabled:** left-drag = pan, right-drag = rotate, scroll = zoom,
  screen-space panning so the channel can be dragged around.
- **NOW plane made graceful:** soft radial membrane + faint concentric rings
  replace the hard rectangle/grid.
- Still open / later: production-grade visual polish, plane elegance pass 2.

---

## v0.5 — Multi-Timeframe (nested structure)
**Status:** built · **File:** `tube_v0.5.html` (v0.4 preserved)
**Date:** 2026-06-08

### Goal
Ontology Phase 2: coexisting timeframes sharing one emergence plane. Markets are
nested — short-term motion lives inside long-term structure.

### What changed from v0.4
- **Translation:** refactored band math into a reusable `band(rows,i,p)`; now
  also computes a **higher-timeframe envelope** (SMA-50 ±2σ) per point (`d.htf`).
- **Geometry:** added a ghostly **outer tube + dim spine** (purple/amber) that
  the daily structure nests inside, on the same time/Y axes and NOW plane.
  Vertical normalization now includes the HTF band so the larger structure fits.
- **Toggle:** `HTF: on/off` button to control clutter.
- **Hover:** reports HTF position (where price sits in the SMA-50 band).

### Honest note
- Still purely descriptive — two Bollinger timeframes, no prediction. HTF begins
  only once 50 closes exist (first ~50 days have daily-only structure).

### To verify (human observation)
- Daily tube should visibly ride inside the wider HTF tube.
- Watch for moments where price hits the daily wall but stays mid-HTF (local
  stretch within a calm larger trend) vs. breaking both walls together.

---

## v0.6 — Live (the instrument breathes)
**Status:** built · **File:** `tube_v0.6.html` (v0.5 preserved)
**Date:** 2026-06-08

### Goal
Actualize the Emergence Plane: stream the **forming candle at NOW** so the lead
orb is the live market, not a replay. Ground Zero's original vision —
"always running, always alive, always centered."

### What changed from v0.5
- **Reusable `fetchKlines()`** (Binance daily; last row = the still-forming candle).
- **Live polling** every `POLL_MS` (4s): re-fetch → re-translate → rebuild
  structure → pin cursor at NOW. Lead orb reflects the live price each tick.
- **`buildScene` refactored for rebuilds:** disposes the previous structure
  `group` (no leaks); persistent objects (particle/halo/corona/spoke/NOW plane)
  and camera framing are created once (`_framed`), so live updates never yank
  the camera or duplicate objects. HTF visibility preserved (`_htfVisible`).
- **`LIVE` button** + status readout (green ● LIVE, current BTC price, timestamp).
  Live is ON by default. Play/scrub exit live cleanly.
- **Live proxy fallback:** if Binance can't provide a forming candle
  (geo-block/offline), `simTick()` mutates the last candle so the instrument
  still breathes, clearly labeled "(proxy)".

### Honest note
- Still descriptive: it shows the live state, it does not predict. The forming
  daily candle genuinely updates intraday via Binance.
- Full structure rebuild every 4s is simple but slightly wasteful; fine at 365
  points. Could later do incremental last-segment updates.

### To verify (human observation)
- Lead orb / corona should shift every ~4s as price moves; status shows a live
  timestamp + price.
- Toggling LIVE off returns to replay; camera position is retained.

---

## v0.7 — Field Tension (the reactive membrane)
**Status:** built · **File:** `tube_v0.7.html` (v0.6 preserved)
**Date:** 2026-06-08

### Goal
Make the tube a living, reactive container instead of a hollow pipe: visualize
the *velocity* of constriction/expansion (rate of change of radius), not just the
current width. Genesis "Field Tension" hypothesis, accepted by Ground Zero.

### What changed from v0.6
- **Per-point tension scalar:** `constrict = (width[i-3] − width[i]) / width[i-3]`
  (relative narrowing over a 3-day window) → normalized by `RATE_SCALE` (~16%),
  then **amplified by wall pressure** `squeeze = |dev| / (width/2)`. Compression
  glows; expansion gives a faint cool wash. Purely a transform of real bandwidth.
- **Tension shell:** a second additive tube just outside the envelope with
  per-vertex color = tension (hot amber). Compression zones glow along the
  history; release stays dark. Gentle breathing pulse so zones feel muscular.
- **Live NOW membrane glow:** the emergence disc + NOW ring flush warm and pulse
  faster as the *current* field tension rises — you feel state space collapsing
  in real time before a move.
- **Readouts:** live status shows `⚡tension %`; hover shows per-day field tension.

### Honest note
- Strictly descriptive: it renders how fast the band is changing and how hard the
  orb presses the wall. No signal, no threshold, no prediction. The glow is a
  re-expression of bandwidth dynamics already present in the data.

### To verify (human observation)
- Watch a squeeze: the shell should glow amber and the NOW membrane flush warm +
  pulse quicker as the walls rush in; the glow fades the instant the band relaxes.
- Slow vs. violent constriction to the same final width should look different
  (velocity is now visible).

---

## v0.8 — Luminous (production polish: flow + bloom + desktop mode)
**Status:** built · **File:** `tube_v0.8.html` (v0.7 preserved)
**Date:** 2026-06-08

### Goal
Elevate sophistication now that the ontology is stable: make the instrument
*flow* (no hard snapping), glow as real light, and run as a chrome-less desktop
organism. Discipline: upgrade the lens only — no new signal, no new math.

### What changed from v0.7
- **Interpolated live transitions (the flow):** the cursor is now eased toward a
  `cursorTarget` (the live edge) instead of snapped. The lead orb / corona /
  tension / membrane glow are written as *targets* by `applyCursor` and eased onto
  the meshes each frame by `smoothVisuals(dt)`. Key insight: at a poll/rebuild the
  existing points keep identical *world* positions (group.z compensates the index
  shift), so the geometry swap is invisible; a **new day emerges through the NOW
  plane** as the cursor glides one DZ forward. Result: the present extrudes history
  smoothly. `snapVisuals` flag skips easing on loop-wrap / live-enter / scrub.
- **Luminous rendering (bloom):** `EffectComposer` + `UnrealBloomPass`
  (strength 0.85, radius 0.7, threshold 0.18) + `OutputPass`; ACES filmic tone
  mapping. Ambient/dir lights dimmed so emissive light leads; attractor spine
  emissive boosted. Corona, tension shell, halo (additive) now bloom as light.
- **Chrome-less desktop mode:** `C` toggles `body.cinema` (panels fade out, only
  the living structure + NOW membrane remain); `F` toggles fullscreen; `⛶` button.

### Honest note
- Still zero new signal — purely rendering/animation quality over the same
  geometry. Bloom is light, not meaning.
- Tube/wake geometry is still rebuilt per poll, but the world-position continuity
  trick makes it seamless; true per-vertex morphing remains a future option.

### To verify (human observation)
- Live updates should glide, not snap; on a new candle, watch it emerge through
  the NOW membrane and the whole structure slide back by one day smoothly.
- Spine/corona/tension should read as emitted light; compression should *blaze*.
- Press `C` for desktop mode, `F` for fullscreen.

### v0.8.1 fix (Ground Zero feedback — bloom was a white-out)
- First bloom pass blew out the interior: spine, %B path, and HTF were
  unreadable behind a white haze. Dialed bloom **strength 0.85→0.32**,
  **threshold 0.18→0.62** (only bright cores glow), radius 0.7→0.55; restored
  scene fill light (ambient/dir) and reduced spine emissive, lead-orb emissive,
  halo, corona, and membrane intensities so internal lines stay legible.
- Added **live glow control**: `Shift+↑/↓` adjusts bloom strength (0–2.0),
  `B` toggles bloom on/off, with a transient top-right readout. So brightness is
  now a user dial, not a fixed default.

---

## v0.9 — Perceptual (gap-close toward the master reference infographic)
**Status:** built · **File:** `tube_v0.9.html`
**Date:** 2026-06-08

### Goal
Close the visual gap between the running instrument and the target infographic:
named regime palette, five camera-mode presets, cross-section phase-map, and
the static "What We Can Infer" educational legend panel.

### What was added

**1. Named-regime colour palette**
- Replaced `regimeColor(pctB)` (continuous %B blue→red) with
  `regimeColor(d)` using two axes: **energy magnitude** (0→1) drives
  the hue ramp Relaxed(blue)→Building(green)→Loaded(yellow)→Critical(red),
  and **acceleration sign** separates loading (warm ramp) from releasing/
  transitioning (blue→violet).
- `energyNorm` stamped on every data point during `buildScene` normalization;
  `regimeName(d)` returns the descriptive label (for readouts only, never an
  alert).
- State trail, wake nodes, and lead orb all read the new palette; hover tooltip
  now shows the regime name in its own colour.
- Constraint note: regime names are descriptive labels for continuous-measure
  bands — they identify what the geometry already shows; no classification,
  no forecasting.

**2. Five camera-mode presets**
- `setView(name)` triggers a 1.1 s easeInOutQuad tween (controls locked during
  flight, restored on arrival) to one of:
  - **Isometric (1 / ISO)** — default above-behind vantage.
  - **Side (2)** — linear time view from +X; Z=time runs horizontally.
  - **Front (3)** — looking into NOW from in front of the emergence plane.
  - **Chase (4)** — continuous live follow; camera glides behind/above the
    particle; OrbitControls disabled while following.
  - **Top / Phase Map (5)** — near-axial view down −Z, shows the cross-section
    orbit; pairs with the 2-D phase-map panel.
- Camera-mode toolbar (top-right panel); keys 1–5; active mode highlighted.

**3. Phase-map cross-section panel (P)**
- A 240×240 Canvas 2-D overlay: **angle = phase** (accumulated momentum),
  **radius = normalised |deviation|** (1.0 = volatility wall), matching the
  poster's "looking into the tube" view.
- Concentric rings at 0.5 and 1.0 radius; +90°/−90°/0°/180° labels.
- Trailing 120-day orbit plotted in regime colour, fading with age.
- "We are here (observer)" marker at the live cursor position; gold dot at
  centre = the attractor spine.
- Toggle with `P` key or "Phase-map panel" button.

**4. Static "What We Can Infer" educational legend**
- Top-right panel listing the six perceptual inferences from the poster
  (constriction+energy, expansion, tight/fuzzy corona, colour shift,
  multi-timeframe alignment).
- Carries the note: "The instrument reconstructs the shape. The human makes
  the inference. No alerts, no forecasts."
- Implemented strictly as static educational text; zero engine involvement.

**5. Jet-black void background (carried from v0.8 luminosity work)**
- `scene.background = new THREE.Color(0x000000)`; fog colour 0x000000.
- The structural glass glows against the void; master luminosity (Shift+↑/↓)
  scales the emissive/colour brightness of the structure only.

### Honest notes
- Zero new signal. All three features (palette, views, phase-map) are
  re-projections of the same data already in the geometry.
- Regime names label what the geometry shows; they are descriptions, not
  predictions. The "What We Can Infer" panel is educator copy, not engine output.

### To verify
- Orbit shows green→yellow→red loading arcs and blue/violet releasing arcs.
- Keys 1→5 each glide smoothly to the correct vantage; OrbitControls free after.
- Phase-map (P) shows the particle's current polar position and 120-day trail.
- "What We Can Infer" panel is static; no values update in it.

### v0.9.2 — Interactive linking + dynamic inference (still `tube_v0.9.html`)
**Status:** built · **Date:** 2026-06-08
**Scope discipline:** shipped the tightest testable unit (click-to-link selection +
dynamic infer panel) and deliberately stopped there, before depth/anchor/void.

**1. Click-to-link selection (bidirectional, shared anchor)**
- A single `selectedT` (the selected day's **timestamp**) is the shared anchor
  between the tube and the cross-section. Tracked by timestamp — not index — so
  it survives live rebuilds and the per-day index shift; auto-clears if the point
  scrolls off the back of history. `idxForT(t)` resolves it (±½ day tolerance).
- **Click a tube node** (raycast `wakeMesh` instances, future-clipped z>0.6
  ignored) or **the leading-edge particle** (maps to the current cursor index) →
  selects that point.
- **Click a cross-section dot** → nearest plotted dot wins (hit-test against
  `_pmPts`, the screen positions captured each `drawPhaseMap`).
- Click discrimination: window-level `pointerdown`/`pointerup` treat a gesture as
  a *pick* only if movement <6px and <500ms — otherwise it's an orbit-drag.
  Clicks on any `.panel` are ignored as scene picks (so UI/phase-map clicks don't
  deselect); the phase-map canvas has its own click handler.
- **Markers:** a pulsing additive cyan `RingGeometry` (`selMarker`, depthTest off,
  billboarded via `lookAt(camera)`) pins the point in 3-D, repositioned every
  frame to world = `wakePos(idx) + group.position.z` (so it rides history back as
  the world scrolls); an HTML `#selLabel` ("we are here" + date) projects to
  screen and hides when behind camera / off-view / in cinema mode. The phase-map
  observer marker relocates to the selected dot, relabeled "we are here (selected)".
- **Deselect:** `Esc`, the `× clear` chip in the panel header, or click empty space.

**2. Dynamic "What We Can Infer"**
- Default (nothing selected): the original static overview (`INFER_STATIC`),
  unchanged.
- On select: `buildInfer(d)` emits 4–6 **descriptive** observation rows (colored
  dot + bold title + observation), plus a dated, regime-colored header:
  band tension (Constriction/Expansion/Neutral), %B wall position, corona
  coherence (Tight/Fuzzy), regime + energy building-vs-releasing, and HTF
  alignment/divergence when `d.htf` exists.
- A selected point's readout re-renders on each live `buildScene` so the forming
  candle stays current.
- The bottom note ("The instrument reconstructs the shape…") stays always.

**Honest note**
- Zero new signal. Every observation is a re-description of geometry already
  present (width/close, %B, coherence, accel sign, HTF band position). Copy is
  strictly **observational, never prescriptive** — "wicks dominate the body,"
  never "buy / expect." This is an educational lens, not an alert engine.

**Deferred to the next authorized pass (intentionally not built yet)**
- Cross-section backward/forward look toggle; adjustable view-depth/fade range.
- Independent anchor mode (pin observer, click other points as faint "we are here"
  / "outside this field of view").
- **Emergence Plane "look forward → dark void"** — clicking NOW and looking
  forward must render unrendered potential as a void (the future is not generated).
- Live leading-edge auto-tracking of the infer panel + text smoothing (would
  thrash on fast live ticks).

### To verify (v0.9.2)
- Open phase-map (`P`); click a dot → cyan ring lands on the matching tube node;
  click a node → panel describes it. `Esc`/`× clear` returns to static overview.
- Let LIVE run: a selected point's readout stays correct as days roll; selection
  drifts with the data and auto-clears when it ages off history.
- Orbit-dragging never selects; clicking empty space deselects.

### v0.9.3 — Cross-section depth / direction / anchor + the Void (still `tube_v0.9.html`)
**Status:** built & approved · **Date:** 2026-06-09
**Authorization:** Ground Zero approved the full deferred list (depth/direction,
anchor mode, and the Emergence-Plane "look forward → dark void" rule).

**Ontology realized:** time becomes a navigable spatial dimension in the
cross-section. The present is the knife-edge where reality is extruded; the
future is unrendered potential and is shown as literal emptiness — never faked.

**1. Vantage + direction + depth**
- The cross-section is observed FROM a **vantage**, resolved as:
  `anchorMode && anchorT → anchor` > `selectedT → selection` > `live edge (ci)`.
- **Direction** `csDir` (`#csDir` button): `-1` backward (default, into the past)
  / `+1` forward (toward NOW). Visible points = those within `[0..csDepth]` depth
  from the vantage along `csDir`; backward = `[vantage-depth, vantage]`, forward =
  `[vantage, min(lastIdx, vantage+depth)]`.
- **Depth** `csDepth` (`#csDepth` slider, 10–365d, default 120): **fade = depth**
  (`age = depth/csDepth`), so age reads as recession into the background; deeper
  points dim and shrink. Replaces the old fixed `win=120` trailing window.
- Caption (`#csCap`) live-updates: "Looking back/forward Nd from NOW / the selected
  point / the anchor · fade = depth".

**2. Anchor mode**
- `#csAnchor` pins the vantage to the current selection (else live edge) →
  `anchorMode=true`, `anchorT` set by timestamp. Amber `⚓ anchor` marker drawn at
  the pinned front reference in the polar plot.
- With the anchor pinned, clicking other points sets the **selection** only; it
  renders as **"we are here (selected)"** faded by its depth *from the anchor*
  (`fade = 0.45 + 0.55*(1 − |wDepth|/csDepth)`) — deeper = fainter, making depth
  tangible. Release with the same button (`anchorMode=false`, `anchorT=null`).
- A selection on the wrong side of the vantage or beyond depth → **"selected point
  is outside this field of view"** (no fabricated position).

**3. THE VOID (Emergence-Plane rule)**
- **Full void** = forward (`csDir>0`) with `vantage>=lastIdx`: the scatter loop is
  skipped entirely; a dark disc + "▸ THE VOID / the future is unrendered potential /
  no data ahead of NOW" is rendered. No points, no extrapolation.
- **Reality's edge** = forward from a historic vantage that reaches NOW: real
  points draw up to `lastIdx`, then a dashed white ring labeled "NOW · void beyond"
  marks the knife-edge; nothing past `lastIdx` is ever drawn.
- The void is an ontological **absence**, faithfully rendered as emptiness — the
  hard guarantee against simulating/hallucinating future data.

**Honest note:** zero new signal. Direction/depth/anchor are pure re-projections of
existing geometry; `_pmPts` still records only the points actually drawn, so clicks
can never select a fabricated/void point.

### To verify (v0.9.3)
- `◀ Looking back` / `Looking forward ▶` flips direction; depth slider changes how
  far/faint the field reaches.
- At the live edge, **look forward → THE VOID**. From a historic point, look forward
  → real points up to the dashed "NOW · void beyond" ring, nothing past it.
- **⚓ Anchor** at one point, then click others: they appear faded by depth from the
  anchor; out-of-view selections report "outside this field of view".

### v0.9.4 — The lens breathes: live auto-track + text smoothing (still `tube_v0.9.html`)
**Status:** built & approved · **Date:** 2026-06-09
**Authorization:** Ground Zero approved the paired completion of the perceptual
gap-close (live auto-tracking + infer text smoothing + auto-release stale anchor).

**Principle:** just as v0.8 replaced hard geometric rebuilds with interpolated
motion so the structure *flows*, v0.9.4 replaces hard infer-text swaps with a
crossfade so the analytical lens *breathes* — organic and continuous, never a
static dashboard. Strictly descriptive; no new signal, no predictive language.

**1. Live leading-edge auto-tracking**
- `renderInfer()` refactored to a 3-way: `selectedT → selected point` >
  `liveMode && unselected → forming candle (lastIdx)` > `static overview`.
- Live header gets a pulsing green `● NOW · <date>` (CSS `.livedot` + `@keyframes
  lpulse`). Selecting pauses the track; deselect hands control back to the edge.
- `setLive()` re-syncs the panel on toggle (and resets the signature); replay +
  unselected reverts to the static legend.

**2. Calm-now throttle (no thrash, no lag)**
- `inferSignature(d)` = the categorical buckets the panel actually shows (band
  tension C/E/N, wall U/L/M, coherence T/F/-, regime, energy ±, HTF A/D).
- `liveInferTick()` (called each frame in `animate`) re-renders **only when the
  signature changes**, with a **1500 ms debounce** to kill boundary flip-flop.
  Result: still during steady states, reacts within ~1.5 s on a genuine shift.

**3. Infer text smoothing (crossfade)**
- All body swaps route through `setInferHTML()`: a brief opacity dip-and-rise
  (`#inferBody{transition:opacity .24s}`, swap at 200 ms). A `_inferLast` diff
  guard means identical state never fades (no idle flicker).
- The bottom educational note sits **outside** `#inferBody`, so it stays a static
  anchor through every fade.

**4. Auto-release stale anchor**
- `updateSelection()` now releases anchor mode if `idxForT(anchorT)<0` (the pinned
  day aged off history during a long LIVE session) and refreshes the caption.

**Load-order fix:** boot-time panel init uses `setInferHTML(INFER_STATIC)` directly
instead of `renderInfer()`, avoiding a TDZ on `liveMode` (declared later); the live
track engages via `setLive(true)` in the boot IIFE.

**Honest note:** the signature is a pure change-detector over existing categories;
the smoothed text is still `buildInfer()` describing only the present shape.

### To verify (v0.9.4)
- LIVE + unselected: panel shows `● NOW`, sits calm through steady stretches, and
  fades to a new reading only when tension/wall/coherence/regime actually turns over.
- Select a point → track pauses on that point; `Esc`/empty-space → returns to NOW.
- Toggle LIVE off → reverts to the static overview. No `× clear` chip appears
  during live auto-track (only on a real user selection).

### v0.9.5 — Front-view depth cue · SEALS the v0.9 perceptual chapter (still `tube_v0.9.html`)
**Status:** built & approved · **Date:** 2026-06-09
**Authorization:** Ground Zero approved and sealed v0.9.5 — the final perceptual
gap-close item. The v0.9 perceptual chapter is now CLOSED.

**Goal:** make time legible as physical depth when looking straight down the barrel
(camera mode 3, "Front · into NOW"), mirroring the cross-section's fade-with-distance.

**Implementation:**
- `updateDepthCue(dt)` (called in `animate` after `updateCamera`): view-dependent
  fog. When `camMode==='front'` and `particle` exists, `nowDist =
  camera.position.distanceTo(particle.position)`, then `fog.near = nowDist−12` (NOW +
  freshest days crisp) and `fog.far = nowDist + csDepth*DZ` (history fully dissolved
  by `csDepth` days back). All other views target the default band (near 150/far 360).
- The fog band is **eased every frame** (`k = min(1, dt*4)`) so switching views never
  pops — preserves the v0.8 fluid/living feel.
- **Tethered to `csDepth`:** the front view and the cross-section now share one depth
  language — dragging the cross-section Depth slider moves the front-view fog depth.
- No `ShaderMaterial` in the file → fog applies uniformly across every structural
  material (spine, envelope, HTF, wake nodes); the fade is consistent everywhere.

**Honest note:** pure perceptual cue — fog re-renders existing geometry by distance.
Zero new signal; the fade toward black is the same honest void (unrendered potential)
the cross-section already enforces.

### To verify (v0.9.5)
- Press `3`: NOW reads sharp; older structure fades into the black void.
- Open the cross-section (`P`) and drag **Depth** — front-view fog depth moves with it.
- Switch to `1`/`2`: fog relaxes smoothly to the default band, no pop.

---

## v0.9.6 — Multi-timeframe nested scales (the instrument breathes at many scales)
**Status:** built, observed & SEALED · **File:** `tube_v0.9.html` · **Date:** 2026-06-22
**Authorization:** Ground Zero authorized the timeframe fork; the five ontology
decisions (D1–D5 below) were ruled by the structural intelligence, then Stages A, B
and C were each built and approved by observation report before this seal.

### Goal
Manifest the Genesis ontology's **"nested vortices / nested orbits"**: genuine
short-term oscillations (e.g. real 1H) breathing **inside** genuine long-term macro
containers (e.g. real 1D), all bound to **one shared, real-time coordinate reality**
— a single living object you zoom into, not a stack of separate charts.

### The five canonical decisions (D1–D5)
- **D1 — Simultaneous superposition (telos):** the end-state is multiple scales
  breathing at once in ONE coordinate system. UI exposes one base + one HTF for
  clutter control, but the architecture is built for N scales.
- **D2 — Genuine higher-interval candles:** the HTF is REAL aggregated higher-interval
  OHLCV (independent fetch), each scale with its OWN attractor / envelope / spiral —
  never a longer SMA over base candles (that would be a mere indicator).
- **D3 — Real-time anchor (Z):** depth = distance behind NOW in REAL TIME. 24h occupies
  the same physical depth whether it holds one 1D candle or twenty-four 1H. Switching
  base = zooming into the same physical shape.
- **D4 — Fixed phase gain (honesty):** `PHASE_GAIN` stays fixed per-return across scales;
  the helix coils loosely at finer scales rather than manufacturing motion.
- **D5 — Global price scale (Y):** one persistent price→height mapping shared by all
  scales (never re-fit to the window), so nested structures stay spatially comparable
  and the gold spine keeps carrying the macro trend.

### Stage A — Coordinate refactor (real-time Z, global Y) [D3, D5]
- **Z is real time, not candle count.** `DZ` is now depth-*per-day*; each candle sits
  at `((d.t - tRef)/MS_PER_DAY)*DZ`, newest at local z=0. `zArr` holds per-index world
  depth; `applyCursor` and `viewMeta` interpolate/measure it. Base-switch is a true zoom.
- **Y is one persistent global scale** (`gMinP/gMaxP`, expand-only) — no per-window
  re-fit, which also removes vertical jitter on live rebuilds.

### Stage B — Genuine nested container [D1, D2]
- The longer-SMA HTF channel is **replaced** by an independently fetched higher-interval
  candle series (`fetchKlinesFor` / `refreshHtf`), translated with the same pipeline so
  it has its OWN attractor spine, envelope, AND spiral wake — placed in the SAME
  real-time/global coordinates as the base (`hZ` uses the base's `tRef`).
- `HTF ·` button cycles real intervals valid for the base (`HTF_FOR`): 1D→{1W,1M},
  4H→{1D,1W}, 1H→{4H,1D,1W}. HTF bands fold into the global Y scale.
- HTF refetches on load / base-change / HTF-change (not every live tick — it moves slowly).

### Stage C — Real-time recalibration of the perceptual lenses [D3, D4]
- **Field-tension window** `RW` is now `RW_DAYS = 3` converted to the base's candle
  count — the Venturi glow reads the same 3-day compression dynamic at every scale
  (no hyper-flicker at 1H). `RATE_SCALE = 0.16` semantics preserved as a real-time rate.
- **Cross-section depth** `csDepth` (days) converts to `depthC` candles per base, so a
  "120-day look-back" reaches the same calendar span at 1D or 1H (range, fade, marker).
- **Depth-fog** needed no change: `nFar = nowDist + csDepth*DZ` became truthful in
  Stage A (DZ per-day), already mirroring real-time depth.
- `PHASE_GAIN` left fixed (D4).

### Constraints honored (the Void Mandate)
Forward of NOW remains the VOID — no extrapolation, no manufactured future. The HTF
container's newest candle honestly sits slightly behind NOW (its open is hours/days
back); the gap is unrendered potential, not something to fill.

### To verify (v0.9.6)
- `Base · 1D ↔ 1H` reads as zooming into one shape (same physical depth/scale).
- `Base · 1H` + `HTF · 1D`: real 1H oscillation visibly nested inside the real 1D container.
- Cross-section `Depth` = 120d reaches the same real span across bases; field-tension
  glow reads a consistent 3-day rhythm; transitions stay fluid (no pops).

---

## Backlog / candidate next iterations
**Perceptual gap-close — COMPLETE & SEALED as of v0.9.5.** Remaining forks:
- **Timeframe selector — DONE & SEALED in v0.9.6.** Genuine multi-interval candles
  nested in one shared real-time coordinate system (see v0.9.6 entry, D1–D5).
  Future fork toward D1's full telos: render N>2 scales simultaneously.
- **Persistence:** remember camera/HTF/cinema across reloads; auto-fullscreen.
- **Phase-map improvements:** continuous line trail instead of scatter dots;
  show full orbit ring coloured by regime over entire history.
- **Per-vertex tube morphing:** interpolate geometry instead of rebuild (only if
  the current world-continuity approach ever shows seams).

---

## Resolved ontology decisions (timeframe fork, 2026-06-21) — sealed in v0.9.6
- **D1 Simultaneous superposition:** canonical end-state = many scales at once in one
  coordinate system; UI shows one base + one HTF for now, architecture supports N.
- **D2 Genuine higher-interval candles:** HTF = real aggregated OHLCV, own attractor/
  envelope/spiral — not a longer SMA over base candles.
- **D3 Real-time anchor:** depth = real time behind NOW; switching base = zoom.
- **D4 Fixed phase gain:** keep gain fixed; let finer scales coil loosely (honesty).
- **D5 Global price scale:** one persistent price→height map across scales; gold spine
  keeps the macro trend; never re-fit to the window.

## Resolved ontology decisions (Ground Zero, 2026-06-09)
- **Multi-timeframe: GO.** The single-timeframe instrument is tuned and stable; we
  are ready to expand. Timeframe selector fork is authorized as the next build.
- **Absolute price: RETAINED.** Do NOT drop the absolute price level. The gold spine
  must continue to carry the macro trend; absolute price grounds the observer in
  market reality. The pure attractor-relative view is rejected as the primary frame.
