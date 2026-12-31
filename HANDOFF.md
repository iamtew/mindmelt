# Handoff

Read this file when Meat Bag asks to work on a todo, a handoff item, an item, the open list, or the next item, and when a skill that uses this file is running. A general prompt leaves this file unread. A unit is not done until this file matches the tree. When a unit lands: take it off **Open** when that list exists, rewrite the top index when this file has one, mark **Landed**, and leave a short live-check line when the item named one. Mark **Live-checked** only after Meat Bag says the check passed. When Meat Bag asks for the open list, and again before the next item, name any landed unit whose live check is still unconfirmed and wait for passed, failed, or skip for now. Rule: `.cursor/rules/handoff.mdc`.

## Goal

Mind Melt is a catalog of looping animations in the browser. The docs landing page lists catalog melts. A work-in-progress melt stays at its URL and is left off that list. Each melt is a subdirectory with one looping animation. PixiJS, Three.js, and other graphics libraries are vendored in the repo, not loaded from a CDN. Animations must stay performant on an old PC and work as an OBS browser source. A melt asked for after the new-melt contract also fills a phone window, copies the `folded-rush` settings menu into its page, and runs on a 120bpm clock.

## Current state

Docs site, manual, spec, and Justfile are in place. Catalog melts on the landing page: `docs/between-veils/` (WebGL1 shader, no library) and `docs/folded-rush/` (Three.js corridor, PixiJS fold, settings menu, internal speed clock, 120bpm groove, 8-bar phases, 4-bar ripple, 8-bar burn and shock, haze, and rush streaks). `docs/vitruvian-man/` (Three.js body, PixiJS sheet) is work-in-progress: the page stays at `vitruvian-man/`, and the landing page leaves it off the Melts list. Three.js r188 is in `docs/vendor/three/`. PixiJS 8.24.0 is in `docs/vendor/pixi/`. Tabler outline icons used by the folded-rush menu are in `docs/vendor/tabler-icons/`. The manual uses marked 15.0.12 in `docs/vendor/marked/`. `.cursor/rules/melt.mdc` is the checklist for adding a melt. A melt asked for after the new-melt contract follows `spec/spec.md`: phone framing, the folded-rush menu copied into that page, and a 120bpm clock. Existing melts stay as they are unless asked.

## Next

- Add each melt as a subdirectory of `docs/` with a looping `index.html`.
- List catalog melts on the landing page. Leave a work-in-progress melt off that list.
- Vendor PixiJS, Three.js, and any other graphics library under `docs/vendor/` with its license file. Do not load them from a CDN.
- Keep each animation smooth on an old PC and usable as an OBS browser source.
- A new melt fills a phone window, copies the `folded-rush` settings menu into its page, and runs on a 120bpm clock. Existing melts stay as they are unless asked.

`just docs` in `Justfile` already serves http://localhost:8000. Do not start a second server. No package manifest, no build step, and no per-melt page under `docs/md/`. There is no test suite. A graphics library goes in `docs/vendor/<library>/` with its license beside the copy, and only when that page needs it. Never a CDN. Three.js r188 lives in `docs/vendor/three/` (`three.module.js` and `three.core.js`). PixiJS 8.24.0 lives in `docs/vendor/pixi/pixi.min.js`. Tabler menu icons live in `docs/vendor/tabler-icons/`. Checklist: `.cursor/rules/melt.mdc`. Contract: `spec/spec.md`. Copy the menu from `docs/folded-rush/index.html`. Do not extract shared menu files unless asked.

Build none of the four melts below until Mikael asks for that name. They are not part of Next. Keep their pictures separate.

## leave-the-body

Decided. Not built.

`docs/between-veils/` is already on the Melts list. A melt is one looping page at `docs/<name>/index.html`, linked from that section. This item is the melt `leave-the-body`.

**A dim room, a body-shaped glow, then constellations, then the room again.**

- Meat Bag opens `http://localhost:8000/leave-the-body/` or points an OBS browser source at that URL. The page loops by itself. No controls.
- The glow starts on the floor of a dim room, lifts and thins, and the room falls away. The view is a dark full of slow constellations. The constellations condense back into the body and the room returns. One breath: out, then back in.
- Reuse `.cursor/rules/melt.mdc`: `docs/leave-the-body/index.html` and a Melts link in `docs/index.html`. The trap is a manual page, a CDN script, a package manifest, or a second server.

**Files:** `docs/leave-the-body/index.html` (the loop). `docs/index.html` (link to `leave-the-body/`; remove the "No melts yet" paragraph only if it is still the only Melts content). `docs/vendor/<library>/` plus that library's license only if this page needs a graphics library. Not `spec/spec.md`. Not `docs/md/`. Not `docs/css/site.css`, `docs/js/manual.js`, or `docs/manual.html`.

