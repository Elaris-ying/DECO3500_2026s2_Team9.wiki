# 06 - Concept Development

Gallery Echoes began as a concept for a lightweight social layer in a gallery. Visitors could respond to an artwork and encounter traces of other visitors' perspectives without needing to communicate directly.

## Original concept

The early concept explored turning a personal response into an abstract **Visual Footprint**. The visual was intended as a creative representation of a contribution, not an objective reading of a visitor's emotion. Anonymous, asynchronous responses could help visitors encounter multiple interpretations and save meaningful items for later reflection.

The early interaction flow was: artwork → personal response → visual footprint → shared visitor trace → discovery and reflection.

NFC, a gallery map and a personal collection were explored as supporting features. These were concept directions, not proof that every feature was implemented.

## What changed through evaluation

The app-prototype evaluation supported keeping personal responses and shared perspectives, while identifying a need to simplify labels and steps, clarify how personal input maps to collective output, keep shared content optional and reduce screen time. The team later explored colour-based responses and physical light feedback.

## Literature-informed design framework

The [literature analysis](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/analysis/Literature_Analysis.md) already defines six dimensions. This mapping makes the conceptual rationale explicit and links it to what the proof of concept can currently demonstrate.

| Dimension | Concept decision and trade-off |
|---|---|
| Social experience | Anonymous artwork-linked traces invite awareness without requiring conversation. Asynchronous contribution is an intended social mechanism; the current frontend uses examples. |
| Personal experience | The visitor defines a response, with an opportunity to look independently before opening other views. Colour is expression, not an emotional diagnosis. |
| Participation and play | Short colour input and optional sketch exploration make visitors contributors rather than only information recipients. |
| Agency, guidance and personalisation | Skip actions, optional prompts and flexible browsing preserve different paces and information preferences. |
| Technology mediation | Preset colours, short guidance and quiet controls seek to reduce screen attention; their effects need evaluation. |
| Physical and social context | A mobile interface and portable light connect digital input to the gallery. Space, visibility, comfort and effects on non-users remain design constraints. |

The [research-to-prototype rationale](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/analysis/Prototype%20traces%20back%20to%20the%20research.md) also explores companion traces, asynchronous group exploration and wearable alternatives. These are documented possibilities, not evidence that every direction was implemented. [[09 - Evaluation Findings]] retains the contrasting preferences that should guide further choices.

## Current implementation distinction

The current React/Vite frontend uses prepared image assets and simulations for several interactions. It does not generate abstract visuals with a live AI service. The early visual-generation idea belongs to concept exploration; see [[11 - Functional and Physical Prototype Progress]].

## Evidence

- [Concept development source](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Early%20Research/Concept_Development.md)
- [Evaluation analysis and design changes](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/tree/main/Evaluation/Interview%20for%20App%20User%20Testing/Interview_Analysis)
- [Functional frontend](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/tree/main/Protoytpe)

