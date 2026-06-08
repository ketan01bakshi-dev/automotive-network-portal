# Automotive Network Portal

Static prototype for comparing, decoding, simulating, and diagnosing automotive network protocols. The current implementation is a browser-only HTML app with inline CSS and JavaScript.

## Repository Contents

| Path | Purpose |
| --- | --- |
| `index.html` | Main single-page portal, including navigation, protocol timeline, comparison table, modal content, filtering, search, and export actions. |
| `onewire_connection_demo.html` | Standalone 1-Wire connection SVG demo. |
| `*.png`, `*.jpg` | Local diagrams and images used by protocol modals and portal content. |
| `Requirements.docx` | Requirements/reference document checked into the repo. |

## Run Locally

No package install or build step is required.

```sh
python3 -m http.server 8000
```

Then open:

- `http://localhost:8000/index.html` for the main portal.
- `http://localhost:8000/onewire_connection_demo.html` for the standalone 1-Wire SVG demo.

Opening `index.html` directly from the filesystem can work for basic browsing, but serving the directory over HTTP is closer to deployment behavior and avoids browser differences around local file access.

## App Architecture

`index.html` is organized as a single-page app:

- Header navigation calls `showPage(pageId)` to toggle `.page` sections.
- The home page contains a protocol timeline. Timeline icons call `openProtocolModal(key)`.
- The comparison page contains the protocol table and filter/export actions.
- File Viewer, Diagnostics, and Simulator are placeholders with static copy.
- Protocol modal content lives in the `PROTOCOL_DETAILS` object.
- The OSI modal is separate from protocol modals and opens through `openOsiModal()`.

There is no backend, routing framework, bundler, package manager, or persistence layer in the current codebase.

## Main Workflows

### Navigate Between Pages

Page links and hero buttons call:

```js
showPage('compare')
```

When adding a new page:

1. Add a new `.page` container with a unique `id`.
2. Add a nav link with a matching `nav-*` id.
3. Extend the `map` inside `showPage(pageId)` so the active nav state stays in sync.

### Update Protocol Timeline Details

Timeline entries are in the home page markup. Each icon passes a key to `openProtocolModal(key)`, for example:

```html
<div class="timeline-icon" onclick="openProtocolModal('onewire')">1W</div>
```

The same key must exist in `PROTOCOL_DETAILS`:

```js
const PROTOCOL_DETAILS = {
  onewire: {
    title: "1-Wire Serial Protocol",
    html: `...`
  }
};
```

Keep modal content concise and source-backed. Prefer local assets for durable diagrams when possible, and use descriptive `alt` text for images.

### Update The Comparison Table

The comparison table is the source for search, filters, and CSV export. Every protocol row should keep the same column order as the table header.

Filter logic currently reads these zero-based cell positions:

| Filter | Cell index | Header |
| --- | ---: | --- |
| File format | `9` | `File format` |
| Bandwidth/speed | `11` | `Bandwidth` |
| Topology | `12` | `Topology` |
| ECU domain | `19` | `ECU domain` |

If columns are inserted, removed, or reordered, update `filterTable()` at the same time. Otherwise filters can silently match the wrong data.

### Search And Export

- Global search lowercases row text and hides non-matching protocol rows.
- `exportCSV()` serializes the full comparison table text to `protocol_comparison.csv`.
- `exportHTML()` serializes the current document to `protocol_comparison.html`.
- `shareView()` copies the current base URL with `#compare` appended. The app does not currently read the hash on page load, so the copied link is informational unless hash handling is added.

## Asset Guidelines

- Keep local image filenames stable after they are referenced from `index.html`.
- Filenames with spaces are already used, so quote paths in shell commands, for example `"1 Wire Data Transfer.png"`.
- Several images are loaded from external URLs. If a diagram is important to the portal experience, prefer checking in a local copy and updating the `src`.
- Add meaningful `alt` text whenever a new image is introduced.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Modal opens with no content | Timeline key is missing from `PROTOCOL_DETAILS`. | Add a matching entry or correct the `openProtocolModal('key')` call. |
| Active nav highlight breaks | New page was not added to the `showPage()` map. | Add the page id and nav id to the map. |
| Filters return unexpected rows | Table column order changed without updating `filterTable()`. | Update the cell indexes used by the filter logic. |
| Images do not render | Asset was renamed, omitted, or blocked if loaded from an external URL. | Verify the `src` path and prefer a local asset for critical diagrams. |
| Shared `#compare` URL opens home page | Hashes are written by `shareView()` but not consumed on load. | Add load-time hash handling if deep links become required. |

## Deployment Notes

The current app can be hosted by any static file server. Deploy the repository contents as static assets and use `index.html` as the main entry point. No server-side API, environment variables, or build artifacts are required.