**Tests:** No test suite. With `just docs` already running, load `http://localhost:8000/leave-the-body/` and watch one loop return to the dim room and the glow on the floor. Confirm `docs/index.html` links to `leave-the-body/`. Do not start a second server.

Rejected. Do not bring these back:

- Ending on the constellations. The loop returns to the body and the room.
- A river of light, peeling worlds, or an arch. Those pictures are the other parked melts.
- Controls, a manual page, or a package manifest.

## astral-current

Decided. Not built.

`docs/between-veils/` is already on the Melts list. A melt is one looping page at `docs/<name>/index.html`, linked from that section. This item is the melt `astral-current`.

**A point of view carried in a river of light. One fullscreen shader.**

- Meat Bag opens `http://localhost:8000/astral-current/` or points an OBS browser source at that URL. The page loops by itself. No controls.
- Filaments drift past like aurora, sometimes braid into a mandala, then loosen into current again. No tunnel and no destination.
- Reuse `.cursor/rules/melt.mdc`: `docs/astral-current/index.html` and a Melts link in `docs/index.html`. The trap is drawing this as a 3D scene, a tunnel, a CDN script, or a second server. Keep it one fullscreen shader.

**Files:** `docs/astral-current/index.html` (the shader loop). `docs/index.html` (link to `astral-current/`; remove the "No melts yet" paragraph only if it is still the only Melts content). `docs/vendor/<library>/` plus that library's license only if this page needs a graphics library. Not `spec/spec.md`. Not `docs/md/`. Not `docs/css/site.css`, `docs/js/manual.js`, or `docs/manual.html`.

**Tests:** No test suite. With `just docs` already running, load `http://localhost:8000/astral-current/` and confirm a looping fullscreen shader of a light-river that braids into a mandala and loosens again. Confirm `docs/index.html` links to `astral-current/`. Do not start a second server.

Rejected. Do not bring these back:

- A tunnel, a destination, a room, a body, peeling landscapes, or an arch.
- A 3D scene. This melt is one fullscreen shader.
- Controls, a manual page, or a package manifest.

## world-skins

Decided. Not built.

`docs/between-veils/` is already on the Melts list. A melt is one looping page at `docs/<name>/index.html`, linked from that section. This item is the melt `world-skins`.

**Three worlds. Each skin peels off, and the first world is under the last peel.**

- Meat Bag opens `http://localhost:8000/world-skins/` or points an OBS browser source at that URL. The page loops by itself. No controls.
- A simple horizon cracks with light. The surface peels and curls off. Under it is another world with the gravity wrong: shapes float, colors inverted. That skin cracks and peels too. The third peel reveals the first world again. The loop is the peeling.
- Reuse `.cursor/rules/melt.mdc`: `docs/world-skins/index.html` and a Melts link in `docs/index.html`. The trap is a new world on every cycle, so the loop never lands, or a CDN script, or a second server.

**Files:** `docs/world-skins/index.html` (the loop). `docs/index.html` (link to `world-skins/`; remove the "No melts yet" paragraph only if it is still the only Melts content). `docs/vendor/<library>/` plus that library's license only if this page needs a graphics library. Not `spec/spec.md`. Not `docs/md/`. Not `docs/css/site.css`, `docs/js/manual.js`, or `docs/manual.html`.

**Tests:** No test suite. With `just docs` already running, load `http://localhost:8000/world-skins/` and watch three peels return to the first horizon. Confirm `docs/index.html` links to `world-skins/`. Do not start a second server.

Rejected. Do not bring these back:

- A fourth world, or a new world every cycle. Three worlds, then the first again.
- A river of light, a body leaving a room, or an arch.
- Controls, a manual page, or a package manifest.

## the-threshold

Decided. Not built.

`docs/between-veils/` is already on the Melts list. A melt is one looping page at `docs/<name>/index.html`, linked from that section. This item is the melt `the-threshold`.

**One arch of light in fog. The view approaches and never crosses.**

- Meat Bag opens `http://localhost:8000/the-threshold/` or points an OBS browser source at that URL. The page loops by itself. No controls.
- The arch breathes. As the view approaches, the arch recedes. Around it the room melts: the floor becomes sky, and what was falling starts to rise. The view never crosses. The loop is the approach. Almost still.
- Reuse `.cursor/rules/melt.mdc`: `docs/the-threshold/index.html` and a Melts link in `docs/index.html`. The trap is letting the view pass through the arch, or a CDN script, or a second server.

**Files:** `docs/the-threshold/index.html` (the loop). `docs/index.html` (link to `the-threshold/`; remove the "No melts yet" paragraph only if it is still the only Melts content). `docs/vendor/<library>/` plus that library's license only if this page needs a graphics library. Not `spec/spec.md`. Not `docs/md/`. Not `docs/css/site.css`, `docs/js/manual.js`, or `docs/manual.html`.

