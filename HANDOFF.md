# Handoff

## Goal

Mind Melt is a catalog of looping animations in the browser. The docs landing page lists them. Each melt is a subdirectory with one looping animation. PixiJS, Three.js, and other graphics libraries are vendored in the repo, not loaded from a CDN. Animations must stay performant on an old PC and work as an OBS browser source.

## Current state

Skeleton only. Docs site, manual, spec, and Justfile are in place. No melts yet. PixiJS and Three.js are not in the tree yet. `.cursor/rules/melt.mdc` is the checklist for adding a melt.

## Next

- Add each melt as a subdirectory of `docs/` with a looping `index.html`.
- List every melt on the landing page.
- Vendor PixiJS, Three.js, and any other graphics library under `docs/vendor/` with its license file. Do not load them from a CDN.
- Keep each animation smooth on an old PC and usable as an OBS browser source.
