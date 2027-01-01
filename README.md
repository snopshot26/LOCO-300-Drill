![LOCO 300 two-stage rover drill mounted in the original chassis. G18 design for 735 mm of travel, a 300 mm depth target and a 24 V supply.](Assembly.png)

[**FreeCAD assembly**](LOCO-300.FCStd) · [**STEP + STL**](Drill-STEP.zip) · [**Parts list**](Parts.csv) · [**Engineering guide**](engineering/README.md) · [**Verification**](verification/README.md)

The LOCO 300 drill retracts above the rover’s underside for driving. Two feed stages lower the original auger through the chassis. A hopper and rake route soil to two removable sample receivers, each with a weighing station at home.

> [!WARNING]
> **G18 is a digital prototype for design review.** The emergency brake failed all 120 cases in each simulated oil condition. Fabrication, powered operation and installation remain on hold. No hardware tests have been completed.

## From transport to drilling depth

![Animated CAD side view. The outer slide moves 365 mm, then the inner carriage travels up to 370 mm. The soil surface is 358.51 mm below the belly.](engineering/Feed.gif)

The auger starts **27.50 mm above the belly**. With 358.51 mm of ground clearance, the first 386.01 mm of travel bring its tip to the surface. A feed of **686.01 mm** places the tip 300 mm below that plane. The preview shows geometry only. Sample origin and recovery still need testing.

| Design quantity | G18 value | Basis |
| --- | ---: | --- |
| Body opening | 150 × 200 mm | Adapters reach ten existing holes beyond the opening |
| Lowest cutter clearance in transport | 18.56 mm | Above the belly in the home position |
| Maximum tip depth | 348.99 mm | Full travel on the assumed level surface |
| Estimated drill mass | 17.26 kg | Planning estimate before soil |
| Estimated loaded mass | 18.34 kg | Includes 1.075 kg assumed soil |

## Review the assembly

| Open | What to inspect |
| --- | --- |
| [FreeCAD model](LOCO-300.FCStd) | The complete rover and **1,934 drill components**. Change **Feed** in **00 \| G18 travel preview \| HOLD** to inspect movement. |
| [Exchange package](Drill-STEP.zip) | **1,931 STEP solids** and the original auger mesh for SOLIDWORKS. Import both in millimetres at the same origin. |
| [Parts inventory](Parts.csv) | **1,705 entries** linked to the CAD tree by component ID. Includes grouped hardware and purchased assemblies. |
| [Engineering guide](engineering/README.md) | Assembly views, CAD controls, manufacturing routes and mass assumptions. |
| [Verification report](verification/README.md) | Reaction map, test conditions, numerical limits and unresolved cassette faults. |

## Emergency brake results

The same 120 failure cases were simulated under three friction conditions. Each case must pass both a steady load and a load reversal.

| Condition | Cases accepted | Histories ending at the travel cutoff |
| --- | ---: | ---: |
| Dry | 120 / 120 | 0 / 240 |
| Oil on the brake faces | 0 / 120 | 207 / 240 |
| Wider oil contamination | 0 / 120 | 234 / 240 |

**8 mm is the simulation cutoff.** Stopping distance remains unknown for interrupted runs. [Inspect the 120 cases](verification/Brake-cases.csv) or [review the acceptance criteria](verification/README.md#acceptance-gates).

The next design review must resolve emergency arrest and cassette sensing. Hardware qualification also requires the actual Maxon and gearbox, available branch current, chassis payload, sample retention and weighing accuracy.