**Tests:** No test suite. With `just docs` already running, load `http://localhost:8000/the-threshold/` and confirm the arch is still ahead at the end of a loop, with the floor and sky having melted around it. Confirm `docs/index.html` links to `the-threshold/`. Do not start a second server.

Rejected. Do not bring these back:

- Crossing the arch, arriving, or traveling on into another world.
- A river of light, a body leaving a room, or peeling horizons.
- Controls, a manual page, or a package manifest.

## vitruvian-man

Work-in-progress. Off the landing page. Page stays at `vitruvian-man/`.

`docs/vitruvian-man/index.html` is the loop. The landing page does not link to it. A comment in `docs/index.html` notes the work-in-progress page. Three.js r188 is in `docs/vendor/three/`. PixiJS 8.24.0 is in `docs/vendor/pixi/`. Meat Bag is still working on the picture.

**A nude adult male on parchment. Square pose, then circle pose. Vitruvius ratios cycle on the sheet.**

- Meat Bag opens `http://localhost:8000/vitruvian-man/` or points an OBS browser source at that URL. The page loops by itself. No controls. Opaque parchment fill, full frame. Leonardo look: ink figure, circle, square, aged paper.
- One loop is about 16 seconds: hold the square pose (feet together, arms out, height equals arm span), move to the circle pose (legs apart, arms raised, fingers and toes on the circle), hold, move back. The square and its section lines are strong in the square pose. The circle and its section lines are strong in the circle pose. They fade with the pose.
- Three.js draws the body: a nude, anatomically correct adult male, with a face, ink-on-parchment. PixiJS draws the circle, the square, the section lines, and the labels. The camera stays mostly front-on, with a slow small sway so the 3D reads.
- A short set of labels is on screen at once. Over the loop they cycle through the proportions written on Leonardo's Vitruvian Man sheet, his transcription of Vitruvius: 4 fingers = 1 palm, 4 palms = 1 foot, 6 palms = 1 cubit, 4 cubits = height, outspread arms = height, navel at the circle center, hairline to chin 1/10, chin to crown 1/8, chest to crown 1/6, chest to hairline 1/7, nipples to crown 1/4, shoulder width 1/4, elbow to fingertip 1/5, elbow to armpit 1/8, hand 1/10, genitals at mid-height, foot 1/7 as written on that sheet, sole to below knee 1/4, below knee to genitals 1/4, face thirds (chin to nose, hairline to brows, ear).
- Reuse `.cursor/rules/melt.mdc` for the page. Vendor PixiJS and Three.js under `docs/vendor/pixi/` and `docs/vendor/three/` with each license beside the copy. Load them from those paths. The trap is putting it back on the landing list before Meat Bag says it is ready, a CDN script, a heavy scanned mesh that stalls an old PC, a capsule mannequin instead of an anatomical body, a manual page, a package manifest, or a second server.

**Files:** `docs/vitruvian-man/index.html` (the loop). `docs/index.html` (comment only; no Melts link). `docs/vendor/pixi/` and `docs/vendor/three/` plus each license, because this page needs both. `spec/spec.md` and `docs/md/` now allow a work-in-progress melt to stay off the landing list. Not `docs/css/site.css`, `docs/js/manual.js`, or `docs/manual.html`. Not `docs/between-veils/`. Not `docs/vendor/marked/`. Not `leave-the-body`, `astral-current`, `world-skins`, or `the-threshold`.

**Tests:** No test suite. With `just docs` already running, load `http://localhost:8000/` and confirm the Melts list has no `vitruvian-man/` link. Load `http://localhost:8000/vitruvian-man/` and confirm the page still plays. Do not start a second server.

Rejected. Do not bring these back:

- A still drawing, a stick figure, a clothed figure, or a proportion mannequin.
- A full camera orbit, a locked still camera, a transparent OBS overlay, or a dark neon field.
- All canon labels on screen at once, labels with no words, or classical Vitruvius foot 1/6 against the sheet's 1/7.
- Circle and square both fully drawn the whole time, or both staying fixed with no fade.
- Controls, a manual page, a package manifest, or a CDN.
- Building `leave-the-body`, `astral-current`, `world-skins`, or `the-threshold` as part of this item.

## folded-rush

Built. Live-checked.

`docs/folded-rush/index.html` is the loop. The landing page links to `folded-rush/`. Three.js r188 and PixiJS 8.24.0 were already in `docs/vendor/`.

**A dark corridor rush. Five phases. Mechanical morphs. Centered fold in bursts.**

