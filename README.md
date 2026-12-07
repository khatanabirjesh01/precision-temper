# precision-temper

**Universal Hardware Precision Tempered-Glass Applicator for Any Smartphone**

`precision-temper` is an open hardware project focused on designing and building a universal mechanical (and optionally electro-mechanical) fixture that aligns and laminates tempered-glass screen protectors onto **any** smartphone with sub-millimeter repeatability, minimal dust contamination, and zero trapped air bubbles.

---

## Why This Exists

Applying tempered glass by hand—or with cheap disposable plastic trays—has several persistent problems:

- **Device-specific waste:** Standard alignment frames only fit one exact phone model and become useless as new phones launch.
- **Misalignment:** Even a 0.5 mm offset can cover sensors, interfere with front cameras, or lift at the edges when used with a phone case.
- **Camera bump tilt:** Modern smartphones rarely lie flat on their backs, causing uneven contact and poor glass seating.
- **Trapped air & dust:** Uneven manual pressure traps bubbles and pulls in airborne dust during placement.

`precision-temper` solves this at the hardware level with a **universal, reusable precision jig** that adapts mechanically to different phone dimensions instead of relying on model-specific molds.

---

## Core Hardware Design Goals

- **Universal Phone Compatibility:** Adjustable self-centering clamp/rail mechanism that accommodates a wide range of smartphone widths, lengths, and thicknesses without swapping model-specific trays.
- **Level Support with Camera-Bump Clearance:** Raised or segmented support pads so the display glass always sits level and rigid regardless of rear camera module protrusion.
- **High-Repeatability Glass Alignment:** Precision upper carrier stage that registers the tempered glass parallel to the phone's centerline and display edges.
- **Progressive Lamination (Bubble-Free):** Controlled lowering and a compliant roller / squeegee pass that bonds the adhesive progressively from one edge (or centerline) outward to expel air.
- **Dust Mitigation:** Quick-prep workflow and optional enclosure/cover to shield the cleaned screen during the peel-and-apply window.
- **Accessible Fabrication:** Designed around standard hardware components (linear guides, lead screws/gears, silicone pads, fasteners) paired with 3D-printed, laser-cut, or CNC-machined structural parts.

---

## Proposed Hardware Subsystems

> **Status:** Early concept / architecture definition. Exact CAD, BOM, and electronics specs will be added as prototypes are built.

1. **Base & Self-Centering Phone Bed**
   - Opposing synchronized jaws (e.g., dual-thread lead screw or rack-and-pinion) to automatically center any phone along its X/Y axes.
   - Non-marring TPU/silicone contact faces to hold devices securely without scratching frames or pressing side buttons.
2. **Camera-Bump Compensation Stage**
   - Recessed or height-adjustable support zones so the phone's screen plane stays parallel to the fixture base.
3. **Upper Glass Carrier & Registration Frame**
   - Hinged or vertically guided frame using micro-suction pads or adjustable edge stops to hold the tempered glass flat during backing-film removal and alignment.
   - Fine X/Y/theta adjustment (mechanical stops, vernier/scale, or optical reference) for accurate placement relative to bezels and cutouts.
4. **Controlled Drop & Lamination Mechanism**
   - Damped lowering path onto the screen surface followed by a compliant silicone roller or linear sweep for uniform bonding pressure.
5. **Optional Future Automation (V2+)**
   - Stepper-driven centering and lamination pass, load-cell pressure limiting, and camera-assisted alignment for shop/kiosk repeatability.

---

## Intended Workflow

1. **Mount & Center:** Place the phone in the universal bed; tighten/close the self-centering mechanism so the device sits flat and centered.
2. **Prep Screen:** Clean the display with alcohol wipe, microfiber cloth, and dust absorber.
3. **Load Glass:** Seat the tempered glass in the upper carrier frame and align to the display reference.
4. **Peel & Apply:** Remove the protective adhesive liner, lower the carrier smoothly onto the screen, and run the lamination roller pass.
5. **Release:** Open the carrier and clamps, then remove the finished phone.

---

## Roadmap

- [ ] Define dimensional envelope (min/max phone width, length, thickness, and camera bump heights) and target alignment tolerance.
- [ ] Design Version 1 mechanical prototype CAD (self-centering bed + hinged glass carrier + lamination roller).
- [ ] Build and test V1 across multiple phone sizes and bezel styles.
- [ ] Document Bill of Materials (BOM), print/machining files, and assembly instructions.
- [ ] Evaluate semi-automated / motorized and optical-alignment upgrades.

---

## Project Scope & Notes

This repository is currently in the **hardware planning and documentation stage**. Contributions, mechanical design ideas, and tolerance feedback are welcome as the first prototype architecture takes shape.
