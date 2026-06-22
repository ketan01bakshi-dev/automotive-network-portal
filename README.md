# Automotive Network Portal

Static HTML prototype for comparing automotive network protocols and explaining
protocol wiring, timing, file formats, and tooling constraints.

The current implementation is intentionally simple: `index.html` contains the
styles, markup, content data, and browser JavaScript for the portal. There is no
package manager, build step, backend service, or test runner in this repository.

## Run Locally

Open `index.html` directly in a browser, or serve the directory with any static
file server:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

Serving over HTTP is recommended when checking downloads, clipboard behavior,
or images referenced by relative paths.

## Main Surfaces

- `index.html`: single-page portal with Home, Compare, File Viewer,
  Diagnostics, and Simulator sections.
- `onewire_connection_demo.html`: standalone 1-Wire connection SVG demo.
- Local image assets in the repository root: diagrams used by the Hardwired I/O
  and 1-Wire modal content.
- `Requirements.docx`: tracked source/reference document. It is not read by the
  app at runtime.

## Current Features

- Protocol timeline on the Home page.
- Protocol detail modal driven by the `PROTOCOL_DETAILS` object.
- Comparison table for CAN/CAN FD, LIN, and 1-Wire rows.
- Global table search plus Compare-page filters for speed, topology, file
  format, ECU domain, and row text.
- Browser-only exports for CSV and full-page HTML.
- Share button that copies a `#compare` URL when the Clipboard API is available.

The File Viewer, Diagnostics, and Simulator pages are placeholders only.

## Documentation

- `docs/ARCHITECTURE.md`: structure and JavaScript codepaths in `index.html`.
- `docs/CONTENT_MAINTENANCE.md`: runbook for adding protocols, assets, and
  troubleshooting common static-app issues.