- Meat Bag opens `http://localhost:8000/folded-rush/` or points an OBS browser source at that URL. The page loops by itself. No controls. Opaque dark fill, full frame.
- The camera rushes forward through a corridor of repeating 3D geometry. Slices wrap so the rush never ends. Inner rings, outer rings, hoops, wall pattern, and camera sway run on different clocks.
- Five phases, 12 seconds each, then the first look again: cyan octahedra, amber cubes, green icosahedra, violet tetrahedra, magenta dodecahedra. Each slice has an inner ring of five and an outer ring of seven. Solids share one mesh. After a hold, that mesh rebuilds into the next solid.
- Slices fade as they near the camera and recycle while still in front of it. Nothing sits on the view axis.
- Wall patterns change with the phase: triangles, rings, squares, diamonds, gears. No hex wall, no fog sheets, and no cloth veil.
- Most of each phase is a straight rush. Near the end, a centered mirror fold takes over, then lets go as the next phase arrives. The fold stays locked to the center of the rush, symmetric left/right and top/bottom. Even phases open from the center out. Odd phases close in from the edges.
- Three.js draws the corridor, the solids, and the patterned wall. PixiJS composites that frame and applies the fold bursts.
- Reuse `.cursor/rules/melt.mdc`: `docs/folded-rush/index.html` and a Melts link in `docs/index.html`. Load PixiJS and Three.js from `docs/vendor/`. The trap is a CDN script, a racer-speed tunnel, a fold that sweeps in from the left, a fold on the whole time, a torus morph on a sphere-like mesh, a core on the view axis, slices that pass through the camera, a manual page, a package manifest, or a second server. Time must wrap: a rAF timestamp can sit slightly before `performance.now()`, and a negative time makes the phase index -1.

**Files:** `docs/folded-rush/index.html` (the loop). `docs/index.html` (link to `folded-rush/`). Not `spec/spec.md`. Not `docs/md/`. Not `docs/css/site.css`, `docs/js/manual.js`, or `docs/manual.html`. Not `docs/between-veils/`. Not `docs/vitruvian-man/`. Not `docs/vendor/`. Not `leave-the-body`, `astral-current`, `world-skins`, or `the-threshold`.

**Tests:** No test suite. With `just docs` already running, load `http://localhost:8000/folded-rush/` and watch: a dark corridor rush, octahedra holding, then rebuilding into cubes, a wall pattern change, and a centered fold burst. Confirm one burst opens from the center and the next closes in from the edges. Confirm objects fade before they reach the camera and the center of the view stays open. Confirm the loop returns to the cyan octahedra. Confirm `docs/index.html` links to `folded-rush/`. Confirm PixiJS and Three.js load from `docs/vendor/`, not a CDN. Do not start a second server.

Live check: open `http://localhost:8000/folded-rush/` and watch octahedra rebuild into cubes, one fold burst, and that objects do not flash into the camera.

Rejected. Do not bring these back:

- A drug-related name, a bright full-frame visual, or a racer-speed tunnel.
- A fold that sweeps from the left toward the center, a fold on the whole time, or no fold.
- The between-veils fog, cloth veil, or hex wall.
- A torus morph on the shared sphere-like mesh. That mesh cannot open a hole, so the torus reads as a blob.
- A core on the view axis, or slices that pass through the camera and flash the frame.
- Open space with no corridor, or rings only with no solids.
- Controls, a manual page, a package manifest, or a CDN.
- Building `leave-the-body`, `astral-current`, `world-skins`, or `the-threshold` as part of this item.

## folded-rush-settings

Built. Live-checked.

`docs/folded-rush/` is already on the Melts list and live-checked. This item adds a settings menu and a global speed clock to that melt. Audio sync is out. A browser page cannot hear a playback device, and Meat Bag rejected that path.

**An ink settings panel, an internal clock, and sliders that change the rush.**

- Meat Bag opens `http://localhost:8000/folded-rush/`. The melt still loops by itself. The cog is visible in the corner from the start so it can be clicked. Clicking the cog or double-clicking the background opens the menu. Close with the menu close icon. In an OBS browser source the cog and menu stay hidden.
- The cog sits in the bottom right, about `2.5rem`, blended into the melt with `mix-blend-mode: overlay`.
- The menu is a dark rounded panel with custom sliders. Each control is a label, a slider, the current value, and a reset button. Hovering a label shows what that control does. There is no preview.
- Speed is a bipolar slider centered on 120bpm. Full left is 60bpm. Full right is 210bpm. The slow half moves at 1x. The fast half moves at 1.5x. Speed scales the whole animation clock. A change accumulates time, so the pose does not jump.
- Fold, spin, and sway scale the fold burst, the ring and solid turns, and the camera sway. Defaults keep the original look. Reset puts that one control back to its default. Reset all puts every control back.
- The page does not capture audio, list audio devices, or open a permission prompt.
- Tabler `settings.svg`, `x.svg`, and `restore.svg` stay in `docs/vendor/tabler-icons/`. The trap is a CDN script, chrome left visible on the default OBS URL, audio capture, a menu preview, a speed change that resets the clock, or a second server.

