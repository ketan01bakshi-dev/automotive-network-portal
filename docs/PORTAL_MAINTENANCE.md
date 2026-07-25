# Portal maintenance guide

Implementation constraints for `index.html` and the standalone
`onewire_connection_demo.html`. This guide is for developers maintaining the
static prototype. It does not describe the File Viewer, Diagnostics, or
Simulator placeholders as working features.

## Architecture

`index.html` is a single-file browser application:

- The main `<style>` block defines shared layout, controls, tables, pages, and
  modals. The Home timeline has an additional inline `<style>` block.
- Five `.page` elements provide Home, Compare, File Viewer, Diagnostics, and
  Simulator. Home starts with `.active`.
- Inline JavaScript at the end of the file handles navigation, search,
  filtering, exports, sharing, and modal content.
- There is no router, persistent state, API, or framework.

Unused CSS for `.protocol-grid` / `.card` remains from an earlier Home layout.
Header search still queries `.protocol-grid .card`, but no such elements exist
in the current markup, so search does not affect the timeline.

### Navigation contract

`showPage(pageId)` clears `.active` on all pages, activates the requested page,
and activates the matching nav link:

```js
const map = {
  home: 'nav-home',
  compare: 'nav-compare',
  viewer: 'nav-viewer',
  diagnostics: 'nav-diagnostics',
  simulator: 'nav-simulator'
};
```

When adding or renaming a page, update the page ID, nav ID, click handler, and
this map together. `showPage()` does not read or write `window.location.hash`.

### JavaScript interfaces

| Interface | Responsibility | Constraint |
| --- | --- | --- |
| `showPage(pageId)` | Switches visible page and active nav item. | IDs must exist in the hard-coded map. |
| `globalSearch(query)` | Shows comparison rows containing the query. | Also queries absent `.protocol-grid .card` elements. |
| `filterTable()` | Applies Compare controls to table rows. | Fixed select order and cell indexes. |
| `resetFilters()` | Resets the four selects and text input. | Assumes one `.filter-input`. |
| `exportCSV()` | Serializes all table headers and cells. | Image-only cells export as empty text; hidden rows are included. |
| `exportHTML()` | Downloads `document.documentElement.outerHTML`. | Exports the entire portal; images stay as URL references. |
| `shareView()` | Copies the current URL with `#compare`. | Does not navigate or restore Compare on load. |
| `openProtocolModal(key)` | Renders `PROTOCOL_DETAILS[key]`. | Unknown keys return silently; modal HTML must remain trusted. |
| `openOsiModal()` / `closeOsiModal()` | Opens/closes the OSI diagram modal. | Diagram is a remote image. |
| `closeProtocolModal()` | Hides the protocol modal. | No Escape-key or backdrop-click close. |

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

The timeline, modal details, and comparison table are independent static
surfaces. Changing one does not update the others.

### Add a timeline protocol

1. Add a `.timeline-event` to the Home timeline.
2. Set its icon handler to `openProtocolModal('<key>')`.
3. Add the exact same key to `PROTOCOL_DETAILS`, with `title` and `html`.
4. If comparison is required, add a complete 24-cell row to `#comparison-table`.
5. Verify the timeline remains usable at narrow widths and that the modal opens.

`openProtocolModal()` assigns `PROTOCOL_DETAILS[key].html` to `innerHTML`.
Protocol HTML must remain static, repository-controlled content. Do not insert
user-provided values into it without sanitization.

### Example: keep 1-Wire consistent

1-Wire appears in all three surfaces today:

- Timeline key: `onewire`
- Modal: physical connection, time-slot waveform, ROM addressing, local images
- Compare row: 24 cells including bandwidth `~16 kbps` and topology
  `Single-wire bus`

If you change bandwidth wording, also reconsider the speed-filter examples
below—they depend on the literal text `kbps` / `mbps`.

## Compare table and filters

The table schema is positional. `filterTable()` reads these zero-based cells
(indexing includes the leading `<th>`):

| Filter | Column | Cell index |
| --- | --- | --- |
| File format | `File format` | `cells[9]` |
| Speed | `Bandwidth` | `cells[11]` |
| Topology | `Topology` | `cells[12]` |
| ECU domain | `ECU domain` | `cells[19]` |

If columns are added, removed, or reordered before any indexed field, update
these four references in the same change.

The four `<select>` elements are also read by position: speed, topology, file
format, and ECU domain. Keep their DOM order aligned with `selects[0]` through
`selects[3]`.

### Matching semantics

Filters use case-insensitive substring checks, not structured values:

