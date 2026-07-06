# Portal maintenance guide

This guide documents the current `index.html` implementation so content changes
can stay consistent with the static prototype.

## Architecture

The portal is a single HTML file with embedded styles and scripts.

- Page sections are `<div class="page" id="...">` containers.
- `showPage(pageId)` removes `.active` from all pages, activates the requested
  page, then marks the matching nav link active using a hard-coded ID map.
- Home timeline icons call `openProtocolModal(key)`.
- `PROTOCOL_DETAILS` stores modal titles and HTML fragments for each protocol.
- The OSI layers button opens a separate `#osi-modal`.
- There is no client-side router. URL hashes are not read during startup.

The standalone `onewire_connection_demo.html` is not wired into navigation; it
is an independent page containing an inline SVG explanation of a 1-Wire bus.

## Adding or updating protocol content

Protocol details currently appear in two places:

1. Home timeline and modal content.
2. Compare table rows.

When adding a protocol, update both surfaces if the protocol should be visible
in the complete portal experience.

### Home timeline and modal

1. Add or update a `.timeline-event` in the Home page timeline.
2. Ensure the icon calls `openProtocolModal('key')`.
3. Add a matching `PROTOCOL_DETAILS.key` entry with:
   - `title`
   - `html` string containing the displayed explanatory content
4. Keep modal images accessible and give them useful `alt` text.

Example shape:

```html
<div class="timeline-icon" onclick="openProtocolModal('can')">CAN</div>
```

```js
can: {
  title: "CAN / CAN FD",
  html: `
    <p><strong>Connection type:</strong> 2-wire twisted differential bus.</p>
  `
}
```

If the key passed to `openProtocolModal()` is missing from `PROTOCOL_DETAILS`,
the function returns without opening a modal.

### Compare table

The table has 24 columns. The first cell in each body row is a row header
(`<th>`), followed by 23 data cells (`<td>`). Keep row cell counts aligned with
the header row.

Current header order:

| Index | Header |
| --- | --- |
| 0 | Protocol |
| 1 | Connection type |
| 2 | Cable image |
| 3 | Physical connections |
| 4 | Voltage waveform |
| 5 | Waveform image |
| 6 | Hardware |
| 7 | Guidelines |
| 8 | Message format |
| 9 | File format |
| 10 | Use cases |
| 11 | Bandwidth |
| 12 | Topology |
| 13 | Arbitration |
| 14 | Termination |
| 15 | Signal levels |
| 16 | Max nodes |
| 17 | OSI layer |
| 18 | Tools |
| 19 | ECU domain |
| 20 | Standards |
| 21 | Payload examples |
| 22 | Frame size |
| 23 | Error handling |

`filterTable()` reads specific fields by numeric index:

- `cells[9]` - file format
- `cells[11]` - bandwidth
- `cells[12]` - topology
- `cells[19]` - ECU domain

If you reorder, insert, or remove columns, update these indexes at the same time.

## Filtering, search, and exports

### Compare filters

The filter dropdown order is also positional:

1. Speed
2. Topology
3. File format
4. ECU domain

`filterTable()` reads them with `document.querySelectorAll('.filter-select')` and
uses indexes `0` through `3`. Changing the control order requires updating the
function.

Speed filtering is text-based:

- Low matches bandwidth text containing `kbps`.
- Medium matches bandwidth text containing `kbps` or `1 mbps`.
- High matches bandwidth text containing `mbps`.

Review bandwidth wording when adding rows so speed filters behave as expected.

### Global search

`globalSearch(query)` filters Compare table rows by `row.innerText`. It also
queries `.protocol-grid .card`, but the current Home page uses the timeline
instead of protocol cards, so that selector is effectively inactive.

### Exports and sharing

- `exportCSV()` serializes every table row in the DOM into
  `protocol_comparison.csv`. Hidden rows are still exported because the function
  does not check `row.style.display`.
- `exportHTML()` downloads the full current document as
  `protocol_comparison.html`.
- `shareView()` copies `<current URL without hash>#compare`. It does not include
  filter state, search text, or modal state.
- The copied `#compare` hash is informational in the current app because the app
  does not read `location.hash` when loading.

## Assets

`index.html` references both local and remote assets.

Local assets are root-relative to the HTML file and must keep their exact names:

- `1-Test-Arduino_SMALL.jpg`
- `hardwired_io_block_clean.png`
- `Hardwired IO.png`
- `1 wire OSI.png`
- `1 Wire Data Transfer.png`
- `1 Wire VMM.png`

These names include spaces and mixed case. Verify them on a case-sensitive
filesystem before publishing.

Other checked-in images may be design or generated artifacts rather than runtime
dependencies. Before removing, moving, or renaming assets, search the HTML for
matching `src` values and update the references in the same change.

Remote image and font URLs are loaded at runtime. If the portal must work
offline, replace remote references with checked-in assets and update the `src`
or `href` values.

## Placeholder pages

The File Viewer, Diagnostics, and Simulator nav items currently show placeholder
sections only. Before documenting them as available workflows, implement the
corresponding UI and update this guide with:

- Supported file types or diagnostic flows.
- Expected inputs and outputs.
- Error states and troubleshooting steps.
- Any browser or hosting constraints.

## Manual validation checklist

After content changes, serve the repo with `python3 -m http.server 8000` and
verify:

1. Home, Compare, File Viewer, Diagnostics, and Simulator nav items switch pages.
2. Each timeline icon opens the expected protocol modal and Close hides it.
3. The OSI layers modal opens and closes.
4. Compare filters still match expected rows after any table edits.
5. Reset restores all Compare rows.
6. CSV and HTML export buttons download files.
7. Share view copies or displays a `#compare` link.
8. Local and remote images load, or missing image behavior is acceptable for the
   target environment.
