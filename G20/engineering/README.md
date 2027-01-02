# G20 · Mechanical review

[Overview](../README.md) · [Assembly](../LOCO-300.FCStd) · [Parts register](../Parts.csv) · [Verification](../verification/README.md)

![Retracted drill, lower pack, receivers, auger and tube](Components.png)

[Team guide](Team-guide.pdf) · [Assembly drawings](../drawings/Assembly-interfaces.pdf) · [Brake sheets](../drawings/Brake-detail.pdf) · [Find a part](../drawings/README.md) · [Workshop review](Workshop-review.pdf)

**Supporting records** are in [Evidence.zip](../verification/Evidence.zip). Within the archive, paths starting with `Checks` are relative to its root. Other mechanical study folders are under `Review/engineering`. The separate [lined plunger coupon](Journal-coupon.zip) is a proposed bench article.

## Feed and collection

The first slide carries the second. Both travel along the feed axis. In FreeCAD, select **00 | G20 feed preview | Engineering review** and change **Feed** in **Position**. Toggle **90 | Original LOCO rover - reference only** with Space. Use a working copy and reset Feed to zero.

| Feed mm | Slide 1 mm | Slide 2 mm | Auger tip relative to level soil |
| ---: | ---: | ---: | --- |
| 0 | 0 | 0 | 386.01 mm above |
| 365 | 365 | 0 | 21.01 mm above |
| 386.01 | 365 | 21.01 | Contact |
| 686.01 | 365 | 321.01 | 300 mm below |
| 735 | 365 | 370 | 348.99 mm below |

The lowest cutter feature has 18.56 mm of nominal transport clearance above the belly. The model uses an assumed loaded ground clearance of 358.51 mm. Neither suspension movement nor cutting forces are applied in this preview.

The retained auger U01 rotates inside U02, a 26 mm OD, 22 mm ID, 220 mm tube. The intended deep sample passes through the U05 expanding liner and U09–U11 transition. The U12 spindle, U13 upper flight and U14/U15 paddles feed the D01/D03/D06 selector. Its outlets serve receiver CA01, receiver CB01 or the D14 reject path. **E01 and SP03 collect surface spoil separately.** Material in that hopper cannot demonstrate a deep sample.

At HOME the two TAL221 stations are intended to weigh removable receivers. Verify the actual Maxon variant U31, sample origin, material falling back down the tube, more than 100 g retained, separation between receivers and 1 g accuracy under rover conditions. The first full cutting edge is about 19.86 mm above the tip. At the 300 mm tip position it is only 280.14 mm deep.

## Reserve brake

![Exploded H1 lower pack with matching CAD IDs](Brake.png)

A captured nut backdrives a separate Tr6×3(P1) screw after loss of its normal drive path. Axial movement closes an end pack. The journal face and splined rotor rotate with the screw. A tabbed stator and the pressure shoe react torque to the support. The opposite pack serves reversed loading. The lower radial plunger has its own spring and electromagnetic release. Its torque and the friction of the rail pads matter to arrest. Losing a reserve nut breaks this load path.

[Four individual pack STEP files](Brake-packs.zip) contain five inspection solids per pack in HOME coordinates. H1 and H2 are the stages, U and L the upper and lower ends. Each file includes the rotor, spindle or lower journal, stator, reaction shoe and plate stop. Springs, supports and fasteners remain in the [full assembly](../LOCO-300.FCStd).

| Interface | Nominal geometry or input | Verification needed |
| --- | --- | --- |
| Saddle | 0.652 mm body, 0.040 mm free wave, 0.692 mm envelope, 5.65 mm outer radius | Waviness, thickness, runout, keyway radii, residual stress and contact under torque |
| Floating stator | 0.582 mm thick. Both faces grooved. Minimum web between opposed grooves 0.382 mm | Local bending, loaded flatness, tab retention and wear |
| Working stack | 0.582 + 0.692 + 3 × 0.017 = 1.325 mm per end | Three gap minima and a further 0.020 mm retainer allowance |
| Grooves | Seven rings plus 36 radial channels per patterned face, 0.140 mm wide and 0.100 mm deep | Minimum remaining radial land width 0.10875 mm. Check burrs, edge break and blockage |
| Vents | Twelve Ø0.450 mm cap bores on radius 3.475 mm and six Ø0.400 mm radial shoe outlets per end | Nominal radial bore-to-land separation 0.10 mm. Residual wall strength and fluid access remain open |
| Spring stacks | 24 and 24 discs on stage 1, 21 and 15 on stage 2. Three discs in parallel per group. Groups in series 8, 8, 7 and 5 | Model starts at 20% of free cone travel. Measure complete loading and unloading curves for each assembled stack |
| Captured nut | H1NutCap and H2NutCap, two M2.5 screws per cap | Assumed total lost motion 0.020 mm and equivalent coupling play 0.0072 mm. Verify engagement and retention under reversal |
| Radial plunger | 5.80 mm journal radius and 0.11 mm release travel | Check actual wet torque, residual attraction and pull-in (`Journal/README.md`) |

