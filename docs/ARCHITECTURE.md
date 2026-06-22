# Architecture

`index.html` is a static single-page app. The portal has no bundled assets,
server-side API, client-side framework, package manager, or build pipeline.
Every runtime behavior is implemented with browser DOM APIs in the inline
`<script>` block at the bottom of the file.

## File Layout

- `index.html`: all application markup, CSS, content, and JavaScript.
- `onewire_connection_demo.html`: standalone SVG demo for a 1-Wire physical
  connection.
- Root-level images: local diagrams referenced from protocol modal content.
- `Requirements.docx`: repository artifact/reference file, not loaded by the
  browser code.

## Page Model

The portal is split into page sections with `.page` elements:

- `home`
- `compare`
- `viewer`
- `diagnostics`
- `simulator`

`showPage(pageId)` is the only in-page router. It removes `.active` from all
`.page` elements, activates the requested page, then updates the matching nav
link using a hard-coded map:

```js
const map = {
  home: 'nav-home',
  compare: 'nav-compare',
  viewer: 'nav-viewer',
  diagnostics: 'nav-diagnostics',
  simulator: 'nav-simulator'
};
```

When adding or renaming a page, update all of these together:

- the page `<div id="...">`
- the nav link `id`
- the `showPage()` map
- any button that calls `showPage('...')`

There is no defensive handling for unknown page IDs, so mismatches will throw
when `document.getElementById(...)` returns `null`.

## Home Timeline And Modals

The Home page timeline contains fixed protocol events. Each timeline icon calls
`openProtocolModal(key)` with a key from `PROTOCOL_DETAILS`.

`PROTOCOL_DETAILS` is the source of truth for modal titles and HTML fragments.
For example, the 1-Wire timeline item calls:

```html
onclick="openProtocolModal('onewire')"
```

and the matching object entry is:

```js
onewire: {
  title: "1-Wire Serial Protocol",
  html: `...`
}
```

Modal HTML is assigned through `innerHTML`, so only trusted, reviewed content
should be placed in `PROTOCOL_DETAILS`. Keep image `alt` text meaningful because
the modal relies heavily on diagrams.

The OSI modal is separate from `PROTOCOL_DETAILS` and is controlled by
`openOsiModal()` and `closeOsiModal()`.

## Compare Table

The comparison table is plain HTML. The filtering code depends on column
positions, not semantic column names:

| Filter | Source column index in `cells` | Header |
| --- | ---: | --- |
| File format | `9` | File format |
| Bandwidth/speed | `11` | Bandwidth |
| Topology | `12` | Topology |
| ECU domain | `19` | ECU domain |

Because the row query uses `row.querySelectorAll('td,th')`, the protocol name
`<th>` is counted as column index `0`. If a new column is inserted or reordered,
update `filterTable()` at the same time or filters will target the wrong data.

Speed filtering is string-based:

- Low checks for `kbps`.
- Medium checks for `kbps` or `1 mbps`.
- High checks for `mbps`.

This is adequate for the current static rows, but can produce broad matches for
mixed units. Prefer normalizing the filter logic before adding many more rows.

## Search, Reset, Export, And Share

`globalSearch(query)` lowercases the input and hides comparison rows whose
`innerText` does not contain the query. It also contains legacy support for
`.protocol-grid .card` elements, but that grid is not used by the current Home
page timeline.

`resetFilters()` resets all `.filter-select` elements and clears the Compare
text input before calling `filterTable()`.

`exportCSV()` serializes all table rows, escapes double quotes, and downloads
`protocol_comparison.csv` via a temporary object URL.

`exportHTML()` downloads `document.documentElement.outerHTML` as
`protocol_comparison.html`. This exports the whole current page source, not just
the comparison table.

`shareView()` copies the current base URL with `#compare` appended when
`navigator.clipboard` is available. Otherwise it displays the URL in an alert.
The app does not currently read `location.hash` on load, so the hash is a share
hint rather than automatic routing.

## Assets

The app mixes local repository assets and remote image URLs.

Local assets currently referenced by `index.html` include:

- `1-Test-Arduino_SMALL.jpg`
- `hardwired_io_block_clean.png`
- `Hardwired IO.png`
- `1 wire OSI.png`
- `1 Wire Data Transfer.png`
- `1 Wire VMM.png`

Keep local asset filenames synchronized exactly, including spaces and casing.
When possible, prefer checked-in assets for diagrams that are core to the portal
so the page remains useful without third-party image hosts.

## Current Limitations

- No automated tests or linting are configured.
- No hash-based routing on initial load.
- No persistence for filters or selected page.
- Several pages are placeholders: File Viewer, Diagnostics, and Simulator.
- External images may fail independently of this repository.
