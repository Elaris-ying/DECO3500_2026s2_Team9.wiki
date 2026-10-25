# 05 - Experience Requirements

Based on the research findings, we defined the following experience requirements to guide the development of Gallery Echoes.

## ER1 — Social interaction should be optional and low-pressure

Visitors should be able to become aware of and respond to other people's experiences without being required to start direct conversations or participate continuously.

## ER2 — Visitors should be able to contribute their own interpretations

The experience should support visitors in expressing personal observations, feelings, or interpretations rather than only receiving institutional information.

## ER3 — Different perspectives should be discoverable

Visitors should be able to encounter traces of how other people responded to the same or nearby artworks, allowing multiple interpretations to coexist without presenting any response as the correct one.

## ER4 — Mobile interaction should remain lightweight and contextual

Digital interaction should be brief, optional, and connected to the artwork or gallery context so that the device does not become the main focus of the visit.

## ER5 — Visitors should retain control over their exploration

Navigation and guidance should support orientation while allowing visitors to decide where to go, what to engage with, and how long to stay.

## ER6 — The experience should support later reflection

Visitors should be able to preserve selected artworks, personal responses, or visitor traces so that meaningful parts of the visit can be revisited afterwards.

## Research-to-Requirement Connection

| Research Finding | Experience Requirement |
| --- | --- |
| Visitors want social connection without losing control | ER1 — Optional and low-pressure social interaction |
| Visitors are active meaning-makers | ER2 — Support personal interpretation |
| Other visitors can support discovery and interpretation | ER3 — Make multiple perspectives discoverable |
| Technology should not dominate the visit | ER4 — Lightweight and contextual mobile interaction |
| Visitors value spatial support and autonomy | ER5 — Preserve visitor control |
| Meaningful experiences can continue after the visit | ER6 — Support later reflection |

## Implementation and evaluation trace

The [research evidence supporting features](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Early%20Research/Feature_Requirements.md) connects response capture, shared traces, the map and collection to the original sources. The [cross-source synthesis](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/analysis/Triangulation_Cross_Source_Synthesis.md) explains the wider tensions. App groups G1–G6 and wearable themes T1–T7 refer to the linked analyses below; they are separate evidence sets.

| Requirement | Current design or implementation | Evaluation evidence and remaining limit |
|---|---|---|
| ER1: optional, low-pressure participation | Skip paths, optional Look Again and browsing examples without submission. | App G4–G5; wearable T4, T6 and T7. Available controls do not establish freedom from pressure in unassisted use. |
| ER2: personal interpretation | Artwork-linked colour choices and individual confirmation; saved Echo colours remain local. | App G1–G3; wearable T1–T2. Check understanding of colour, confirmation and the meaning of an Echo. |
| ER3: discover different perspectives | Illustrative visitor responses and optional sketches. | App G3–G4; wearable T5. Partially demonstrated through examples; actual cross-user contribution flow remains unresolved. |
| ER4: lightweight, contextual mobile interaction | Preset colours, short guidance, quiet controls and an optional detailed colour studio. | App G5; wearable T2, T4 and T6. Attention benefits and actual task duration are not established by preference reports. |
| ER5: control over exploration | Browsing and map screens with choices about sequence and participation. | App G6; wearable T7. Map/location and scan interactions are simulations, not tested indoor positioning or routing. |
| ER6: later reflection | Collection and download flows plus locally retained artwork colours. | Original My Collection rationale and app G6. Prepared collection data and fixed visual downloads do not establish sustained post-visit reflection or cross-device access. |

Evidence: [app grouping](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Evaluation/Interview%20for%20App%20User%20Testing/Interview_Analysis/Interview_Grouping.md), [wearable analysis](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Evaluation/Interview%20for%20Wearable%20User%20Testing/Gallery_Echoes_Wearable_User_Testing_Interview_Analysis.md) and [current app source](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Protoytpe/src/App.jsx). Requirements are experience goals, not completed test results. [[10 - Design Changes]] records responses and [[11 - Functional and Physical Prototype Progress]] defines operational boundaries.
