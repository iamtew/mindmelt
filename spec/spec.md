# Mind Melt

Mind Melt is a catalog of looping animations in the browser. Each animation is a melt.

## Catalog

The landing page (`docs/index.html`) lists catalog melts. Each melt is a subdirectory of `docs/`. The directory name is the melt's name in lowercase, with spaces written as hyphens. That subdirectory's page is `index.html`, plus any files that page needs. The animation loops.

The Melts section on the landing page is a link to each catalog subdirectory. A melt marked work-in-progress stays at its URL and is left off that list until it is ready. Until those subdirectories exist, the section says there are no melts.

## Playback

A melt must stay performant on an old PC. The same page must work as an OBS browser source: a URL that points at the melt's subdirectory.

`just docs` serves the site at http://localhost:8000/. A melt's local URL is `http://localhost:8000/<name>/`.

## Libraries

PixiJS, Three.js, and any other graphics library a melt uses live in the repo under `docs/vendor/<name>/`, with that library's license file beside the copy. A page loads those files from the repo. It does not load them from a CDN.

MIT, BSD, ISC, and SPL copies do not get a credits page.
