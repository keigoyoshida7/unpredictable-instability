# unpredictable instability

Keigo Yoshida, 2026.

https://keigoyoshida7.github.io/design-unpredictability/

A dense spatial drawing continually seeks its own instability. Stacked floors,
spiral stairs, cut walls, minute joints and nonlinear roof fields form a connected
architectural ensemble. The initial seven wings contain about 310,000 generated
line segments. The composition range remains 3–100; even three units retain dense
interiors. At high counts, detail is budgeted to keep the scene manageable.

A shared projective deformation moves floors, frames, bridges and circulation
together. Ground anchors remain fixed. Horizontal floors remain planar and their
straight lines remain straight. Curved roofs and helical stairs provide nonlinear
geometry. Twenty-four refined figures walk at 0.42–0.69 m/s relative to their
routes, with single spherical heads and softly shaded body volumes.

## Instability as a process

The drawing begins with zero global deformation. A seeded controller explores
twist, shear, anisotropy, projective convergence, drift and changing storey height.
It evaluates a reduced nominal gravity model as the form changes. When the model
ratio exceeds 1.02, a critical member is represented as rupturing. The deformation
returns smoothly towards a recently accepted state, then branches in another
direction. The camera occasionally approaches that event. The model's live demand
also drives the optional load map.

This is an artistic reduced model, **not finite element analysis or a real
fracture simulation**. It uses nominal axial/bending interaction, a span-squared
beam demand, transformed tributary-area estimates and a calibrated drift-moment
factor. Assumptions include E = 200 GPa, Fy = 235 MPa / 1.8, gravity loads 7 kPa
and 1.8 kPa, 420 mm box columns with 20 mm walls, and nominal 500 mm I beams.
The drift factor of 0.09 is a model calibration, not an engineering design rule.

The connectivity graph checks attachment to foundations; connectivity alone does
not establish stability. Connections, shear-wall stiffness, torsion, lateral
loads, wind, earthquakes, soil, foundations, fabrication, egress and code
compliance are not verified. The drawings include deliberately unstable states
and do not establish that any state can be constructed safely.

## Sonification

Click Enable sound. The displayed raster is scanned from top to bottom, with
horizontal position mapped to 1,000–10,000 Hz. Luminance controls amplitude.
Phase-coherent inverse STFT uses 2,048-sample windows and 128-sample hops at 48 kHz.
There are no independent random notes, impact samples or footsteps.

Random scan speed can be switched on or off. Seeded random speed targets are
joined by smooth curves; their exact integral defines scan phase. The same clock
runs in AudioWorklet and the visible cursor, and parameter changes preserve phase.
Corresponding drawing frames are buffered against the audio output timestamp.
Transform windows, display refresh and hardware latency limit physical precision.
AudioWorklet requires a secure supported browser and a user gesture.

## Controls and source

Drag to orbit; Shift-drag to pan; scroll or pinch to zoom. Space pauses, R starts
another seed, H hides the interface and F enters fullscreen. Parameters include
composition, detail, hairline width, instability drive, branch freedom, residual
traces, camera, people, load display and scan speed. Spatial, plan and section
views can be selected manually or sequenced automatically. PNG and SVG save a
moment. Reduced-motion preferences begin paused.

The site is buildless HTML/CSS/JavaScript, with WebGL 2 and a Canvas 2D fallback.
There are no external assets, fonts, APIs or keys. The published index.html
contains all thirteen modules and styles. npm run check verifies module syntax.
An optional query such as ?seed=1234abcd selects a repeatable initial scene.

Offline QA covers millions of finite geometry segments, support connectivity,
shared deformation, fixed ground points, planar floors, rollback and branching,
slow figure proportions, spherical heads, random-clock integration, phase
continuity, UI/worklet agreement, spectral bounds and dense SVG exports.
