# SCARAB 300 · R1

![SCARAB mechanical assembly](06%20-%20Images/overview.png)

**A budget-focused CoreXY mechanical platform for builders who want to understand and improve their own printer.**

SCARAB provides the structure, motion system, moving bed and direct-drive toolhead for a nominal 300 × 300 × 300 mm build volume. This repository contains the complete mechanical STEP assembly, printable parts, mechanical BOM and illustrated manual.

**Electronics are the builder's responsibility.** The builder chooses, supplies, wires and configures the controller, drivers, power supply and control system. Motors, fans, heaters and probes appear in the mechanical package because their dimensions affect fit. The package does not include a complete electrical design or firmware configuration.

**R1 is the first published release.** This is a mechanical prototype with digital checks. Physical assembly, print performance, load capacity and thermal behaviour still require testing.

## The story

The project began with a student in his second year of intermediate college, around grade 12, who wanted to build a 3D printer. He approached the project's creator for help. That encounter brought back the experience of being the same age, wanting to build something and having nobody to explain how the design could become a machine.

SCARAB is intended to provide that starting point. A student should be able to understand the structure, collect the parts, follow an assembly sequence and continue improving it as their skills and budget grow.

Sourcing parts in Pakistan, particularly ordinary hardware in Karachi, shaped the design. The priorities are familiar materials, fewer fastener variations, standard rod lengths and measurements that a builder can check. Availability still varies between suppliers. Compare actual parts with the specifications before ordering in bulk.

The Afterburner and Clockwork arrangement provides an established toolhead ecosystem. SCARAB integrates an Ender-style MK8 hotend, an adjustable probe mount and a carriage with three LM8UU bearings.

## Design overview

| Feature | R1 |
| --- | --- |
| Motion | CoreXY XY motion and vertically moving bed |
| Nominal volume | 300 × 300 × 300 mm |
| Bed | 310 × 310 mm, mounting pattern specified in BOM |
| Frame | 2020 extrusion, 500 × 480 × 441 mm nominal frame envelope |
| Reinforcement | Three metal brackets per main frame corner |
| Smooth shafts | Eight Ø8 × 400 mm |
| Z screws | Two unmachined 400 mm Tr8×8 with spring-loaded nuts |
| Bed support | Square 2020 frame and insulating spacers |
| Toolhead | Afterburner, Clockwork 1 and Ender-style MK8 |
| X bearings | Two upper LM8UU and one lower LM8UU |
| Probe | Adjustable mount for specified 3D Touch geometry |
| Hardware | Button/socket screws, one M3 insert size, M3/M5 flat washers |
| Printed parts | 56 instances in nine assembly folders |
| Manual | 94 pages |

## Downloads and repository layout

Use GitHub's Code menu and Download ZIP to obtain the whole project.

| Folder | Contents |
| --- | --- |
| [01 - Assembly](01%20-%20Assembly) | PDF manual and logo |
| [02 - CAD](02%20-%20CAD) | Coloured STEP assembly |
| [03 - BOM](03%20-%20BOM) | CSV shopping list and detailed Excel workbook |
| [04 - Print STLs](04%20-%20Print%20STLs) | Printed instances organized by assembly |
| [05 - Checks](05%20-%20Checks) | Part mappings, mesh checks and contact notes |
| [06 - Images](06%20-%20Images) | Renders, diagrams and manual previews |

All dimensions are in millimetres. Print each supplied STL once. Separate left/right and repeated instances are already included. Gaps in part numbering are intentional. Download the STEP for use in a CAD viewer. Thread forms and some internal details are simplified.

## Builder-supplied electronics

| Area | Builder responsibility |
| --- | --- |
| Controller | Board, driver channels, motor current and input/output compatibility |
| Power | Voltages, supply capacity, protection and cable selection |
| Wiring | Pinouts, connectors, strain relief and moving cable clearance |
| Firmware | CoreXY setup, directions, travel limits, homing and probe offsets |
| Heating | Compatible sensors and heaters, control tuning and fault handling |
| Commissioning | Supported motion trials, switch tests, probe trigger and clearance |

Changing motors, bed, hotend or probe can affect fit, loads and travel. Compare replacement dimensions against the assembly and repeat the affected checks.

## Assembly gallery

These are actual illustrations from the supplied manual. They show the design and assembly sequence, rather than a physically completed printer.

### Frame joints

![Frame joints](06%20-%20Images/metal-corners.png)

### Bed frame

![Bed frame](06%20-%20Images/bed-frame.png)

### Z bearing clamp

![Z bearing clamp](06%20-%20Images/z-bearing-clamp.png)

