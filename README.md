# Musical Geometry

Exploring the intersection of music and geometry through small, self-contained,
browser-runnable visualisations. Each sketch is plain HTML + vanilla JavaScript
(SVG/Canvas, no build step, no dependencies) so it can be opened by double-clicking
the file or hosted as a static page.

## Sketches

| File | Concept |
|------|---------|
| `index.html` | **The Chromatic Circle** — the 12 pitch classes of 12-tone equal temperament spaced evenly around a circle (one semitone = 30°). Click notes to build a chord and hear it (Web Audio); read off its shape, frequencies, and step pattern. A **root selector** sets which note sits at 12 o'clock (rotating the labels), and an **A4 reference slider** (default 440 Hz) retunes everything via `f = A4·2^((m−69)/12)`. A **sound selector** chooses the synthesis source — a triangle oscillator, a pure **sine** tone, or a from-scratch **Karplus–Strong** plucked string (with a one-pole excitation filter, adjustable brightness `R`, and a first-order **allpass fractional-delay** loop for accurate tuning, adapted from the MATLAB reference in `Context/`) — and a **Ring time** slider sets the pluck decay, with its far end switching to a held Sustain. **Playback** can be a chord (all notes together) or an ascending **sequence/arpeggio**. A4 is set by either a slider or a typed value. Presets are root-relative; symmetric sets form regular polygons (augmented = equilateral triangle, dim 7th = square, whole-tone = regular hexagon). Below the circle, a **frequency axis** spanning one octave above the root plots the selected notes with Hz gridlines and note names underneath. It toggles between **log** scaling (equal semitones become equal spacing — the circle "unrolled") and **linear** scaling (distance proportional to Hz, so a ratio shows as a proportion), and between absolute **Hz** and **ratio-to-root** labels; ratio mode also shows the nearest just-intonation ratio and the equal-tempered deviation in cents. A toggleable **harmonic-series overlay** marks the octave-folded harmonics of the root (odd harmonics 3–15, drawn taller/brighter for the lower, more consonant ones), so you can see which selected notes lock onto a low harmonic (consonant) versus fall in the gaps (dissonant) — e.g. a major triad snaps onto harmonics 3 and 5, while a diminished 7th sits in the high-harmonic gaps. The page uses a three-column layout: controls, circle, and the frequency plot + readout. Node *i* sounds *i* semitones above the root, so frequencies rise monotonically round the circle and the ratio to the root is 2^(i/12). |

## Running

Open any `.html` file directly in a browser, or serve the folder statically:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Ideas / next steps

- Toggle between chromatic ordering and the **circle of fifths** (same 12 nodes,
  reordered — chords morph into different polygons).
- Expose the KS loss (rho) as a control; adjustable arpeggio tempo.
- Further oscillator waveforms (square, sawtooth).
- Tonnetz lattice, Lissajous figures, Euclidean rhythms.
