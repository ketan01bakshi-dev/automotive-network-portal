# Automotive Network Portal

Static browser prototype for comparing automotive network protocols and
explaining physical connections, formats, waveforms, tooling, and ECU domains.

There is no package manager, build step, backend, or automated test runner. The
main application is inline HTML, CSS, and JavaScript in `index.html`.

## Run locally

Serve the repository root over HTTP for the most representative behavior:

```bash
python3 -m http.server 8000
```

Open <http://localhost:8000/index.html>. Opening `index.html` as a `file://`
URL also works, but clipboard access used by **Share view** may be blocked.

Network access is required for Google Fonts and remote protocol images. Local
images continue to work offline.

## Feature status

| Area | Status | Current behavior |
| --- | --- | --- |
| Home protocol timeline | Implemented | Eight timeline icons open protocol detail modals. |
| OSI reference | Implemented | Opens an externally hosted OSI diagram in a modal. |
| Protocol comparison | Implemented | Compares CAN/CAN FD, LIN, and 1-Wire across 24 columns. |
| Search and filters | Implemented with constraints | Header search is live; Compare filters apply only after **Apply filters**. |
| CSV and HTML export | Implemented | Downloads the comparison table as CSV or the full document as HTML. |
| Share view | Partial | Copies a URL ending in `#compare`; page load does not restore that view. |
| File Viewer | Placeholder | Does not load or parse DBC, LDF, FIBEX, or ODX files. |
| Diagnostics | Placeholder | No diagnostics workflow is implemented. |
| Simulator | Placeholder | No virtual ECU or network simulation is implemented. |

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | Single-page portal: styles, markup, protocol content, and application logic. |
| `onewire_connection_demo.html` | Standalone inline-SVG 1-Wire wiring demo; not linked from the portal. |
| `*.png`, `*.jpg` | Protocol images. Paths are case-sensitive on Linux; several filenames contain spaces. |
| `Requirements.docx` | Product backlog notes. Not loaded by the browser application. |
| `docs/PORTAL_MAINTENANCE.md` | Architecture, content workflows, filter constraints, and verification. |
| `docs/PRODUCT_BACKLOG.md` | Tracked requirements extracted from `Requirements.docx`, mapped to current coverage. |

`generated-image.png` is tracked but is not referenced by either HTML page.

## Common development workflows

### Change protocol content

Protocol information can appear in three independent places:

1. Timeline markup on the Home page.
2. The `PROTOCOL_DETAILS` object used by the modal.
3. A row in `#comparison-table`, when the protocol is compared.

Keep the applicable locations in sync. Before adding or reordering Compare
table columns, read the [maintenance guide](docs/PORTAL_MAINTENANCE.md)—four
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
| A filter broke after columns moved | Update the fixed indexes in `filterTable()` to match the table schema. |
| Topology **Bus** also shows 1-Wire | Substring match: 1-Wire topology text is `Single-wire bus`. |
| A speed row appears in two buckets | Speed matching uses overlapping text checks, not exclusive numeric ranges. |
| Changing a filter select does nothing | Selects require the **Apply filters** button. |
| Search and filters fight each other | Both write `row.style.display`; the last action wins. |
| A new timeline icon does nothing | Its key must exactly match a key in `PROTOCOL_DETAILS`; missing keys fail silently. |
| A local image works on one OS but not Linux | Match the filename's exact case and spaces. |
| Remote images or fonts are missing | Check network access and third-party image hosts. |
| Clipboard copy fails | Serve from `localhost` or HTTPS; otherwise use the fallback alert URL. |
| The 1-Wire wiring demo is missing from nav | Open `/onewire_connection_demo.html` directly. |
