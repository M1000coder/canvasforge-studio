# CanvasForge Studio — parity and limits

CanvasForge Studio is an original, independent, local-first implementation inspired by a
well-known developer-tool category. It shares no name, branding, assets or code
with any existing product, and it is **not** affiliated with or endorsed by anyone.

A single static HTML file cannot honestly reproduce a hosted platform.
This document states exactly where the line is, so nobody is misled.

| Capability area | Status here |
|---|---|
| Multi-user realtime collaboration, presence cursors | Not included — single-browser only. Share exported JSON/SVG files instead. |
| Cloud storage, version history, team libraries | Not included — data lives in your browser's localStorage; export JSON for backup. |
| Comments | Local notes only; they do not sync or notify anyone. |
| Advanced vector editing (pen paths, boolean ops, auto-layout, prototyping links) | Not included — primitive shapes, transforms and alignment only. |
| Design-system components / variables | Not included. |
| Exports | JSON project, SVG and PNG are real and functional. |

## What is genuinely real

Everything listed under *Features* in the README works offline in your browser:
state is persisted in `localStorage`, JSON import/export round-trips your data,
and the domain interactions (editing, querying, or test execution, depending on
the tool) are actually performed — locally.

## What would require a backend

Multi-user sync, real credentials, server-side enforcement, hosted storage,
cross-device access and anything involving other people's browsers all require
a server you operate. If you need those, treat this project as a free prototype
and learning tool, export your JSON, and graduate to a self-hosted stack you control.

## Data and privacy

- No network calls, no analytics, no accounts.
- Data lives only in your browser's `localStorage` for this file/origin.
- Clearing site data deletes it — export JSON backups for anything important.
- Never enter real passwords or secrets into a local simulator.

## Pro upgrade (this version)

- Shape tools (rectangle, ellipse, text, line, star, frame) with drag-to-move, **corner-handle resize**, rotation, opacity and arrow-key nudging
- **Multi-page documents**: add / duplicate / rename / delete pages, present mode with keyboard navigation, HTML presentation export
- **Components**: save any shape as a reusable component and insert instances
- **Multi-select** (Shift-click layers) with distribute, auto-stack (auto-layout), grouping (dragging one member moves the group), lock and hide layers (hidden layers are excluded from exports)
- Palette extraction from your design + **design-token export** (CSS variables / JSON) and copy-SVG / copy-CSS
- **WCAG contrast audit** for every text layer against the canvas background
- Named **version history** (save / restore / delete, capped at 20) on top of 60-step undo/redo
- Snap-to-8px grid, alignment, zoom, templates, local comments, layer search/filter
- Real exports: JSON project, SVG vector, PNG 1600×1120, HTML presentation, design tokens
- Hardened import (2 MB cap, schema validation, prototype-pollution stripping), CSP meta, ARIA labels, responsive + reduced-motion

These additions are genuinely functional locally; they do not change the hosted-platform limits in the table above.

## Engine room upgrade (v3)

- **Pen tool**: click points on the canvas → real vector `path` shape (movable, resizable, exported in SVG/PNG/JSON). Straight segments only — no Bézier handles yet.
- **Image placement**: uploads are downscaled to ≤900px and stored as data URLs in the project (≤1.4 MB each); quota failures warn instead of breaking the editor.
- **Style engine**: stroke colour/width, corner radius, two-stop gradients, shadows, font size, text alignment with automatic word wrapping, flip horizontal/vertical, copy/paste (Ctrl+C/V), select-all multi-select (Ctrl+A).
- **Prototype mode**: link any shape to a page; in Prototype mode linked shapes are clickable and navigate between pages.
- **Exports**: PNG at 1×/2×/3×, whole-page HTML/CSS, copy-CSS for the selected shape.
- Fixes: 1280px and 390px layouts no longer overflow; JSON export syncs the current page before writing; undo/redo refresh the page bar.