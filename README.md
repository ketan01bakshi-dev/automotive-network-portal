# Automotive Network Portal

Static prototype for comparing automotive network protocols and explaining
their physical connections, file formats, waveforms, tooling, and ECU domains.

The portal currently runs entirely in the browser from `index.html`. There is
no package manager, build step, backend, or test runner in this repository.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | Main single-page portal with inline CSS, markup, and JavaScript. |
| `onewire_connection_demo.html` | Standalone SVG example for the 1-Wire connection type. |
| `*.png`, `*.jpg` | Local images referenced by protocol modal content in `index.html`. Keep filenames exact, including spaces and case. |
| `Requirements.docx` | Tracked document; not loaded by the browser app. |
| `docs/PORTAL_MAINTENANCE.md` | Developer notes for changing the comparison table, timeline, modals, filters, and exports. |

## Run locally

Open `index.html` directly in a browser:

```text
file:///path/to/automotive-network-portal/index.html
```

For local HTTP testing, serve the repository root with any static file server,
for example:

```bash
python3 -m http.server 8000
```

Then visit:

```text
http://localhost:8000/index.html
```

The app uses only browser-native HTML, CSS, and JavaScript. Network access is
only needed for external fonts and externally hosted images referenced in the
HTML.

## Current user workflows

- **Home / protocol timeline:** protocol timeline icons open the protocol detail
  modal through `openProtocolModal(key)`.
- **OSI reference:** the "OSI layers in automotive networks" button opens a
  separate OSI image modal through `openOsiModal()`.
- **Protocol comparison:** the Compare page shows a table covering CAN/CAN FD,
  LIN, and 1-Wire rows.
- **Filtering:** the Compare page supports speed, topology, file format, ECU
  domain, and free-text row filtering.
- **Global search:** the header search hides comparison table rows that do not
  match the entered text. The JavaScript also contains legacy handling for
  `.protocol-grid .card` elements if that grid is reintroduced.
- **Export:** Compare page buttons export the current document as HTML or the
  comparison table as CSV.
- **Share view:** copies a `#compare` URL to the clipboard when the Clipboard
  API is available.

The File Viewer, Diagnostics, and Simulator pages are visible navigation
targets, but they are placeholders only.

## Common developer tasks

### Add or update protocol content

Most protocol content is duplicated in two places:

1. The Home timeline entry that calls `openProtocolModal('<key>')`.
2. The `PROTOCOL_DETAILS` object that renders modal content for that key.

If the protocol should appear in the Compare page, also update the
`#comparison-table` row. See `docs/PORTAL_MAINTENANCE.md` before changing table
columns because the filter code depends on fixed column positions.

### Add local images

Place the image in the repository root or update the `src` path in
`index.html`. Local image references are relative to the HTML file, so a rename
or case-only change can break images on case-sensitive filesystems.

### Validate changes

Because there is no automated test suite, verify changes manually in a browser:

1. Open the Home page and each changed protocol modal.
2. Open the OSI modal.
3. Navigate to Compare and apply each filter type.
4. Use and clear global search, then reset Compare filters.
5. Export CSV and HTML.
6. Click Share view and confirm the copied URL ends with `#compare`.

## Known constraints

- The app does not route from `location.hash` on page load. A copied `#compare`
  URL is informational until hash routing is implemented.
- Header global search and Compare filters both write `row.style.display`; they
  are not composed into one shared filter state.
- Compare filters assume specific table column indexes.
- The placeholder pages do not load or parse DBC, LDF, FIBEX, ODX, or simulator
  data yet.
