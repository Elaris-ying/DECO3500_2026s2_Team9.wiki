# 10 - Design Changes

This page connects evaluation findings to design decisions and the current implementation. It distinguishes a proposed direction, code that is available, a change reported in team materials and an outcome verified through testing. Their presence together does not establish that every later feature was caused by a particular interview.

## Changes after app evaluation

The [app design-change analysis](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Evaluation/Interview%20for%20App%20User%20Testing/Interview_Analysis/Design%20Changes.md) derives six directions from groups G1–G6. The current implementation provides different levels of support for them.

| Evaluation finding | Design decision and current response | Status and evidence |
|---|---|---|
| G1: personal responses were understood and valued | Retain artwork-linked colour responses and individual confirmation. | Implemented in the frontend; submitted artwork colours persist locally. This does not publish them to other visitors. |
| G2: labels, steps and next actions needed clarification | Provide a short skippable guide, preset colours, one submission action and clear confirmation. | Present in current app code. Reduced confusion or faster completion has not been established by a documented retest of this version. |
| G3: the relationship between a personal contribution and the collective result was unclear | Show the chosen colour and artwork, and label illustrative compositions and responses. | Partly addressed. The central artwork images remain prepared assets; a live collective composition from visitor input is not implemented. |
| G4: social interaction should stay lightweight | The analysis proposed removing written response sharing and concentrating on optional sketches and simple likes. | The current app has sample written reflections plus session-local sketch uploads and likes. This differs from a fully implemented shared sketch community; the value and pressure of like counts remain unresolved. |
| G5: screen interaction should remain secondary, with choice about when to see others | Let visitors form a personal view first, skip contributions, browse examples without submitting and optionally open Look Again. | These paths are present in code. Their effect on attention and interpretation still needs evaluation. |
| G6: gallery support should remain secondary | Retain artwork information and simple map, visit and scan flows. | Information and navigation screens are available; NFC scanning and indoor location are simulations. |

Implementation evidence: [app flow and storage](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Protoytpe/src/App.jsx), [interaction and feedback state](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Protoytpe/src/Wristband.jsx) and [dated implementation notes](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Protoytpe/DESIGN-NOTES.md). The dated notes include earlier versions; their historical test results should not be applied automatically to the latest build.

## Responses to wearable findings

The [wearable analysis](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Evaluation/Interview%20for%20Wearable%20User%20Testing/Gallery_Echoes_Wearable_User_Testing_Interview_Analysis.md) identifies seven themes from records W01–W07. These are source-file identifiers, not independently verified participant counts.

| Finding and source | Response visible in the current implementation | Remaining verification or deferred work |
|---|---|---|
| T1: input, Echo and confirmation need explanation; W02–W07 | First-use guidance and confirmation of the selected artwork colour. | Check unassisted understanding of preview, local saving and actual sharing. |
| T2: precise colour selection can distract; W01–W07 | Preset-colour shortcut alongside an optional detailed colour studio. | Observe task time and return to the artwork; stated preferred durations are not measured results. |
| T3: fit, viewing angle and light quality differ; W01–W07 | Brightness and light-power controls are available. The poster reports softer light as the physical iteration undertaken within the time limit. | Confirm the demonstrated build and record the physical change. The poster defers fit/viewing-angle and off/timing changes; later software controls do not establish that those physical changes were tested. |
| T4: vibration has conditional value; W01–W07 | Quiet mode and a Vibration preview switch. | Vibration remains an on-screen simulation. Physical haptics and suitable timing are not validated. |
| T5: timing of social information affects interpretation; W01–W07 | Personal-response-first flow, with voluntary browsing without submission. | Other visitors' responses are examples. Verify the core interaction between actual visitors. |
| T6: Look Again helps some but conflicts with another visitor's pace; W03–W07 | Expandable and optional Look Again, with a continue/skip path. | Retest the revised flow without treating skipping as failure. |
| T7: additional social features are not wanted by everyone; W01–W07 | Contributions and sketch browsing remain optional. | Evaluate like counts and the need for sketch sharing, retaining contrary preferences. |

The [poster](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/DECO3500-Poster.pdf) records an iteration decision, not an independent hardware verification report. The [colour studio](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Protoytpe/src/WristbandColourStudio.jsx) and [firmware](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/tree/main/Protoytpe/firmware) establish available implementation; they do not demonstrate comfort, light diffusion or gallery suitability.

## What still needs to be demonstrated

The project has moved from proposing changes to implementing several controls, but the evaluation records do not establish a completed retest of every current feature. Record the exact final software and installed firmware, the observed result, assistance required and unresolved issues when verifying the demonstration. Do not count the later document-based analysis as another user-test round.

See [[08 - Prototype Evaluation]] for methods, [[09 - Evaluation Findings]] for source-linked findings, [[11 - Functional and Physical Prototype Progress]] for operation and [[13 - Next Steps]] for outstanding work.
