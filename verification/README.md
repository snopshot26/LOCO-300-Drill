# Brake and latch verification

[Overview](../README.md) · [FreeCAD](../LOCO-300.FCStd) · [STEP + STL](../Drill-STEP.zip) · [Inventory](../Parts.csv) · [Engineering guide](../engineering/README.md)

**G18 · Simulation only · Release on hold**

The reserve brake failed under both oil assumptions. In the dry model, the highest reaction reached **826.8 N**, leaving **23.2 N** to the 850 N screen. That margin describes the calculation only. Physical load capacity remains unknown.

## Brake result matrix

[Brake-cases.csv](Brake-cases.csv) contains one row per scenario with all three conditions at the same 10 µs integration step. Each condition combines an initial history and a load-reversal history. Force and travel are maxima across both histories. Clearance and shaft margin are minima. Acceptance requires both histories to satisfy every gate.

| Condition | Accepted scenarios | Early histories | Peak reaction, N | Maximum observed travel, mm | Maximum final support residual, N |
| --- | ---: | ---: | ---: | ---: | ---: |
| Dry ERC | 120 / 120 | 0 / 240 | 826.767 | 1.243495 | 0.0000723 |
| OilSeat | 0 / 120 | 207 / 240 | 658.086 | 8.004411 | 385.391 |
| OilSystem | 0 / 120 | 234 / 240 | 554.192 | 8.005941 | 405.045 |

Each early exit above reached the **8 mm travel cutoff**. Numerical steps can cross the limit slightly. The interrupted reactions and displacements stop there. Lower observed peaks under oil cannot establish a safer stop. Two diagnostic runs that extended the cutoff to 30 mm also failed.

## Dry peak reaction by scenario

![Dry brake reaction map for eight applied loads and fifteen failure and speed combinations, with the 826.8 N maximum highlighted.](Reactions.png)

Rows identify the failed stage and its initial velocity. A dash means the companion stage remains locked. Each cell shows the larger peak across the two load histories. The maximum occurs when both stages fail at **+10.3 mm/s** with an initial **+200 N** load. Stage-1-only cases infer the reaction on the carried second stage from the mass ratio, stage-1 reaction and applied load.

## Loads, histories, and assumptions

The replay uses reference moving masses of 12.260 kg and 5.981 kg for stages 1 and 2, respectively. Each active stage takes initial velocities of −10.3, 0, and +10.3 mm/s. The signed applied load `Q_N` takes −200, −130, −100, −66, 0, 100, 200, and 300 N. Positive load acts downward in the model.

| Failure mask | Active stages | Velocity combinations per load | Scenarios | Dry early histories | OilSeat early histories | OilSystem early histories |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 1 | Stage 1 | 3 | 24 | 0 / 48 | 39 / 48 | 45 / 48 |
| 2 | Stage 2 | 3 | 24 | 0 / 48 | 42 / 48 | 45 / 48 |
| 3 | Both stages | 9 | 72 | 0 / 144 | 126 / 144 | 144 / 144 |

The planned duration is 0.5 s. The initial history keeps the selected load. The reversal history applies the selected load until 0.20 s, −200 N until 0.25 s, then +300 N through the remaining duration. An early exit can prevent a scheduled reversal from occurring.

| Model parameter | Dry ERC | OilSeat | OilSystem |
| --- | ---: | ---: | ---: |
| Sliding face friction `mu` | 0.18 | 0.035 | 0.035 |
| Static face friction `mud` | 0.20 | 0.045 | 0.045 |
| Thread friction parameter `mun` | 0.10 | 0.10 | 0.065 |
| Rail limits `cap1`, `cap2`, N | 35, 15 | 35, 15 | 15, 6 |
| Equivalent journal drag in N `tangent` | 3.2 | 3.2 | 0.8 |

The friction values and force limits are assumptions. The model applies the journal contribution after 15 ms with a 2 ms rise. The rail model uses the same force limit for static projection and sliding. Measured wet static and sliding limits, buildup, repeatability, and contamination variability remain required for a wet holding claim. The replay adds no viscous damper.

## Acceptance gates

| Gate | Requirement in each history |
| --- | --- |
| `Path` | History completes without model termination, the spring plate remains within its 75% screen, both remaining travel clearances are strictly positive, and peak reaction is ≤850 N |
| `Quiet` | Both last recorded motion times are ≤0.48 s, leaving a 20 ms margin to the planned end |
| `Still` | Recorded late-window speed is <0.02 mm/s and drift is <0.01 mm |
| `Balance` | Final support and actuator residuals are each <0.1 N, final axial speed and spin are each <0.02 mm/s, and shaft margin is ≥−0.01 N |
| `Accept` | `Path`, `Quiet`, `Still`, and `Balance` all pass in both histories |

The plate flag uses the original solver's `over75 < 1e-7` comparison. The initial history records late speed and drift after 0.18 s. The reversal history records them during its final 40 ms. `Quiet` and `Still` can retain true values when a history exits before observation. In the 10 µs oil runs, all 207 OilSeat early histories and all 234 OilSystem early histories retain `Quiet = True`. Of those, 201 and 231 respectively also retain `Still = True`. `InModel` therefore remains mandatory in `Path`. These flags alone cannot indicate readiness.

Energy error is diagnostic and has no G18 acceptance threshold. At 5 µs, maximum oil energy errors fall from 0.484152 to 0.203514 N·mm for OilSeat and from 0.443689 to 0.223138 N·mm for OilSystem. Acceptance remains 0 / 120 for each oil condition. Dry acceptance remains 120 / 120 at 5 and 2.5 µs. Individual peak reactions change by up to 17.368 N for dry 10→5 µs and 248.592 N for OilSeat 10→5 µs. Peak-load convergence remains an open numerical concern.

## False permissive latch indications

The cassette decoder incorrectly indicated a safe state in **4 of 16** input cases. This check is separate from the brake matrix.

| Fault case | Reported indication | Unresolved physical condition |
| --- | --- | --- |
| False pattern | Clear | Near and far ends are at 3.5 and 7 mm |
| Missing toe | Closed | A load-bearing engagement feature is missing |
| Empty cradle | Closed | The cassette is absent |
| Loose sensor | Closed | The near end is displaced by 1 mm |

The signal patterns `1010` with `Away` and `0101` with `Home` describe indication states. Safe motion, removal, retention, and weighing still require independent confirmation of end travel, cassette presence and seating, engagement, clear withdrawal paths, support, and isolation. The proposed observations and fault handling require hardware integration and physical validation.
