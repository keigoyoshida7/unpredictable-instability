# unpredictable instability

Keigo Yoshida, 2026. [Open the work](https://keigoyoshida7.github.io/unpredictable-instability/).

A dense architectural drawing continually de-symmetrizes. Curved courts, folded sections, displaced cusps, saddle roofs, pinched shells, ribbons and twisting strata blend through 32 shape parameters. Four initial site arrangements and fourteen target families mix with seeded variation; they are destinations in a continuing morph, not a fixed slideshow. Floors, walls, stairs, minute joints, partitions, door swings, furniture, counters, service runs, bridge ends and walking routes use the same geometry map.

The current default has seven connected wings, twenty-four slow walkers and several hundred thousand fine segments. Composition remains adjustable from 3 to 100. High counts use a detail budget. Floors remain horizontal and grounded nodes remain on the ground plane as their footprints change. Slender white lines are combined with shaded floor, wall and roof surfaces, depth-tested visible edges and faint concealed lines. Trees have branching trunks, fine twigs and irregular foliated crowns. Water has a detailed shore, bank contours, ripples and fine hatching; survey contours surround the waterside. Figures have one spherical head, rounded body volumes and restrained opacity.

## Invention leads; structural correction follows

The generator changes plan curvature, taper, span, shell relief, section height and floor stacking. Lateral translation is not a creative or failure driver. A reduced member model follows changing tributary area, arc length, span and curvature. An overload must persist briefly before a member is shown as rupturing. A delayed partial retreat responds to the recent shape and the critical member's sensitivity. The next shape continues developing throughout the correction. It never resets the entire design to a neutral box.

This is an artistic reduced model, **not finite element analysis, actual fracture simulation or verification of constructability**. Assumptions include E = 200 GPa, Fy = 235 MPa / 1.8, gravity loads of 7 kPa and 1.8 kPa, nominal 420 mm box columns with 20 mm walls and 500 mm I beams. A calibrated drift-moment coefficient of 0.012 is part of the visual model, not an engineering rule. The high-demand member set plus stratified samples is capped at 1,500 evaluations per model update. The load map estimates individual displayed segments and is illustrative. Support connectivity alone does not establish stability. Connections, shell buckling, lateral stiffness, torsion, wind, earthquakes, soil, foundations, fabrication, egress and code compliance are unverified. The drawings deliberately include unstable states.

## Sonification

Click Enable sound. The displayed raster is scanned top to bottom; horizontal position maps to 1,000–10,000 Hz and luminance controls amplitude. Inverse STFT uses 2,048-sample windows with 128-sample hops at 48 kHz. There are no independent random notes, impact samples or footsteps. Surface tones, landscape and people participate because all sound comes from the displayed drawing.

Random scan speed is switchable. Smooth seeded rate changes use an exact integrated phase clock shared between AudioWorklet and the visible cursor. Drawing frames are buffered against audio output time. Transform windows, screen refresh and hardware latency limit physical synchronization precision. A secure supported browser and a user gesture are required for sound.

## Controls and validation

Drag to orbit; Shift-drag to pan; scroll or pinch to zoom. Space pauses, R chooses another seed, H hides the controls and F opens fullscreen. Spatial, plan, section, walker-tracking and load-map sequences continue automatically. PNG and SVG save a moment; vector export includes shaded surfaces and a software depth field. Reduced-motion preferences begin paused.

The published HTML embeds sixteen JavaScript modules and all CSS. It has no external assets, fonts, APIs or keys. WebGL 2 has a Canvas 2D fallback. `npm run check` verifies source syntax. A query such as `?seed=000004d2` selects a repeatable initial scene.

Offline V6 QA covers 120 seconds of evolution, eleven visited form families, all feedback modes, continuing invention during retreat, continuous parameter motion, finite vectors and surfaces, floor planarity, grounded foundations, bridge-end agreement, figure height and lighter figure opacity. It also checks that a longer generated span raises model demand and that composition can reach both 3 and 100 units. The unchanged scan clock and synthesis retain their V5 phase-continuity and 1–10 kHz spectral checks.

Portrait layouts keep parameter sections at their natural height inside a scrollable panel. Sound, camera controls, the load caption and drawing legend share one responsive HUD; diagram-export metadata is kept off the interactive canvas.

## 4K recording with sound

Click **4K REC** to start; **STOP** saves the recording, including the raster sonification. Sound starts and the drawing resumes automatically. Portrait windows produce 2160×3840; landscape windows produce 3840×2160. Orientation is fixed at the start. The architecture is rendered at UHD pixel density during recording, composed into an exact 4K canvas with a proportion-preserving black matte when needed. Buttons and interface captions are excluded. The screen stays interactive.

The recording selects buffered drawing frames against the AudioContext stream clock and taps the same post-volume synthesis signal. It does not copy the speaker-latency-corrected presentation, so hardware audio-output delay and the manual screen timing offset do not shift the file's alignment. The scan cursor uses the same clock. STFT windows and actual video-frame cadence still limit timing resolution. Pausing the drawing or hiding the tab pauses both recording tracks; return and resume to continue. During a recording pause, synthesis is held and silenced while the AudioContext clock keeps advancing; resuming shifts the synthesis origin, preserving monotonic capture timestamps.

MediaRecorder requests 30 fps, 36 Mbps picture and 256 kbps audio; actual frame rate depends on the device, geometry and encoder. A supported MP4 encoder is preferred, otherwise WebM is used. The UI reports the selected format, resolution, duration and accumulated size. Recordings remain in browser memory until stopped, so available memory limits duration. The latest completed file also remains available through a Download 4K video link if the browser blocks an automatic download. There is no microphone, camera, screen-sharing request or external upload. On unsupported browsers the recording controls are disabled.
