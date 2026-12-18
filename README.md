# rink.bot
Autonomous systems for ice rink operations. Founded June 2026
**Active prototyping**
rink.bot is an independent robotics development project exploring autonomous systems for ice rink maintenance, surface analysis, and facility operations. Current work is centered on a compact mobile platform for ice navigation, spatial data collection, and repeatable ice-depth measurements.
<p align="center">  <img src="assets/rinkbot-bench-prototype.jpg" alt="First-generation rink.bot mobile platform undergoing bench development" width="350"></p>
*First-generation mobile platform undergoing bench development.*
## Areas of development
- Embedded systems and motor control- Autonomous navigation and localization- Ice-depth measurement- Sensor integration and telemetry- Operational data collection
## Engineering diagrams
These branded drawings are concept/reference graphics based on the supplied component material. They are not build instructions or confirmed rink.bot specifications. Verify selected hardware, pinouts, voltage levels, and dimensions before assembly.
<p align="center">  <img src="assets/top-plate-off-wiring.svg" alt="Angled rink.bot tracked platform concept with the top plate removed and wiring visible" width="720"></p>
- <u>[Platform overview and reference dimensions](assets/platform-overview-branded.jpg)</u>- <u>[System wiring reference](assets/system-wiring-branded.jpg)</u>- <u>[Motor module and encoder connector guide](assets/motor-module-guide.svg)</u>- <u>[Motor reference sheet](assets/motor-reference.svg)</u>
## Development status
The project is in an early prototyping phase. The repository currently contains planning documents and untested engineering scaffolding; hardware interfaces, algorithms, and operating procedures remain under development. No performance claims or test results are implied.
See the <u>[development roadmap](docs/ROADMAP.md)</u> for the current focus and planned work. Detailed progress notes will be shared through the <u>[rink.bot website](https://rink.bot)</u> and a future devblog.

## Recent development journal

- **Dec 10 — LA-02 guided stage research:** compared stage, load-cell, thermal-break and probe-holder concepts; exploratory, with supplier details still unverified. [Full entry](docs/2026-12-la02-guided-stage-journal.md) · [Research PDF](docs/rinkbot_LA-02_guided_stage_thermal_probe_research.pdf)


- **Dec 10 — Cartridge heater research:** compared miniature heater options; research only, and supplier outreach was not confirmed sent. [Full retrospective journal](docs/journal/2026-12.md)
- **Dec 9 — Measurement architecture:** outlined single-step and multi-step options; neither is selected or validated. [Full retrospective journal](docs/journal/2026-12.md)

- **Dec 17 — Non-destructive ice thickness research:** reviewed rink-specific ultrasound precedents, commercial and open-hardware instrumentation, and alternatives to drilling. Research only; field accuracy and integration remain unverified. [Full entry](docs/research/2026-12-17-nondestructive-ice-thickness.md) · [1982 technical note (PDF)](docs/research/En13-6-1-82-06-eng.pdf)

- **Dec 8 — Electrical integration:** documented missing components and connector questions; no powered motor test is confirmed. [Full retrospective journal](docs/journal/2026-12.md)

Use [docs/JOURNAL_FORMAT.md](docs/JOURNAL_FORMAT.md) for future full entries. README updates are curated and maintained manually.

## Repository map
- <u>[Firmware](firmware/README.md)</u> — firmware structure and bring-up notes- <u>[Hardware](hardware/README.md)</u> — platform and integration notes
- [Navigation](navigation/README.md) — navigation and localization scaffolding
- [Sensors](sensors/README.md) — sensor interface notes
- [Testing](testing/README.md) — verification approach
- [Roadmap](docs/ROADMAP.md) — roadmap and project documentation

## Privacy and scope

This public repository intentionally excludes proprietary measurement designs, credentials, private facility information, and site-specific operational data.

## License

No license has been selected. Unless a license is added, standard copyright rules apply and reuse is not granted.

## Platform illustration

<p align="center">
  <img src="assets/rinkbot-platform-illustration.jpg" alt="Technical line illustration of the tracked rink.bot prototype platform" width="720">
</p>

*Concept illustration based on the current platform reference; not a manufacturing drawing.*

## Technical documentation

The Plan D technical white paper is included as a project reference.

- [Plan D technical white paper (PDF)](docs/rinkbot_Plan_D_Technical_White_Paper.pdf)
