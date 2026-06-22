# INDEX — The Bitcoin Tube

The navigation layer for the project. This repository is a **living field of
interconnected artifacts**, not a flat collection of files. This map explains how the
field is organized and which layers are public versus private.

> Public on the remote: `README.md`, `INDEX.md`, `LICENSE`, and `development/`.
> The genesis foundation (`ontology/`, `conversations/`, `imagery/`, `bootcode/`) is
> kept **local and private** — it is the foundation the public output emerged from.
> `bootcode/` contains credentials and is never published.

---

## Root (navigation + legal anchors — public)

- [`README.md`](./README.md) — the introduction and high-level vision.
- `INDEX.md` — this master map.
- [`LICENSE`](./LICENSE) — Creative Commons Attribution-NonCommercial 4.0 International.

---

## `development/` — the emerged instrument (public)

The implementation records: every generation of the instrument and the build log.

- `tube_v0.1.html` … `tube_v0.9.html` — the preserved lineage, one self-contained
  file per generation. `tube_v0.9.html` is the **living file** (current: v0.9.6).
- [`development/DEVLOG.md`](./development/DEVLOG.md) — the full development log: intent,
  honest simplifications, and what to verify, for every version.

Run the latest locally:

```
python -m http.server 8123
```

then visit `http://localhost:8123/development/tube_v0.9.html`.

---

## `ontology/` — canonical concepts (private)

The stable descriptions of the project's concepts. **All implementation decisions
must remain compatible with the documents here** unless an ontology revision is logged.

- `Ontology_Summary.md` — primary ontology; the stable concepts.
- `Tube_Instrument_Genesis.md` — narrative of purpose, philosophy, and emergence.
- `Architecture_Summary.md` — how ontology becomes software (concepts → implementation).
- `Architecture of the Tube Instrument Genesis.md` — extended architecture notes.

## `conversations/` — the fossil record (private)

The raw emergence process: discarded ideas, alternative geometries, failed coordinate
systems, and conceptual lineage. Preserved, never minimized.

- `Genesis_Conversation.md` — the original emergence conversation.

## `imagery/` — observations of the emerging object (private)

Generated renders, reference images, and screenshots. Treated as **observations** of
the emerging object rather than mere illustrations. New visual discoveries are appended,
never replacing prior generations.

## `bootcode/` — operational continuity (private — contains credentials)

Project continuity and operational intelligence used to preserve project intent across
systems. **Contains credentials; must never be published.**

- `the_boot_code_pt.1.txt`, `the_boot_code_pt.2.txt`

---

## Repository philosophy

Preserve lineage. Preserve emergence. Preserve discoveries. Allow understanding to
compound over time. The objective is **continuity of understanding**, not document
minimization.

*Not a chart. Not a prediction. An instrument for seeing.*
