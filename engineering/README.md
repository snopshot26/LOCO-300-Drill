# LOCO 300 engineering guide

[Overview](../README.md) · [FreeCAD](../LOCO-300.FCStd) · [STEP + STL](../Drill-STEP.zip) · [Parts](../Parts.csv) · [Verification](../verification/README.md)

![Retracted drill, lower reserve brake, removable receivers with weighing stations and a longitudinal section of the auger inside the existing tube.](Components.png)

The original auger, tube and Maxon drive remain in the design. Each feed stage has a drive screw and a separate reserve screw. The first slide carries the second, including the tool and sample mechanism. Views use different scales. The cutaway exposes the auger for review.

> [!WARNING]
> **Design review only.** The brake loses control in 21 immediate-rewet cases. Independent arrest, sensor fault handling and structural capacity remain open. Keep fabrication, procurement, installation and power on hold.

## Inspect the motion

1. Open [LOCO-300.FCStd](../LOCO-300.FCStd) in FreeCAD. The review file was checked in FreeCAD 26.3.
2. To isolate the drill, select **90 | Original LOCO rover - reference only** and press **Space**.
3. Select **00 | G19 feed preview | Engineering review**. In **Position**, edit **Feed**. Use the positions below to inspect the two slides.
4. Return **Feed** to zero before saving a working copy.

| Feed | First slide | Second slide | Tip position |
| ---: | ---: | ---: | --- |
| 0 mm | 0 mm | 0 mm | 27.50 mm above the belly |
| 365 mm | 365 mm | 0 mm | 21.01 mm above the soil plane |
| 386.01 mm | 365 mm | 21.01 mm | Surface contact |
| 686.01 mm | 365 mm | 321.01 mm | 300 mm below the surface |
| 735 mm | 365 mm | 370 mm | 348.99 mm below the surface |

The ground plane assumes 358.51 mm clearance under a level chassis. The preview sets slide positions only. It does not simulate soil cutting, gear motion or loaded deflection.

For SOLIDWORKS or another CAD system, extract [Drill-STEP.zip](../Drill-STEP.zip). Open **LOCO-300-Drill.step** and add **U01-Drill-Auger.stl** at the same origin in millimetres. The STEP carries 1,949 solids at HOME. U01 is an open mesh. Two terminal envelopes, SP70 and SP71, and the rover reference remain in FreeCAD.

## Mechanical interfaces

Match **CAD IDs** in [Parts.csv](../Parts.csv) to the **Number** property under **Engineering** or **LOCO** in FreeCAD. Inspect **Route**, **MaterialHint** and **Disposition** where present.

| Subsystem | IDs | Question for review |
| --- | --- | --- |
| Chassis | MBL, MBR, MFL, MFR, MRL, MRR | The moving tool uses the 150 × 200 mm opening. Can the surrounding volume accept the adapters that reach ten existing holes beyond its edges? |
| Feed | F101/F112, F201/F212 | Do the screw leads, nut flats, supports and access match the chosen drives? |
| Reserve | H1Spindle/H1LeadNut, H2Spindle/H2LeadNut | Can the Tr6×3(P1) nuts retain the carriage in both axial directions at the assumed play? |
| Soil transfer | U01, U02, E01, SP03, D03 | Can the auger and Ø26/22 × 220 mm tube deliver material through the hopper, rake and chute without fallback or mixing? |
| Receivers | CA01/CB01, CA20/CB20 | Do the cassettes seal independently and transfer their full weight to the TAL221 stations at HOME? |
| Power | U31, F1DB/F2DB, N10/N11/N20/N21 | Which Maxon motor and gearbox are installed, and how much current is available on the 24 V branch? |

The chassis model is unchanged. **The mounting brackets extend outside the requested opening.** Team approval of the interface and a physical fit check remain open. The sample goals of more than 100 g from deep soil and ±1 g weighing accuracy also remain open.

## Reserve brake

![H1 lower pack exploded along the shaft. The journal, retainer, tabbed plate, splined rotor and pressure shoe are shown with their CAD IDs.](Brake.png)

If the primary load path is lost, motion of a captured nut can backdrive the reserve screw. Axial movement takes up the clearance at one end. The journal and splined rotor turn with the screw. The tabbed reaction plate and shoe transfer braking torque to the support. Reversing the load brings the opposite pack into play.

| Feature | G19 model | Review concern |
| --- | --- | --- |
| Four end packs | Three friction interfaces per end, 4.50 mm effective radius | The 0.075 mm total gap per end assumes three nominal 0.025 mm gaps. The floating parts can redistribute them. |
| Spring stacks | 24 / 24 discs on stage 1, 21 / 15 on stage 2 | Groups of three in parallel, with 8 / 8 and 7 / 5 groups in series. The model starts at 20% of reference deflection. |
| Drainage | Seven annular grooves and 24 radial channels per grooved face, 0.14 mm wide × 0.10 mm deep | Six axial ports and six radial ports per pack. The passages and thin covers need manufacturing and strength checks. |
| Nut retention | H1NutCap and H2NutCap, two M2.5 fasteners per cap | The model allows 0.020 mm total nut lost motion and 0.0072 mm equivalent reversal play in the coupling. Actual fits remain unknown. |
| Working land | 22.905 mm² at each of 12 interfaces | The 850 N calculation gives 37.11 MPa mean pressure. Local edge and key stresses can be much higher. |

The [brake review](../verification/README.md#failure-sensitivity) identifies the load cases that still fail. The model takes no credit for an additional independent brake.

## Parts and mass

The register has **1,643 rows covering 1,952 CAD IDs exactly once**. The fixed frame has 301 IDs, the first slide 551 and the second 1,100. G19 replaces 105 objects and adds 18. Grouping the 84 disc springs into four rows reduces the line count.

| Route | Rows | Route | Rows | Route | Rows |
| --- | ---: | --- | ---: | --- | ---: |
| SPECIAL | 602 | BUY | 489 | MAKE | 303 |
| RESERVE | 123 | FINISH | 52 | PROCESS | 45 |
| KIT | 24 | REUSE | 3 | PRINT | 2 |

Use **Quantity × Estimated mass (g)**. A kit may cover several IDs and counts once per listed unit. Disc spring rows give mass per piece. PRINT covers the E01 hopper and D03 chute. Material, supplier and process choices remain provisional.

| Basis | Mass | Contents |
| --- | ---: | --- |
| Register subtotal | 15.644 kg | U01 and U02 have blank masses. WB02, WH00 and WB37 have zero placeholders. |
| Planning estimate | 17.266 kg | Includes allowances for unresolved items |
| Loaded reference | 18.341 kg | Adds 1.075 kg of assumed soil distributed across the system |

The loaded moving masses are **12.265 kg** for stage 1 and **5.986 kg** for stage 2. The first already includes the second. The rover’s payload limit, centre of gravity and actual retained sample mass require measurement.

## Drive trade-off

The stronger rail drag increases the modeled sliding work over six feed phases from 36.61 J to **61.50 J**. At an assumed 20 V at the drive, 70 °C and a 0.70 A winding limit, the loaded reference meets six of six feed calculations and peaks at **0.673 A**. At 0.65 A, three phases fail. The 17.0 / 8.5 kg moving-mass case also misses three phases at 0.70 A.

Winding current describes the modeled feed motor. Sizing the battery branch still requires the actual motor and gearbox data, simultaneous loads, losses, thermal duty and the rover’s current limit.
