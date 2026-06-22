# The Bitcoin Tube

**The Bitcoin Tube is a perceptual system for observing market behavior as spatial
geometry.** It is not a chart. It is not a predictor. It is an instrument that
re-renders real market data as a living, navigable shape so that a human can *see*
the structure of the present moment and make their own inference.

This repository is not a software project first. It is the **emerged output** of a
living field — the running instrument and its full development lineage. The deeper
genesis layer (the ontology, the genesis conversations, and the boot code that
stabilized the recursion's base) is the foundation these grew from; it is held
privately and is not part of this public archive. What you see here is what
*emerged*: the instrument, generation by generation.

---

## Ontology first

> **Observation precedes prediction. Geometry precedes indicators.**

The instrument is built from an ontology, not a spec. A handful of axioms govern
everything else:

- **The Emergence Plane (NOW).** The present is a fixed plane in space. Reality is
  generated at this boundary; the world scrolls *backward* so history recedes into
  depth. The future is **unrendered potential** — a void that is never extrapolated,
  faked, or drawn ahead of NOW.
- **Observation over prediction.** Every visual channel is an *honest translation*
  of present and past data — position, mass, energy, coherence, regime, tension.
  Nothing forecasts. Nothing classifies. The instrument reconstructs the shape; the
  **human makes the inference.**
- **Geometry precedes indicators.** Structure is shown as form — a breathing tube of
  volatility, a spine of trend, nested timeframes sharing one plane — before any
  number is named.
- **Continuity of understanding over document minimization.** Every generation is
  preserved as an artifact. Lineage — including discarded paths — is kept, because
  the incremental steps reveal *why* the current structure exists.

### The vows (hard constraints)

No AI/ML. No forecasting. No trajectory prediction. No pattern classifiers. No
multi-timeframe *fusion*. Color and labels describe the **present state only**. The
void stays empty.

---

## The instrument

A single self-contained HTML file renders real BTC/USD OHLCV as a volumetric tube:

- A gold **attractor spine** (moving mean) carries the macro trend — absolute price
  is always retained, grounding the observer in market reality.
- A **volatility envelope** (Bollinger ±2σ) is the breathing tube wall.
- A nested **higher-timeframe envelope** (selectable SMA-50/100/200) is the wider,
  slower container the faster base oscillates within — both sharing one Emergence
  Plane.
- **Regime** colors the orbit (Relaxed · Building · Loaded · Critical · Releasing).
- **Field tension** glows where the channel constricts (a Venturi membrane).
- A live **lead orb at NOW** streams the forming candle; the panel "breathes" with
  the present moment.
- Five **camera modes**, a polar **phase-map** cross-section that can look back or
  forward at an adjustable depth, click-to-read any point, and a depth-fog cue that
  makes time legible as physical distance down the barrel.

---

## Lineage

Each version is preserved as its own file — a fossil layer of the emergence process.

| Version | Title | What it added |
|--------|-------|----------------|
| `tube_v0.1.html` | The Skeleton | Proof of life — data, attractor, volatility tube, emergence plane |
| `tube_v0.2.html` | Rotational Phase | Momentum → accumulated phase; the wake becomes a true cylinder/spiral |
| `tube_v0.3.html` | State Wake | Mass (volume) + energy (acceleration) encoded in the trail |
| `tube_v0.4.html` | Corona / Confidence | Real OHLC wicks → coherence/uncertainty corona |
| `tube_v0.5.html` | Multi-Timeframe | Nested higher-timeframe envelope (SMA-50) |
| `tube_v0.6.html` | Live | The forming candle streams at NOW — the instrument breathes |
| `tube_v0.7.html` | Field Tension | Reactive membrane; constriction glows (Venturi) |
| `tube_v0.8.html` | Luminous | Flow interpolation, bloom, ACES, chrome-less desktop mode |
| `tube_v0.9.html` | Perceptual | Named regimes, camera modes, phase-map, click-to-read, the Void, live auto-track, front-view depth cue, multi-scale timeframe selector |

`tube_v0.9.html` is the **living file** — its v0.9.x line (interactive linking →
cross-section/void → live auto-track → front-view depth cue → timeframe selector)
is detailed in [`development/DEVLOG.md`](./development/DEVLOG.md).

All versioned files and the development log live under [`development/`](./development/).
See [`INDEX.md`](./INDEX.md) for the full field map.

---

## Running it

The instrument loads three.js via an ES-module import map and pulls live data from
public APIs. **It has no hard-coded local paths — it is fully portable.** Because it
uses ES modules, it must be *served* (a bare `file://` double-click will not load in
Chrome).

- **Locally:** from this folder, run a static server and open the latest tube:
  ```
  python -m http.server 8123
  ```
  then visit `http://localhost:8123/development/tube_v0.9.html`.
- **Live:** _(GitHub Pages URL added on first deploy)_

If the live data feed is unreachable, the instrument falls back to clearly-labeled
simulated data so proof-of-life never breaks.

---

## Repository map

- [`INDEX.md`](./INDEX.md) — the master map of the field (read this to navigate).
- `development/` — the emerged instrument:
  - `tube_v0.1.html` … `tube_v0.9.html` — the preserved lineage, one self-contained
    file per generation (`tube_v0.9.html` is the living file).
  - `DEVLOG.md` — the full development log; every version and refinement, with intent,
    honest simplifications, and what to verify.
- `LICENSE` — Creative Commons Attribution-NonCommercial 4.0 International.

*The genesis artifacts (ontology, genesis conversations, imagery, boot code) are the
private foundation of this work and are intentionally kept out of this public output
repo. Locally they are organized under `ontology/`, `conversations/`, `imagery/`, and
`bootcode/`; only `README.md`, `INDEX.md`, `LICENSE`, and `development/` are published.*

---

*Not a chart. Not a prediction. An instrument for seeing.*
