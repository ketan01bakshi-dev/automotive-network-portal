# Portal maintenance guide

This guide covers the implementation constraints in `index.html` and the
standalone `onewire_connection_demo.html`. It is for developers maintaining the
static prototype; it does not describe the unimplemented viewer, diagnostics,
or simulation workflows as working features.

## Architecture

`index.html` is a single-file browser application:

- The main `<style>` block defines shared layout, controls, tables, pages, and
  modals. The Home timeline has an additional inline `<style>` block.
- Five `.page` elements provide Home, Compare, File Viewer, Diagnostics, and
  Simulator views. Home is active initially.
- Inline JavaScript at the end of the file handles navigation, search,
  filtering, exports, sharing, and modal content.
- There is no router, persistent state, API, or framework.

### Navigation contract

`showPage(pageId)` removes `.active` from all pages, activates the requested
page, and activates the corresponding navigation element:

```js
const map = {
  home: 'nav-home',
  compare: 'nav-compare',
  viewer: 'nav-viewer',
  diagnostics: 'nav-diagnostics',
  simulator: 'nav-simulator'
};
```

When adding or renaming a page, update the page ID, navigation ID, click
handler, and this map together. `showPage()` does not read or update
`window.location.hash`.

### JavaScript interfaces

| Interface | Responsibility | Constraint |
| --- | --- | --- |
| `showPage(pageId)` | Switches the visible page and active nav item. | IDs must exist in the hard-coded map. |
| `globalSearch(query)` | Shows comparison rows containing the query. | Also queries legacy `.protocol-grid .card` elements, which are absent. |
| `filterTable()` | Applies the Compare controls to table rows. | Uses fixed select order and cell indexes. |
| `resetFilters()` | Resets the four selects and text input. | Assumes one `.filter-input`. |
| `exportCSV()` | Serializes all table headers and cells. | Image-only cells export as empty text. |
| `exportHTML()` | Downloads `document.documentElement.outerHTML`. | Exports the entire portal, not only visible content; images remain URL references. |
| `shareView()` | Copies the current URL with `#compare`. | Does not navigate or restore Compare on load. |
| `openProtocolModal(key)` | Renders `PROTOCOL_DETAILS[key]`. | Unknown keys return silently; modal HTML must remain trusted. |
| `openOsiModal()` | Opens the OSI diagram modal. | The diagram is a remote image. |

Both modals close only through their **Close** buttons. There is no Escape-key
or backdrop-click handler.

## Maintain protocol content

The Home timeline contains eight protocol entries:

| Timeline label | Modal key | Compare row |
| --- | --- | --- |
| Hardwired I/O | `hardwired` | No |
| 1-Wire | `onewire` | Yes |
| CAN | `can` | Yes |
| LIN | `lin` | Yes |
| MOST | `most` | No |
| FlexRay | `flexray` | No |
| SENT | `sent` | No |
| Automotive Ethernet | `eth` | No |

The timeline, modal details, and comparison table are static, separate content
surfaces. A change to one does not update the others.

### Add a timeline protocol

1. Add a `.timeline-event` to the Home timeline.
2. Set its icon handler to `openProtocolModal('<key>')`.
3. Add the exact same key to `PROTOCOL_DETAILS`, with `title` and `html`.
4. If comparison is required, add a complete 24-cell row to
   `#comparison-table`.
5. Verify the timeline remains usable at narrow widths and that the modal
   opens.

`openProtocolModal()` assigns `PROTOCOL_DETAILS[key].html` to `innerHTML`.
Protocol HTML must remain static, repository-controlled content. Do not insert
user-provided values into it without sanitization.

## Compare table and filters

The table schema is positional. `filterTable()` reads these zero-based cells:

| Filter | Column | Cell index |
| --- | --- | --- |
| File format | `File format` | `cells[9]` |
| Speed | `Bandwidth` | `cells[11]` |
| Topology | `Topology` | `cells[12]` |
| ECU domain | `ECU domain` | `cells[19]` |

