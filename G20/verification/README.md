# Reserve arrest · G20 numerical verification

[Project](../README.md) · [Stress tests PDF](Stress-tests.pdf) · [120 cases](Brake-cases.csv) · [Summary](Summary.csv) · [Offline viewer](Offline-review.zip) · [Evidence and replay](Evidence.zip)

**Hardware status — HOLD.** All 120 pairs pass each of six reference conditions for the modeled loss of a drive path. A different fault with a connected drive still causes runaway motion. The calculations do not demonstrate a safe stop after arbitrary oil ingress.

## Reference results

| Condition at 2.5 µs | Accepted pairs | Incomplete histories | Peak reaction N | Maximum observed travel mm |
| --- | ---: | ---: | ---: | ---: |
| Dry | 120 / 120 | 0 | 793.60 | 1.376 |
| Oil on pack faces | 120 / 120 | 0 | 792.91 | 1.377 |
| Oil on modeled reserve interfaces | 120 / 120 | 0 | 810.07 | 1.631 |
| Limited refill, 0.060 N·s | 120 / 120 | 0 | 807.82 | 1.629 |
| Immediate refill, 0.060 N·s | 120 / 120 | 0 | 807.76 | 1.629 |
| Immediate refill, 0.080 N·s | 120 / 120 | 0 | 806.57 | 1.667 |