| Filter | Match rule with current data |
| --- | --- |
| Low speed | Bandwidth contains `kbps` → LIN and 1-Wire |
| Medium speed | Bandwidth contains `kbps` **or** `1 mbps` → all three rows |
| High speed | Bandwidth contains `mbps` → CAN only |
| Topology **Bus** | Cell contains `bus` → CAN, LIN, **and** 1-Wire (`Single-wire bus`) |
| File format **ARXML** | Cell contains `arxml` → CAN and LIN |
| ECU domain **Body** | Cell contains `body` → CAN (`... body`) and LIN (`Body, comfort`) |
| ECU domain **Sensors** | Cell contains `sensors` → 1-Wire only |
| Row text box | Matches anywhere in the row text |

Speed buckets overlap by design of the current string checks. Topology
**Point-to-point**, **Switched**, **Star**, **Ring**, and **Daisy-chain** match
no current rows. File formats **FIBEX** and **ODX** also match none of the three
compared protocols (those formats appear only in modal copy for FlexRay /
Ethernet).

Select changes do not apply automatically; the user must click **Apply
filters**. `resetFilters()` clears controls and restores all rows.

### Header search interaction

Header search runs on every input and filters comparison rows even while
another page is visible. It does not filter the Home timeline.

`globalSearch()` and `filterTable()` each write `row.style.display` without
shared state. Whichever runs last controls row visibility. If combined search
and filtering is required, consolidate both paths into one predicate.

## Exports and share links

- `exportCSV()` serializes every `th` and `td` in `#comparison-table`, including
  rows currently hidden by search or filters. It downloads
  `protocol_comparison.csv`.
- `exportHTML()` downloads the entire current document as
  `protocol_comparison.html`. Relative and remote image references are
  preserved; image bytes are not embedded.
- `shareView()` strips an existing hash and copies a URL ending in `#compare`.
  Clipboard access generally requires HTTPS or localhost.

There is no startup hash handler. A shared `#compare` URL still opens Home until
the user selects Compare.

## Assets

Local files referenced by `index.html`:

| File | Used in |
| --- | --- |
| `1-Test-Arduino_SMALL.jpg` | Hardwired modal |
| `hardwired_io_block_clean.png` | Hardwired modal |
| `Hardwired IO.png` | Hardwired modal |
| `1 wire OSI.png` | 1-Wire modal |
| `1 Wire Data Transfer.png` | 1-Wire modal |
| `1 Wire VMM.png` | 1-Wire modal |

Paths are relative to `index.html`; case and spaces must match exactly on
case-sensitive filesystems. After moving an image, update every `src` and open
the affected modal.

Remote images and the Inter font load from third-party hosts (Cloudinary
`pplx-res`, Imperva, and other sites referenced in modal/table markup). A local
HTTP server does not make those resources available offline. For offline use,
replace each remote URL with a checked-in asset and preserve useful `alt` text.

`Requirements.docx` and `generated-image.png` are tracked but are not referenced
by either HTML page. See [PRODUCT_BACKLOG.md](PRODUCT_BACKLOG.md) for the
docx contents.

## Standalone 1-Wire demo

`onewire_connection_demo.html` is self-contained and has no external assets. Its
inline SVG shows a shared DQ line, master, pull-up resistor, three slaves, and
shared ground. It is not linked from `index.html`; open it directly at
`/onewire_connection_demo.html`.

If the demo becomes part of the portal, add an explicit link or embed and include
that route in manual verification.

## Placeholder pages

These pages exist only as navigation targets and copy hooks:

| Page ID | Current markup intent |
| --- | --- |
| `viewer` | Future DBC/LDF/FIBEX/ODX file viewer |
| `diagnostics` | Future diagnostics workflows |
| `simulator` | Future virtual ECU / network simulation UI |

Do not document or demo these as implemented features. When implementing one,
replace the placeholder section, wire any new JS interfaces, and extend the
manual verification checklist.

## Manual verification

Run these checks after portal content or logic changes:

1. Serve the repository root with `python3 -m http.server 8000`.
2. Open Home, Compare, File Viewer, Diagnostics, and Simulator from navigation.
3. Open all eight timeline modals; verify local and remote images, then close
   each modal.
4. Open and close the OSI modal.
5. Apply each Compare select independently, including all three speed options
   and topology **Bus** (expect 1-Wire to remain visible).
6. Search for known values such as `CAN`, `LDF`, and `Sensors`; reset and confirm
   all three rows return.
7. Use header search, clear it, then recheck Compare filters.
8. Download CSV; confirm all headers and three protocol rows are present.
9. Download HTML; open it and confirm image references resolve as expected.
10. Use **Share view**; confirm the value ends in `#compare` and remember that
    it does not restore the view.
11. Open `/onewire_connection_demo.html` directly.
