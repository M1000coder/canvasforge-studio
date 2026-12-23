# CanvasForge Studio

![CanvasForge Studio hero](assets/hero.png)

**Design anything, locally — pages, components, tokens and contrast audits in one free file.**

Free forever (MIT) · No account · No build step · No tracking · Your data stays in your browser.

![CanvasForge Studio logo](assets/logo.png)

## Quick start

1. Download or clone this repository.
2. Open `index.html` in any modern browser — double-clicking the file is enough.
3. Start working; everything is saved automatically to `localStorage`.
4. Use **Export JSON** for backups or to move a project to another machine, and **Import** to load it back.

Optional local server (nicer URLs, same app):

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Features

- Shape tools (rectangle, ellipse, text, line, star, frame) with drag-to-move, **corner-handle resize**, rotation, opacity and arrow-key nudging
- **Multi-page documents**: add / duplicate / rename / delete pages, present mode with keyboard navigation, HTML presentation export
- **Components**: save any shape as a reusable component and insert instances
- **Multi-select** (Shift-click layers) with distribute, auto-stack (auto-layout), grouping (dragging one member moves the group), lock and hide layers (hidden layers are excluded from exports)
- Palette extraction from your design + **design-token export** (CSS variables / JSON) and copy-SVG / copy-CSS
- **WCAG contrast audit** for every text layer against the canvas background
- Named **version history** (save / restore / delete, capped at 20) on top of 60-step undo/redo
- Snap-to-8px grid, alignment, zoom-to-fit, templates, local comments, layer search/filter
- **Engine room**: pen-path tool, image placement (downscaled, stored locally), stroke/radius/gradient/shadow/font-size/text-align styling, flip, copy/paste, clickable **prototype links** between pages, PNG 1×/2×/3×, page HTML/CSS export, autosave size indicator with quota warning
- Real exports: JSON project, SVG vector, PNG 1600×1120, HTML presentation, design tokens
- Hardened import (2 MB cap, schema validation, prototype-pollution stripping), CSP meta, ARIA labels, responsive + reduced-motion

## Keyboard shortcuts

`Ctrl/⌘ S` export JSON · `Ctrl/⌘ P` present · `Ctrl/⌘ Z` undo · `Ctrl/⌘ D` duplicate · `Del` delete · arrows nudge (Shift = 10px) · `/` search · `R/C/T` add shape · Shift-click layers = multi-select

## Architecture

One self-contained `index.html`: inline CSS + vanilla JS, an SVG stage re-rendered from a single `state` object, `localStorage` persistence (`canvasforge.v1`). Pages, components and versions live inside the same JSON project, so exports stay portable and diff-friendly. No dependencies, no network calls, no tracking.

```
.
├── index.html                  # the entire application (HTML + CSS + JS)
├── assets/hero.png             # original hero artwork (1600×900)
├── assets/logo.png             # original logo (512×512)
├── assets/logo.svg             # original vector logo
├── assets/social-preview.png   # social preview (1280×640)
├── docs/PARITY_AND_LIMITS.md   # honest capability comparison
├── tests/test.mjs              # Node test suite (no dependencies)
├── LICENSE                     # MIT
└── README.md
```

All artwork in `assets/` is original and generated for this project; it does not copy any existing product's branding.

## Security & privacy

- No network calls, no analytics, no accounts, no tracking.
- Data lives only in your browser's `localStorage` for this file/origin — clearing site data deletes it, so export JSON backups for anything important.
- Imports are size-capped and schema-validated; prototype-pollution keys are stripped.
- A Content-Security-Policy meta restricts the page to itself; user text is HTML-escaped before rendering.
- Never enter real passwords or secrets into a local simulator.

## Honest limits (parity)

This is an original, independent implementation of a well-known tool *category*.
It deliberately does **not** copy any existing product's name, branding, assets or code,
and it does not claim feature parity with hosted/commercial platforms.
The full comparison lives in [docs/PARITY_AND_LIMITS.md](docs/PARITY_AND_LIMITS.md). Summary:

| Capability area | Status here |
|---|---|
| Multi-user realtime collaboration, presence cursors | Not included — single-browser only. Share exported JSON/SVG/HTML files instead. |
| Cloud storage, team libraries | Not included — localStorage + JSON export/import + local version snapshots. |
| Comments | Local notes only; they do not sync or notify anyone. |
| Pen paths, boolean ops, prototyping links | Pen paths (click-to-place points) and clickable prototype page links are real; boolean ops and Bézier handles are not included. |
| Design-system variables | Partially real: palette extraction and token export (CSS/JSON); no live variable binding across shapes. |
| Exports | JSON, SVG, PNG (1×/2×/3×), HTML presentation, page HTML/CSS and tokens are real and functional. |

Where this tool goes further than a plain clone: it is free, offline, account-free,
single-file, and adds the Pro tools listed above (audits, exports, safety rules)
that hosted tools often gate behind plans or servers — within the honest limits stated.

## Testing

```bash
node tests/test.mjs
```

The suite checks file integrity, image assets and dimensions, self-containment
(no external scripts/styles), persistence, import/export, the Pro feature surface,
accessibility hooks, and scans for secrets/personal data. No dependencies.

## Roadmap

- Bézier handles on pen paths
- Boolean shape operations
- Live variable binding for tokens
- Import SVG files as editable shapes
- Optional self-hosted sync adapter (bring your own server)

## Contributing

Issues and pull requests are welcome. Keep the core promise: one file, free,
offline, no tracking, honest limits. New features should ship with a test in
`tests/test.mjs` and a parity note if they change what the tool claims.

## License

MIT — free to use, copy, modify and distribute. See [LICENSE](LICENSE).

## Engine room upgrade (v3)

Verified in a real headless browser (desktop 1280px + mobile 390px, console
clean, no horizontal overflow): pen paths, gradient styling, copy/paste,
prototype navigation and CSS/PNG downloads all execute locally. Fixes in this
pass: desktop/mobile layout overflow, clipped CTA/headline text, text wrapping
with font size + alignment, and JSON export now syncs the current page first.

Honest limits stay: single-browser only, no realtime collaboration, no boolean
operations, images live in `localStorage` (watch the size indicator; export
JSON for backups).