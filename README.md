# Automotive Network Portal

Static HTML prototype for comparing automotive network protocols and showing
protocol-specific reference material.

## Repository contents

- `index.html` - main single-page portal with inline CSS and JavaScript.
- `onewire_connection_demo.html` - standalone 1-Wire connection SVG demo.
- `*.png` / `*.jpg` assets - image artifacts; selected files are referenced
  directly by `index.html` and must keep their exact filenames.
- `Requirements.docx` - requirements artifact kept in the repo; the running app
  does not parse it.
- `docs/PORTAL_MAINTENANCE.md` - maintenance notes for changing portal content
  safely.

## Run locally

There is no package manager, build step, backend, or test runner. Serve the
workspace as static files so browser security behavior is close to a hosted
environment:

```sh
python3 -m http.server 8000
```

Then open:

- Main portal: `http://localhost:8000/index.html`
- 1-Wire demo: `http://localhost:8000/onewire_connection_demo.html`

Opening `index.html` directly from the filesystem also works for most UI
checks, but serving it over HTTP is better when validating downloads, copied
links, and image loading.

## Main portal behavior

`index.html` is a single-file app:

- Top navigation and hero buttons call `showPage(pageId)` to toggle `.page`
  sections for Home, Compare, File Viewer, Diagnostics, and Simulator.
- The Home page shows a protocol timeline. Timeline icons call
  `openProtocolModal(key)`, which renders HTML from the `PROTOCOL_DETAILS`
  object.
- The Compare page contains the protocol comparison table, filter controls,
  CSV/HTML export buttons, and a share button.
- File Viewer, Diagnostics, and Simulator are placeholders in the current
  prototype.

## Developer notes

- Local image filenames are referenced exactly from `index.html`; keep assets at
  the repository root unless the `src` paths are updated. Filenames containing
  spaces and mixed case are case-sensitive on Linux.
- Some images and the Inter font are loaded from external URLs, so a fully
  representative visual check requires network access.
- `shareView()` copies a `#compare` URL, but the app does not currently route
  from `location.hash` on page load.
- The comparison filters depend on fixed table column positions. See
  `docs/PORTAL_MAINTENANCE.md` before reordering columns or adding filterable
  fields.
