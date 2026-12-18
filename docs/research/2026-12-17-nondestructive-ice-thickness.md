# Non-destructive ice thickness measurement — ultrasonic and alternative sensing

**Development date:** December 17, 2026  
**Category:** Ice-depth measurement, sensors, research  
**Validation status:** Research only — no rink.bot instrument or field test has been completed.

## Objective

Investigate whether rink.bot can measure the full thickness of a layered artificial ice sheet without drilling or melting a hole. The initial working range is up to 2.5 in (63.5 mm); the intended test sheet is no more than about 2 in (50.8 mm). The desired accuracy is ±0.010 in (±0.254 mm), with ±0.001 in (±0.0254 mm) a stretch goal, not a verified specification. Prefer an instrument that can exchange measurements with a Raspberry Pi over USB and eventually operate autonomously.

## Work performed

Reviewed historical ice-metrology literature, rink-specific ultrasonic precedents, industrial thickness gauges, and open-hardware ultrasound acquisition systems. Compared the implications of contact pulse-echo ultrasound, radar and other non-drilling approaches. Identified questions for manufacturers and an open-hardware developer. No purchases, successful outreach, or physical tests are asserted.

## Findings

### Ultrasonic pulse-echo: strongest near-term research candidate

A contact transducer sends a short acoustic pulse into the ice and measures the round-trip time to a reflecting boundary. With known longitudinal sound velocity **v**, thickness **d = v × Δt / 2**. Here the desired echo is the ice-to-substrate interface, not a paint layer or internal defect. The sensor needs consistent acoustic coupling and sufficient bandwidth, dynamic range and time resolution. Conventional air-coupled distance/sonar sensors measure the upper surface; simply substituting one for the contact transducer does not establish the ice thickness.

There is meaningful rink precedent, not merely a theoretical proposal:

