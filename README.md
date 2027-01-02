# LOCO 300 · Two-stage rover drill

**G21-C · Engineering prototype · 02 Jan 2027**  
735 mm total feed · 300 mm target depth · 24 V nominal · 16.55 kg estimated with a 125 g sample

**[Rover assembly](https://raw.githubusercontent.com/snopshot26/LOCO-300-Drill/main/G21-C-Rover.FCStd)** · **[Drill only](https://raw.githubusercontent.com/snopshot26/LOCO-300-Drill/main/G21-C.FCStd)** · **[STEP and engineering files](https://raw.githubusercontent.com/snopshot26/LOCO-300-Drill/main/Engineering.zip)** · [Illustrated review](G21-C.pdf) · [Parts register](Parts.csv) · [Detached fit samples](G21-C-Fit.zip)

> [!WARNING]
> **Manufacturing hold.** Zero physical trials. Review the design and inspect detached samples only. Do not drill the chassis, suspend hardware or power the assembly from this revision.

<img src="Workshop/Shoes.png" width="35%" alt="Twin rails with four capture ears"> <img src="Workshop/Stack.png" width="24%" alt="Exploded six-rotor brake stack"> <img src="Workshop/Wiper.png" width="30%" alt="Shaft wiper and shroud">

## Open the model

Download either native file directly. Open **G21-C-Rover.FCStd** in FreeCAD for the installation or **G21-C.FCStd** for the drill alone. In a working copy change Feed on the preview object to inspect motion. For neutral exchange load the STEP and U01 auger STL from Engineering.zip → Exchange together in millimetres at the original origin.

For a complete local copy, extract **Engineering.zip** and place both FCStd files in the resulting **LOCO-300-G21-C** folder alongside Check.py. The archive includes the design review, inspection sheets, CAD, simulation inputs, solvers and results. Run `python3 -B Check.py` after running `sha256sum -c SHA256SUMS` inside that folder to audit the saved records. The CAD rebuild scripts depend on the original development workspace.

## What changed

- **Mounting.** Four integral ears land on the 2 mm floor. Four underside screws restrain lift. The opening remains 150 × 200 mm. The ears require an extra 10 mm on each side. The rover model includes four proposed holes. Only 2 mm of sheet remains between each seat rim and the opening.
- **Braking.** Each screw carries six rotors and twelve friction faces. An inlet wiper, drain galleries, shroud and insulated lead gland divert contamination. Actual sealing and release performance remain unverified.
- **Sampling.** A single receiver and reject route retain the original auger and tube. The two-sample mission, 300 mm soil penetration, sample recovery and weighing accuracy remain open.

## Power loss with intact shafts

[Six cases at μ = 0.05](Tests/Power/Mu005.csv) · [Timing and clamp sensitivity](Validation/Sensitivity.csv) · [All numerical groups](Tests/Summary.csv)

The model covers loss of either main brake or both, empty and loaded. The baseline uses 98.63 N clamp force and a 5 ms torque rise after a 50 ms delay. At μ = 0.05 each supplemental brake supplies an assumed 0.562 N·m. The simulation credits no improvement in friction from the shroud.

| Friction | Clamp | Delay | Passed | Peak reaction |
|---|---:|---:|---:|---:|
| 0.25 | 100% | 50 ms | 6/6 | 462.42 N |
| 0.08 | 100% | 50 ms | 6/6 | 672.89 N |
| **0.05** | **100%** | **50 ms** | **6/6** | **769.40 N** |
| 0.05 | 80% | 75 ms | 2/6 | 851.08 N |
| 0.05 | 100% | 100 ms | 0/6 | 856.27 N |
| 0.03 | 100% | 50 ms | 0/6 | 864.79 N |

The 850 N threshold is an internal calculation criterion. The separate reserve study passed 120 paired motion and force checks in each of 16 groups. Some near-balanced cases settled without [confirmed engagement](Tests/Contact.csv). The drive study passed 72 feed checks under assumed motor data.

## Before fabrication

1. Inspect the detached rails and floor strips. Review edge tear-out, pull-through, vibration and fastener retention with the chassis team.
2. Verify the 25 µm average release gap per face, guide loads, spring fatigue, coil force and independent electrical control.
3. Measure delay, contaminated torque and clamping force on a guarded fixture after engineering review. Repeat the calculations with measured ranges.
4. Confirm motor and gearbox identity, branch current and payload budget before rover integration.

## Earlier design

[Archived G20 project](G20/README.md) · [Original G20 commit](https://github.com/snopshot26/LOCO-300-Drill/tree/5c5fe2e60b6e52d2210ae411b2a72ae73d4cdf48)

<details>
<summary>G20 feed animation · historical geometry</summary>

![G20 feed motion before the G21-C changes](G20/engineering/Feed.gif)

</details>
