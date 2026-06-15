# Assets

The portal uses both tracked local images and third-party remote images. Local
assets are loaded from the repository root by `index.html`; remote assets load
directly from their source URLs in the browser.

## Tracked Local Files

| File | Used by | Purpose |
| --- | --- | --- |
| `1-Test-Arduino_SMALL.jpg` | `PROTOCOL_DETAILS.hardwired` | Hardwired cable image. |
| `hardwired_io_block_clean.png` | `PROTOCOL_DETAILS.hardwired` | Hardwired I/O block diagram. |
| `Hardwired IO.png` | `PROTOCOL_DETAILS.hardwired` | Hardwired I/O OSI stack image. |
| `1 wire OSI.png` | `PROTOCOL_DETAILS.onewire` | 1-Wire connection / OSI visual. |
| `1 Wire Data Transfer.png` | `PROTOCOL_DETAILS.onewire` | 1-Wire data transfer diagram. |
| `1 Wire VMM.png` | `PROTOCOL_DETAILS.onewire` | 1-Wire file-format visual. |
| `generated-image.png` | Not referenced by `index.html` | Generated image artifact retained in the repo. |
| `Requirements.docx` | Not referenced by `index.html` | Requirements artifact retained in the repo. |

The local asset filenames include spaces and mixed casing. Preserve the exact
filename when updating `src` attributes, or move assets into a normalized folder
and update every reference in the same change.

## Remote Images

Remote images are used for:

- CAN and LIN comparison table cable/waveform cells.
- The OSI layers modal.
- Hardwired I/O supplemental visuals.
- CAN, LIN, FlexRay, Automotive Ethernet, MOST, and SENT modal visuals.

These references are convenient for the prototype but create operational
constraints:

- Offline demos will not render all images.
- Third-party URLs can change or block hotlinking.
- Exported HTML preserves remote references rather than embedding image bytes.

For long-lived documentation or demos, prefer committing stable images to the
repo and referencing them locally.

## Standalone 1-Wire Demo

`onewire_connection_demo.html` is a self-contained HTML page with inline SVG. It
does not load external images or scripts.

Open it directly or through the local HTTP server:

```text
http://localhost:8000/onewire_connection_demo.html
```

The demo shows a single open-drain 1-Wire data line, master device, pull-up
resistor, shared ground note, and three example slave devices. It is not linked
from the main portal today, so share the URL directly when using it in reviews or
walkthroughs.

## Asset Maintenance Checklist

1. Keep local filenames and `src` attributes synchronized.
2. Add descriptive `alt` text for every image used in modal content.
3. Prefer root-relative or same-folder paths that work from the static server.
4. Re-test `exportHTML()` after changing images; exported files still depend on
   reachable asset URLs.
5. Document any new standalone demos here so reviewers can find them without
   searching the repository.