- Prec“Ice” Technology's [US 8,132,461 B2](https://patents.google.com/patent/US8132461B2/en) describes a portable acoustic rink survey device. Becker Arena Products historically distributed the [IceTec IT8](https://skateisi-staging.1p.agency/wp-content/uploads/2017/06/2008MayJun.pdf#page=4), advertised for concrete- and sand-base rinks. This establishes a prior commercial approach, not present-day availability, accuracy, integration support or patent freedom to operate.
- In [KTH's *Energy Usage in Ice Rink Resurfacing*, §4.4](https://kth.diva-portal.org/smash/get/diva2%3A1138683/FULLTEXT01.pdf), a metal-pipe thickness meter was adjusted to ice velocity and compared with physical measurements. One rink point measured 40.0 mm by drilling and 40.5 mm by ultrasound, while another differed by 9.8 mm. Inclusions, poor contact and air produced very shallow readings; the approach did not succeed uniformly. Even 0.5 mm (0.0197 in) exceeds our desired ±0.010 in error.
- Hansman and Kirby's [1986 ice-accretion study](https://ntrs.nasa.gov/citations/19860035122) reported ±0.5 mm with pulse-echo ultrasound on aircraft-related icing experiments. This corroborates acoustic measurement feasibility, but its geometry and ice conditions differ from painted rink ice.

### Candidate instrumentation

| Candidate | Potential advantage | Outstanding limitation |
| --- | --- | --- |
| [DeFelsko PosiTector UTG](https://www.defelsko.com/positector-utg), Advanced body, C/C LF/M probes | Portable integrated industrial gauge, adjustable velocity and A-scan display; digital data options. C nominally 5 MHz, C LF 2.25 MHz; compare low-frequency penetration against higher-frequency resolution and multi-echo options. | Intended for industrial materials, not confirmed rink ice. Determine ice velocity range, near-surface dead zone, access to live readings and underlying echo data, external triggering and Linux/Pi interface. Rental or demonstration before purchase is preferable. |
| [pic0rick](https://un0rick.cc/pic0rick), [USB/raw-data FAQ](https://un0rick.cc/pic0rick/faq) | Open-hardware ultrasound acquisition board; RP2040/RP2350 support, 60 MS/s 10-bit ADC, raw acquisitions via USB, Python library. Enables inspection and custom echo-picking rather than trusting an opaque thickness number. | Not a plug-and-play ice gauge; requires compatible transducer, pulser configuration, coupling, calibration, packaging and signal processing. No verified rink-ice results. |
| Other digital industrial USB thickness meters | Potentially lower-cost, packaged measurement path. | Host connectivity alone is insufficient: verify programmable ice sound velocity, usable echo information, trigger/read protocol and repeatability. |
| Radar/GPR, electromagnetic induction | Non-acoustic alternatives potentially applicable to subsurface interfaces. | Thin-layer separation, dielectric calibration, substrate and metal/refrigeration-system interactions, footprint, and resolution must be demonstrated. |
| Optical/OCT or other optical ranging | Potential for non-contact interface imaging in suitable transparent samples. | Visible opacity, paint, ice scattering and practical depth penetration are significant unknowns. |
| Rolling/contact ultrasound | Possible route to higher sampling rate over a moving chassis. | Coupling, pressure and motion artifacts must first be solved at stationary measurement points. |
| Laser/optical surface leveling | Useful for elevation or a surface-profile map. | Surface elevation is not absolute thickness without a registered substrate reference. |

At an illustrative ice velocity of 3,860 m/s, a 2.5-in sheet has an approximately 32.9 μs round trip. A 60 MS/s acquisition has about 0.032 mm (0.00127 in) nominal one-sample axial spacing at that velocity. This is **not** real thickness accuracy: pulse bandwidth, echo detection, calibration, temperature, layering, coupling, and noise dominate the error budget.

### Main engineering risk

Painted, built-up rink ice may include dispersed microbubbles, layer boundaries, impurities, variable grain structure, temperature gradients, and rough or wet surfaces. These may attenuate or scatter the acoustic pulse, shift effective propagation velocity, or produce false echoes that precede the true substrate return. A short but plausible reading must not be automatically accepted as a depth. Store trace or quality information, calibration and validity alongside measurement, location, units and time. Failed or ambiguous measurements should be reported as invalid rather than filled with an invented value.

### Historical reference: 1982 Canadian technical note

A.S. Watson, *A Note on Instrumentation Techniques for the Measurement of River Ice Thickness and Certain Related Parameters*, Technical Note E82-06, National Water Research Institute, Hydraulics Division, Environment Canada, September 1982.

- [Government of Canada publication record](https://publications.gc.ca/site/eng/9.874811/publication.html)
- [Archived reference PDF](En13-6-1-82-06-eng.pdf) · [Official original PDF](https://publications.gc.ca/collections/collection_2019/eccc/en13-6/En13-6-1-82-06-eng.pdf)

The archived file is an unaltered copy of the official Government of Canada publication, supplied for public non-commercial research reference. rink.bot is not affiliated with or endorsed by the Government of Canada. See [Crown copyright reproduction conditions](https://www.canada.ca/en/canadian-heritage/services/crown-copyright-request.html).

This review compares impulse radar, top-contact ultrasonic gauging, upward acoustic sounding from underneath, and electromagnetic induction. Its field objective was river-ice thickness at centimetre-scale accuracy, so it is conceptually valuable but not evidence that rink.bot can meet submillimetre accuracy or operate on a concrete substrate. Its authors emphasized practical comparative testing instead of treating any method as universally superior.

## Open questions

- Can the actual slab echo be distinguished from the paint layer and bubble-related returns across realistic built-up ice?
- Which frequency, transducer geometry, coupling medium, contact force and temperature calibration produce a valid signal without altering the rink surface?
- Is a packaged commercial gauge capable of live USB acquisition under Linux, including echo/confidence information, or is a raw-waveform board necessary?
- Is there an extant IceTec device, demonstration, or support route that can provide a practical benchmark?
- What proportion of valid locations actually meets the desired ±0.010 in error?

## Next steps

1. Request technical guidance from DeFelsko and the un0rick/pic0rick developer: prior ice or rink applications, recommendations for frequency and probe, layer and microbubble effects, raw A-scan access, and live Pi-compatible interface. Investigate the historical IceTec product with its distributor. Outreach/sending remains unconfirmed.
2. Test on known-thickness sacrificial samples before rink deployment: clear ice, painted and layered ice, intentionally aerated ice, multiple temperatures and thicknesses, and representative substrate interfaces.
3. Compare repeated acoustic readings against independently measured physical thickness. Log bias, repeatability, maximum absolute error, invalid-read rate, coupling conditions and ambiguous echoes. Retain raw traces when available.
4. Treat the ±0.010 in goal as a test acceptance criterion, not an advertised capability. Do not select a production sensor or abandon mechanical/thermal measurement options until realistic sample comparisons establish reliability.

**Decision:** Add ultrasound as a parallel research branch, with the potential to reduce rink damage and simplify the measurement mechanism. Retain the existing mechanical approach as a comparison/fallback until the non-destructive method is validated.
