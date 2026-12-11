# Retrospective — LA-02: A Guided Stage for the Thermal Probe

**Date:** December 10, 2026 (development date from the research conversation; published as a retrospective entry)  
**Category:** Mechanical integration and component research  
**Status:** Exploratory engineering research — not an approved design

## Objective

Narrow the vertical measurement subsystem to a guided lead-screw stage and explore how a force sensor, thermal break, and interchangeable heated probe could fit the proposed UGV01 chassis. The UGV01 is a dimensional reference, not a committed final chassis.

## Work performed

This entry records desk research and conceptual mechanical integration only. Candidate categories included guided miniature lead-screw stages, threaded inline tension/compression load cells, M3/M6 thread adapters, carriage brackets, thermal-break materials, and interchangeable probe holders. Static examples replace the original interactive force, thermal-conduction, packaging, and simulated-cycle controls. The accompanying PDF includes the detailed comparison tables, conceptual diagrams, calculations, source links, and a printable checklist.

No physical assembly, supplier email, purchase, or test result is documented by this research snapshot. The response referred to product image-search cards rather than attached supplier photographs; the accompanying engineering figures are original conceptual diagrams, not product images or dimensioned drawings.

## Findings

### Why investigate a guided stage?

A guided carriage offers a stable mounting surface for the tool and helps resist probe rotation and sideways movement. A modular tool below the carriage could allow the load cell, heater, thermal isolation, or probe holder to change without replacing the stage. The research therefore gives LA-02 (a guided stepper-driven stage) priority for further investigation, while retaining the lighter telescoping LA-01 concept as a rapid-prototype alternative.

### Chassis envelope

The earlier research quoted the Waveshare UGV01 as approximately 9.09 inches long, 7.76 inches wide, and 5.94 inches high, with 6.69-inch mounting-rail center spacing and a 13.67-pound manufacturer-rated driving payload. These figures and the chassis weight and rail details need confirmation against current manufacturer documentation and the actual unit. The payload rating does not establish how much downward force the robot can apply without lifting, tilting, or flexing.

Suggested research targets—not approved requirements—were 5.0–5.91 inches of stage travel, stage length under 10 inches, width under 1.75 inches, a load-cell and probe-holder diameter under 0.80 inches, a 0.75–1.50-inch thermal break, and a complete vertical subsystem ideally below 2 pounds.

### Guided-stage shortlist

- **LS-01 — ModuSystems NEMA 11:** The earlier response reported a 5.91-inch travel option, approximately 7.58-inch body, 1.31/1.77-inch motor options, 8.89–9.35-inch estimated combined length, approximately 1.14-inch width, four M2.5 carriage holes, and 33 lbf published continuous thrust. It is a promising dimensional lead, but its thrust is far greater than the preliminary measurement-force range. Confirm current drawing, motor configuration, CAD model, force limits, price, and mount clearances before selection.
- **LS-02 — DURAFORCE T6×1 NEMA 11:** A 150 mm travel configuration and 1 mm screw lead were considered attractive for bench experiments. Current availability, mass, mounting pattern, full drawing, and ratings were not verified; do not order until those details are confirmed.
- **LS-03 — Modular MGN9 stage:** A custom rail, screw, and stepper assembly provides dimensional control but requires more fabrication and alignment.

### Force measurement and interfaces

The term “pressure sensor” was refined to an axial compression or inline tension/compression load cell, because the goal is to measure force applied to the probe. The **FUTEK LCM100** was the priority sensor lead; the earlier response described a compact body with M3 × 0.5 male threads at both ends and a range of variants. A reported IP67 QSH01983 variant may be relevant around meltwater. The **Forsentek FL13** was a larger M6-threaded alternative. Exact model drawings, capacity, sealing, calibration, mounting torque, temperature tolerance, current pricing, and cable details require supplier confirmation.

M3 female coupling standoffs and M3/M6 adapter concepts could support mock-ups. Final joints need verified thread engagement and load-cell mounting instructions. Carriage adapter concepts range from an inexpensive drilled angle bracket to a compact machined 6061 block. A short probe-axis offset helps reduce bending at the carriage.

### Thermal isolation and probe holding

Thermal-break candidates were MACOR machinable glass ceramic, PEEK, zirconia, and a thin-wall metallic heat break. Material names alone do not establish suitability: grade-specific conductivity, strength, temperature behavior, moisture tolerance, thermal cycling, and loaded geometry all matter. A retained ceramic spacer may conduct heat through its fasteners; a thin-wall metal neck may reduce cross-section but still needs fatigue and heat-path evaluation.

Probe holders remain open until heater manufacturers provide sheath diameter, clamp zone, allowable axial load, lead-wire strain relief, and any threaded or cartridge option. ER8 and ER11 collets offer interchangeable clamping concepts; a split clamp may be lighter and less expensive after probe dimensions are known. Do not clamp the heater sheath or termination without supplier approval.

