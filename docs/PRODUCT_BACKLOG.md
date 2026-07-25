# Product backlog (`Requirements.docx`)

`Requirements.docx` is a tracked Word document with product notes. The portal
does **not** load this file at runtime. The list below was extracted from the
docx text so engineers can see planned work without opening Office formats.

Status is relative to the current static prototype in `index.html` (verified
against source, not aspirational copy on the Home hero).

## Backlog items

| Requirement (from docx) | Current coverage |
| --- | --- |
| Remove PSI, A2B & K-Line / Diagnostics protocols | Done for the live timeline/compare set: those protocols are not present. |
| Add one wire protocol | Done: timeline modal (`onewire`), Compare row, and standalone wiring demo. |
| Change images & give references | Partial: mix of local assets and third-party URLs; many remote hosts, limited citation text. |
| Add images & comparison related to message frame formats across all protocols | Partial: frame/message columns exist for the three Compare rows; timeline-only protocols cover frames mainly in modal prose. |
| Definitions of OSI layers & AUTOSAR architecture & how they connect | Partial: OSI modal shows an external diagram only. No AUTOSAR architecture content in the app. |
| Distinguish protocols based on OSI layer & AUTOSAR | Partial: Compare has an `OSI layer` column for three protocols. No AUTOSAR mapping UI. |
| Cost-benefit & other insights from the protocol dataset | Not implemented. |
| RTOS | Not implemented. |
| Add I2C, SPI, CAN, PCIe buses | Partial: CAN is present. I2C, SPI, and PCIe are not in the timeline or Compare table. |
| Add diagnostics UDS | Not implemented. Diagnostics page is a placeholder; UDS is mentioned only in CAN modal use-case text. |
| OSI layers to AUTOSAR architecture | Not implemented beyond the OSI diagram modal. |
| How CAN (and similar) differentiate normal vs diagnostic messages | Not implemented as dedicated content or Compare columns. |

## Using this backlog

- Prefer updating `index.html` content surfaces (timeline, `PROTOCOL_DETAILS`,
  Compare row) when closing an item that affects the live portal.
- When an item is completed, update this table in the same documentation PR so
  the backlog stays honest.
- Do not treat Home hero marketing copy ("decode, simulate, diagnose") as
  evidence that File Viewer, Diagnostics, or Simulator are implemented.
