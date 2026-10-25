# 12 - Challenges and Limitations

Gallery Echoes has progressed from early Figma concepts to a functional mobile interface and a physical colour-feedback exploration. The prototype demonstrates selected parts of the intended experience, while limitations remain in shared interaction, physical integration, evaluation and documentation.

## Prototype boundaries

### Digital and social interaction

The frontend provides working navigation, colour selection, local Echo saving, sketch previews and feedback controls. However, several parts of the wider experience remain simulated:

- NFC scanning, team pairing and indoor positioning are interface simulations.
- Other visitors’ responses are illustrative examples rather than live contributions.
- Abstract compositions use prepared assets rather than a live generative AI service.
- Vibration is an on-screen preview rather than physical haptic feedback.

Submitted artwork colours and some preferences are saved in the current browser. Sketch uploads and likes remain in page memory and reset on reload. Local storage does not provide sharing between visitors, devices or browser origins.

The prototype therefore communicates the intended social experience but does not yet demonstrate a complete cross-user contribution flow. Phone-to-light control alone does not establish how one visitor encounters another visitor’s actual response.

### Physical implementation

Firmware and setup instructions are available in the repository. The remaining issue is verifying the final demonstration configuration, rather than the absence of source code.

The implemented hardware target is the Nano ESP32 onboard RGB LED. This does not establish a finished wearable with an integrated light strip, physical vibration or a validated enclosure.

Interview feedback identifies concerns about bulk, palm posture, viewing angle and bright or concentrated light. Software brightness and power controls address part of the interaction, but do not prove that physical fit, light diffusion or comfort throughout a visit have been improved.

The public application and device-control page also use separate network contexts. Visitors must deliberately connect to the device network and return to the online gallery afterwards. The device network may lack internet access, and the public application should not be assumed to work fully offline.

See [[11 - Functional and Physical Prototype Progress]] for the current implementation and operating steps.

## Evaluation limits

A document-based thematic analysis of wearable interview records 01–07 is now available:

- [Wearable prototype interview analysis](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Evaluation/Interview%20for%20Wearable%20User%20Testing/Gallery_Echoes_Wearable_User_Testing_Interview_Analysis.md)

The analysis identifies recurring issues and contrasting preferences. It is not a new evaluation or a retest of subsequent changes.

The evidence has several limits:

- Dates, tested versions, settings and participant identifiers are not consistently documented.
- Records describe different combinations of palm interaction, phone input and physical feedback, so identical testing conditions cannot be assumed.
- Some questions and follow-ups may encourage confirmation of the proposed features.
- Reported comfort, attention and responsiveness are subjective accounts rather than measured performance.
- Willingness to try the device does not establish sustained use during a full gallery visit.

Files 08–10 are excluded from the analysis pending provenance verification because earlier versions labelled them fictional or simulated.

Preferences also differ. Some records favour palm interaction, while another prefers a phone. “Look Again” is useful in several accounts but unwanted in another. These differences support optional interaction rather than a single required workflow.

The available evidence does not establish that later changes have resolved the identified issues. Findings, implementation and retest results should remain clearly distinguished.

## Repository and portability

The repository contains source code, firmware and design notes, but several documentation and packaging issues remain:

- Prototype instructions contain machine-specific `E:/UQ/figma/...` paths. These need repository-relative links and portable setup steps.
- Dependency folders are committed, and an appropriate ignore file is still needed. A fresh environment should install dependencies for its own platform.
- Multiple frontend directories and firmware packages make version selection less clear. The final demonstration version should be identified consistently.
- Interface exports are split across similarly named ZIP archives. They should be labelled by content and version rather than assumed to be duplicates.
- The root README primarily records the team charter. It still needs prominent navigation to the prototype, usage instructions and final documentation.

Design notes already exist; inaccessible local links should not be described as missing files.

## Research and ethics

Research records are publicly accessible. Agreement to recording does not automatically establish permission to publish a transcript, image or quotation. Publication scope and anonymisation still require confirmation.

Quiet mode, skip options and preview controls provide useful choices, but their presence does not prove accessibility or suitability for every visitor. Further evaluation should consider colour interpretation, alternative interaction methods and effects on nearby non-users.

Prepared visitor responses and simulated interactions should remain clearly identified during the exhibition. Claims about saving, sharing and device feedback should match what the demonstrated version actually does.

See [[Ethical Considerations]] for the ethical assessment and [[13 - Next Steps]] for follow-up work.