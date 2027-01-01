# LOCO 300 | Two-stage rover drill

**G18 · Mechanical design review · Build on hold**

The drill retracts above the underside of the rover for driving. Two feed stages lower the auger through the chassis opening. A hopper routes soil into two sample cassettes with separate weighing stations in the home position.

> The emergency brake failed every simulated oil-contamination case. Keep this assembly off the rover and unpowered. No physical tests have been performed.

![LOCO rover with the drill retracted](Assembly.png)

## Open the model

| File | Use |
| --- | --- |
| [LOCO-300.FCStd](LOCO-300.FCStd) | Complete FreeCAD assembly with the rover, the original auger mesh and a travel preview. Tested in FreeCAD 26.3. |
| [Drill-STEP.zip](Drill-STEP.zip) | Static drill for SOLIDWORKS and other CAD tools. Extract both files and import the STEP and STL in millimetres at the same origin. |
| [Parts.csv](Parts.csv) | 1,705 inventory entries covering 1,934 drill components. Use the CAD IDs to locate each part. Blank masses are unknown. Procurement is on hold. |

In FreeCAD, select **90 | Original LOCO rover - reference only** and press Space to hide the chassis. Select **00 | G18 travel preview | HOLD** and edit **Feed** under **Position**. Set it back to zero before saving.

| Feed | Position |
| ---: | --- |
| 0 mm | Retracted. The cutter clears the underside by 18.56 mm. |
| 365 mm | End of the first stage |
| 686.01 mm | Auger tip about 300 mm below the assumed ground plane |
| 735 mm | Full extension. The second stage adds 370 mm. |

The reference belly height is 358.51 mm. Maximum geometric tip depth is 348.99 mm on level ground. Actual sample depth and recovery remain unverified. The preview moves geometry only.

The STEP contains 1,931 solids. U01 is the original open STL mesh and cannot provide a reliable solid volume. Two cable terminal envelopes, SP70 and SP71, appear only in FreeCAD.

## What still needs proof

- **Emergency arrest.** In the same 120 simulated feed failures, the dry model passed 120, oil on the brake faces passed 0, and wider oil contamination passed 0. Each case includes a steady load and a reversal. The 8 mm simulation cutoff is not a stopping distance. The design needs a revised arrest mechanism and independent, guarded testing.
- **Rover fit.** The main body fits the 150 × 200 mm opening. The adapters reach beyond it to ten existing chassis holes. Check the actual clearances, mounts and load path.
- **Drive and payload.** Confirm the Maxon motor and gearbox, 24 V branch current limit, installed mass and allowable payload.
- **Sampling.** Verify the 26/22 × 220 mm tube and auger on the actual parts. Resolve four false-ready latch indications and test soil transfer, sample separation, sealing and weighing to ±1 g.