**Baseline comparison.** [G19 published review](https://github.com/snopshot26/LOCO-300-Drill/tree/b8ece3fa76c35be66d7c25a08892f8a917482d14) accepted 99/120 at 0.060 N·s with 42 histories interrupted. A correction splits a kinetic stop and possible reverse motion within one step before deciding whether static friction holds. Repeating the old geometry with this correction still gave 99/120 with 40 interruptions. G20 changes the pack, compliance and inertia. The improvement cannot be attributed solely to the solver correction. The identical case definitions and acceptance criteria were retained.

[![Peak forces in the 120 adverse refill cases](Reactions.png)](Brake-cases.csv)

## How to check a result

1. Extract [Evidence.zip](Evidence.zip) to a clean folder. Start with `README.md`. Report paths below are relative to `Review/verification` unless they begin with `Checks` or `Review`.
2. For the reference matrix, follow `Review/verification/Replay/README.md`. A Linux workstation with Python 3 and a C compiler can run both checks offline.
3. Look up `Checks/Runs.csv` and `Checks/Raw-pairs.zip` to inspect a sensitivity or rejected case. `Checks/README.md` explains the full calculation commands. The retained-drive and alternate studies have separate methods and result files.

## The 120 keys

Mask 1 means loss of the S1 drive path, mask 2 means S2 and mask 3 means both. An inactive stage is constrained. There are eight external loads in N, −200, −130, −100, −66, 0, 100, 200 and 300. Positive acts down in addition to gravity. Each active coordinate starts at −10.3, 0 or +10.3 mm/s. The key count is 8 × (3 + 3 + 9) = 120.

Each pair contains two 0.50 s histories. One keeps the initial load. The other steps to −200 N at 0.20 s and +300 N at 0.25 s. Every pair must satisfy all gates on both histories. The full reference run covers 1,440 histories. Each peak is the maximum screened reaction on any individual path over the pair. Unrelated peaks are never added.

| Gate | Required result |
| --- | --- |
| Complete | Both histories reach their horizon. Crossing the 8 mm numerical cutoff is a failure. An incomplete run gives no final stopping distance. |
| Path | Peak ≤850 N, positive travel margin, spring compression within the 75% reference limit and no premature termination. Downward limits S1 3.5 mm, S2 7.5 mm. Upward 3.5 mm each. |
| Quiet | Last motion and axial threshold crossings at or before 0.48 s. |
| Still | Late peak speed below 0.02 mm/s and drift below 0.01 mm. The observation begins at 0.18 s for the steady history and 0.46 s for reversal. |
| Balance | Final support and actuator residuals below 0.1 N, axial and lead-equivalent spin speeds below 0.02 mm/s and reserve at least −0.01 N equivalent. |

The inherited Contact marker is diagnostic. It does not add an acceptance gate. Quiet alone can be true on a truncated run. Always check completion and the full decision. Raw sensitivity files retain partial maxima for failed histories. Only completed pairs have a reported travel in the interactive reference.

### Assumptions with the largest influence

| Parameter | Dry | OilSeat | OilSystem and replenished variants |
| --- | ---: | ---: | ---: |
| Sliding / static face friction | 0.18 / 0.20 | 0.035 / 0.045 | 0.035 / 0.045 |
| Thread friction | 0.100 | 0.100 | 0.065 |
| S1 / S2 rail friction limits, N | 60 / 24 | 60 / 24 | 25.714 / 9.6 |
| Lower journal, N equivalent per stage | 3.2 | 3.2 | 0.8 |

Exact inputs (`Checks/Loads/FinalInputs.csv`) include 7,000 N/mm seat stiffness, 8,000 N/mm nut stiffness, the spring curves, masses and inertias. The radial journal contribution starts after an assumed 15 ms and rises over 2 ms. In the film variants the model withholds pack friction until normal-force impulse reaches the specified threshold. It gives no benefit from fluid torque. Immediate refill resets that surface after separation. Limited refill removes at most 5.4923 N·s per second of separation. The model has no fully coupled lubrication or temperature solution.

The drainage calculation (`Review/engineering/Oil-path/README.md`) gives 0.063918 N·s nominal and 0.076072 N·s for the widest selected witness under its fluid and outlet assumptions. The 0.060 benchmark is below the nominal estimate. The 0.080 challenge exceeds these three selected estimates. Oil viscosity, entry, clogging, air, phase and wear can change the result. A separate 0.100 witness fails two pairs.

## Independent checks and resolution

- **Repeatability.** A second runner reproduced all 9,360 exported comparisons, including identifying fields and release labels. Standard (`Replay/Standard.verification.json`) and adverse (`Replay/Adverse.verification.json`) logs use the same governing equations.
- **Step sensitivity.** All six steps (`Refinement-cases.csv`) from 10 through 0.3125 µs preserve every decision in each of the three film conditions. Peak values do vary. Between 0.625 and 0.3125 µs the largest adverse case change is 62.85 N and 0.295 mm in case 84. Four finer integrations (`Refine84.csv`) down to 0.01953125 µs keep that case accepted. Avoid interpreting decision stability as convergence of all peaks. See differences (`Convergence.csv`).
- **Moving plates.** A second formulation gives each rotor and stator axial inertia. It shares normal force across three contacts conservatively, takes the smallest simultaneous contact for friction and adds a one-sided retainer. A middle-face interpolation error in preliminary tests was corrected. The force regression (`SplitCheck.csv`) recovers the single-rotor law for each of 8, 7 and 5 series groups at 10,905 points. Obsolete runs are excluded.
- **Floating sensitivity.** [16 full runs](Floating-summary.csv) all accept 120/120, including both gap biases and contact damping 0.003, 0.006, 0.020 and 0.040 in model units. The two bias cases redistribute gaps without imposing full gravity seating. The worst peak of this set is 837.96 N. The late gates track carriage, spindle and lead rotation. Separate instrumentation (`Plate-motion/README.md`) checks plate speeds in 32 selected histories, including offset retainer contact. These are sampled observations only. [Additional floating checks](FloatMargin20.csv) repeat the narrow-margin condition at finer steps and test selected journal variants.

## Where the brake still fails

| [Independent perturbation](Limits20.csv) | Accepted / 120 | Implication |
| --- | ---: | --- |
| No journal drag | 21 | Engagement timing and actual wet torque must be measured |
| No friction at the faces | 0 | Complete loss of traction defeats this mechanism |
| Only one effective face | 0 | The three interfaces require simultaneous support |
| Reserve nut lost on either one stage | 24 | The accepted cases do not exercise the failed stage. None of the 96 applicable cases arrest successfully |
| Both reserve nuts lost | 0 | An independent load path is still required |
| Spring curve ×0.90 | 114 | Six failures, 931.32 N peak |
| Immediate refill 0.100 N·s | 118 | Four histories reach the cutoff |
| Heavy 17.0 / 8.5 kg moving masses | 72 | The loaded design result cannot be used for arbitrary payloads |

The spring sensitivity (`Springs20.csv`) extends a one-point supplier deviation to a whole force curve as a hypothetical screen. It is not a supplier tolerance for assembled packs. At 0.080 N·s the 0.925 and 1.25 multipliers give 118 and 108 accepted pairs. The 0.975 and 1.025 points both pass. Measure actual stacks over their full working range. See the [SPIROL disc spring guide](https://www.spirol.com/assets/files/dsc-disc-spring-design-guide-us.pdf#page=11).

The 34 input sets in Limits20.csv retain all 748 rejected pairs among 4,080 evaluations. They include deliberately failed mechanisms. Their proportions do not describe field reliability.

### Combined deviations

The L/H suffix denotes three factors in order. Spring scale is 0.975/1.025, total end gap is 0.045/0.057 mm and nut half-lash is 0.005/0.015 mm. All eight use face sliding/static 0.030/0.035, thread 0.055 and immediate 0.080 N·s rewet. Case 12 fails in four combinations with 0.4 N journal action (`Corners20.csv`) and two with 0.8 N (`Journal20.csv`). See the finer repeat (`Corner-recheck/README.md`).

[Journal candidates](Window20.csv) retain the same histories, timing and friction-circle reduction. J12 and J16 label 1.2 and 1.6 N equivalent wet capacity. The Dry and OilSeat trials assume four times the corresponding wet capacity. The journal note (`Review/engineering/Journal/README.md`) converts these inputs to torques and spring demands. The reference matrix in the viewer remains the original 0.8 N wet design. Hardware and continuous tolerance limits are unqualified.

The two assumed capacities each pass all eight combined points and all six reference conditions, giving 3,360 accepted pairs across 28 full matrices. This completes the wider sweep requested in the earlier case 12 note. No hardware or production tolerance is inferred from those points.

### A small force margin

For the floating model at 1.2 N equivalent, J12HHH combines the upper spring, gap and lash inputs with the adverse wet setting. At 1.25 µs the peak is 847.218 N. [Two extra full runs](Guard20.csv) give 847.922 N at 0.625 µs and 846.886 N at 0.3125 µs. All 120 pairs pass at each step. The lowest remaining headroom for that point is **2.08 N**. It leaves no established allowance for model, measurement, wear or manufacturing uncertainty.

## Different fault — power loss with the drive still connected

The retained-drive campaign (`Power-loss/Report.md`) completed 306 histories. Across the five retained-drive groups, 152 met the criteria and 154 failed. These counts include repeated controls and refinements. With zero credited main braking torque, the ERC reference descends **4.948 mm on S1 and 5.031 mm on S2** by 0.55 s and remains in motion. A working brake on one drive cannot guarantee arrest of the other. A passive shunt alone does not close the fault set. Three hundred sixty-two numerical refinement comparisons passed, while a stricter adapter check retained 26 vibration discrepancies out of 160 comparisons.

The alternate torque study (`Alternate/MiniReport.md`) covers one failed primary and a surviving brake. At the higher assumed efficiency and inertia, a hypothetical separate 0.90 N·m dynamic brake starts after 50 ms and rises over 5 ms. The surviving main brake delivers 0.90 N·m starting after 15 ms and rising over 2 ms. Four selected fine cases pass. The auxiliary device is absent from CAD. It does not solve a broken shaft, a missing reserve nut or common oil contamination. The study records all three unresolved refinement differences among 408 checks.

The [Kendrion 86 61104H00-0022](https://www.kendrion.com/en/productfinder/group/product/brakes/86-61104h00-0022) has a catalogue **static** rating of 2.2 N·m and IP00 construction. The [H00 instructions, pp. 9–12](https://www.kendrion.com/fileadmin/user_upload/Downloads/Datasheets_Operating_instructions/Industrial_Brakes/Operating-Instructions-permanent-magnet-brake-pm-line-BA-86-611..H00-2022.07.pdf#page=9) require dry friction surfaces. No wet torque or independent safety function is assigned to this unit. A proposed enclosure lacks space at the nearest posts. A rack concept also interferes with the stage 2 support. Neither is installed.

**Release conditions.** Resolve the independent arrest path and single failures, obtain measurements and repeat the model with traceable data. Confirm frame retention, power limits, moving cable clearance, cassette latch detection, guarding and soil tests separately. The [evidence checklist](../engineering/Bench-evidence.csv) keeps these items open.
