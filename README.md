# FarzLab — kernel v0.1

A tiny, offline-capable mechanics assumption-counterexample compiler. Pick a shortcut, search a bounded physical parameter range, then inspect paired free-body SVG schematics and a replayable numerical witness. English labels with short Roman Urdu hints. Educational models, NOT a design or safety checker.

**Live:** https://mohdsohailbaig786-lab.github.io/farzlab/

## Novelty claim (scope, not a priority claim)
FarzLab focuses on bounded minimum-change assumption testing and inspectable calculation witnesses, rather than a physics animation or AI tutoring. A deterministic solver looks for the nearest tested change to a baseline where a named shortcut exceeds an error threshold. Each result exposes both answers, the parameter delta, equilibrium calculations and exportable evidence. This kernel demonstrates the idea for one assumption and one varying parameter at a time; it makes no claim to invent statics, formal verification, or establish global novelty over research or prior art such as PhET or error-based teaching.

## Use
Open the live page; select a shortcut, optionally change the baseline and error threshold, and click **Find nearest counterexample**. Reveal each calculation or show all steps. Download full-precision JSON or a readable text witness. The paired diagrams compare the same final physical situation with and without the shortcut. They are schematics, not scaled geometry. A no-result message means no match on this grid, NOT proof of safety. Refresh once online to install the offline cache; after the cache-ready message the page and tests work without network. No fonts, analytics, APIs or libraries are fetched.

## Four well-defined 2D statics shortcuts
All forces in N, lengths in m, masses in kg, g=9.81 m/s². Angles stored in degrees, converted to radians. Ideal rigid bodies and ideal supports; no deformation, failure or dynamics.

| Shortcut | Physical model and searched range | Shortcut / correct output |
|---|---|---|
| Ignore beam weight | 4 m simply supported beam, 40 kg point load at x=1 m; uniform beam mass 0–100 kg | Right reaction W x/L / (W x + B L/2)/L |
| Triangular load at midpoint | 4 m simply supported beam with central 100 N load; right-increasing triangle peak q=0–1000 N/m | Q=qL/2; right reaction P/2+Q/2 / P/2+2Q/3 |
| Ignore incline friction | 20 kg block, 25° incline, uphill pull at impending upward slip, mu=0–0.8 | mg sin(theta) / mg sin(theta)+mu mg cos(theta) |
| Small-angle sin(theta)=theta | Symmetric ideal massless cables supporting 200 N; each cable 1–75° above horizontal | W/(2 theta radians) / W/(2 sin(theta)) |

Replacing a distributed load by its resultant **at the true centroid is exact** for external rigid-body equilibrium. The triangular shortcut deliberately uses the wrong midpoint. Friction is limiting static friction only in the explicitly specified impending-upward condition; it is not universally mu N. Cable angles never reach singular 0°. Self-weight is uniform. These constraints define the model, not arbitrary real-world certification.

## Search and witness
engine.js is pure dependency-free JS separate from the UI. Each model fixes the geometry and other parameters and varies exactly one scalar within a stated physical interval. Search enumerates 201 equally spaced values plus the exact baseline; it sorts by absolute change divided by the range width (ties: smaller value), returning the first candidate with abs(shortcut-correct)/abs(correct) >= threshold (default 20%, floating tolerance 1e-12). The baseline itself may already fail and then has zero change. This is an exhaustive **nearest tested grid point**, not a continuous minimum or a search across multiple assumptions. Maximum 202 candidate evaluations at default resolution; engine supports 1–2000 segments. Relative error is well-defined because all correct outputs are positive in the supported bounds.

JSON schema farzlab.witness.v1 contains the named assumption, baseline, final physical parameters, changed parameter, outputs, relative error, search bounds/resolution/distance, numeric calculation steps and equilibrium residual. FarzLab.verify(witness) recomputes the model, outputs, relative error and steps and checks a small equilibrium residual; inspect the short engine or replay equations independently. It is a consistency check using the same solver, not a formally independent proof system. Full IEEE-754 numbers are exported; UI rounds to six decimals. Text export includes every step without needing to reveal them first.

## Tests and local use
Open [tests.html](https://mohdsohailbaig786-lab.github.io/farzlab/tests.html) in a browser: expected **27 passed; 0 failed**. Tests include known analytic cases, threshold crossing, nearest-grid checks, equilibrium across all 201 grid points per model, JSON replay, corruption rejection, invalid inputs and no-result behavior. No build or package install needed: clone/download the repo and open index.html; service-worker offline navigation needs HTTPS (GitHub Pages) or a local HTTP server, not file://. The already-open page calculates entirely locally either way.

Files: index.html (UI and SVG rendering); engine.js (model/solver/search/witness); tests.html (browser suite); sw.js (small same-origin offline cache). No runtime dependencies; application source is about 20 KB uncompressed. Cache version must be bumped when changing assets.

## Deliberately excluded / v1 roadmap
- No free-text natural-language parser, AI tutor, animations or simulation engine.
- No dynamics, thermal systems, deformable bodies, cable sag or structural safety certification in this kernel.
- No multi-assumption minimum set search or formal/continuous optimization yet.
- v1: more mechanics domains, dynamics and thermo assumption families; coupled multi-assumption bounded minimum search; richer parameter editing; interval/error bounds and independently implemented witness checker; optional local Python/SymPy/Z3 batch mode with browser-readable witnesses. None of these future tools are required or implemented here.
