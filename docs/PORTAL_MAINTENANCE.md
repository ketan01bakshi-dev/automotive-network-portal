# Portal maintenance guide

This guide documents the implementation constraints in `index.html` and the
standalone `onewire_connection_demo.html` example. It is intended for developers
adding protocol content or wiring new workflows into the static prototype.

## Architecture snapshot

`index.html` is a single-file browser app:

- Inline CSS in `<style>` defines layout, table styling, timeline styling, and
  modal styling.
- HTML sections with `.page` form the Home, Compare, File Viewer, Diagnostics,
  and Simulator views.
- Inline JavaScript at the end of the file controls page switching, filtering,
  exports, share links, and modal rendering.

There is no client-side router. Navigation calls `showPage(pageId)`, which:

1. Removes `.active` from every `.page`.
2. Adds `.active` to the requested page element.
3. Updates the active navigation pill by looking up the page in this map:

```js
const map = {
  home: 'nav-home',
  compare: 'nav-compare',
  viewer: 'nav-viewer',
  diagnostics: 'nav-diagnostics',
  simulator: 'nav-simulator'
};
```

When adding a page, add the section markup, navigation link, and map entry
together.

## Home protocol timeline

The Home page protocol timeline is rendered as static HTML. Each protocol icon
calls `openProtocolModal('<key>')`, where `<key>` must exist in
`PROTOCOL_DETAILS`.

Current modal keys:

- `hardwired`
- `onewire`
- `can`
- `lin`
- `flexray`
- `eth`
- `most`
- `sent`

To add a protocol tile:

1. Add a `.timeline-event` in the timeline markup.
2. Choose a short icon label that fits in `.timeline-icon`.
3. Add a matching `PROTOCOL_DETAILS.<key>` entry with `title` and `html`.
4. Open the Home page in a browser and click the new timeline icon.

The modal injects `info.html` into `#protocol-modal-content` with
`innerHTML`. Keep content trusted and repository-controlled; do not pass user
input into protocol detail HTML.

## Compare table and filters

The Compare page table is static markup under `#comparison-table`.
`exportCSV()` reads this table directly, so CSV output changes whenever table
headers or cells change.

`filterTable()` uses fixed column positions from each row:

| Filter | Column header | Cell index used |
| --- | --- | --- |
| File format | `File format` | `cells[9]` |
| Bandwidth / speed | `Bandwidth` | `cells[11]` |
| Topology | `Topology` | `cells[12]` |
| ECU domain | `ECU domain` | `cells[19]` |

If you add, remove, or reorder table columns before any of these fields, update
the indexes in `filterTable()` in the same change.

### Speed filter behavior

The speed filter is text-based:

- `Low (<100kbps)` matches rows whose bandwidth text includes `kbps`.
- `Medium (100kbps-1Mbps)` matches rows whose bandwidth text includes `kbps`
  or `1 mbps`.
- `High (1Mbps+)` matches rows whose bandwidth text includes `mbps`.

This means wording in the `Bandwidth` column affects filter results. When adding
rows, include clear `kbps` or `Mbps` text if the row should match a speed
bucket.

### Global search interaction

`globalSearch(query)` and `filterTable()` both set `row.style.display`.
Whichever function runs last controls row visibility. If the product needs
combined search-and-filter behavior, consolidate them into one shared filtering
function instead of layering more direct style writes.

## Exports and share links

- `exportCSV()` serializes every `th` and `td` in `#comparison-table` and
  downloads `protocol_comparison.csv`.
- `exportHTML()` downloads the current `document.documentElement.outerHTML` as
  `protocol_comparison.html`.
- `shareView()` copies the current URL without any existing hash plus
  `#compare`.

`shareView()` does not navigate or restore the Compare page on load. Implement a
`location.hash` check during startup before treating `#compare` URLs as deep
links.

## Image assets

Local assets referenced by `index.html` include:

- `1-Test-Arduino_SMALL.jpg`
- `hardwired_io_block_clean.png`
- `Hardwired IO.png`
- `1 wire OSI.png`
- `1 Wire Data Transfer.png`
- `1 Wire VMM.png`

These paths are case-sensitive on Linux and include spaces in several names.
When renaming or moving assets, update every `src` reference in `index.html` and
recheck the modal that uses the asset.

Some images are loaded from external URLs. If the portal must work offline,
replace those references with checked-in assets and update the corresponding
`src` attributes.

## Placeholder pages

The following pages currently contain placeholder copy only:

- File Viewer
- Diagnostics
- Simulator

Do not document them as functional workflows until they have code that loads
files, runs diagnostics, or simulates networks. When these pages become real
features, add runbook details for accepted inputs, browser APIs, error states,
and expected outputs.

## 1-Wire standalone demo

`onewire_connection_demo.html` is a separate static page with an inline SVG
diagram showing:

- One shared DQ data line.
- A master MCU/bridge.
- A pull-up resistor to VCC.
- Three example slave devices.
- A shared-ground note.

It is not currently linked from `index.html`. If it becomes part of the portal,
add a link or embed point and document how users reach it.

## Manual verification checklist

Run these checks after documentation or content changes:

1. Open `index.html` from the filesystem or a static HTTP server.
2. Visit Home, Compare, File Viewer, Diagnostics, and Simulator through the nav.
3. Click each protocol timeline icon and close the modal.
4. Open and close the OSI modal.
5. Apply each Compare filter independently.
6. Use text filtering with a known row value such as `CAN`, `LDF`, or `Sensors`.
7. Reset filters and confirm all table rows return.
8. Use header global search and then clear it.
9. Download CSV and confirm headers and rows are present.
10. Download HTML and confirm local image references still match repository
    filenames.
11. Use Share view and confirm the copied value ends in `#compare`.
