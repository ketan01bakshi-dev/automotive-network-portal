# Protocol Content Guide

Protocol information appears in two separate places in `index.html`:

1. The Home page protocol timeline and modal encyclopedia.
2. The Compare page table.

Update both surfaces when a protocol should be discoverable from the timeline
and comparable in the table.

## Timeline And Modal Content

The Home page timeline renders 8 protocol families. Each timeline icon calls
`openProtocolModal(key)`, and each key must exist in the `PROTOCOL_DETAILS`
registry.

| Timeline label | Modal key | Current modal title |
| --- | --- | --- |
| Hardwired I/O | `hardwired` | Hardwired I/O |
| 1-Wire | `onewire` | 1-Wire Serial Protocol |
| CAN | `can` | CAN / CAN FD |
| LIN | `lin` | LIN |
| MOST | `most` | MOST (Media Oriented Systems Transport) |
| FlexRay | `flexray` | FlexRay |
| SENT | `sent` | SENT |
| Automotive Ethernet | `eth` | Automotive Ethernet |

Each `PROTOCOL_DETAILS` entry contains:

- `title`: text shown in the protocol modal header.
- `html`: trusted HTML inserted into the modal body.

When adding modal content, include practical details that are already represented
elsewhere in the portal where possible:

- Connection type and physical wiring.
- Waveform or signaling behavior.
- Hardware/transceiver expectations.
- Message or frame structure.
- File formats and tooling.
- Common automotive use cases.

## Comparison Table

The Compare page currently includes 3 rows:

- CAN / CAN FD
- LIN
- 1-Wire

The table has 24 columns. Filters and exports read directly from this table, so
column order is part of the page's behavior.

| Column | Purpose |
| --- | --- |
| Protocol | Display name for the protocol row. |
| Connection type | Physical connection summary. |
| Cable image | Inline image or empty cell. |
| Physical connections | Wires, grounds, pull-ups, and termination details. |
| Voltage waveform | Text summary of signaling. |
| Waveform image | Inline image or empty cell. |
| Hardware | Controllers, transceivers, or device classes. |
| Guidelines | Design or protocol operation notes. |
| Message format | Frame or command structure. |
| File format | DBC, LDF, ARXML, FIBEX, ODX, datasheets, or similar artifacts. |
| Use cases | Typical automotive domains and examples. |
| Bandwidth | Speed text used by the Speed filter. |
| Topology | Topology text used by the Topology filter. |
| Arbitration | Bus access or scheduling behavior. |
| Termination | Required termination or pull-up details. |
| Signal levels | Electrical level summary. |
| Max nodes | Practical node count guidance. |
| OSI layer | Layer coverage summary. |
| Tools | Common analysis or configuration tools. |
| ECU domain | Domain text used by the ECU domain filter. |
| Standards | Standards or governing specifications. |
| Payload examples | Example signals, data, or diagnostic payloads. |
| Frame size | Payload or frame sizing. |
| Error handling | CRC, checksum, retransmission, or equivalent behavior. |

## Filter Coupling

`filterTable()` uses positional indexes from each table row:

| Filter | Table column | Zero-based cell index |
| --- | --- | --- |
| Speed | Bandwidth | `11` |
| Topology | Topology | `12` |
| File format | File format | `9` |
| ECU domain | ECU domain | `19` |
| Text search | Full row text | N/A |

If a column is inserted, removed, or reordered, update these indexes at the same
time.

## Known Coverage Gaps

- The timeline has 8 protocol families, while the comparison table has 3 rows.
- MOST, FlexRay, SENT, Automotive Ethernet, and Hardwired I/O have modal entries
  but no comparison rows.
- The 1-Wire comparison row does not include cable or waveform images; its modal
  content and `onewire_connection_demo.html` provide the richer visual examples.
- `globalSearch()` filters the Compare table from any page, but Home timeline
  events are not table rows and are not filtered by the current search field.

## Adding A Protocol

1. Add or update the timeline event and choose a stable modal key.
2. Add a matching `PROTOCOL_DETAILS[key]` entry.
3. Add a Compare table row if the protocol should be filterable/exportable.
4. Confirm filter text matches available filter options, especially bandwidth,
   topology, file format, and ECU domain.
5. Add any local image files to the repo, then document them in `docs/ASSETS.md`.
6. Test the page in a browser and export both CSV and HTML if table content
   changed.
