# G20 · Drawing library

[Project](../README.md) · [Part number directory](pdf/G20-Atlas-00-Directory.pdf) · [Searchable index](pdf/AllComponents-index.csv) · [Parts register](../Parts.csv) · [Team guide](../engineering/Team-guide.pdf)

**556 A3 pages** cover assembly interfaces, reserve brake details and all **1,952 drill CAD IDs**. Dimensions are nominal and given in millimetres unless indicated. Use this library for review and measurement planning. **Manufacturing release is on hold.**

## Start with a question

| What do you need? | Document | Sheets |
| --- | --- | --- |
| Rover attachment and movement | [Assembly interfaces](Assembly-interfaces.pdf) | 01–03 arrangement, window and ten fasteners · 04–07 drives, auger, spoil and selector · 08–11 receivers, material paths and dimensional basis |
| Reserve brake details | [Brake detail](Brake-detail.pdf) | 01–05 stack, saddle, stator, reaction shoe and ports · 06–07 nut retention and springs · 08–10 separate coupon, exploded stack and open decisions |
| A specific part | [CAD ID directory](pdf/G20-Atlas-00-Directory.pdf) | 24 searchable pages with links to the seven component volumes |
| Function, analysis or inspection | [Team guide](../engineering/Team-guide.pdf) · [Stress tests](../verification/Stress-tests.pdf) · [Workshop review](../engineering/Workshop-review.pdf) | The guides include contents, page references and a blank inspection record |

## Find a part in three steps

1. Pick a part in the browser viewer or read its **Number** in FreeCAD. Search the directory or [index](pdf/AllComponents-index.csv) for the complete ID.
2. Open the volume below. The index gives the PDF page and the numbered card. In a desktop PDF viewer, keep the directory and all seven volumes together in the `pdf` folder. Some browser previews disable links between documents.
3. Match `Register_ID` to the row in [Parts.csv](../Parts.csv). The quantity belongs to that whole register row. Several CAD IDs can represent one purchased assembly.

For example, **H1LRotor** is on [volume 03](pdf/G20-Atlas-03.pdf), page 2, card 2. Its keyed saddle profile is on [brake detail](Brake-detail.pdf), sheet 02. The torque and elastic assumptions are in [stress tests](../verification/Stress-tests.pdf), pages 8–10.

## Component atlas

| Volume | Subsystem | CAD IDs | Drawing pages |
| --- | --- | ---: | ---: |
| [01 · Mounts](pdf/G20-Atlas-01.pdf) | Fixed frame and rover attachments | 189 | 47 |
| [02 · Feed](pdf/G20-Atlas-02.pdf) | Moving stages, guides and drives | 475 | 120 |
| [03 · Brake](pdf/G20-Atlas-03.pdf) | Reserve packs and captured nuts | 183 | 45 |
| [04 · Sampling](pdf/G20-Atlas-04.pdf) | Auger, tube, transfer and spoil hardware | 460 | 117 |
| [05 · Receiver A](pdf/G20-Atlas-05.pdf) | A-side weighing, sensing and latches | 292 | 78 |
| [06 · Receiver B](pdf/G20-Atlas-06.pdf) | B-side weighing, sensing and latches | 292 | 78 |
| [07 · Harness](pdf/G20-Atlas-07.pdf) | Wiring, isolation and service space | 61 | 26 |
| **Total** | **Seven drawing volumes** | **1,952** | **511** |

## Reading dimensions

- The atlas projects the G20 display meshes. The printed extents are taken from the nominal HOME assembly bounds. X, Y and Z refer to the assembly axes. For a rotated part, those extents can differ from the stock dimensions. Use the [native assembly](../engineering/G20-Drill.FCStd) to inspect features. Do not scale a print.
- U01 is the retained open auger mesh. Its volume and mass cannot be inferred from this drawing. SP70 and SP71 reserve cable space and belong to the SP05 gearmotor register line. Do not buy them as separate parts.
- The reference sheets omit some hidden features. Before making any part, establish its functional datums, tolerances, hole and thread specifications, fits, material grade, heat treatment, finish, inspection method and approval. The original rover is reference context. The part atlas covers the drill module.

[Mechanical review](../engineering/README.md) · [Open evidence register](../engineering/Bench-evidence.csv) · [Verification](../verification/README.md)

