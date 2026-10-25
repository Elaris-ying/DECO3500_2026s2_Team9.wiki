# 02 - Design Process Overview

## Exhibition and prototype access

- [Conference poster](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/DECO3500-Poster.pdf)
- [Public mobile prototype](https://gallery-echoes-mobile.netlify.app/) — no account required for online browsing
- [Usage and physical-device connection instructions](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Protoytpe/MOBILE-SETUP.md)
- [Current source](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/tree/main/Protoytpe) and [firmware instructions](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Protoytpe/firmware/README.md)

## Summary

Gallery Echoes explores low-pressure social connection in art galleries. Visitors can choose a colour response to an artwork and encounter other perspectives without being required to talk, keep pace with a group or contribute at every stop. Physical light explores a tangible link between phone input and the gallery setting. The proof of concept combines working local interactions, prepared examples and an optional Nano ESP32 light-control workflow. Actual cross-visitor sharing remains a limitation.

## Process 1 - Research to initial concept

We combined literature research, a gallery-based sticker probe and interviews. Literature established questions about social awareness, interpretation and mobile mediation; the probe captured situated preferences; interviews explored why visitors valued companionship, independent pace, active looking and optional information. The [methods](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Early%20Research/ResearchMethod.md) and [cross-source synthesis](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/analysis/Triangulation_Cross_Source_Synthesis.md) distinguish complementary evidence from assumptions about a particular technology.

Our opportunity was connection without surrendering autonomy. Six [[05 - Experience Requirements]] translated this into optional participation, personal expression, discoverable perspectives, lightweight interaction, freedom of exploration and later reflection. Supporting navigation and collections followed these goals; they were not reasons to build an unrestricted social platform.

## Theory informing the design

The existing [literature-informed analytical framework](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/analysis/Literature_Analysis.md) provides six dimensions for reviewing the social/mobile experience. The mapping below makes their application explicit; it does not claim a separate framework workshop occurred.

| Framework dimension | Application and trade-off |
|---|---|
| Social experience | Artwork-linked traces support awareness and asynchronous encounters; prepared responses currently demonstrate this intention. |
| Personal experience | Visitors define their own response rather than receiving an authoritative emotional interpretation. |
| Participation and play | Colour selection and optional sketches invite contribution; neither is required at every artwork. |
| Agency, guidance and personalisation | Skip actions, optional depth and choice about social browsing preserve pace and interpretation. |
| Technology mediation | Preset colours, brief guidance and quiet controls aim to reduce attention demands; this benefit needs testing. |
| Physical and social context | Artwork location and portable light connect interaction to place; actual positioning, comfort and effects on non-users remain limited. |

## Early prototype and first evaluation

The initial Figma concept connected an artwork, a personal response, an abstract Visual Footprint, shared traces and reflection. Onboarding and Personal/Together modes made the proposed experience tangible enough to discuss. The repository preserves screenshots and three complementary screen-export archives; it does not establish an accessible interactive Figma URL or precise version dates.

![Archived early onboarding screens](https://raw.githubusercontent.com/Elaris-ying/DECO3500_2026s2_Team9/main/picture/early%20Figma%20prototype.png)

*Figure 1. Early onboarding screenshot. It documents design intent rather than working NFC or team pairing.*

Proxy users experienced the early prototype and completed semi-structured interviews. The [app evaluation plan](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Evaluation/Interview%20for%20App%20User%20Testing/Interview/Test_plan.md) emphasised concept understanding, flow, social value and feature priorities rather than formal performance metrics. Initial coding was grouped into six areas. Responses supported personal expression but questioned labels, next steps and how an individual contribution affected a collective visual. Preferences also differed about seeing other interpretations first.

## Process 2 - Digital iteration and implementation

The [app change analysis](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Evaluation/Interview%20for%20App%20User%20Testing/Interview_Analysis/Design%20Changes.md) proposed simpler interaction, clearer contributions, optional social exploration and secondary gallery-support features. Meeting records describe Figma revision and internal checks after the initial evaluation. Those activities should be distinguished from any additional user test, which needs its own version and records.

The later React/Vite application provides 24 screen routes. Current responses include a skippable guide, preset-colour submission, confirmation, an optional Look Again prompt and browsing examples without contributing. Quiet mode and vibration-preview preferences provide further control. Submitted Echo colours and some settings persist locally; sketches and likes are temporary page state. These changes are visible in code, but their existence is not evidence of a successful user retest. [[10 - Design Changes]] connects findings, responses and verification boundaries.

## Physical interaction exploration

Team records describe difficulties controlling an external LED strip and a change to the Nano ESP32 onboard RGB light. A phone-to-light Wi-Fi connection was reported, giving the project a physical colour-feedback demonstration. Published firmware now makes the implementation available for inspection. The installed demonstration version still needs identification; an optional device-hosted application and the public-web handoff are distinct workflows.

![Wristband model illustration](https://raw.githubusercontent.com/Elaris-ying/DECO3500_2026s2_Team9/main/Protoytpe/preview/wristband-shape.png)

*Figure 2. Rendered wristband model preserved with the source. This is a design illustration, not a photograph or proof of the final physical device.*

The [wearable analysis](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Evaluation/Interview%20for%20Wearable%20User%20Testing/Gallery_Echoes_Wearable_User_Testing_Interview_Analysis.md) synthesises records W01–W07 into seven themes. Simple colour selection and tangible feedback had appeal, alongside unclear Echo meanings, posture concerns and distraction from precise adjustment. One record preferred a phone and rejected revisiting an artwork; another valued palm light but found its viewing angle awkward. Vibration was useful only under some conditions. The poster reports softer light as the time-limited physical iteration, with other ergonomic/control changes deferred. Actual improvement needs version-specific evidence.

## What we learned and what remains limited

The strongest learning is that social connection and visitor control must be designed together. A shared perspective can invite another look, but early exposure may also shape interpretation. A prompt can help reflection without being appropriate for everyone. We therefore retain choice rather than interpret participation or agreement as the only successful outcome.

The prototype balances real local interaction with simulation. NFC, pairing and indoor location remain simulated; visitor content and abstract images are prepared examples; vibration is a screen preview. Firmware and controls do not prove long-term comfort or suitability for a quiet gallery. A meaningful two-user contribution flow remains to be demonstrated. [[12 - Challenges and Limitations]] records these boundaries.

The [[Ethical Considerations]] page applies the Ethical Disclaimer framework to privacy, voluntary participation, accessibility, representation and effects on non-users. Local storage is not a privacy guarantee, recording consent is not publication consent, and mitigation controls still require evaluation.

## Who did what

Documented responsibilities include Elaris's research analysis and repository records; Yifan's coordination, wearable development and interviews; Mingjie's technical implementation and feasibility work; Fufu's synthesis, Wiki structure and poster planning; and Tracy's Figma refinement, evaluation preparation and physical iteration. These are recorded contributions rather than a quantitative account of effort. See [[Team Contributions]] and [[Internal Stand-up Records]] for detail.

## Evidence and final completion

[[03 - Research Approach]], [[04 - Key Research Findings]], [[06 - Concept Development]], [[07 - Early Prototype]], [[08 - Prototype Evaluation]] and [[09 - Evaluation Findings]] provide the supporting narrative. [[13 - Next Steps]] tracks final verification, documentation and submission priorities. Export this overview with the ethics page as the required submission PDF after the team confirms final links, evidence and remaining limitations.
