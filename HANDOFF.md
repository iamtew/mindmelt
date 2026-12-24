# Handoff

## Goal

Mind Melt is a catalog of looping animations in the browser. The docs landing page lists them. Each melt is a subdirectory with one looping animation. PixiJS, Three.js, and other graphics libraries are vendored in the repo, not loaded from a CDN. Animations must stay performant on an old PC and work as an OBS browser source.

## Current state

Docs site, manual, spec, and Justfile are in place. Melts: `docs/between-veils/` (WebGL1 shader, no library) and `docs/image-spinner/` (Three.js r188, silhouette extrusion of a PNG, default `smiley.png`, hideable settings, iro.js color pickers). Landing page links to both. Three.js r188 is vendored in `docs/vendor/three/` (`three.module.js`, `three.core.js`, LICENSE). iro.js 5.5.2 is vendored in `docs/vendor/iro/` (`iro.min.js`, `iro.js`, LICENSE.txt). PixiJS is not in the tree yet. `.cursor/rules/melt.mdc` is the checklist for adding a melt.

## Next

- Add each melt as a subdirectory of `docs/` with a looping `index.html`.
- List every melt on the landing page.
- Vendor PixiJS, Three.js, and any other graphics library under `docs/vendor/` with its license file. Do not load them from a CDN.
- Keep each animation smooth on an old PC and usable as an OBS browser source.

`just docs` in `Justfile` already serves http://localhost:8000. Do not start a second server. No package manifest, no build step, and no per-melt page under `docs/md/`. There is no test suite. A graphics library goes in `docs/vendor/<library>/` with its license beside the copy, and only when that page needs it. Never a CDN. Three.js r188 is in `docs/vendor/three/`. iro.js 5.5.2 is in `docs/vendor/iro/`. PixiJS is not in the tree yet. Checklist: `.cursor/rules/melt.mdc`. Contract: `spec/spec.md`. `image-spinner` hides its panel with the Hide button, the H key, or `?ui=0`. Axis speeds are bipolar sliders; rotation presets set those sliders and restore origin orientation. Color chips unfold the iro.js pickers; each picker also has a hex field.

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
