# FarzLab — kernel v0.3

A tiny, offline-capable mechanics assumption-counterexample compiler. Pick a shortcut, search a bounded physical parameter range, then inspect paired free-body SVG schematics and a replayable numerical witness. English labels with short Roman Urdu hints. Educational models, NOT a design or safety checker.

**Live:** https://mohdsohailbaig786-lab.github.io/farzlab/

## Novelty claim (scope, not a priority claim)
FarzLab focuses on bounded minimum-change assumption testing and inspectable calculation witnesses, rather than a physics animation or AI tutoring. A deterministic solver looks for the nearest tested change to a baseline where a named shortcut exceeds an error threshold. Each result exposes both answers, the parameter delta, equilibrium calculations and exportable evidence. This kernel supports ten single-assumption families and one explicitly coupled two-assumption beam family; it makes no claim to invent statics, formal verification, or establish global novelty over research or prior art such as PhET or error-based teaching.

## Use
Open the live page; select a shortcut, optionally change the baseline and error threshold, and click **Find nearest counterexample**. Reveal each calculation or show all steps. Download full-precision JSON or a readable text witness. The paired diagrams compare the same final physical situation with and without the shortcut. They are schematics, not scaled geometry. A no-result message means no match on this grid, NOT proof of safety. Refresh once online to install the offline cache; after the cache-ready message the page and tests work without network. No fonts, analytics, APIs or libraries are fetched.

## Six well-defined 2D statics shortcuts
All forces in N, lengths in m, masses in kg, g=9.81 m/s². Angles stored in degrees, converted to radians. Ideal rigid bodies and ideal supports; no deformation, failure or dynamics.

| Shortcut | Physical model and searched range | Shortcut / correct output |
|---|---|---|
| Ignore beam weight | 4 m simply supported beam, 40 kg point load at x=1 m; uniform beam mass 0–100 kg | Right reaction W x/L / (W x + B L/2)/L |
| Triangular load at midpoint | 4 m simply supported beam with central 100 N load; right-increasing triangle peak q=0–1000 N/m | Q=qL/2; right reaction P/2+Q/2 / P/2+2Q/3 |
| Ignore incline friction | 20 kg block, 25° incline, uphill pull at impending upward slip, mu=0–0.8 | mg sin(theta) / mg sin(theta)+mu mg cos(theta) |
| Small-angle sin(theta)=theta | Symmetric ideal massless cables supporting 200 N; each cable 1–75° above horizontal | W/(2 theta radians) / W/(2 sin(theta)) |

| Trapezoidal load at midpoint | 4 m beam, q(x)=100(1+slope x/L), slope 0–8 | Q=400(1+slope/2), centroid x=4(1/2+slope/3)/(1+slope/2); Q/2 / Qx/4 |
| Ignore upward wall friction | Uniform 4 m, 200 N ladder at 60°, wallMu 0–1, impending outward base slip | H=100/tan(60°) / 100/(tan(60°)+wallMu) |

The ladder is an explicitly limiting wall-contact equilibrium, not an arbitrary ladder-slip prediction. Upward wall friction is wallMu H; base friction is H and vertical base reaction is W-wallMu H. The witness reports the required base coefficient; sufficient base friction is a condition, not an asserted material property.

Replacing a distributed load by its resultant **at the true centroid is exact** for external rigid-body equilibrium. The triangular shortcut deliberately uses the wrong midpoint. Friction is limiting static friction only in the explicitly specified impending-upward condition; it is not universally mu N. Cable angles never reach singular 0°. Self-weight is uniform. These constraints define the model, not arbitrary real-world certification.

## Search and witness
engine.js is pure dependency-free JS separate from the UI. Each single-assumption model fixes the geometry and other parameters and varies exactly one scalar within a stated physical interval. Search enumerates 201 equally spaced values plus the exact baseline; it sorts by absolute change divided by the range width (ties: smaller value), returning the first candidate with abs(shortcut-correct)/abs(correct) >= threshold (default 20%, floating tolerance 1e-12). The baseline itself may already fail and then has zero change. This is an exhaustive **nearest tested grid point**, not a continuous minimum. Maximum 202 candidate evaluations at default resolution; engine supports 1–2000 segments. Relative error is well-defined because all correct outputs are positive in the supported bounds.

JSON schema farzlab.witness.v1 contains the named assumption, baseline, final physical parameters, changed parameter, outputs, relative error, search bounds/resolution/distance, numeric calculation steps and equilibrium residual. FarzLab.verify(witness) recomputes the model, outputs, relative error and steps and checks a small equilibrium residual; inspect the short engine or replay equations independently. It is a consistency check using the same solver, not a formally independent proof system. Full IEEE-754 numbers are exported; UI rounds to six decimals. Text export includes every step without needing to reveal them first.

## Coupled two-assumption mode (v0.2)
Select **TWO assumptions: beam weight + centroid**. A single shared 4 m simply supported beam has a central 100 N load, uniform mass 0–100 kg and right-increasing triangle peak 0–1000 N/m. Shortcut Rb=50+Q/2 omits beam weight and misplaces Q; correct Rb=50+B/2+2Q/3, B=mass g, Q=qL/2. The six witness equations separate the two omitted contributions.

Both baselines are editable. Both parameters must differ from their baselines (single-axis changes are excluded intentionally). The exhaustive bounded 51×51 grid plus exact baselines tests at most 2601 combinations, normally 2500. Sort by Euclidean distance sqrt((deltaMass/100)^2+(deltaPeak/1000)^2), ties by smaller mass then peak. This is the nearest-grid result over tested combinations, NOT a continuous or formal optimum or a minimum set over arbitrary assumptions. No result is NOT proof of safety. Engine segments are integers 1–100; the UI uses 50. Other assumption pairs are not supported yet.