## Static examples

The detailed PDF includes these non-interactive examples:

- **Tip pressure:** At 1 lbf, a flat 1/8-inch circular tip corresponds to about 81.5 psi, a 1/4-inch tip to 20.4 psi, and a 3/8-inch tip to 9.1 psi. At 2 lbf, the values double. This is ideal contact pressure, not a validated safe threshold. The earlier research suggested starting between 0.25 and 2 lbf on sacrificial samples.
- **Stepper increment:** With 200 full steps per revolution and a 1 mm/revolution lead screw, the theoretical increment is about 0.000197 inches per full step and 0.0000123 inches per 1/16 microstep. These increments do not equal measurement accuracy; backlash, deflection, missed steps, thermal expansion, and robot movement remain.
- **Thermal conduction:** For an assumed 0.25-inch diameter, 1-inch-long MACOR rod between fixed 400°F and 100°F ends, using the cited representative conductivity of 1.7 W/m·K, the idealized conduction estimate is about 0.45 W. It omits other heat paths and does not predict load-cell temperature.
- **Packaging:** A static comparison shows how a longer stage can approach or exceed the UGV01’s reported 9.09-inch chassis length. The exact stage length and tool envelope require the supplier drawing and a mounted CAD layout; vertical component lengths overlap and should not simply be added.

The original simulated penetration control contained hypothetical values only and is not represented as test data. Force rise may indicate floor contact, inadequate heating, debris, or refreezing; it cannot identify the floor by itself.

## Open questions

- What travel is actually required for the final platform geometry, and what is the deployed/stowed envelope?
- Can the UGV01 mount carry the assembly while resisting probe reaction without lifting or tilting?
- Which load-cell capacity provides useful resolution while tolerating transients?
- What thermal exposure can the chosen sensor tolerate, and how will the temperature near it be measured?
- What probe diameter, clamp zone, and axial loads will heater suppliers permit?
- What mechanism limits excessive force if the stage can produce much more thrust than the probe should apply?
- What experimentally validated signal distinguishes rink floor from melt, debris, heater failure, or refreezing?
- Can the ESP32 and existing power architecture support the motor, sensor conditioning, heater control, travel limits, and emergency stop after a power-budget review?

## Next steps

1. Request a current ModuSystems drawing, STEP model, quote, thrust details, and exact carriage interface.
2. Ask FUTEK and Forsentek for exact variant drawings, capacities, temperature limits, ingress protection, calibration, and mounting instructions.
3. Ask heater suppliers for dimensional and axial-load constraints before selecting a holder.
4. Compare thermal-break materials using grade-specific data and evaluate a temperature sensor near the load cell.
5. Build a mechanically limited bench fixture with independent travel stops, heater cutoff, fuse, and emergency stop.
6. Use sacrificial ice samples to characterize low-force contact and thermal penetration; log force, position, temperature, and time.
7. Confirm the chassis envelope, mount stiffness, stability, and collision clearance before integrating the subsystem.

## Validation status

**Desk research and conceptual diagrams only.** Supplier specifications, availability, and prices reproduced from the earlier research response are not independently verified in this entry. No physical prototype, calibration, thermal test, ice test, floor-contact threshold, or measurement-accuracy result is documented. The concept must not be treated as an approved rink.bot design.

## References

- [Waveshare UGV01](https://www.waveshare.com/product/robotics/mobile-robots/ugv01.htm)
- [ModuSystems NEMA 11 drawing](https://modusystems.com/wp-content/uploads/NEMA-11-LS.pdf)
- [DURAFORCE 150 mm stage](https://www.duraforce.com/products/150mm-effective-travel-length-mini-guide-lead-screw-t6x1-w-nema11-stepper-motor?variant=53042293506321)
- [DURAFORCE 200 mm stage](https://www.duraforce.com/products/200mm-t6-1-mini-linear-rail-module-leadscrew-stage-actuator-with-nema11-stepper?variant=53042285838609)
- [FUTEK LCM100 family](https://www.futek.com/store/load-cells/threaded-in-line-load-cells/miniature-threaded-in-line-lcm100/mcp03544)
- [FUTEK QSH01983](https://www.futek.com/store/load-cells/load-button/miniature-threaded-in-line-lcm100/qsh01983)
- [Forsentek FL13](https://www.forsensor.com/quality-10563524-miniature-tension-compression-load-cell-5kg-10kg-20kg-50kg-100kgf)
- [Corning MACOR material information](https://www.corning.com/worldwide/en/products/advanced-optics/product-materials/specialty-glass-and-glass-ceramics/glass-ceramics/macor-machinable-glass-ceramic.html)
