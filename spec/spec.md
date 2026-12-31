# Mind Melt

Mind Melt is a catalog of looping animations in the browser. Each animation is a melt.

## Catalog

The landing page (`docs/index.html`) lists catalog melts. Each melt is a subdirectory of `docs/`. The directory name is the melt's name in lowercase, with spaces written as hyphens. That subdirectory's page is `index.html`, plus any files that page needs. The animation loops.

The Melts section on the landing page is a link to each catalog subdirectory. A melt marked work-in-progress stays at its URL and is left off that list until it is ready. Until those subdirectories exist, the section says there are no melts.

## Playback

A melt must stay performant on an old PC. The same page must work as an OBS browser source: a URL that points at the melt's subdirectory.

`just docs` serves the site at http://localhost:8000/. A melt's local URL is `http://localhost:8000/<name>/`.

## New melts

A melt asked for after this contract must fill the window on a desktop and on a phone, in portrait and in landscape, and stay centered.

That melt has a settings menu. The local page shows a cog from the start. Clicking the cog, or double-clicking the picture, opens the menu. An OBS browser source hides the cog and the menu.

The menu has a speed control centered on 120bpm, plus look controls that belong to that melt. Each control has a reset. Reset all puts every control back. Hovering a label on a desktop shows what that control does. Tapping a label on a phone shows the same explanation.

That melt runs on an internal clock at 120bpm. Time is counted in beats and bars. One bar is four beats. Speed scales the whole clock, and a speed change does not jump the pose. The picture chooses how it uses the beat.

`between-veils`, `folded-rush`, and `vitruvian-man` keep their current pages unless a later request changes them. `folded-rush` is the pattern for the menu, the clock, and the phone framing.

## Libraries

PixiJS, Three.js, and any other graphics library a melt uses live in the repo under `docs/vendor/<name>/`, with that library's license file beside the copy. A page loads those files from the repo. It does not load them from a CDN.

MIT, BSD, ISC, and SPL copies do not get a credits page.
