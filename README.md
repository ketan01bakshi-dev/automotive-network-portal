# Automotive Network Portal

Static prototype for comparing and explaining automotive network protocols. The
current app is a client-only HTML portal: `index.html` contains the page markup,
styles, and JavaScript, while `onewire_connection_demo.html` is a standalone
1-Wire wiring demo.

## Quick Start

No package manager, build step, or backend service is required.

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/index.html`.

You can also open `index.html` directly from the filesystem, but serving it over
HTTP more closely matches browser behavior for downloads, clipboard access, and
external image loading.

## Repository Layout

| Path | Purpose |
| --- | --- |
| `index.html` | Main static single-page portal with inline CSS and JavaScript. |
| `onewire_connection_demo.html` | Standalone SVG demo of a 1-Wire bus connection. |
| `docs/ARCHITECTURE.md` | Engineering map for the static SPA and its JavaScript codepaths. |
| `docs/PROTOCOL_CONTENT.md` | How protocol timeline, modal, and comparison table content is organized. |
| `docs/ASSETS.md` | Bundled and remote image dependencies, plus asset maintenance notes. |

## Current Feature Status

| Area | Status | Notes |
| --- | --- | --- |
| Home / protocol library | Implemented | Timeline entries open modal details for 8 protocol families. |
| OSI modal | Implemented | Opens a remote OSI layer image from the Home page. |
| Protocol comparison | Implemented | Table currently includes CAN / CAN FD, LIN, and 1-Wire. |
| Filters | Implemented | Filters by speed, topology, file format, ECU domain, and row text. |
| Export | Implemented | Exports the comparison table as CSV or the full page as HTML. |
| Share view | Partial | Copies a `#compare` URL, but the app does not route from URL hash on load. |
| File Viewer | Placeholder | UI copy references future DBC/LDF/FIBEX/ODX viewer integration. |
| Diagnostics | Placeholder | Reserved for future diagnostics workflows. |
| Simulator | Placeholder | Reserved for future virtual ECU/network simulation UI. |

## Development Notes

- Keep documentation changes focused on verified behavior in source. The hero
  copy mentions future workflows, but the only live interactive sections are the
  Home timeline/modals and Compare table.
- The comparison table and modal encyclopedia are separate content surfaces. Add
  or update both when a protocol should appear consistently across the portal.
- Filter logic depends on fixed table column positions. If table columns move,
  update `filterTable()` and `docs/PROTOCOL_CONTENT.md` together.
- Several images are hotlinked from third-party domains, so offline rendering is
  incomplete even when local assets are present.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Images do not load | Confirm local image files are present and that remote image hosts are reachable. |
| Share link opens Home instead of Compare | The copied URL contains `#compare`, but there is no hash router on page load. Click `Compare` after opening the link. |
| Filters hide unexpected rows | Review the hard-coded column mappings in `filterTable()` before changing table structure or labels. |
| Clipboard copy does not work | Use an HTTP localhost server or copy the URL shown in the browser alert. |
