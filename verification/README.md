# Brake and latch verification

[Overview](../README.md) · [Model](../LOCO-300.FCStd) · [Engineering guide](../engineering/README.md) · [120 cases](Brake-cases.csv)

**G19 · Numerical study · Hardware release on hold**

Oil supply changes the prediction. When replenishment is limited, the brake meets all criteria in 120 cases at the reference step. When each unloaded pack immediately regains its full film, **21 cases fail**. The number of failures changes with the time step. No wet holding capacity has been demonstrated on hardware.

## Reaction map

![Estimated peak reactions in newtons for the limited-replenishment model. Orange corners mark the 21 cases that fail with immediate replenishment at a 2.5 microsecond time step.](Reactions.png)

Read down a column to compare initial speeds at one tool load. A dash marks a locked companion stage. The outlined cell is **798.2 N** with both stages affected, stage 1 initially stationary, stage 2 at −10.3 mm/s and a −66 N load. Orange corners show failures under the second oil assumption. They do not mark a force exceedance in the displayed calculation.

## Reference results

[Brake-cases.csv](Brake-cases.csv) contains one row per input combination. Each row covers five conditions and two load histories per condition. The table uses the common **2.5 µs** integration step. A case must satisfy all criteria under both histories.

| CSV prefix | Cases accepted | Early histories | Highest observed reaction | Largest completed travel |
| --- | ---: | ---: | ---: | ---: |
| Dry | 120 / 120 | 0 / 240 | 775.283 N | 1.311 mm |
| OilSeat | 120 / 120 | 0 / 240 | 767.309 N | 1.311 mm |
| OilSystem | 120 / 120 | 0 / 240 | 795.421 N | 1.654 mm |
| SlowFilm | 120 / 120 | 0 / 240 | 798.171 N | 1.932 mm |
| InstantRewet | **99 / 120** | **42 / 240** | 792.322 N | See cutoff below |

**All 42 interrupted histories reached the 8 mm travel cutoff.** Force peaks for those histories cover only the simulated interval. Their stopping distance is unknown. The CSV leaves travel blank for an incomplete pair and records both end times. A smaller observed force alone gives no assurance of a stop.

| Mask | Primary paths lost | Input combinations | Immediate-rewet failures |
| ---: | --- | ---: | ---: |
| 1 | First stage | 24 | 2 |
| 2 | Second stage | 24 | 2 |
| 3 | Both stages | 72 | 17 |

## Inputs and assumptions

The loaded reference uses 12.265 kg on stage 1, including 5.986 kg on stage 2. Each failed stage begins at −10.3, 0 or +10.3 mm/s. The signed external load **Q** adds to gravity on the lowest active body. Positive acts down. Each velocity combination is evaluated at −200, −130, −100, −66, 0, +100, +200 and +300 N.

- **Steady history** keeps Q for 0.50 s.
- **Reversal history** keeps Q until 0.20 s, applies −200 N until 0.25 s and then +300 N through 0.50 s. Early termination can precede the reversal.

| Input | Dry | OilSeat | OilSystem and both film cases |
| --- | ---: | ---: | ---: |
| Face friction, sliding / static | 0.18 / 0.20 | 0.035 / 0.045 | 0.035 / 0.045 |
| Thread friction coefficient | 0.100 | 0.100 | 0.065 |
| Rail drag limit S1 / S2, N | 60 / 24 | 60 / 24 | 25.714 / 9.6 |
| Journal drag, equivalent N per stage | 3.2 | 3.2 | 0.8 |

The journal contribution starts after 15 ms and rises over 2 ms. Static and sliding rail limits are equal in this model. The coefficients, clearances, spring response and drag remain assumptions. No extra viscous damper is included.

**SlowFilm** and **InstantRewet** delay friction by accumulating normal force over time. Each end requires **0.060 N·s** of normal impulse before full traction is available. Normal support remains active. SlowFilm assumes replenishment while unloaded at 0.10 MPa times the gross annular area, about 5.49 N equivalent. InstantRewet resets the unloaded end immediately.

The delay approximates oil squeeze-out. A separate channel-flow calculation at 0.20 Pa·s gave 0.053–0.058 N·s to reach a 1 µm film under the selected drain assumptions. The motion model gives no braking credit for fluid torque and does not solve pressure or fluid transport during motion. Film thickness at traction onset, viscosity, outlet restrictions and resupply require measurement.

## Acceptance gates

| Gate | Each history must meet these checks |
| --- | --- |
| Completion | Reach 0.50 s without model termination |
| Path | Retain positive travel in both directions, stay within the spring deflection screen and keep the peak reaction ≤850 N |
| Quiet | Last threshold crossings for motion and axial response at or before 0.48 s |
| Still | Late speed <0.02 mm/s and drift <0.01 mm |
| Balance | Final support and rotor residuals each <0.1 N, axial and lead-equivalent rotation speeds each <0.02 mm/s, shaft reserve ≥−0.01 N equivalent |
| Accepted | Both histories complete and satisfy Path, Quiet, Still and Balance |

The available travel is 3.5 mm up on either stage and 3.5 / 7.5 mm down on stages 1 / 2. The spring flag uses the solver’s 75% deflection check with an excess tolerance of 10⁻⁷. For a first-stage-only failure, the reaction of the carried stage is inferred from the mass ratio, reaction extrema and applied loads.

Late observation starts at 0.18 s for the steady history and 0.46 s for the reversal. **All 21 rejected reference cases still report Quiet = 1** because early exit can bypass the observation period. Always read the acceptance flag and both end times. Energy error is a separate numerical diagnostic.