**Files:** `docs/folded-rush/index.html` (menu, speed clock, look sliders). `docs/vendor/tabler-icons/restore.svg`. Not `docs/index.html`. Not `spec/spec.md`. Not `docs/md/`. Not `docs/css/site.css`, `docs/js/manual.js`, or `docs/manual.html`. Not `docs/between-veils/`. Not `docs/vitruvian-man/`. Not `leave-the-body`, `astral-current`, `world-skins`, or `the-threshold`.

**Tests:** No test suite. With `just docs` already running, load `http://localhost:8000/folded-rush/` and confirm the overlay-blended cog is visible in the bottom right. Click it to open the menu. Confirm there is no preview. Move speed to the left, center, and right: the labels read 60, 120, and 210, and the rush slows or speeds without a jump. Move fold to 0, then press its reset: fold returns to 1.00. Confirm Tabler loads from `docs/vendor/`, not a CDN. Do not start a second server.

Live check: open `http://localhost:8000/folded-rush/`, confirm the overlay cog is visible and clickable, open the menu, hover each label, move speed, fold, spin, and sway, then reset each control.

Rejected. Do not bring these back:

- A menu preview of the corridor.
- Audio capture, an output-device picker, a microphone prompt, or a screen-share dialog.
- A microphone-only default, or reading the OBS mixer.
- Chrome visible in an OBS browser source.
- Hiding the cog on the local page.
- A CDN script, a manual page, a package manifest, or a second server.

## folded-rush-groove

Built. Live-checked.

`docs/folded-rush/` already loops. This item adds a 120bpm groove, contrast splashes, haze, and rush streaks. Audio sync stays out.

**The corridor dances on the internal clock, with haze and streaks into the center.**

- Inner rings hit the kick. Outer rings hit the offbeat. The camera sways on the two. Hits are continuous sines.
- Some solids, an accent hoop, and wall bands wear a contrast splash. The frame stays dark.
- Two haze cylinders sit off the view axis. Pixi adds a light radial blur and streaks toward the center.
- Reset all sits under the sliders. The cog is 2.5rem. The menu sits high enough to clear it.
- The trap is a beat that snaps, haze on the view axis, a bright full-frame wash, or a menu that covers the cog.

**Files:** `docs/folded-rush/index.html`. Not `docs/index.html`. Not `spec/spec.md`. Not `docs/md/`. Not `docs/vendor/`.

**Tests:** No test suite. With `just docs` already running, load `http://localhost:8000/folded-rush/` and watch the groove, haze, and streaks. Confirm the center stays open and objects do not flash into the camera. Open the menu, move the sliders, press reset all, and confirm every control returns to default. Confirm the cog is larger than the old 1.5rem icon. Do not start a second server.

Live check: open `http://localhost:8000/folded-rush/`, watch the jiggle, haze, and streaks, open the menu, press reset all, and confirm the 2.5rem cog.

Rejected. Do not bring these back:

- Audio capture or a beat that snaps scale back.
- Between-veils fog sheets, a cloth veil, or a hex wall.
- A core on the view axis, or a racer-speed tunnel.
- A CDN script, a manual page, a package manifest, or a second server.

## Session notes

