# Libraries

Graphics libraries are files in the repo, under `docs/vendor/<name>/`, with that library's license beside the copy. Pages load them from there. They do not load them from a CDN.

PixiJS and Three.js are the libraries named for melts. Any other graphics library a melt needs is stored the same way.

Three.js r188 (MIT) lives in `docs/vendor/three/` as `three.module.js` and `three.core.js`, with the license beside them. That copy does not need a credits page.

iro.js 5.5.2 (MPL-2.0) lives in `docs/vendor/iro/` as `iro.min.js`, with `iro.js` and `LICENSE.txt` beside it.

The manual renders markdown with marked 15.0.12 (MIT) from `docs/vendor/marked/`. That copy does not need a credits page.
