# AGENTS.md

Read `HANDOFF.md` when Meat Bag asks to work on a todo, a handoff item, an item from that file, the open list, or the next item, and when a skill that uses that file is running. A general prompt leaves `HANDOFF.md` unread. Close each unit in that file: off **Open** when that list exists, top index matches when that file has an index, **Landed**, and a live-check line when the item named one. Mark **Live-checked** only after Meat Bag says the check passed. When Meat Bag asks for the open list, and again before the next item, pause on any unconfirmed live check. Rule: [`.cursor/rules/handoff.mdc`](.cursor/rules/handoff.mdc).

## Source of truth

`spec/` is the source of truth. Do not invent features that are not in the spec.

Human manual: `docs/md/`. Landing: `docs/index.html`.

License: SPL-1.0.

## Readers

Meat Bags and Clankers both read and change this repo. Write so either can maintain it without the session that created it.

Use this language's ordinary layout, the one its own tooling creates. Do not invent another structure.

Names, files, and comments should be clear without a chat transcript.

No package manifest and no build step. The site is static files under `docs/`. Each melt is a subdirectory of `docs/` with its own `index.html`. Shared files stay in `docs/css`, `docs/js`, and `docs/vendor`. Graphics libraries are vendored files in `docs/vendor/`. Melt subdirectories of `docs/` are part of this site.

## Melt

A melt is one looping animation in this catalog. To add one, create `docs/<name>/index.html`, link it from the landing page, and load graphics libraries from `docs/vendor/`. A new melt also fills a phone window, copies the `folded-rush` settings menu into its page, and runs on a 120bpm clock. Existing melts stay as they are unless asked. The checklist is `.cursor/rules/melt.mdc`. The contract is `spec/spec.md`.

## Constraints

Animations must stay performant on an old PC and work as an OBS browser source. A new melt must also look right on a phone. PixiJS, Three.js, and any other graphics library are vendored under `docs/vendor/`. Pages must not load them from a CDN.