### T8 nut mount

![T8 nut mount](06%20-%20Images/t8-mount.png)

### Lead screw coupling

![Lead screw coupling](06%20-%20Images/lead-screw.png)

### Bed stack

![Bed stack](06%20-%20Images/bed-stack.png)

### Idler section

![Idler section](06%20-%20Images/idler-section.png)

### X beam

![X beam](06%20-%20Images/x-beam.png)

### Rod installation

![Rod installation](06%20-%20Images/rod-installation.png)

### Carriage

![Carriage](06%20-%20Images/carriage.png)

### Probe slide

![Probe slide](06%20-%20Images/probe-slide.png)

### MK8 hotend

![MK8 hotend](06%20-%20Images/mk8-hotend.png)

### Direct drive

![Direct drive](06%20-%20Images/direct-drive.png)

### Cooling

![Cooling](06%20-%20Images/cooling.png)

### Belt routing

![Belt routing](06%20-%20Images/belt-routing.png)

### Probe clearance

![Probe clearance](06%20-%20Images/probe-clearance.png)

## Start here

1. Open the manual at page 2. Select a chapter or use PDF bookmarks. Start with pages 3–7 for fit checks, tools, cut lengths and one trial corner.
2. Use **Qty** in the shopping list or CSV and subtract what you already have. The fasteners are grouped by M5, M3 and M2. The **Specifications** tab lists BOM numbers, required quantities, spares and fit checks. Qty already includes spares. Each of the 19 loose fastener lines includes at least two extras or 10% rounded up, whichever is larger. Lines 96–98 cover backup hardware for bought assemblies. Confirm actual kit contents. Electronics, wiring and firmware are separate.
3. Print the 56 files in the nine assembly folders once each, in mm at 100%. Left and right copies are included. Numbers are stable and have gaps. See the [print index](05%20-%20Checks/Print%20crosscheck.csv) or pages 88–93. Follow the supplied print index and use the matching R1 files.
4. Use one heat-resistant PC blend for all structural prints. This is a proposed material choice. Start with the inserts, tapped T8 arm and a bearing fit. Confirm your printer, drying, bed and enclosure can meet the selected grade’s requirements. Check large braces for distortion. See [one manufacturer's example](https://prusament.com/materials/prusament-pc-blend/). Slice before buying filament. Four 1 kg spools are an allowance, not a measured consumption. Check layer orientation, wall strength, bridges, support removal and the duct outlets in the slicer.
5. Keep the moving bed restrained independently until the complete lift has been checked. Build the toolhead on the bench. Leave the rear cap off until both belt tails at each height and the three X bearings are in place.

## The 400 mm layout

Buy eight identical Ø8 × 400 mm hardened, ground smooth shafts and two unmachined 400 mm Tr8×8 lead screws. The 440 and 460 mm cuts are **2020 frame extrusions**. Keep those cuts to preserve the roof and the bed clearances.

- X uses two shafts with 11 mm nominal engagement at each end in blocks 17 and 19. Centre the rods before locking. The 378 mm opening leaves 3 mm to the 72 mm carriage body at either end of a centred 300 mm stroke. The switch and pin need their own check.
- Y uses two shafts. Put each front tip 40 mm behind the front cut of its side rail. Leave the caps open until the beam and side bearings are seated together. See pages 43–55, especially the two views on page 52.
- Z uses the remaining four smooth shafts. Check each pair for straightness and equal length. Maintain independent bed supports.
- Use ordinary M3 and M5 flat washers. The CAD examples are 0.5 and 1 mm thick respectively. Test an X lock, one angle and one frame joint with your local washers to check grip and screw reach. Never stack washers at an idler.
- Each of the eight idlers bears against two Ø7 raised rings integrated into the prints. Clean away support residue. Trial fit one wheel before printing the full set. Reject contact on the rotating shield or flange, binding, looseness or crushing of the rings.

## Workshop reference

| Manual pages | Measure from | Check |
| --- | --- | --- |
| 8–15, 29–36 | Bottom of posts and labelled cut ends | 500 × 480 × 441 frame. 693.1 diagonals in plan. Three metal angles in each of eight corners plus the four bed angles. |
| 16–20, 30 | Front cut of each 440 | Smooth rods at 105 and 285. Motor and top bearing at 195. Motor shaft 32.04 in from outer side. |
| 21–28 | Front cut of each 220 | Arm centres 20, 110 and 200. Four M3 × 12 into tapped plastic per brass flange. No inserts in these pilots. |
| 37–39 | Post bottoms | Guides 20–420. Tr8×8 screws 39–439. Couplings 23–48 with Ø6 balls between 33 and 39. |
| 40–42 | Machine-left end of each 260 | M3 slot nuts at 10 and 250. PEEK spacers 4 high on both crossrails. |
| 43–55 | Roof top | Y rods 38 above. X rods 14 and 64 above. Left drive belt 54.25 above and right 23.25. |
| 56–77 | Toolhead bench | Fit 27 identical M3 inserts. Check the short liner against the actual MK8 and Clockwork before closing. |
| 78–85 | Jaw pockets and nozzle | Route lower belt first, check both slide adjusters and test actual probe stow, deployment and trigger. |
| 86–93 | Inventory | 288 separate screws in 11 specifications. Hardware and numbered print references. |

## Check samples before bulk orders

| Part | What to match at the shop |
| --- | --- |
| 2020 and slot nuts | Test both thread sizes in one offcut. The 10 × 5.8 body must turn across the 6 slot, catch both lips and clamp before the screw bottoms out. Buy 205 M5 and six M3. |
| [Cast corners](https://electrobes.com/product/2020-aluminum-corner-for-extrusion-rod/) | 20 × 20 × 17. Check the leg thickness, slot reach and access for the key. Reject locating tabs that hold a face off the profile. |
| [M3 inserts](https://electrobes.com/product/m3-m4-m5-heat-set-threaded-inserts/) | Ø4.5 × 4. Test one in a Ø4.05 pilot in your chosen PC blend. Check seating, thread engagement and pullout before making a full set. |
| [400 mm screws](https://www.diyautomation.pk/products/t8-8-400mm-round-nut) | Right-hand Tr8×8 with four starts. Match both spring-loaded nuts. Rotate one turn and measure 8 mm of travel. A [different 400 mm product](https://hallroadlahore.pk/products/t8-400mmx8mm-threaded-rod-with-brass-nut-in-pakistan) specifies only 2 mm per turn. |
| [Spring nut drawing, pp. 1–2](https://www.handsontec.com/dataspecs/Anti-backlash-T-nut.pdf) | Two 15 mm halves, Ø22 × 4 flange, four M3 holes on Ø16, Ø10.3 body and Ø14 follower. Match the keyed halves, test the four flange screws and compress the spring before engaging threads. The drawing gives no fixed operating preload. CAD shows a 28 mm assembled example with 2 mm tab overlap. Check the actual tabs stay engaged without bottoming and the spring moves freely in the Ø13.3 passage. |
| [5 to 8 coupling](https://hallroadlahore.pk/products/5x8mm-flexible-coupling-shaft-in-pakistan) | Ø19 × 25 outside. Require split clamps, open centre, flat solid shaft ends, 10 mm motor grip and 9 mm screw grip. Verify the actual bore, clamp capacity and internal clearance for the ball. |
| [608-2Z](https://cdn.skfmediahub.skf.com/api/public/0901d196802809de/pdf_preview_medium/0901d196802809de_pdf_preview_medium.pdf#page=322) | 8 × 22 × 7. The upper guide holds the outer race. Reject a lead screw that binds in the bore or forces the guide sideways. |
| Bed | 310 × 310 × 3 with four plain insulated Ø4.2 holes on a 240 square. The 12 screw goes through 3 of plate and 4 of spacer, leaving 5 below the rail face. Verify thermal movement and flat contact. Punch Ø10 reliefs only in the loose 2 mm magnet. A 1.65 button leaves 0.35 nominal under the sheet. |
| MK8 and 3D Touch | Measure 53 from red top to tip. Probe lengths 41.5 and 46.5 are unpowered estimates. Adjust the slide for the actual nozzle. Prove the powered pin triggers first and clears the bed when stowed. |

These links identify dimensions and sourcing leads. They do not confirm stock in Karachi or a fit for every supplier variant. The screw listing was out of stock when checked. The 400 mm length and the photographs alone cannot establish the thread lead.

## Check the lift before adding weight

The two screws move a square bed guided by four Ø8 rods. Each upper 608 provides radial guidance only. The two steel balls are a design choice for axial contact between the screw ends and motor shafts. There is no upper thrust lock. The motor bearings must accept the load. NEMA 17 defines a frame size and does not establish an axial rating.

1. Restrain both sides independently. Check that neither shaft has a centre hole, the ball seats, the hubs grip and the flexure stays clear. Mark the shaft and both hubs. With the bed supported, turn both screws by hand. Stop if the spring winds up, a tab disengages or the upper guide forces a bend.
2. Weigh the complete moving assembly including the heaviest intended print. At rest, an evenly centred load of mass m kg puts about 9.81 × m / 2 newtons on each shaft. Off-centre loads, acceleration and binding can raise one side considerably. Check actual reactions and supplier axial limits. No working load is established.
3. Test under independent catches and check dial-indicator readings after repeated lifts and holds. Inspect the ball seats for dents, clamps for slip and printed arms for creep. Reject any combination that settles or binds. Four-start screws can back-drive. Keep hands clear and support the bed before removing drive torque. Repeat these checks after upgrades.

## What the digital checks cover

- R1 reopened with 974 occurrences in seven groups. The [order crosscheck](05%20-%20Checks/Order%20crosscheck.csv) allocates every occurrence once. A kit or length of stock can account for several solids. The print-stock line includes the hinge offcut.
- The [contact list](05%20-%20Checks/Contact%20review.csv) carries forward unchanged joints and updates the modified pairs. It records nominal intersections, including the eight screw envelopes in the tapped T8 pilots. It is a fit checklist, not proof of strength or a guarantee of zero interference.
- A nominal clearance check sampled X and Y on a 13 × 13 grid at 25 mm intervals and Z at 13 heights. No new rigid-body travel conflict was detected at those samples. Ten intermediate positions per side were checked for the rod entry sequence with rear stops parked 15 mm forward. These checks exclude flexible belt dynamics, actual switch trip points, tool access during insertion, stiffness, thermal growth and manufacturing variation. Verify a cold manual sweep before use.
- Each exported STL was checked for one closed solid, positive volume and no detected triangle self-intersections. After matching orientation, the largest sampled surface deviation against the CAD tessellation was under 0.038 mm. This is a sampled export check only. Slicer settings and material shrinkage need separate validation.
- Test the T8 attachment carefully. The spring envelope is about Ø12.86 in a Ø13.3 passage, with roughly 0.19 mm nominal radial clearance to the nearest screw shank. Test the actual spring, brass flange, printed threads and screw retention under restraint before relying on the lift.

## Design sources and sharing

This is an independent adaptation. Changes include the 400 mm shaft seats, printed idler rings, frame size, bed and lift integration, carriage, adjustable probe, MK8 cooling outlets, hardware representations, assembly drawings and Scarab markings.

- [BugBu by Royce Rentz](https://github.com/Rolls17/BugBu#readme) supplies the frame and gantry basis. Retain attribution and the [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) noncommercial restriction for that material.
- [Voron Design](https://github.com/VoronDesign/Voron-1) supplies the Voron 1.8 and Afterburner design references. See [the supplied licence](Voron-LICENSE.md) and [Voron 2.4](https://github.com/VoronDesign/Voron-2) for the bed-mount reference.
- The supplied MK8 front and rear modifications are associated with [Printables model 164700](https://www.printables.com/model/164700). Confirm the original author, permission to modify and redistribute, and required notices before further redistribution. Check source-file obligations and compatibility of all included licences. This folder has no blanket redistribution clearance.


## Build sequence

Begin with sample bearing and fastener fits. Cut and label the frame members, build the base, install the lift and moving bed frame, and close the roof around the guides. Follow the illustrated rod-entry sequence when fitting the X beam. Build the toolhead on the bench, install it, route the belts and check cold movement.

Measurements refer to specific cut ends and reference faces. Use the reference shown in each drawing. Record the first-build measurements on the manual's worksheet.

## Full manual previews

Every page appears below. Download the PDF for full-size dimensions and navigation.

![Manual pages, sheet 1](06%20-%20Images/manual-review-01.png)

![Manual pages, sheet 2](06%20-%20Images/manual-review-02.png)

![Manual pages, sheet 3](06%20-%20Images/manual-review-03.png)

![Manual pages, sheet 4](06%20-%20Images/manual-review-04.png)

![Manual pages, sheet 5](06%20-%20Images/manual-review-05.png)

![Manual pages, sheet 6](06%20-%20Images/manual-review-06.png)

![Manual pages, sheet 7](06%20-%20Images/manual-review-07.png)

![Manual pages, sheet 8](06%20-%20Images/manual-review-08.png)

## Contributions and build reports

Open an issue with the part ID, manual page, measurements and photographs of the problem. For printed fit problems, include material, print settings and actual hardware dimensions. For movement problems, identify the position and the contacting parts.

Proposed modifications should include design files, STLs, hardware changes and evidence of fit and retained travel. Report any loss of travel or change in load. Physical build reports help establish what the digital model cannot prove.

## Release history

R1 is the initial published mechanical package. Future releases should identify changed dimensions, BOM quantities and printed parts that need replacement. Build from one consistent release.

