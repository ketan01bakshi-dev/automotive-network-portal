# Content Maintenance Runbook

Use this runbook when updating protocol content, adding diagrams, or debugging
the static portal. Verify all behavior against `index.html`; there is no
separate data file or generated source.

## Add Or Update A Protocol

1. Update the Home timeline if the protocol should appear there.
2. Add or edit the matching `PROTOCOL_DETAILS` entry.
3. Add or edit the Compare table row if the protocol should be filterable or
   exportable.
4. Check local and remote image references in a browser.
5. Re-test search, filters, modal opening, CSV export, and HTML export.

Timeline keys and modal keys must match. Example:

```html
<div class="timeline-icon" onclick="openProtocolModal('can')">CAN</div>
```

```js
can: {
  title: "CAN / CAN FD",
  html: `...`
}
```

If the key is missing from `PROTOCOL_DETAILS`, `openProtocolModal()` returns
without showing anything.

## Keep Table Filters Working

The Compare-page filters rely on column order. Before changing table columns,
inspect `filterTable()` and update the indexed reads:

```js
const bandwidth = cells[11].textContent.toLowerCase();
const topo      = cells[12].textContent.toLowerCase();
const fileFmt   = cells[9].textContent.toLowerCase();
const ecu       = cells[19].textContent.toLowerCase();
```

When adding a protocol row:

- Keep the row cell count aligned with the header.
- Put file formats in the `File format` column, for example `DBC, ARXML`.
- Put topology values in the `Topology` column using terms that match the
  filter options when possible, such as `Bus`, `Point-to-point`, `Switched`,
  `Star`, `Ring`, or `Daisy-chain`.
- Put ECU domains in the `ECU domain` column using terms that match the filter
  options when possible, such as `Body`, `Powertrain`, `Chassis`, `ADAS`,
  `Infotainment`, or `Sensors`.
- Include speed units in the `Bandwidth` column because speed filters are
  string-based.

## Asset Guidelines

Prefer checked-in local diagrams for core explanations and stable references.
Remote images are acceptable for prototypes, but they can break if the host
changes or blocks requests.

When adding a local asset:

1. Place it in the repository root unless a broader asset reorganization is
   intentionally being done.
2. Reference the exact filename from `index.html`.
3. Add useful `alt` text for every image.
4. Serve the site locally and check the browser network panel for missing files.

Current local images are referenced from modal HTML, so filename mistakes will
not be caught until the modal is opened.

## Static-App Checks

There is no configured test command. For documentation-only or content-only
changes, perform these manual checks:

- Serve the site with `python3 -m http.server 8000`.
- Open `/` and verify the Home timeline renders.
- Click each changed timeline item and verify the modal title, copy, and images.
- Open Compare and apply each changed filter.
- Use global search for a protocol name and a term from the changed row.
- Run CSV export and confirm the downloaded file contains the changed row.
- Run HTML export and confirm the browser downloads an `.html` file.

## Troubleshooting

### A timeline icon does nothing

Confirm the `onclick` key exists in `PROTOCOL_DETAILS`. The function exits early
when a key is unknown.

### A filter hides the wrong rows

Check whether table columns were inserted, removed, or reordered. The filter
logic reads fixed column indexes.

### A local image is broken

Check spelling, spaces, and case in the filename. The app currently references
root-level assets with names such as `1 Wire Data Transfer.png` and
`Hardwired IO.png`.

### The share link opens Home instead of Compare

This is current behavior. `shareView()` copies a URL ending in `#compare`, but
the app does not read the hash on load. Use `showPage('compare')` after opening
the page, or add hash routing before treating the shared URL as deep linking.

### Clipboard copy fails

The browser may block `navigator.clipboard` for direct `file://` pages or
non-secure contexts. Serve the repo locally over HTTP during development.