## Reproduce the reference

The [offline review kit](Offline-review.zip) includes a browser viewer and the numerical model. Extract the ZIP and open **LOCO-G19.html** to inspect the assembly and compare individual cases. To rerun the reference on Linux, use Python 3.10 or newer and a C11 compiler in the extracted directory.

```sh
cd replay
python3 replay.py --workers 2
```

A clean local run reproduced **1,200 histories** with **zero mismatches across 7,320 checked cells**. Those cells include 6,600 model outputs and 720 input or status fields. The comparison excludes the two archival decisions at 10 and 5 µs. See **results/verification.json** for differences from the reference. Matching results confirm that the calculations can be reproduced on that system. Physical performance remains untested.

## Time-step sensitivity

| Step | SlowFilm accepted | InstantRewet accepted | Early InstantRewet histories | Decisions changed since previous step |
| ---: | ---: | ---: | ---: | ---: |
| 10 µs | 120 / 120 | 103 / 120 | 32 / 240 | — |
| 5 µs | 120 / 120 | 101 / 120 | 37 / 240 | 4 |
| 2.5 µs | 120 / 120 | 99 / 120 | 42 / 240 | 4 |
| 1.25 µs | 120 / 120 | 98 / 120 | 44 / 240 | 1 |
| 0.625 µs | 120 / 120 | 99 / 120 | 42 / 240 | 1 |

**Across all five steps, 98 immediate-rewet cases pass consistently, 16 fail consistently and six change their outcome.** The 0.625 and 2.5 µs steps agree on all 120 decisions. The intervening step differs on one case. The CSV includes the 10 and 5 µs immediate-rewet decisions alongside those at 2.5 µs. Between 5 and 2.5 µs, four immediate-rewet decisions changed. Individual peaks changed by up to 81.2 N under SlowFilm and 77.1 N under OilSystem. Even between 1.25 and 0.625 µs, a SlowFilm peak changes by 72.2 N. Peak loads remain unresolved.

## Failure sensitivity

Separate 10 µs calculations vary one assumption at a time under wider oil contamination. The two nut-loss rows include only cases affecting the disabled stage.

| Change | Cases accepted | Implication |
| --- | ---: | --- |
| Moving masses 17.0 / 8.5 kg | 83 / 120 | The selected payload strongly affects arrest |
| Rail drag reduced by modeled wear | 87 / 120 | Wear allowance needs a measured limit |
| Journal drag removed | 21 / 120 | The brake depends on journal action |
| One friction interface unavailable | 114 / 120 | Uneven contact can invalidate arrest |
| Stage 1 reserve nut unavailable | 0 / 96 | No independent load path demonstrated |
| Stage 2 reserve nut unavailable | 0 / 96 | No independent load path demonstrated |

A separate power-loss study keeps the primary drive attached with an assumed inertia of 0.010 kg·m² per drive. The selected descending dry case reaches **833 N** at the reference masses and **873 N** at 17.0 / 8.5 kg. With journal action lost, stage 1 travels **4.95–5.01 mm** by 0.55 s against 3.5 mm available and remains in motion.

The earlier 65 G15 exceptions map to 18 distinct inputs after removing the old indexing phases. All 65 mapped rows pass the dry and wider-oil checks. Across the larger 72-input historical set at 13.35 / 6.80 kg, one wider-oil case still reaches the cutoff. It has both stages affected, Q = −100 N, V1 = +10.3 mm/s and V2 = 0.

## Geometry and strength

FreeCAD reopened the assembly, exercised the feed and returned to HOME. All 1,949 STEP solids matched their IDs and installed bounds on reimport. A second kernel version checked solid validity. The 13 flagged volume comparisons were repeated using adaptive integration. The largest relative volume difference was below 0.000027%.

The local geometry review found no penetration in 921 selected HOME pairs and 184 pack-position checks. All 48 drain ports were open in the nominal model. These checks omit loaded deformation, manufacturing variation and wear.

The 850 N screen gives **37.11 MPa** average pressure on a 22.905 mm² working land. A 0.60 mm shoe vent leaves 0.160 mm cover. Simple strip estimates give 261–391 MPa bending there. Estimated key bearing stress ranges from about 165 MPa with six-way sharing to 987 MPa on first contact at one key. These calculations do not establish local fatigue strength or material allowables.

## Cassette indications

The existing cassette logic gave **four false permissive indications in 16 input patterns**. This separate check is carried forward from G18.

| Fault | Indication | Physical discrepancy |
| --- | --- | --- |
| False pattern | Clear | The near and far ends remain at 3.5 and 7 mm |
| Missing toe | Closed | A load-bearing engagement feature is absent |
| Empty cradle | Closed | The cassette is missing |
| Loose sensor | Closed | The near end is displaced by 1 mm |

## Release decisions

1. **Arrest and retention** — establish an independent load path, verify release and capture under faults, and measure stopping travel with oil, wear and power loss.
2. **Structure and fit** — qualify the spring seats, thin vent covers, keys, nut capture and mounting reactions. Check the adapters outside the chassis opening.
3. **Sensing and sampling** — verify cassette presence, engagement, isolation, sealing, sample provenance, retained mass and ±1 g weighing.
4. **Rover integration** — confirm actual moving masses, payload, motor and gearbox variants, branch current and thermal duty.

**Release remains on hold.** The calculations support design review only.