A separate liner coupon study (`Journal/Coupon/README.md`) splits the plunger into a 0.20 mm crown, 0.02 mm bond allowance and backing. The trial retains a nominal spring clearance of only 0.000535 mm at its closest sampled point. The adhesive, retention, wear allowance and real clearance are unresolved. The mounted drill retains its original one-piece plunger.

The local saddle surface uses u = 0.616 + 0.020 + 0.020 (x² − z²) / 5.65² mm with local x,z in mm. The hub extends from 0.139 to 0.616 mm. Inspect the part origin and local orientation before using the relation. It defines review geometry only.

### Contact and strength

Net land area is 21.4436 mm² per working face after grooving. At 850 N the mean pressure for full contact would be 39.64 MPa. Partially seated edges can carry higher local pressures. The model uses 4.50 mm as the torque arm. Uniform-pressure and uniform-wear estimates give 4.8081 and 4.7395 mm. The smallest sampled FE reaction radius is 4.7329 mm. These comparisons do not guarantee that three friction interfaces are loaded equally.

The rotor analysis (`Elastic/README.md`) uses idealized platens. Interpolating the M3 scalar results at 850 N gives 0.040043985 mm closure and 272.71 MPa peak von Mises stress. The closure path reaches **283.83 MPa earlier**, near 0.0392 mm closure. Peak stress changes by 4.0% from M2 to M3. Four independent CalculiX checks reproduced selected M2 force states using the same contact sets. Yield, fatigue, torque superposition, impact, grooved supports, attachments and material grade remain unqualified. See elastic release review (`Elastic/RELEASE_REVIEW.md`) and oil-path assumptions (`Oil-path/README.md`).

### CAD checks

The mounted and separate native models carry the same 1,952 drill IDs and component shape hashes. The feed sweep includes 14 positions with the return to HOME, including 364.999, 365.000 and 365.001 mm on either side of the changeover. No invalid object appeared in that sequence. The HOME check (`Checks/Geometry/HOME.csv`) and pack-fit check (`Checks/Geometry/PackFits.csv`) found zero overlaps among 285 and 256 selected pairs. The full exchange readback (`Checks/Geometry/Step20.csv`) covers 1,949 solids. This scope leaves full tolerance, load, flexible-routing and assembly-access reviews open.

## Shop and installation limits

E01 and D03 are candidates for printed fit studies. Assess aluminum parts against the actual CNC capability. Treat the thin steel saddle, splines, return spring, vented shoes and wear surfaces as supplier and metrology reviews. No material substitution, heat treatment, surface finish, fastener torque or cutting program has been released.

Use CAD IDs in [Parts.csv](../Parts.csv) to match **Number** in the native assembly. The register has 1,643 rows covering 1,952 IDs once. There are 301 fixed IDs, 551 on slide 1 and 1,100 on slide 2. The 84 disc springs are grouped by stack.

| Route | Rows | Route | Rows | Route | Rows |
| --- | ---: | --- | ---: | --- | ---: |
| SPECIAL | 602 | BUY | 489 | MAKE | 303 |
| RESERVE | 123 | FINISH | 52 | PROCESS | 45 |
| KIT | 24 | REUSE | 3 | PRINT | 2 |

Quantity times listed unit mass gives 15.644 kg. U01 and U02 have blank masses. Several cable entries use zero placeholders. Planning mass including allowances is 17.266 kg. The ERC load assumption adds 1.075 kg across the system, giving 18.341 kg. Stage 1 moves 12.265 kg **including** the 5.986 kg of stage 2. Weigh each assembled stage and check the mass cases (`Checks/Loads/FinalMass.csv`) before replacing those inputs.

The surrounding adapters MBL, MBR, MFL, MFR, MRL and MRR reach beyond the window. The existing 2 mm edge has no verified independent retention. The actual frame must stay unchanged pending integration review. The dry-brake enclosure study (`Enclosure/README.md`) also finds insufficient room for a complete guard at the current posts. No oil protection or redundant catch is credited.