- 2026-12-31: Meat Bag marked `vitruvian-man` live check passed. Built `folded-rush` after the picture interview. Files: `docs/folded-rush/index.html`, `docs/index.html`. Trap: negative loop time on the first rAF frame.
- 2026-12-31: Meat Bag called `vitruvian-man` weak and asked to hide it. Landing list no longer links to it. Comment in `docs/index.html` notes work-in-progress. Page still at `docs/vitruvian-man/`. Spec and manual now allow a work-in-progress melt off the landing list. Trap: putting the Melts link back before Meat Bag says it is ready.
- 2026-12-31: Meat Bag said the `folded-rush` burst folded from the left toward the center. The fold is now locked to the rush center. Even phases open from the center. Odd phases close in from the edges. File: `docs/folded-rush/index.html`. Trap: folding by angle, which wraps on the left.
- 2026-12-31: Meat Bag marked the first `folded-rush` live check passed, then asked to push it further because it still looked like between veils. The copied fog, veil, and hex are gone. Solids rebuild on one mesh. Rings and wall run on different clocks. Phase 1 is cubes, not tori. File: `docs/folded-rush/index.html`. Trap: morphing that mesh into a torus.
- 2026-12-31: Meat Bag said objects hit the `folded-rush` camera head-on and flashed. Cores on the view axis are gone. Slices fade near the camera and recycle while still in front of it. File: `docs/folded-rush/index.html`. Trap: wrapping a slice after it has already crossed the camera.
- 2026-12-31: Meat Bag marked the `folded-rush` live check passed: octahedra rebuild into cubes, one fold burst, and objects do not flash into the camera.
- 2026-12-31: Meat Bag asked for a `folded-rush` settings menu and music clock. Decided, not built. Files when built: `docs/folded-rush/index.html`, `docs/vendor/tabler-icons/`. Trap: Sesh Helpers glass chrome, OBS mixer capture, or every part hitting the same beat.
- 2026-12-31: Built `folded-rush-music`. Files: `docs/folded-rush/index.html`, `docs/vendor/tabler-icons/` (`settings.svg`, `volume.svg`, `x.svg`, `LICENSE`). Default URL stays clean. Double-click opens the ink menu. Audio prefers a loopback device after permission. Silence keeps the 120bpm ratios. Trap: resetting the wall clock on every onset, which would make the wall hit with every beat. Live check still open: play music through loopback and watch the speaker plus the offset hits.
- 2026-12-31: Meat Bag said `folded-rush` stuttered back and forth and had no settings menu. Live sample: travel stayed forward, wall time reversed on each wall hit, inner scale snapped back after each beat. The wall hit had added a decaying offset to `uTime`. Hits are smaller now, and wall time only moves forward. Double-click still opens the menu. File: `docs/folded-rush/index.html`. Trap: adding a decaying hit onto a clock that should only advance.
- 2026-12-31: Meat Bag said the cog looked like plain white with opacity, and that it must be visible on the local page from the start. The cog now uses `mix-blend-mode: overlay` and stays in the corner unless the page is an OBS browser source (`window.obsstudio`). File: `docs/folded-rush/index.html`. Trap: hiding the cog until a double-click.
- 2026-12-31: Meat Bag said `folded-rush` was still choppy and sent a screenshot of the melt stuck in a 300x150 patch. The canvas now sizes from the window and is forced to fill the frame. Wall and hoop beat hits no longer snap the pattern or the turn. File: `docs/folded-rush/index.html`. Trap: reading `clientWidth` on a canvas that is still the default 300x150, and adding a discrete `wallStep` onto wall time.
- 2026-12-31: Meat Bag said the audio list showed microphones and missed Speakers (4- ESI Audio Device - U22 XT). The picker now lists outputs. Capture uses system audio, or a loopback input when one is chosen. File: `docs/folded-rush/index.html`. Trap: listing `audioinput` devices, which hides the playback device.
- 2026-12-31: Meat Bag rejected the screen-share dialog. Audio opens with getUserMedia and a device list again. File: `docs/folded-rush/index.html`. Trap: getDisplayMedia in an OBS browser source.
- 2026-12-31: Meat Bag said the picture was super zoomed and the browser listed microphones again. A canvas buffer smaller than the window was being stretched. Resize now keeps the buffer matched to the displayed canvas, and Pixi is nudged if it skips that resize. Audio on no longer calls getUserMedia with no device, which opened the microphone picker. The menu lists outputs. File: `docs/folded-rush/index.html`. Trap: a 300x150 buffer stretched to the window, and unlockDevices() calling getUserMedia({audio:true}).
- 2026-12-31: Meat Bag said clicking audio did nothing and the device list never appeared. `fillDevices` hid the list when `enumerateDevices` returned outputs with an empty `deviceId`. The list now always renders. File: `docs/folded-rush/index.html`. Trap: hiding `#devices` when the filtered list is empty.
- 2026-12-31: Meat Bag saw only `output 1` and asked why the page cannot listen to audio-output devices. Edge hides device labels until media permission is granted. The menu now asks for that permission, then lists `audiooutput` names. `getUserMedia` and Web Audio still cannot capture an `audiooutput` device. File: `docs/folded-rush/index.html`. Trap: treating a blank `audiooutput` label as the device name.
- 2026-12-31: Meat Bag dropped audio sync. A page cannot hear Speakers, and the retries wasted the session. `folded-rush-music` is now `folded-rush-settings`. Audio capture, the device list, and the beat hits are gone. The menu draws a Pixi panel and a folded preview of the Three.js corridor. Speed is bipolar around 120bpm: left 60, right 210. Fold, spin, and sway change the rush. File: `docs/folded-rush/index.html`. Trap: resetting animation time when speed changes, and leaving the old audio permission prompt in the menu. Live check still open: move the sliders and watch the rush.
- 2026-12-31: Meat Bag said the settings menu was jacked. The corridor preview left a hole in the panel. The preview is gone. Each control now has a reset button, the same job as the Sesh Helpers restore button. File: `docs/folded-rush/index.html`. Icon: `docs/vendor/tabler-icons/restore.svg`. Trap: leaving the preview margin in the menu after the preview is removed. Live check still open: move the sliders, reset them, and watch the rush.
- 2026-12-31: Meat Bag said the menu looked ugly and the labels did not say what they do. The panel now uses custom sliders, and each label shows a hover explanation. File: `docs/folded-rush/index.html`. Trap: a tooltip that covers the menu header. Live check still open: hover the labels, move the sliders, and reset them.
- 2026-12-31: Meat Bag marked the `folded-rush-settings` live check passed: overlay cog, menu, hover labels, sliders, and resets.
- 2026-12-31: Meat Bag asked `folded-rush` to groove without audio sync. The rush now hits a 120bpm clock: inner on the kick, outer on the offbeat, camera on the two. Contrast splashes sit on some solids, an accent hoop, and wall bands. File: `docs/folded-rush/index.html`. Trap: a discrete beat that snaps scale back, and a decaying hit added onto wall time.
- 2026-12-31: Meat Bag liked the jiggle, asked for reset all, a stronger rush into the center, haze, and streaks, then asked for a 2.5rem cog. Two haze cylinders sit off the view axis. Pixi adds radial blur and streaks. The menu has reset all. The cog is 2.5rem, and the panel sits higher so it clears the cog. File: `docs/folded-rush/index.html`. Trap: haze on the view axis, a bright full-frame wash, and a menu that covers the larger cog. Live check still open: watch the groove, haze, and streaks, open the menu, reset all, and confirm the 2.5rem cog.
- 2026-12-31: Meat Bag marked the `folded-rush-groove` live check passed: the groove, haze, streaks, reset all, and 2.5rem cog look right.
- 2026-12-31: Meat Bag asked `folded-rush` for rarer hits on a music grid, and said a phase should be 8 bars because 8 is double of 4. Each phase is now 16 seconds. Every 4 bars a ripple rolls out from the vanishing point. Every 8 bars a burn and a corridor shock take the frame. The fold waits for the ripple, then takes the last two bars. File: `docs/folded-rush/index.html`. Trap: a 6-bar phase, a ripple that lights the view axis, and a hit that ignores the speed clock. Live check still open: watch an 8-bar phase, the ripple, the burn and shock, and the fold.
- 2026-12-31: Meat Bag said `folded-rush` looked weird and off-center on a phone. The Three.js corridor was already centered. Pixi sized the sprite against the default 300x150 canvas texture, then that texture grew to the window while the old scale stayed. Resize now rebuilds the canvas texture after the buffer matches the window, then sizes the sprite. File: `docs/folded-rush/index.html`. Trap: sizing the sprite before the canvas texture has left 300x150, and `Texture.from(canvas)` handing back the stale cached texture after a later resize. Live check still open: open `folded-rush` on a phone and confirm the corridor stays centered and fills the frame.
- 2026-12-31: Check pass found `folded-rush` resize wrote `lastW`/`lastH` before the texture rebuild finished. A throw after that write made the next frame skip the retry. Those two values now update only after the sprite matches the window. File: `docs/folded-rush/index.html`. Trap: recording the new size before the resize work is done.
- 2026-12-31: Check pass found `folded-rush` destroyed the old canvas texture before `sceneTex` pointed at the new one. A throw in destroy left the frame loop updating a texture the sprite no longer used. Resize now swaps `sceneTex` first, then destroys the previous texture. File: `docs/folded-rush/index.html`. Trap: destroying the old canvas texture while `sceneTex` still names it.
- 2026-12-31: Meat Bag marked the `folded-rush-mobile` live check passed: the corridor stays centered and fills the frame on a phone.
- 2026-12-31: Meat Bag marked the `folded-rush-phrases` live check passed: an 8-bar phase, a 4-bar ripple, an 8-bar burn and shock, and the fold after the ripple.
- 2026-12-31: Meat Bag called `folded-rush` the pattern for future melts. Spec, melt rule, and manual now say a new melt fills a phone window, copies the folded-rush menu, and runs on a 120bpm clock. Existing melts stay as they are. Files: `spec/spec.md`, `.cursor/rules/melt.mdc`, `docs/md/melts.md`, `docs/md/overview.md`, `AGENTS.md`. Trap: retrofitting `between-veils` or `vitruvian-man`, extracting shared menu files, or following a parked melt's old "no controls" line over the spec. Live check still open: read `spec/spec.md` New melts and confirm it matches the ask.

