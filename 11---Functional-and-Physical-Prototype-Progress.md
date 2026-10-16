# 11 - Functional and Physical Prototype Progress

Gallery Echoes has a React/Vite frontend prototype and a physical colour-feedback prototype reported in team records. Their implementation boundaries differ; the repository does not contain firmware for the physical device.

## Functional frontend

The repository contains a React/Vite application with 23 routes. It includes page navigation and simulated interactions for wristband use, NFC scanning, team pairing and map locations. Visuals use prepared local assets. Sketch uploads and likes remain in page-session state and reset on refresh; there is no shared backend storage for visitor contributions.

The README links to a deployed demo: [Gallery Echoes web prototype](https://gallery-echoes.vercel.app/). Availability depends on the deployment remaining active.

## Physical colour feedback

Stand-up records report that the team moved from an unreliable external LED strip to the Nano ESP32 onboard RGB light. Phone colour selection was connected to the light over Wi-Fi, followed by seven wearable/physical prototype interviews.

Physical-device source code is absent, so the hardware implementation cannot be reproduced from the repository. These hardware statements reflect team records and interview materials.

## Evidence
- [Frontend source and assets](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/tree/main/Prototype_functional)
- [Frontend usage and limitations](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Prototype_functional/README.md)
- [Meeting records](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/wiki/Internal-Stand-up-Records)
- [Wearable findings](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/wiki/09---Evaluation-Findings)

