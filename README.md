# Automotive Network Portal

Static browser prototype for comparing automotive network protocols and
explaining their physical connections, formats, waveforms, tooling, and ECU
domains.

The portal has no package manager, build step, backend, or automated test
runner. The main application is inline HTML, CSS, and JavaScript in
`index.html`.

## Run locally

For the most representative behavior, serve the repository root over HTTP:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/index.html>. Opening `index.html` directly also
works, but clipboard access used by **Share view** may be unavailable on a
`file://` URL.

Network access is required for Google Fonts and externally hosted protocol
images. Local images continue to work offline.

## Feature status

| Area | Status | Current behavior |
| --- | --- | --- |
| Home protocol timeline | Implemented | Eight timeline icons open protocol detail modals. |
| OSI reference | Implemented | Opens an externally hosted OSI diagram in a modal. |
| Protocol comparison | Implemented | Compares CAN/CAN FD, LIN, and 1-Wire in a 24-column table. |
| Search and filters | Implemented with constraints | Header search is live; Compare filters run after **Apply filters**. |
| CSV and HTML export | Implemented | Downloads the comparison table as CSV or the entire current document as HTML. |
| Share view | Partial | Copies a URL ending in `#compare`, but page load does not restore that view. |
| File Viewer | Placeholder | Does not load or parse DBC, LDF, FIBEX, or ODX files. |
| Diagnostics | Placeholder | No diagnostics workflow is implemented. |
| Simulator | Placeholder | No virtual ECU or network simulation is implemented. |

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | Single-page portal, including styles, page markup, protocol content, and application logic. |
| `onewire_connection_demo.html` | Standalone inline-SVG 1-Wire wiring example; it is not linked from the portal. |
| `*.png`, `*.jpg` | Protocol images. Relative paths are case-sensitive on Linux and several filenames contain spaces. |
| `Requirements.docx` | Tracked source document; it is not loaded by the browser application. |
| `docs/PORTAL_MAINTENANCE.md` | Architecture, content workflows, implementation constraints, and verification checklist. |

`generated-image.png` is also tracked but is not referenced by either HTML
page.

## Common development workflows

### Change protocol content

Protocol information can appear in three independent locations:

1. Timeline markup under the Home page.
2. The `PROTOCOL_DETAILS` object used by the modal.
3. A row in `#comparison-table`, when the protocol is compared.

Keep the applicable locations in sync. Before adding or reordering table
columns, read the [maintenance guide](docs/PORTAL_MAINTENANCE.md), because four
filters depend on fixed cell indexes.

### Validate a change

There is no automated test suite. At minimum:

1. Open every changed protocol modal and the OSI modal.
2. Navigate through all five page tabs.
3. Apply and reset each Compare filter, then use and clear header search.
4. Download both exports.
5. Confirm **Share view** produces a URL ending in `#compare`.

## Troubleshooting

| Symptom | Cause or action |
| --- | --- |
| A shared URL opens Home | Hash routing is not implemented; select **Compare** manually. |
| A filter changed after table columns moved | Update the fixed indexes in `filterTable()` with the table schema. |
| A speed row appears in two buckets | Speed matching uses overlapping text checks, not numeric ranges. |
| Changing a filter select does nothing | Select filters require the **Apply filters** button. |
| Search and filters produce unexpected visibility | Both independently set each row's `style.display`; the last action wins. |
| A new timeline icon does not open a modal | Its key must exactly match a key in `PROTOCOL_DETAILS`; missing keys fail silently. |
| A local image works on one OS but not Linux | Match the filename's exact case and spaces. |
| Remote images or fonts are missing | Check network access and the third-party image URL. |
| Clipboard copy fails | Serve from `localhost` or HTTPS; otherwise use the URL shown by the fallback alert. |
| The 1-Wire wiring demo is not in navigation | Open `/onewire_connection_demo.html` directly. |