## folded-rush-phrases

Built. Live-checked.

`docs/folded-rush/` already loops on the 120bpm clock. This item puts the rare hits on that same clock, in bars. One bar is 4 beats. At 120bpm a bar is 2 seconds.

**Each phase is 8 bars. A ripple every 4 bars. A burn and a shock every 8 bars.**

- Meat Bag opens `http://localhost:8000/folded-rush/`. The melt still loops by itself. Speed still scales the whole clock, so the bars stay locked to the groove.
- Each phase is 16 seconds, which is 8 bars. Five phases make a 40-bar loop. The morph still holds, then rebuilds. The fold waits until the 4-bar ripple has passed, then takes the last two bars.
- Every 4 bars a ripple leaves the vanishing point and rolls out through the frame. The center stays open.
- Every 8 bars a burn flares the splash color on the walls and hoops, and a corridor shock kicks the solids, hoops, and camera harder than the groove. For a moment that hit owns the frame, then it lets go.
- No new menu slider. The hits ride the existing speed clock.
- The trap is a 6-bar phase, a hit that snaps, a bright core on the view axis, a full-white wash, or a speed change that breaks the bar grid.

**Files:** `docs/folded-rush/index.html`. Not `docs/index.html`. Not `spec/spec.md`. Not `docs/md/`. Not `docs/vendor/`.

