# TODO: Missing lesson page for the spec-clarity-analyzer MicroSim

**Repository:** automating-instructional-design
**Date:** 2026-12-01
**Status:** Pre-existing content gap, unrelated to the Zensical migration — left unfixed, not fabricated.

## What's broken

`mkdocs.yml` nav lists:

```
- Spec Clarity Analyzer: sims/spec-clarity-analyzer/index.md
```

and `docs/sims/index.md` links to `./spec-clarity-analyzer/index.md`, but
`docs/sims/spec-clarity-analyzer/` has no `index.md` — only the MicroSim
implementation itself (`main.html`, `spec-clarity-analyzer.js`,
`spec-clarity-analyzer.png`). The lesson page that is supposed to describe
the sim and embed the iframe was never written.

**Confirmed:** both `mkdocs build --strict` and `zensical build` report this
as a dead link / "page does not exist" (nav entry and the `sims/index.md`
cross-reference both point at a file that isn't there). This predates the
Zensical migration — it would have been just as broken under the old
`mkdocs gh-deploy` flow, just never surfaced because nothing ran in strict
mode.

## What still works

The MicroSim itself is real and functional (`main.html` loads the p5.js/JS
sketch). Only the lesson page wrapping it (title, description, embedded
iframe, references) is missing.

## How to fix

Write `docs/sims/spec-clarity-analyzer/index.md` following the same
structure as any sibling sim's `index.md` (e.g.
`docs/sims/spec-quality-checklist/index.md`): frontmatter (`title`,
`description`, `image: sims/spec-clarity-analyzer/spec-clarity-analyzer.png`,
`social: {cards: false}`), an `<iframe src="main.html" ...>` embed, and a
short description of what the tool does. This needs real authored content
(what the Spec Clarity Analyzer actually evaluates and how to use it), which
is why it was not fabricated here — left as a flagged gap instead.

Re-run `mkdocs build --strict` and `zensical build -s` after adding the page
to confirm both the nav reference and the `sims/index.md` link resolve
cleanly.
