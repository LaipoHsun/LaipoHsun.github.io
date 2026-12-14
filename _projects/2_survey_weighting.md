---
layout: page
title: Non-probability survey integration
description: PAPP-BART pseudo-weights for a 17-wave online panel, benchmarked against TEDS.
importance: 2
category: research
github: https://github.com/LaipoHsun/Non-prob-survey-integration
---

Survey weighting for the NTU Web Survey (NTUWS), built at the Social Network Study Lab, NTU (advisor: Chih-Sheng Hsieh).

- Harmonised **17 waves** of a non-probability online panel (2022–2026; 14,870 members), reconciling party feeling-thermometer scales and
  party-identification wordings across waves.
- Implemented two-stage **PAPP-BART** pseudo-weights against the TEDS 2025 probability benchmark and compared them with raking in a 2×2 design
  (demographic vs. demographic + party thermometers). PAPP-BART reduced the party-identification TVD from **17.16 to 6.59** percentage points
  (raking: 10.44).
- Validated the weights on outcomes held out of estimation (2020 and 2024 presidential vote; leave-one-thermometer-out), with several bootstrap
  schemes and a simulation study of three selection mechanisms.

**Tools:** R, BART, raking, bootstrap, simulation.

[Code on GitHub](https://github.com/LaipoHsun/Non-prob-survey-integration)
