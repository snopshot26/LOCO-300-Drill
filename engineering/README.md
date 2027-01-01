# Engineering guide

[Overview](../README.md) · [FreeCAD](../LOCO-300.FCStd) · [STEP + STL](../Drill-STEP.zip) · [Inventory](../Parts.csv) · [Verification](../verification/README.md)

![G18 brake, sample receivers and a longitudinal cutaway of the tube and auger.](Components.png)

Two successive feed stages carry the auger through the rover opening. The hopper and rake collect discharged soil, and two removable cartridges have separate weighing stations at HOME. The detail views isolate selected parts at different scales. The original tube remains intact in the CAD file.

> **G18 is on hold for design review.** The proposed load paths, sample transfer and weighing stations still require physical validation.

## Work with the CAD

1. Open [LOCO-300.FCStd](../LOCO-300.FCStd) in FreeCAD. The review copy was checked in version 26.3.
2. Select **90 | Original LOCO rover - reference only** and press **Space** to hide the chassis.
3. Select **00 | G18 travel preview | HOLD**. Under **Position**, change **Feed** to one of the values below.

| Feed | Review position |
| --- | --- |
| 0 mm | HOME, retracted |
| 365 mm | First stage complete |
| 686.01 mm | Tip about 300 mm below the assumed ground plane |
| 735 mm | Full geometric extension, 365 + 370 mm |

Return Feed to zero before saving. This control previews geometry. Depth depends on the assumed 358.51 mm belly height and level ground.

For other CAD tools, extract [Drill-STEP.zip](../Drill-STEP.zip). Import its STEP and auger STL in millimetres at the same origin. The STEP contains 1,931 solids. U01 is an open mesh, and SP70/SP71 terminal envelopes appear only in FreeCAD.

## Mechanical interfaces

Match the **CAD IDs** in [Parts.csv](../Parts.csv) to each object's **Number** in the **Engineering** or **LOCO** property group. Read **Route**, **MaterialHint** and **Disposition** alongside the geometry.

| Assembly | Parts to inspect | Review focus |
| --- | --- | --- |
| Feed screw and nut | F101/F112, F201/F212 | Match lead, confirm nut flats, preload and support access. |
| Reserve screw and nut | H1Spindle/H1LeadNut, H2Spindle/H2LeadNut | Tr6×3(P1) study. Confirm retention in both axial directions and braking. |
| Rover mounting | MBL/MBR, MFL/MFR, MRL/MRR | Adapters and rails reach ten existing holes. The brackets extend beyond the 150 × 200 mm opening. |
| Soil path | U01/U02, E01, SP03, D03 | Confirm the reused 26/22 × 220 mm tube, auger fit, hopper clearance and transfer. |
| Cartridges and weighing | CA01/CB01, CA20/CB20 | Inspect receiver seating and TAL221 load-cell envelopes. Verify release, sealing and ±1 g performance. |
| Drives and power | U31, F1DB/F2DB, N10/N11/N20/N21 | Identify the Maxon variant and gearbox. Confirm feed drives, cable routing and the 24 V branch budget. |

## Read the inventory

The inventory has **1,705 rows covering 1,934 unique CAD IDs**. Every row has Quantity **1** in its stated Unit. A grouped drive or kit can cover several CAD objects. Count the row once when planning that item.

| Supply route | Rows | Supply route | Rows | Supply route | Rows |
| --- | ---: | --- | ---: | --- | ---: |
| SPECIAL | 607 | BUY | 565 | MAKE | 284 |
| RESERVE | 123 | FINISH | 52 | PROCESS | 45 |
| KIT | 24 | REUSE | 3 | PRINT | 2 |

The existing auger, tube and Maxon drive account for the three REUSE entries. PRINT covers the E01 hopper in PETG and the D03 chute in PA. Materials, processes and purchased variants still need confirmation. The inventory is on hold for procurement.

## Mass planning

| Basis | Mass | What the number means |
| --- | ---: | --- |
| Inventory subtotal | 15.639 kg | Sum of populated estimates. U01 and U02 are blank. WB02, WH00 and WB37 are zero. |
| Target assembly | 17.262 kg | Includes planning allowances for unresolved and grouped hardware. |
| Loaded case | 18.337 kg | Adds 1.075 kg of assumed soil to the target assembly. |

The loaded case assumes a combined soil load across the sampling system. It cannot establish how much material a receiver will retain. Stage 1 moving mass already includes stage 2. Confirm the final mass and centre of gravity on the assembled hardware before comparing against the rover payload limit.