Combined JSON schema farzlab.witness.v2 includes both changes, units, bounds, metric, counts, baseline and six steps. Replay recomputes the deterministic search and checks the entire witness, including metadata. This is still same-solver consistency, not an independent physics proof. Both SVG panels show the same final physical load system, with weight omission and resultant placement distinguished. Text and JSON exports use the existing controls. Old four equations, ranges and search behavior are unchanged.

Offline cache is **farzlab-v0.3.2** and activation deletes old FarzLab caches. No external assets or new dependencies.

## Tests and local use
Open [tests.html](https://mohdsohailbaig786-lab.github.io/farzlab/tests.html) in a browser: expected **82 passed; 0 failed**. Tests include known analytic cases, threshold crossing, nearest-grid checks, equilibrium across all 201 grid points per model, JSON replay, corruption rejection, invalid inputs and no-result behavior. No build or package install needed: clone/download the repo and open index.html; service-worker offline navigation needs HTTPS (GitHub Pages) or a local HTTP server, not file://. The already-open page calculates entirely locally either way.

Files: index.html (UI and SVG rendering); engine.js (model/solver/search/witness); share.js (offline summary and PNG rendering); tests.html (browser suite); sw.js (small same-origin offline cache). No runtime dependencies; application source remains small (about 42 KB for index, engine, share, tests and worker combined). Cache version must be bumped when changing assets.

## Deliberately excluded / v1 roadmap
- No free-text natural-language parser, AI tutor, animations or simulation engine.
- No drag models, real-fluid property tables, deformable bodies, cable sag or structural safety certification in this kernel.
- No arbitrary multi-assumption minimum-set search or formal/continuous optimization; only the explicitly coupled beam pair above.
- v1: independently checked dynamics and thermo extensions; additional coupled assumption families; richer parameter editing; interval/error bounds and independently implemented witness checker; independent checker implementations. No Python/SymPy/Z3 or paid APIs are used. None of these future tools are required or implemented here.

## New in v0.3: dynamics and thermodynamic bounds

All six statics shortcuts and the coupled 51×51 beam mode retain their equations, bounds and search. Four new single-parameter models use the same 201-point bounded search, baseline, threshold, steps, JSON/readable export and same-solver replay:

| Shortcut | Physical model / searched range | Shortcut / reference |
|---|---|---|
| Small-angle pendulum period | Ideal undamped point bob, massless rod, L=1 m; amplitude 1–150°, baseline 1° | T0=2π√(L/g); reference T=T0/AGM(1,cos(amplitude/2)), 20 iterations, seconds |
| Ignore rolling rotational energy | Rigid no-slip rolling through h=1 m from rest, sufficient static friction, no dissipation; k=I/(mr²) from 0–1, baseline 0 | √(2gh) / √(2gh/(1+k)), m/s. k=0 is a limiting translational model. |
| Accept fixed engine efficiency | Two-reservoir cyclic engine, Th=600 K; Tc=240–500 K, baseline 240 K; claim η=0.60 | Claim / Carnot ceiling 1−Tc/Th, dimensionless |
| Accept fixed refrigerator COP | Two-reservoir work-driven cyclic refrigerator, Tc=270 K; Th=337.5–600 K, baseline 337.5 K; cooling COP claim 4 | Claim / reversed-Carnot ceiling Tc/(Th−Tc), dimensionless |

AGM is a simple convergent numerical evaluation of the complete elliptic integral; no property lookup data. Temperatures are absolute kelvin. Thermal references are UPPER BOUNDS, never actual device predictions. A claim below a bound is not proved feasible; only above-bound claims are impossible within the explicitly two-reservoir cyclic assumptions. Chosen search bounds keep claims at/above their bounds. The usual relative-error expression is a **claim-to-bound discrepancy** for these models, not a measured device error. No real gas or temperature-dependent heat-capacity claims.

New-model residuals are algebraic period, energy or bound identities in their respective units, not statics equilibrium or independent numerical error estimates. Same-solver replay is consistency only, not independent proof. Educational idealized bounded-grid examples; no safety certification.

## Offline share cards
After any single or coupled counterexample, **Share card** locally renders a self-contained 1080×900 PNG with shortcut name, both answers and units, relative error (claim-to-bound gap for thermo), paired diagrams, limitations and the canonical site URL. Use **Download PNG share card** to save it for WhatsApp or YouTube Community; no auto-post or external service. **Copy summary text** uses the browser clipboard; when denied, an editable selected-text fallback is shown (manual copy may be necessary). All fonts are system fonts. Cards embed only generated vectors and text; no uploaded images, CDN or tracking. PNG rendering and clipboard permissions depend on the browser. Cached index, engine, share and tests support local generation without connectivity.

Additional v0.3 tests cover every new bounded grid and replay, analytic rolling/Carnot values, a known elliptic ratio, fixed-parameter rejection, thermal interpretation, summary validation, SVG structure and actual PNG rendering. Manual acceptance also checks legacy diagrams, downloads, clipboard fallback, narrow screens and service-worker cache. Roadmap: independent witness implementation, rigorously bounded integration/roundoff errors, more explicit coupled families, richer parameter controls, and user-supplied but physically validated heat/work scenarios. Not implemented: drag, real-fluid cycles or independent proof.
