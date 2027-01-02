# LOCO 300 · Two-stage rover drill

[![LOCO 300 installed on the rover. G20, 735 mm of feed, 300 mm target depth and a 24 V supply.](Assembly.png)](engineering/Team-guide.pdf)

**[Download the interactive 3D model](https://raw.githubusercontent.com/snopshot26/LOCO-300-Drill/5c5fe2e60b6e52d2210ae411b2a72ae73d4cdf48/verification/Offline-review.zip)** · **[Team guide](engineering/Team-guide.pdf)** · **[Drawing library](drawings/README.md)** · **[Stress tests](verification/Stress-tests.pdf)** · **[Parts list](Parts.csv)**

The drill retracts above the belly of the rover, extends through a **150 × 200 mm** opening and routes material to two removable receivers. G20 changes 16 parts in the four reserve brake packs. The design keeps the team's auger, tube and Maxon drive.

> [!WARNING]
> **G20 is a digital prototype for engineering review.** No hardware trials have been completed. With both main brakes ineffective and the drives still connected, slide 1 travels **4.95 mm** against a **3.50 mm** limit and keeps moving. Manufacturing, purchasing to this design, installation and powered use remain on hold.

## Explore the assembly

1. Extract [Offline-review.zip](verification/Offline-review.zip) and open **LOCO-G20.html** in a desktop browser. Drag to rotate, Shift-drag to pan and scroll to zoom. The viewer works offline.
2. Select **Drill**, **Brake** or **Receivers**. Move **Feed** through Home, Contact and 300 mm. Search for a part such as `H1LRotor` under **Parts**.
3. Open **Brake study** to inspect the two load histories at each operating point. For details outside the viewer, see the [verification report](verification/README.md).

[![CAD motion preview showing retraction, slide transfer, soil contact and the 300 mm target](engineering/Feed.gif)](engineering/README.md)

The first slide moves **365 mm**. The second adds **370 mm**. With an assumed loaded belly height of 358.51 mm, the tip touches level ground after 386.01 mm of feed. At 686.01 mm of feed the tip reaches 300 mm below grade. The first full cutting edge is then only 280.14 mm deep. At full stroke the tip and first full edge reach 348.99 and 329.13 mm respectively. These dimensions do not establish the origin of the collected soil.

| Open a working file | What it contains |
| --- | --- |
| [Rover with drill · FreeCAD](LOCO-300.FCStd) | Original rover reference, complete module and editable feed preview |
| [Drill only · FreeCAD](engineering/G20-Drill.FCStd) | Lighter assembly with the same 1,952 drill IDs |
| [STEP and auger STL](Drill-STEP.zip) | 1,949 STEP solids plus the retained open auger mesh at the same origin. Two service keepouts stay in the native model. |
| [Parts register](Parts.csv) · [Component index](drawings/pdf/AllComponents-index.csv) | 1,643 register rows linked to 1,952 IDs. Count quantities once per register row. |
| [Brake packs](engineering/Brake-packs.zip) · [Separate coupon](engineering/Journal-coupon.zip) | Four inspection assemblies and a separate lining study. The coupon is absent from the mounted drill. |

## Find the right PDF

The [drawing library](drawings/README.md) covers every drill ID. The atlas uses nominal dimensions for review. Manufacturing still requires controlled tolerances, datums, specifications and inspection plans.

| Team question | Document | Where to start |
| --- | --- | --- |
| How do the slides, auger, selector and scales work? | [Team guide](engineering/Team-guide.pdf) | Pages 4–11 for motion and material flow, 12–16 for protection, electronics and responsibilities |
| How do we mount it and where do parts meet? | [Assembly interfaces](drawings/Assembly-interfaces.pdf) | 11 A3 sheets with chassis views, ten mounting axes and the two material paths |
| Which drawing shows my part? | [Searchable drawing directory](drawings/pdf/G20-Atlas-00-Directory.pdf) | Find the CAD ID, then open its page in one of [seven volumes](drawings/README.md). Keep the PDFs together for local links. |
| How does the reserve brake work? | [Brake detail](drawings/Brake-detail.pdf) | 10 A3 sheets covering stack order, grooves, springs, nut capture and the separate coupon |
| What was tested and what failed? | [Stress tests](verification/Stress-tests.pdf) | Pages 3–7 for the reference model, 8–12 for margins, stress and unresolved faults |
| What should we measure before a build? | [Workshop review](engineering/Workshop-review.pdf) | 36 open checks and a fillable record on page 9. Track results in [Bench-evidence.csv](engineering/Bench-evidence.csv). |

## What changed in the brake

[![Exploded reserve brake showing the vented journal, retainer, grooved reaction plate, saddle rotor and pressure shoe](engineering/Brake.png)](drawings/Brake-detail.pdf)

A captured nut turns a separate reserve screw when a feed path is lost. Axial force closes one of two end packs on that stage. The new rotor has a **40 µm** saddle profile. Three working gaps total **51 µm** per pack. Grooves and radial outlets give oil an escape route. Actual friction, engagement delay and wear still need measurements. See the [mechanical review](engineering/README.md).

### Six reference conditions

Each row repeats the same 120 operating points with a constant load and a load reversal. All **1,440 numerical histories** reached 0.50 s. No acceptance threshold changed. Peak force and peak travel may occur in different cases.

| Condition at 2.5 µs | Pairs accepted | Peak reaction | Max travel |
| --- | ---: | ---: | ---: |
| Dry | 120 / 120 | 793.60 N | 1.376 mm |
| Oil on pack faces | 120 / 120 | 792.91 N | 1.377 mm |
| Oil on reserve interfaces | 120 / 120 | 810.07 N | 1.631 mm |
| Limited refill · 0.060 N·s | 120 / 120 | 807.82 N | 1.629 mm |
| Immediate refill · 0.060 N·s | 120 / 120 | 807.76 N | 1.629 mm |
| Immediate refill · 0.080 N·s | 120 / 120 | 806.57 N | 1.667 mm |

[![Heat map of the 120 immediate-refill cases at 0.080 newton seconds. Peak 806.57 N in case 80.](verification/Reactions.png)](verification/Brake-cases.csv)

The [G19 baseline](https://github.com/snopshot26/LOCO-300-Drill/tree/b8ece3fa76c35be66d7c25a08892f8a917482d14) passed 99/120 at immediate 0.060 N·s refill. The same old hardware model still passed 99 after the solver correction. Review the [case matrix](verification/Brake-cases.csv), [step study](verification/Summary.csv) and [reproduction files](verification/Evidence.zip).

### Limits that matter before building

- **Connected-drive power loss.** Only 152 of 306 histories met the separate criteria. The proposed extra brake is absent from CAD. Losing either reserve nut also defeats all 96 pairs that depend on it.
- **Oil and tolerances.** Two combined deviations fail at the reference journal setting. Two higher assumed capacities pass 3,360 paired evaluations. One additional moving-plate check reaches **847.92 N** against an 850 N limit. The 2.08 N margin has no allowance for measurement uncertainty.
- **Strength.** The rotor model reaches **283.83 MPa** during closure. Material yield, fatigue, torque and impact remain unqualified. The [limits sweep](verification/Limits20.csv) retains all 748 rejected pairs across 4,080 evaluations.
- **Rover fit.** Six adapters reach ten existing holes outside the specified window. The frame remains unchanged. The all-inside requirement is open. The loaded estimate of **18.34 kg** needs weighing and payload approval.

## Next decisions

1. **Mechanical and safety** — resolve independent retention for both stages and review a guarded fixture. Confirm acceptable mounting space and the frame load path.
2. **Drives and electrical** — identify the real Maxon and gearbox, set the 24 V branch limits, confirm the stop circuit and inspect the moving harness.
3. **Manufacturing and metrology** — measure stack force, clearances, journal drag, engagement time and oil behavior. Review specialist processes before releasing individual drawings.
4. **Science and controls** — demonstrate depth of origin, more than 100 g retained, receiver isolation, reliable latch feedback and 1 g weighing accuracy under rover conditions.
5. **Verification** — repeat the simulations using measured ranges, resolve the remaining failed cases and obtain an independent hardware review before any release.

[Mechanical review](engineering/README.md) · [Verification and failure cases](verification/README.md) · [Drawing library](drawings/README.md) · [Open evidence register](engineering/Bench-evidence.csv)

