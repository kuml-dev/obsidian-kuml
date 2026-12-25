# Changelog

All releases of the kUML Diagrams plugin for Obsidian. Tags carry no `v` prefix.
The entries up to 0.6.0 were reconstructed on 2026-12-25 from the Git tags and
commit messages; dates are the commit dates of the tagged commits.

## Unreleased

- README corrected: install path, server port, DSL example, list of supported
  notations, minimum kUML versions.
- Manifest description names all notations.
- esbuild updated to 0.28.2 (GHSA-67mh-4wv8-2f99), OSV audit script added
  (`npm run audit:osv`).
- Pinned GitHub Actions moved to their Node.js 24 runtime versions.

## 0.6.0 — 2026-07-28

- New setting "Show kUML watermark".
- Zoom view: sizing and legibility fixed for large diagrams; the Fit button
  now computes a real contain-fit scale, and the legibility floor that kept
  Fit from fitting was removed.

## 0.5.0 — 2026-07-17

- Zoom view gains a toolbar with zoom, pan and download.

## 0.4.0 — 2026-07-05

- Click a diagram to open it in a zoom view (lightbox).
- Server mode renders with the `kuml` theme instead of `plain`.

## 0.3.0 — 2026-06-28

- New `kuml-animated` code fence: SMIL-animated diagrams inline in Obsidian
  (CLI mode, desktop only).

## 0.2.6 — 2026-06-14

- CLI backend fixed on Electron (Node modules are loaded lazily at run time).

## 0.2.5 — 2026-06-12

- Plugin name dropped from the settings heading; `loadData()` result narrowed.

## 0.2.4 — 2026-06-12

- Findings of the Obsidian source-code review addressed.

## 0.2.3 — 2026-06-12

- SVG is inserted through `DOMParser` instead of `innerHTML`.

## 0.2.2 — 2026-06-12

- Canonical Apache-2.0 `LICENSE` text; release assets get build provenance
  attestations.

## 0.2.1 — 2026-06-12

- Plugin id changed from `obsidian-kuml` to `kuml` (ids must not start with
  `obsidian-`). No code changes.

## 0.2.0 — 2026-06-12

- Syntax highlighting for the kUML DSL in Source Mode and Live Preview.
- README, licence and release workflow prepared for the community plugin
  directory.
- Loading indicator while a diagram renders.

## 0.1.0 — 2026-06-11 (untagged)

- First version: `kuml` code blocks render as inline SVG, through a running
  `kuml serve` instance or the local `kuml` CLI; Auto mode tries the server
  first.