**Tests:** No test suite. With `just docs` already running, load `http://localhost:8000/folded-rush/` and watch one 8-bar phase. Confirm a ripple near the middle of the phase, a burn and shock at the start of a phase, and a centered fold in the last two bars. Confirm the speed slider still reads 120 at center and the hits stay on the slowed or sped groove. Do not start a second server.

Live check: open `http://localhost:8000/folded-rush/`, watch an 8-bar phase, a 4-bar ripple, an 8-bar burn and shock, and the fold after the ripple.

Live-checked: Meat Bag confirmed an 8-bar phase, a 4-bar ripple, an 8-bar burn and shock, and the fold after the ripple.

Rejected. Do not bring these back:

- A 6-bar phase, or rare hits that ignore the 120bpm bar clock.
- A full-white flash, or a bright core sitting on the view axis.
- A new menu slider for the hits, unless Meat Bag asks for one.
- Audio capture, a manual page, a package manifest, a CDN, or a second server.

## folded-rush-mobile

Built. Live-checked.

`docs/folded-rush/` already loops. This item keeps that rush centered and full-frame on a phone.

**The Pixi sprite follows the window, including a phone held in portrait.**

- Meat Bag opens `http://localhost:8000/folded-rush/` on a phone, or a phone-sized window. The corridor, rings, and vanishing point sit in the center. The melt fills the frame.
- Resize rebuilds the canvas texture after the drawing buffer matches the window, then sizes the sprite against that texture.
- The trap is sizing the sprite while the texture is still the default 300x150, and reusing a cached canvas texture after the canvas size changes.

**Files:** `docs/folded-rush/index.html`. Not `docs/index.html`. Not `spec/spec.md`. Not `docs/md/`. Not `docs/vendor/`.

**Tests:** No test suite. With `just docs` already running, load `http://localhost:8000/folded-rush/` in a phone-sized portrait window and confirm the corridor is centered and fills the frame. Repeat in landscape. Resize the window and confirm the rush stays centered. Do not start a second server.

Live check: open `http://localhost:8000/folded-rush/` on a phone and confirm the corridor stays centered and fills the frame.

Live-checked: Meat Bag confirmed the corridor stays centered and fills the frame on a phone.

Rejected. Do not bring these back:

- A crop of the corridor, or a sprite scaled against the default 300x150 canvas.
- A wider camera FOV unless Meat Bag asks for one after this framing fix.

## melt-contract

Landed.

`folded-rush` is the pattern for a melt asked for after this unit. Existing melts stay as they are.

**A new melt fills a phone window, copies the folded-rush menu, and runs on a 120bpm clock.**

- Meat Bag asks for a new melt. That page fills the window on a desktop and on a phone, in portrait and in landscape, and stays centered.
- The local page shows the folded-rush cog and menu. Each control has a reset. Reset all is there. Hover shows a label tip. A tap on a phone shows the same tip. An OBS browser source hides the chrome.
- The melt runs on an internal 120bpm clock, counted in beats and bars. Speed scales that clock. The picture chooses how it uses the beat.
- Copy the menu from `docs/folded-rush/index.html` into the new page. Do not extract shared menu files unless asked.
- `between-veils`, `folded-rush`, and `vitruvian-man` keep their current pages unless a later request changes them.
- The four parked melts still say no controls. When Meat Bag asks to build one, the spec contract wins.
- The trap is retrofitting an existing melt, a shared menu extract, or a parked "no controls" line that overrides the spec.

**Files:** `spec/spec.md`. `.cursor/rules/melt.mdc`. `docs/md/melts.md`. `docs/md/overview.md`. `AGENTS.md`. Not `docs/folded-rush/`. Not `docs/between-veils/`. Not `docs/vitruvian-man/`. Not `docs/index.html`. Not `docs/vendor/`.

**Tests:** No test suite. Read `spec/spec.md` New melts, `.cursor/rules/melt.mdc`, and `docs/md/melts.md`. Confirm a new melt must fill a phone window, have the settings menu with resets, and run on a 120bpm clock. Confirm existing melts are left as they are.

Live check: read `spec/spec.md` New melts and confirm it matches the ask: phone framing, settings menu with icons and resets, 120bpm clock, new melts only.

Rejected. Do not bring these back:

- Retrofitting `between-veils` or `vitruvian-man` as part of this unit.
- Shared menu CSS or JS under `docs/css` or `docs/js`.
- A groove that every melt must copy from `folded-rush`. The clock is shared. The picture chooses the hits.
- Audio capture.
