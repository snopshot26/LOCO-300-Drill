![LOCO 300 on the rover. G19 two-stage science drill, 735 mm of feed travel, 300 mm target depth and 24 V supply.](Assembly.png)

[**Offline 3D viewer**](verification/Offline-review.zip) · [**FreeCAD assembly**](LOCO-300.FCStd) · [**STEP + STL**](Drill-STEP.zip) · [**Parts list**](Parts.csv) · [**Engineering guide**](engineering/README.md) · [**Verification**](verification/README.md)

LOCO 300 carries a soil auger above the rover’s belly during transport. Two slides lower it through the chassis opening. The tube guides soil up the auger to a hopper, where a rake directs the sample into one of two removable receivers. Each receiver has a weighing station at the retracted position.

> [!WARNING]
> **G19 is a digital prototype. Fabrication, installation and powered operation remain on hold.** With immediate oil replenishment, the reserve brake failed 21 of 120 cases at the reference step and 16 at every step tested. The cassette sensors also gave four false permissive indications in a separate logic check. No hardware tests have been completed.

## From transport to 300 mm depth

![CAD animation of the outer slide extending 365 mm and the inner carriage extending another 370 mm. The auger retracts above the belly.](engineering/Feed.gif)

The tip starts **27.50 mm above the belly**. With the belly 358.51 mm above level soil, contact occurs at **386.01 mm** of feed. Another 300 mm puts the tip at the design depth. The animation shows the geometry. Sample depth of origin and recovered mass still need measurement.

| Geometric check | G19 | Design basis |
| --- | ---: | --- |
| Chassis opening | 150 × 200 mm | Adapters reach ten existing holes outside the opening |
| Lowest cutter clearance at HOME | 18.56 mm | Measured above the belly in CAD |
| Feed at target depth | 686.01 mm | First slide 365 mm, second slide 321.01 mm |
| Maximum tip depth | 348.99 mm | Full feed at the assumed ground height |
| Planned mass before soil | 17.27 kg | Allowances included, payload limit open |
| Loaded model mass | 18.34 kg | Assumes 1.075 kg of soil across the system |

## Open the assembly

**No CAD software required for a first look.** Extract the [offline review kit](verification/Offline-review.zip) and open **LOCO-G19.html**. Drag to rotate, scroll to zoom and click a part to isolate it. The browser uses local data only. The 3D preview requires WebGL 2.

| File | What to look for |
| --- | --- |
| [Offline review kit](verification/Offline-review.zip) | Rotate the model, search by ID and select any of 120 cases. Includes optional source code to replay the calculations. |
| [FreeCAD model](LOCO-300.FCStd) | Full rover reference and **1,952 drill components**. Change **Feed** in the G19 preview to inspect the motion. |
| [STEP and auger STL](Drill-STEP.zip) | **1,949 solids** and the original auger mesh. Import both files at the same origin in millimetres. |
| [Parts register](Parts.csv) | **1,643 entries** covering every drill ID, with quantities, materials and supply routes. |
| [Engineering guide](engineering/README.md) | Section views, brake components, CAD controls, mass and drive assumptions. |
| [Verification report](verification/README.md) | Reaction map, load histories, numerical sensitivity and unresolved failures. |

## What changed in G19

Each reserve screw now has a three-interface brake pack at each end. Grooved faces and drain ports give trapped oil a path out. The new geometry also changes spring loading, nut retention and rail drag. See the [exploded view and load path](engineering/README.md#reserve-brake).

The [G18 baseline](https://github.com/snopshot26/LOCO-300-Drill/tree/97322d3f1273dc1a71a248b8b8784b8b4af1af7f) failed all 120 cases in each oil condition. The G19 result depends on how quickly the oil returns.

| Simulation at 2.5 µs steps | Cases meeting every criterion | Histories cut short |
| --- | ---: | ---: |
| Dry | 120 / 120 | 0 / 240 |
| Oil on brake faces | 120 / 120 | 0 / 240 |
| Oil on faces, threads, rails and journals | 120 / 120 | 0 / 240 |
| Wider contamination with limited oil replenishment | 120 / 120 | 0 / 240 |
| Wider contamination with immediate oil replenishment | **99 / 120** | **42 / 240** |

Each case includes a steady load and a load reversal. **8 mm is a simulation cutoff.** The final stopping distance of interrupted runs is unknown. [Five integration steps](verification/README.md#time-step-sensitivity) show that peak loads remain sensitive to the calculation interval.

[Explore all 120 cases](verification/Brake-cases.csv) · [Read the acceptance criteria](verification/README.md#acceptance-gates) · [Review the outstanding decisions](verification/README.md#release-decisions)
