# Architecture

The portal is a static single-page app implemented in `index.html`. It has no
framework, package manager, compiled assets, backend API, or build step.

## Runtime Model

`index.html` combines:

- Global CSS in the `<style>` block.
- Page markup for Home, Compare, File Viewer, Diagnostics, and Simulator.
- Modal markup for protocol details and OSI layers.
- Inline JavaScript for navigation, search, filters, export, sharing, and modal
  rendering.

The page can run from a local HTTP server such as `python3 -m http.server 8000`.
No server-side routing is required.

## Page Sections

| Page id | Navigation id | Status | Responsibility |
| --- | --- | --- | --- |
| `home` | `nav-home` | Active by default | Hero copy, protocol timeline, protocol modals, OSI modal button. |
| `compare` | `nav-compare` | Implemented | Filterable comparison table and export controls. |
| `viewer` | `nav-viewer` | Placeholder | Future DBC/LDF/FIBEX/ODX viewer. |
| `diagnostics` | `nav-diagnostics` | Placeholder | Future diagnostics workflows. |
| `simulator` | `nav-simulator` | Placeholder | Future virtual ECU/network simulation UI. |

`showPage(pageId)` controls navigation by removing `.active` from every `.page`
and `.nav-link`, then applying `.active` to the requested page and nav item.
The page map is hard-coded inside the function.

## JavaScript Codepaths

| Function / constant | Purpose | Notes |
| --- | --- | --- |
| `showPage(pageId)` | Switches visible page and active nav item. | Does not update or read `window.location.hash`. |
| `globalSearch(query)` | Filters comparison table rows by text. | Also searches `.protocol-grid .card`, but that grid is currently unused. |
| `filterTable()` | Applies Compare page filters. | Depends on fixed comparison table column indexes. |
| `resetFilters()` | Resets all filter controls and reapplies table filtering. | Assumes one `.filter-input` field. |
| `exportCSV()` | Serializes the comparison table as `protocol_comparison.csv`. | Uses text content, so images become empty cells. |
| `exportHTML()` | Downloads the current document as `protocol_comparison.html`. | Exports the entire page, not only the comparison section. |
| `shareView()` | Copies or displays a URL ending in `#compare`. | There is no hash-on-load router, so the link is informational until a user clicks Compare. |
| `PROTOCOL_DETAILS` | Registry for protocol modal content. | Keys must match timeline `openProtocolModal(...)` calls. |
| `openProtocolModal(key)` | Renders a protocol detail modal from `PROTOCOL_DETAILS`. | Injects trusted local HTML from the registry. |
| `openOsiModal()` | Shows the OSI modal. | The modal image is loaded from a remote URL. |

## Data Flow

1. Navigation links and hero buttons call `showPage(...)`.
2. Timeline icons call `openProtocolModal(key)`.
3. `openProtocolModal(key)` looks up `PROTOCOL_DETAILS[key]` and injects its
   `html` string into the protocol modal.
4. Compare filters read the selected values and text input, then toggle each
   table row's display style.
5. Export buttons build a browser `Blob`, create a temporary object URL, and
   click a generated `<a>` element to trigger download.

## Constraints

- Keep page ids, nav ids, and the `showPage()` map in sync.
- Keep timeline protocol keys and `PROTOCOL_DETAILS` keys in sync.
- Keep Compare table column order and `filterTable()` indexes in sync.
- Use local assets for stable documentation diagrams when possible; remote images
  are convenient but make offline demos incomplete.
- Placeholder pages should remain clearly labeled until real workflows are wired
  in, so the prototype does not imply shipped functionality.