The first cell in each row is a `<th>`, but indexing includes both `th` and
`td`. If columns are added, removed, or reordered before any indexed field,
update these four references in the same change.

The four `<select>` elements are also read by position: speed, topology, file
format, and ECU domain. Keep their DOM order aligned with `selects[0]` through
`selects[3]`.

### Matching semantics

Filters use case-insensitive substring checks rather than structured values:

- Low speed matches bandwidth containing `kbps`.
- Medium speed matches `kbps` or `1 mbps`.
- High speed matches `mbps`.
- Topology, file format, and ECU domain match their option text within the
  corresponding cell.
- The Compare text box matches the entire row.

These speed buckets overlap with current content: CAN matches Medium and High,
while LIN and 1-Wire match Low and Medium. Treat that as current behavior, not
as exclusive numeric categorization.

Select changes do not apply automatically; the user must click **Apply
filters**. `resetFilters()` restores all rows.

### Header search interaction

Header search runs on every input and filters comparison rows even while
another page is visible. Its legacy `.protocol-grid .card` selector has no
matching elements after the Home cards were replaced by the timeline, so
header search does not filter the timeline.

`globalSearch()` and `filterTable()` each write `row.style.display` without
sharing state. Whichever runs last controls row visibility. If combined search
and filtering is required, consolidate both paths into one predicate.

## Exports and share links

- `exportCSV()` serializes every `th` and `td` in `#comparison-table`, including
  rows currently hidden by search or filters. It downloads
  `protocol_comparison.csv`.
- `exportHTML()` downloads the entire current document as
  `protocol_comparison.html`. It preserves relative and remote image references
  rather than embedding image bytes.
- `shareView()` removes an existing hash and copies a URL ending in `#compare`.
  Clipboard access generally requires HTTPS or localhost.

There is no startup hash handler. A shared `#compare` URL still opens Home until
the user selects Compare.

## Assets

Local files referenced by `index.html` are:

- `1-Test-Arduino_SMALL.jpg`
- `hardwired_io_block_clean.png`
- `Hardwired IO.png`
- `1 wire OSI.png`
- `1 Wire Data Transfer.png`
- `1 Wire VMM.png`

Paths are relative to `index.html`; case and spaces must match exactly on
case-sensitive filesystems. After moving an image, update every `src` and open
the affected modal.

Other images and the Inter font are loaded from third-party hosts. A local HTTP
server does not make those resources available offline. For offline use,
replace each remote URL with a checked-in asset and preserve useful `alt` text.

`Requirements.docx` and `generated-image.png` are tracked but are not referenced
by either HTML page.

## Standalone 1-Wire demo

`onewire_connection_demo.html` is self-contained and has no external assets. Its
inline SVG shows a shared DQ line, master, pull-up resistor, three slaves, and
shared ground. It is not linked from `index.html`; open it directly at
`/onewire_connection_demo.html`.

If the demo becomes part of the portal, add an explicit link or embed location
and include that route in manual verification.

## Manual verification

Run these checks after portal content or logic changes:

1. Serve the repository root with `python3 -m http.server 8000`.
2. Open Home, Compare, File Viewer, Diagnostics, and Simulator from navigation.
3. Open all eight timeline modals; verify local and remote images, then close
   each modal.
4. Open and close the OSI modal.
5. Apply each Compare select independently, including all three speed options.
6. Search for known values such as `CAN`, `LDF`, and `Sensors`; reset and confirm
   all three rows return.
7. Use header search, clear it, and then recheck Compare filters.
8. Download CSV; confirm all headers and three protocol rows are present.
9. Download HTML; open it and confirm image references resolve as expected.
10. Use **Share view**; confirm the value ends in `#compare` and remember that
    it does not restore the view.
11. Open `/onewire_connection_demo.html` directly.
