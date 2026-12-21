# SCARAB 300

### R1 CoreXY Mechanical 3D Printer Platform

![SCARAB mechanical assembly](assets/screenshots/printer.png)

**A budget-focused CoreXY mechanical platform for builders who want to understand and improve their own printer.**

SCARAB provides the structure, motion system, moving bed and direct-drive toolhead for a nominal 300 × 300 × 300 mm build volume. This repository contains the complete mechanical STEP assembly, printable parts, mechanical BOM and illustrated manual.

**Electronics are the builder's responsibility.** The builder chooses, supplies, wires and configures the controller, drivers, power supply and control system. Motors, fans, heaters and probes appear in the mechanical package because their dimensions affect fit. The package does not include a complete electrical design or firmware configuration.

**R1 is the first published release.** This is a mechanical prototype with digital checks. Physical assembly, print performance, load capacity and thermal behaviour still require testing.


---

## Table of Contents

- [Quick Start](#quick-start)
- [What This Project Contains](#what-this-project-contains)
- [Why This Project Exists](#why-this-project-exists)
- [Design Overview](#design-overview)
- [Builder-Supplied Electronics](#builder-supplied-electronics)
- [Key Files](#key-files)
- [Folder Structure](#folder-structure)
- [Build Preparation](#build-preparation)
- [Build Sequence](#build-sequence)
- [The 400 mm Layout](#the-400-mm-layout)
- [Workshop Reference](#workshop-reference)
- [Parts and Sourcing](#parts-and-sourcing)
- [Lift Checks](#lift-checks)
- [Validation Performed](#validation-performed)
- [Project Screenshots](#project-screenshots)
- [Full Manual Preview](#full-manual-preview)
- [Credits and References](#credits-and-references)
- [Contributions and Build Reports](#contributions-and-build-reports)
- [Release History](#release-history)

---

## Quick Start

1. Download the repository with **Code → Download ZIP**, or clone it.

   ```bash
   git clone https://github.com/danyalwg/Scarab.git
   ```

2. Read [the assembly manual](docs/SCARAB_300_R1_Assembly.pdf), starting with its fit checks.
3. Review [the BOM workbook](data/bom/SCARAB_300_R1_BOM.xlsx) and its specifications before ordering.
4. Open [the STEP model](cad/SCARAB_300_R1.step) in a compatible CAD application.
5. Print the 56 instances in [stl/](stl) using the [print index](data/checks/Print%20crosscheck.csv).
6. Follow the assembly sequence, then integrate and commission your electronics.

No Python installation is needed to use this mechanical package.

---

## What This Project Contains

- Complete coloured STEP assembly.
- 56 printable instances.
- Shopping CSV and detailed Excel BOM.
- 139-page illustrated assembly manual.
- Part mappings and digital check records.
- Assembly renders and full manual previews.

---

## Why This Project Exists

The project began with a student in his second year of intermediate college, around grade 12, who wanted to build a 3D printer. He approached the project's creator for help. That encounter brought back the experience of being the same age, wanting to build something and having nobody to explain how the design could become a machine.

SCARAB is intended to provide that starting point. A student should be able to understand the structure, collect the parts, follow an assembly sequence and continue improving it as their skills and budget grow.

Sourcing parts in Pakistan, particularly ordinary hardware in Karachi, shaped the design. The priorities are familiar materials, fewer fastener variations, standard rod lengths and measurements that a builder can check. Availability still varies between suppliers. Compare actual parts with the specifications before ordering in bulk.

The Afterburner and Clockwork arrangement provides an established toolhead ecosystem. SCARAB integrates an Ender-style MK8 hotend, an adjustable probe mount and a carriage with three LM8UU bearings.

---

## Design Overview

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
| Manual | 139 pages covering steps 1–94 and 45 lettered sheets |

---

## Builder-Supplied Electronics

| Area | Builder responsibility |
| --- | --- |
| Controller | Board, driver channels, motor current and input/output compatibility |
| Power | Voltages, supply capacity, protection and cable selection |
| Wiring | Pinouts, connectors, strain relief and moving cable clearance |
| Firmware | CoreXY setup, directions, travel limits, homing and probe offsets |
| Heating | Compatible sensors and heaters, control tuning and fault handling |
| Commissioning | Supported motion trials, switch tests, probe trigger and clearance |

Changing motors, bed, hotend or probe can affect fit, loads and travel. Compare replacement dimensions against the assembly and repeat the affected checks.

---

## Key Files

Use GitHub's Code menu and Download ZIP to obtain the whole project.

| Folder | Contents |
| --- | --- |
| [docs](docs) | Illustrated mechanical assembly manual |
| [cad](cad) | Coloured STEP assembly |
| [data/bom](data/bom) | CSV shopping list and detailed Excel workbook |
| [stl](stl) | Printed instances organized by assembly |
| [data/checks](data/checks) | Part mappings, mesh checks and contact notes |
| [assets/screenshots](assets/screenshots) | Renders, diagrams and manual previews |

All dimensions are in millimetres. Print each supplied STL once. Separate left/right and repeated instances are already included. Gaps in part numbering are intentional. Download the STEP for use in a CAD viewer. Thread forms and some internal details are simplified.

---

## Folder Structure

```text
Scarab/
|-- README.md
|-- .gitignore
|-- .gitattributes
|-- Voron-LICENSE.md
|-- cad/
|   `-- SCARAB_300_R1.step
|-- stl/
|   `-- nine assembly folders containing 56 printed instances
|-- data/
|   |-- bom/
|   |   |-- SCARAB_300_R1_BOM.csv
|   |   `-- SCARAB_300_R1_BOM.xlsx
|   `-- checks/
|       |-- Contact review.csv
|       |-- Order crosscheck.csv
|       `-- Print crosscheck.csv
|-- docs/
|   `-- SCARAB_300_R1_Assembly.pdf
`-- assets/
    |-- Scarab.svg
    `-- screenshots/
```

STL part IDs and assembly folder numbers match the manual. Gaps in those numbers are intentional.

---

## Build Preparation

1. Open the manual at page 2. Select a chapter or use the 22 shortcuts on sheet 2A. Read lettered sheets directly after the matching step. The hardware shown there is already counted in the main steps. Start with pages 3–7 for fit checks, tools, cut lengths and one trial corner.
2. Use **Qty** in the shopping list or CSV and subtract what you already have. The fasteners are grouped by M5, M3 and M2. The **Specifications** tab lists BOM numbers, required quantities, spares and fit checks. Qty already includes spares. Each of the 19 loose fastener lines includes at least two extras or 10% rounded up, whichever is larger. Lines 96–98 cover backup hardware for bought assemblies. Confirm actual kit contents. Electronics, wiring and firmware are separate.
3. Print the 56 files in the nine assembly folders once each, in mm at 100%. Left and right copies are included. Numbers are stable and have gaps. See the [print index](data/checks/Print%20crosscheck.csv) or pages 88–93. Follow the supplied print index and use the matching R1 files.
4. Use 1.75 mm ABS. Check the actual spool density and slice the whole list before printing. Print the carriage and one bed arm first to check the probe, bearing fit, support removal and flatness.
5. Keep the moving bed restrained independently until the complete lift has been checked. Build the toolhead on the bench. Support the head against all three bearings. Fit one jaw per belt end in the order 27, 72, 73, 74. See sheets 77A–77F before routing.

---

## Build Sequence

Begin with sample bearing and fastener fits. Cut and label the frame members, build the base, install the lift and moving bed frame, and close the roof around the guides. Follow the illustrated rod-entry sequence when fitting the X beam. Build the toolhead on the bench, install it, route the belts and check cold movement.

Measurements refer to specific cut ends and reference faces. Use the reference shown in each drawing. Record the first-build measurements on the manual's worksheet.

---

## The 400 mm Layout

Buy eight identical Ø8 × 400 mm hardened, ground smooth shafts and two unmachined 400 mm Tr8×8 lead screws. The 440 and 460 mm cuts are **2020 frame extrusions**. Keep those cuts to preserve the roof and the bed clearances.

- X uses two shafts with 11 mm nominal engagement at each end in blocks 17 and 19. Centre the rods before locking. The 378 mm opening leaves 3 mm to the 72 mm carriage body at either end of a centred 300 mm stroke. The switch and pin need their own check.
- Y uses two shafts. Put each front tip 40 mm behind the front cut of its side rail. Leave the caps open until the beam and side bearings are seated together. See pages 43–55, especially the two views on page 52.
- Z uses the remaining four smooth shafts. Check each pair for straightness and equal length. Maintain independent bed supports.
- Use ordinary M3 and M5 flat washers. The CAD examples are 0.5 and 1 mm thick respectively. Test an X lock, one angle and one frame joint with your local washers to check grip and screw reach. Never stack washers at an idler.
- Each of the eight idlers bears against two Ø7 raised rings integrated into the prints. Clean away support residue. Trial fit one wheel before printing the full set. Reject contact on the rotating shield or flange, binding, looseness or crushing of the rings.

---


### One-spool ABS setup

**R1 default · 0.6 mm nozzle · 976.7 g of ABS.** Print each STL once in its supplied orientation. The 56 individual OrcaSlicer 2.4.2 slices include brims and supports. At 1.04 g/cm³, a full 1 kg spool leaves **23.3 g** for purging, hinge stock and retries. Multiply 939.1 cm³ by your ABS density in g/cm³ to estimate your own total. Recheck the slicer estimate when grouping parts or changing settings.

Use [the print index](data/checks/Print%20crosscheck.csv) or manual sheet 5B to set walls, top and bottom layers, infill pattern and percentage by part number. Sheet 5C shows the first layer on parts 17, 19, 47 and 64. First-layer contact areas and patch counts are estimates from model paths alone. The support percentage uses positive extrusion moves.

- Choose Arachne and 0.60 mm model lines. Start with a 0.24 mm first layer at 0.70 mm line width and use 0.20 mm layers after that. Set both minimum shell thicknesses to zero. The nominal wall widths are 1.2 mm for two lines and 1.8 mm for three. Actual widths vary with the geometry.
- Use adaptive cubic infill on 01–05, 07, 09, 11, 17, 19, 26 and 36–43. Use crosshatch on the other 37 parts. The index lists the percentage for each part.
- Use a 5 mm outer brim with zero gap and no skirt. Enable normal automatic supports from the bed only at 40° with 0.62 mm support lines, two top interface layers, a 0.20 mm top gap and 4 mm base spacing. On 26 choose Snug, 5 mm spacing and skip support for bridges up to 12 mm. Turn supports off for 64 and 65. OrcaSlicer generated support for 30 of the 56 parts.
- **Upper 608 retainers (64 and 65)** have a flat 9 mm body with stepped washer recesses. Place the washer side down and the wide bearing pocket up. Check both bridges for sag and the washer seats for flatness. Seat the outer race flush as shown on 29B.
- The trial used 250 °C nozzle and 100 °C bed, with a 10–25% fan range and 30% overhang fan. Use the temperature and surface guidance for your ABS and printer. Avoid drafts and check lifting at the far corners on an unheated chamber build. See [ABS printing guidance](https://help.prusa3d.com/article/abs_2058).
- Lay 36–39 and 42–43 on the broad truss side with the bores horizontal. Clear the split and insert each pair of M3 × 30 clamp screws from the outside, with the nut pockets toward the bed. Check the nut flange sits flush. Inspect the split first layer on 17, 19 and 47. Check the small teeth on 26 with a belt offcut and keep both passages of 44 clear.
- This is a material budget for a prototype. Check layer bonding, insert pullout, frame stiffness and loaded bed-arm creep with independent bed supports. The printed parts have no verified working load. Test duct clearance and heat resistance before use.

### Frame cuts and print setup

Cut **8 × 440 mm** for the four side rails and four uprights, **4 × 460 mm** for the front and rear rails, plus **2 × 260 mm** and **2 × 220 mm** for the bed. With two 12 ft bars, cut 4 × 440, 2 × 460, 1 × 260 and 1 × 220 from each. Allow for saw kerf.

Keep the bottom rails flush with the post bottoms. Clamp the roof rails with their undersides at 421 mm. A straightedge across the roof should clear each post by **1 mm**. This preserves the 401 mm opening for the 400 mm guides. Each foot uses three M5 × 12 buttons with washers and hammer nuts on the post. Measure 20 and 50 mm up the front or rear face and 20 mm up the outer side. A fourth M5 × 12 secures the Ø20/17 × 10 mm rubber pad to a captive hammer nut without a washer. Check the assumed 5.5 mm bore, 10.7 mm head recess and 4 mm rubber web. The screw head must clear the bench. Slide badge 71 into the front slot of the upper 460 mm rail from an open end before closing the roof. Keep all three metal angles at each corner. The one-spool configuration omits the four diagonal braces (13–16). Check frame squareness and racking before operation. Stiffness under motion has not been measured.

Use the supplied STL orientations. Print 26 with the broad front pads down and the belt teeth and bearing seats up. Use a brim and removable supports beneath the overhangs. Keep the side pads intact and clear the left opening for the probe lock. Check that the three bearings seat, the slider moves and a belt offcut engages before fitting the toolhead. Print 27 and 72–74 flat with their bearing grooves up. Check the underside of the bed arms for support removal and keep supports out of the internal passages of 44.

### Z alignment marks

Parts **40 and 41** (Z motor mounts) and **64 and 65** (upper 608 retainers) have alignment V notches. Motor notches are cut into the bottom of the outside flange; the upper retainers use their outside plate edge. Their apices identify the lead-screw station.

Mark **195 mm from the front cut** on each lower side rail and matching roof rail. Extend each line onto the outside face, then align the V apex with it. Each motor mount has two top M5×10 screws and two side M5×12 screws with plain M5 washers, all at 176 and 214 mm. Side holes are Z10 above the rail bottom. Two underside ribs reinforce the mount while leaving the motor back open. The four M3×12 motor screws use Ø6.8 × 5 deep, flat-bottomed seats with 7 mm of plate below them. Check 5 mm engagement in your motor. Upper-retainer screws sit at 182 and 208 mm. Check the shaft and bearing centres as well as the marks before tightening.

The notch is nominally 3 mm wide and 1.5 mm deep. It assists positioning along the rail. It does not establish shaft perpendicularity or correct extrusion squareness.

Start with the two front cuts for the 440 mm rails, the machine-left cut for each 460 mm rail and the bottom cut for each post. Sheets 7A, 7B and 29A show the reference faces.

![Base marking plan](assets/screenshots/frame-base.png)

![Post faces and heights](assets/screenshots/frame-posts.png)

![Roof tower positions](assets/screenshots/frame-roof.png)

![Side rail layout from the front cut](assets/screenshots/z-marking.png)

![Z motor mount alignment notch](assets/screenshots/z-motor-alignment.png)

![Ribbed Z motor mount, underside](assets/screenshots/z-motor-reinforcement.png)

The six bed mounts (36–39, 42, 43) have V notches along their inner tab edges. With the bed frame inverted, mark **20 / 110 / 200 mm from the front cut of each 220 mm side rail**, extend the marks onto the lower inside edge, and align front bearing / T8 nut / rear bearing mounts respectively. On both the underside and the outside face, measure the screw pairs at 13/36, 103/126 and 193/216 mm from that same front cut. Check the axes as well as the marks.

![Bed mount alignment](assets/screenshots/bed-mount-alignment.png)

![Upper lead-screw retainer alignment notch](assets/screenshots/z-retainer-alignment.png)

## Workshop Reference

| Manual pages | Measure from | Check |
| --- | --- | --- |
| 8–15, 29–36 | Bottom of posts and labelled cut ends | 500 × 480 × 441 frame. 693.1 diagonals in plan. Three metal angles in each of eight corners plus the four bed angles. |
| 16–20, 30 | Front cut of each 440 | Smooth rods at 105 and 285. Motor and top bearing at 195. Motor shaft 42.04 mm inward from outer aluminium face or 32.04 from slot centre. |
| 21–28 | Front cut of each 220 | Arm centres 20, 110 and 200. Four M3 × 12 into tapped plastic per brass flange. No inserts in these pilots. |
| 37–39 | Post bottoms | Guides 20–420. Tr8×8 screws 39–439. Rigid couplings 23–48. Motor shaft ends at 33; screw ends at 39, leaving a 6 mm gap. |
| 40–42 | Machine-left end of each 260 | M3 slot nuts at 10 and 250. PEEK spacers 4 high on both crossrails. |
| 43–55 | Roof top | Y rods 38 above. X rods 14 and 64 above. Left drive belt 54.25 above and right 23.25. |
| 56–77 | Toolhead bench | Fit 27 identical M3 inserts. Preload the probe ear screws on 59 and both upper cartridge screws on 64B before closing the duct. Check the short liner against the actual MK8 and Clockwork before closing. |
| 78–85 | Jaw pockets and nozzle | Route lower belt first, check both slide adjusters and test actual probe stow, deployment and trigger. |
| 86–93 | Inventory | 260 separate screws in 11 specifications. Hardware and numbered print references. |

---

## Parts and Sourcing

| Part | What to match at the shop |
| --- | --- |
| 2020 and slot nuts | Test both thread sizes in one offcut. The 10 × 5.8 body must turn across the 6 slot, catch both lips and clamp before the screw bottoms out. Buy 174 M5 and six M3. |
| [Cast corners](https://electrobes.com/product/2020-aluminum-corner-for-extrusion-rod/) | 20 × 20 × 17. Check the leg thickness, slot reach and access for the key. Reject locating tabs that hold a face off the profile. |
| [M3 inserts](https://electrobes.com/product/m3-m4-m5-heat-set-threaded-inserts/) | Ø4.5 × 4. Test one in a Ø4.05 pilot in your chosen ABS. Check seating, thread engagement and pullout before making a full set. |
| [400 mm screws](https://www.diyautomation.pk/products/t8-8-400mm-round-nut) | Right-hand Tr8×8 with four starts. Match both spring-loaded nuts. Rotate one turn and measure 8 mm of travel. A [different 400 mm product](https://hallroadlahore.pk/products/t8-400mmx8mm-threaded-rod-with-brass-nut-in-pakistan) specifies only 2 mm per turn. |
| [Spring nut drawing, pp. 1–2](https://www.handsontec.com/dataspecs/Anti-backlash-T-nut.pdf) | Two 15 mm halves, Ø22 × 4 flange, four M3 holes on Ø16, Ø10.3 body and Ø14 follower. Match the keyed halves, test the four flange screws and compress the spring before engaging threads. The drawing gives no fixed operating preload. CAD shows a 28 mm assembled example with 2 mm tab overlap. Check the actual tabs stay engaged without bottoming and the spring moves freely in the Ø13.3 passage. |
| [Rigid 5-to-8 mm coupling](https://www.servline.com.pk/products/gernal-items-fixed-coupling-d14-25-5-8) | Ø14 × 25 aluminium with supplied grub screws. Set 10 mm motor insertion and 9 mm lead-screw insertion. Verify actual bore depths, fixing dimensions and axial retention. CAD screw positions and M4 fixing envelopes are nominal. No loose ball is used. |
| [608-2Z](https://cdn.skfmediahub.skf.com/api/public/0901d196802809de/pdf_preview_medium/0901d196802809de_pdf_preview_medium.pdf#page=322) | 8 × 22 × 7. The upper guide holds the outer race. Reject a lead screw that binds in the bore or forces the guide sideways. |
| Bed | 310 × 310 × 3 with four plain insulated Ø4.2 holes on a 240 square. The 12 screw goes through 3 of plate and 4 of spacer, leaving 5 below the rail face. Verify thermal movement and flat contact. Punch Ø10 reliefs only in the loose 2 mm magnet. A 1.65 button leaves 0.35 nominal under the sheet. |
| MK8 and 3D Touch | Measure 53 from red top to tip. Probe lengths 41.5 and 46.5 are unpowered estimates. Adjust the slide for the actual nozzle. Prove the powered pin triggers first and clears the bed when stowed. |

These links identify dimensions and sourcing leads. They do not confirm stock in Karachi or a fit for every supplier variant. The screw listing was out of stock when checked. The 400 mm length and the photographs alone cannot establish the thread lead.

---

## Lift Checks

The two screws move a square bed guided by four Ø8 rods. Each upper 608 provides radial guidance only. Rigid couplings secure the motor shafts to the lead screws. The shaft ends remain 6 mm apart, so axial force passes through the coupling fixings. There is no upper thrust lock. The motor bearings must accept the load. NEMA 17 defines a frame size and does not establish an axial rating.

1. Restrain both sides independently. Verify the coupling grips both shafts at the specified insertion depths. Mark each shaft at its coupling. With the bed supported, turn both screws by hand and check for winding springs, misalignment or displaced marks. The coupling must retain the load without axial slip.
2. Weigh the complete moving assembly including the heaviest intended print. At rest, an evenly centred load of mass m kg puts about 9.81 × m / 2 newtons on each shaft. Off-centre loads, acceleration and binding can raise one side considerably. Check actual reactions and supplier axial limits. No working load is established.
3. Test under independent catches and check dial-indicator readings after repeated lifts and holds. Inspect the coupling fixings for slip and printed arms for creep. Reject any combination that settles or binds. Four-start screws can back-drive. Keep hands clear and support the bed before removing drive torque. Repeat these checks after upgrades.

---

## Validation Performed

- The assembly sequence accounts for 602 individual fasteners and inserts across 19 hardware lines. The virtual review screened straight driver access to 260 screws and sampled insertion paths. Use sheet 59 to fit the screws through the loose probe ears first. On 64B, take the upper screws from the step 66 kit. Have a slim ball-ended 2.5 mm key ready before fitting part 44. Actual key reach and fit need a bench check.
- Use sheets 5B–5C to slice and inspect the first layers. Start with 26, 27, 36 and 47. Count successful prints toward the set. Confirm switch actuation and release on 83B before homing. The model shows initial contact roughly 1.5 mm past each nominal negative XY limit. Measure the actual trigger positions during setup.

- R1 reopened with 880 occurrences in seven groups. The [order crosscheck](data/checks/Order%20crosscheck.csv) allocates every occurrence once. A kit or length of stock can account for several solids. The print-stock line includes the hinge offcut.
- The [contact list](data/checks/Contact%20review.csv) carries forward unchanged joints and updates the modified pairs. It records nominal intersections, including the eight screw envelopes in the tapped T8 pilots. It is a fit checklist, not proof of strength or a guarantee of zero interference.
- A nominal rigid-body check of the retained base geometry screened pairs of parts using their swept bounds, then checked potential collisions at 25 mm intervals over 300 mm of relative motion along each relevant axis. No new rigid-body travel conflict was detected at those samples. For rod entry, park the rear stops 15 mm forward and check clearance as you insert the shafts. These checks exclude flexible belt dynamics, actual switch trip points, actual hand clearance, stiffness, thermal growth and manufacturing variation. Verify a cold manual sweep before use.
- All 56 current STLs generated individual OrcaSlicer toolpaths at 0.20 mm layers after a 0.24 mm first layer with a 0.6 mm nozzle and automatic supports except on 64 and 65. This checks slicing only. Test support removal and fit on actual prints. Each exported STL was checked for one closed solid, positive volume and no detected triangle self-intersections. The print index lists the difference in overall dimensions against the CAD solids. Slicer settings and material shrinkage need separate validation.
- Shaft and lead-screw positions are retained. Physical coupling retention still requires testing.
- Test the T8 attachment carefully. The spring envelope is about Ø12.86 in a Ø13.3 passage, with roughly 0.19 mm nominal radial clearance to the nearest screw shank. Test the actual spring, brass flange, printed threads and screw retention under restraint before relying on the lift.

---

## Project Screenshots

These renders, manual illustrations and OrcaSlicer toolpaths show the R1 design before physical testing.

![Rear view of the assembled printer](assets/screenshots/printer-rear.png)

![Centred SCARAB badge and toolhead emblem](assets/screenshots/front-detail.png)

### Frame joints

![Plain foot and rubber pad](assets/screenshots/foot.png)

![Frame joints](assets/screenshots/metal-corners.png)

### Bed frame

![Bed frame](assets/screenshots/bed-frame.png)

### Z bearing clamp

![Z bearing clamp](assets/screenshots/z-bearing-clamp.png)

### T8 nut mount

![T8 nut mount](assets/screenshots/t8-mount.png)

### Lead screw coupling

![Lead screw coupling](assets/screenshots/lead-screw.png)

### Bed stack

![Spacer locations on the two horizontal rails](assets/screenshots/bed-spacers.png)

![Bed stack](assets/screenshots/bed-stack.png)

### Idler section

![Idler section](assets/screenshots/idler-section.png)

### X beam

![X beam](assets/screenshots/x-beam.png)

### Rod installation

![Rod installation](assets/screenshots/rod-installation.png)

### Carriage

Part 26 has tapered sides and uses four separate rear jaws, three LM8UU bearings and the original eight M3 × 16 socket screws. Install the captive nuts before covering the side slots. The left window gives access to the probe lock.

![Toolhead face and bearing seats on part 26](assets/screenshots/carriage-detail.jpg)

Print with the front pads down, the bearing channels up and a 5 mm outer brim. Use 0.20 mm layers after a 0.24 mm first layer, two walls, five top and bottom layers and 25% adaptive cubic infill. The carriage uses an estimated 44.32 g including supports and brim at 1.04 g/cm³. Check the probe slide and bearing fit after support removal.

![Front pads on the bed with supports hidden](assets/screenshots/carriage-orientation.jpg)

![First layer, intermediate section and completed slice. Gold shows removable supports and grey shows the brim.](assets/screenshots/carriage-slice.png)

![Carriage](assets/screenshots/carriage.png)

### Probe slide

![Probe slide](assets/screenshots/probe-slide.png)

### MK8 hotend

![MK8 hotend](assets/screenshots/mk8-hotend.png)

### Direct drive

![Direct drive](assets/screenshots/direct-drive.png)

### Cooling

![Cooling](assets/screenshots/cooling.png)

### Belt routing

From one 5 m roll of 6 mm wide GT2, cut two 2,000 mm blanks. Mark each at **1,942 mm** from a valley to the corresponding valley 971 pitches away. The nominal model path at a 30 mm drive offset is 1,880.2 mm of straights plus 61.3 mm of wrap, including both seated ends. Check the actual fit before trimming. See sheets 77A–77F.

Hold the head against the bearings. Set both shafts 29 mm behind the rear aluminium face. Fit the first jaw, route the free end and check the mark at the seated tip position with slight slack. Trim off the machine. Leave the nominal 0.2 mm tip gap shown on 77F. Seat six teeth per end and fit the second jaw. Keep the head supported until both belts are captured. Each jaw uses two existing M3 × 16 screws.

![Rear view of three bearings and four belt ends](assets/screenshots/carriage-open.png)

![Exploded carriage from above](assets/screenshots/carriage-exploded.png)

![Exploded carriage from below and inside jaw faces](assets/screenshots/carriage-below.png)

![Belt tooth engagement in section](assets/screenshots/belt-section.png)

![Four separate jaws viewed from behind](assets/screenshots/belt-jaws.png)

![Lower B from right jaw 27 to left jaw 72](assets/screenshots/belt-routing.png)

![Upper A from left jaw 73 to right jaw 74](assets/screenshots/upper-belt.png)

Each rear motor adjusts one belt. Square the beam and centre the carriage. Compare the lower left and upper right outside spans at 150 mm between front and moving toothed axles. Match repeated plucks with small adjuster movements, keeping shaft offsets within 29–33 mm. Lock and recheck. Equal pitch on matching spans compares tension. Absolute tension, retention and strength still need physical testing.

### Probe clearance

![Probe clearance](assets/screenshots/probe-clearance.png)

---

## Full Manual Preview

Use the [front orientation guide](assets/screenshots/overview.png) to identify machine left and right. [Open the PDF](docs/SCARAB_300_R1_Assembly.pdf) for full-size drawings and navigation. Use sheet 57A to track the 27 inserts and sheet 83A for the manual travel check. Printed page labels match the STL index.

![Manual pages, sheet 1](assets/screenshots/manual-review-01.png)

![Manual pages, sheet 2](assets/screenshots/manual-review-02.png)

![Manual pages, sheet 3](assets/screenshots/manual-review-03.png)

![Manual pages, sheet 4](assets/screenshots/manual-review-04.png)

![Manual pages, sheet 5](assets/screenshots/manual-review-05.png)

![Manual pages, sheet 6](assets/screenshots/manual-review-06.png)

![Manual pages, sheet 7](assets/screenshots/manual-review-07.png)

![Manual pages, sheet 8](assets/screenshots/manual-review-08.png)

![Manual pages, sheet 9](assets/screenshots/manual-review-09.png)

![Manual pages, sheet 10](assets/screenshots/manual-review-10.png)

![Manual pages, sheet 11](assets/screenshots/manual-review-11.png)

![Manual pages, sheet 12](assets/screenshots/manual-review-12.png)

---

## Credits and References

This is an independent adaptation. Changes include the 400 mm shaft seats, printed idler rings, frame size, bed and lift integration, carriage, adjustable probe, MK8 cooling outlets, hardware representations, assembly drawings and Scarab markings.

- [BugBu by Royce Rentz](https://github.com/Rolls17/BugBu#readme) supplies the frame and gantry basis. Retain attribution and the [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) noncommercial restriction for that material.
- [Voron Design](https://github.com/VoronDesign/Voron-1) supplies the Voron 1.8 and Afterburner design references. See [the supplied licence](Voron-LICENSE.md) and [Voron 2.4](https://github.com/VoronDesign/Voron-2) for the bed-mount reference.
- The supplied MK8 front and rear modifications are associated with [Printables model 164700](https://www.printables.com/model/164700). Confirm the original author, permission to modify and redistribute, and required notices before further redistribution. Check source-file obligations and compatibility of all included licences. This folder has no blanket redistribution clearance.

---

## Contributions and Build Reports

Open an issue with the part ID, manual page, measurements and photographs of the problem. For printed fit problems, include material, print settings and actual hardware dimensions. For movement problems, identify the position and the contacting parts.

Proposed modifications should include design files, STLs, hardware changes and evidence of fit and retained travel. Report any loss of travel or change in load. Physical build reports help establish what the digital model cannot prove.

---

## Release History

The R1 base printer uses 440 mm posts, screw-mounted rubber feet, revised towers, a slide-in rail badge, a tapered three-bearing carriage and six side-printed bed arms. Use the matching STEP, print index and manual together. The base assembly excludes panels, enclosure hardware and electronics.
