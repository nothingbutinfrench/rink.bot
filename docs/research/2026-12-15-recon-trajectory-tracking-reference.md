# Research reference: Recon chassis in published trajectory-tracking research

**Date reviewed:** 2026-12-15  
**Category:** Mobility, motor control, localization  
**Validation status:** Literature review only; no rink.bot hardware validation.

## Citation
Guffanti, D., Mora Murillo, M. F., Bustamante Sanchez, S., Obregón Gutiérrez, J. O., Hinojosa, M. A., Brunete, A., Hernando, M., & Álvarez, D. (2026). *Robust Model Predictive Control with a Dynamic Look-Ahead Re-Entry Strategy for Trajectory Tracking of Differential-Drive Robots*. Sensors, 26(2), 520. https://doi.org/10.3390/s26020520

- [Full article, PubMed Central (PMC12845739)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12845739/)
- [PubMed record (PMID 41600318)](https://pubmed.ncbi.nlm.nih.gov/41600318/)

## Objective and work performed
Reviewed independent published research for precedents for a goBILDA Recon chassis operating as a trajectory-control platform.

## Findings
The study's experimental platform used a four-wheel Recon chassis with four 312 RPM Yellow Jacket 5203 planetary motors (19.2:1 gear ratio), integrated quadrature encoders (537.7 pulses per output-shaft revolution), two RoboClaw 2×15A dual-channel drivers, an STM32F207ZG microcontroller, a WT901C-TTL IMU, and a Slamtec A2 2D LiDAR. The authors evaluated model-predictive trajectory tracking with dynamic look-ahead re-entry. This provides an independent precedent for modular motor control and localization on the chassis family.

## Relevance and limitations
The reference does not establish traction on ice, water resistance, measurement precision, or suitability under probe loads. The study is by independent researchers and indexed by PubMed Central; it is not an NIH-authored or NIH-endorsed rink.bot study. No purchase, implementation, or experimental validation is claimed.

## Open questions and next steps
- Confirm chassis fit, traction, and motor current under representative loads.
- Evaluate individual wheel feedback, motor control, and localization requirements.
- Review control methods before physical testing.
- Use this literature as a reference, not evidence of rink.bot performance.
