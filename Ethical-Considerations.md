# Ethical Considerations

## 1. Overview

Gallery Echoes explores how gallery visitors can express personal responses to artworks and discover visual traces left by others. Its aim is to support reflection and low-pressure social connection while keeping the physical artwork at the centre of the experience.

This opportunity also raises ethical questions about privacy, consent, accessibility, interpretation, social influence, and distraction. A shared colour or sketch can invite connection, but it can also expose an unwanted response, influence another visitor's interpretation, or exclude someone who cannot use the interaction as designed.

This page distinguishes design intentions from measures visible in the current repository prototype and measures that still require implementation or evaluation. It does not claim that all risks have been resolved.

### 1.1 Ethical Framework

This assessment applies the [Ethical Disclaimer method from Ethics for Designers](https://www.ethicsfordesigners.com/ethical-disclaimer). The method connects the design context, affected stakeholders, intentions, possible unethical situations, and designers' responsibilities. It also treats ethical reflection as an ongoing process that should be revisited as the design changes.

It suits Gallery Echoes because the consequences extend beyond the person using the prototype: other visitors may see its lights or shared content, and gallery staff may need to respond to disruption or inappropriate contributions.

The following application structures this assessment; it does not claim that a facilitated workshop or agreement with all stakeholders has already taken place.

| Framework step | Application to Gallery Echoes |
|---|---|
| Describe the context | A quiet, shared gallery where visitors have different expectations of technology and social participation. |
| Identify stakeholders | Consider participants and people affected without choosing to use the system. |
| State intentions | Support expression, discovery and autonomy while preserving attention to artworks. |
| Identify unethical situations | Examine unwanted exposure, exclusion, pressure, misleading interpretation and disruption. |
| Clarify responsibility | Identify actions within the team's control and matters requiring gallery or stakeholder involvement. |

### 1.2 Stakeholders

- **Participating visitors:** need understandable choices, privacy and control over what they share.
- **Non-participating visitors:** may be affected by lights, movement, crowding or visible content without using Gallery Echoes.
- **Visitors with different access needs:** may encounter barriers involving colour, language, smartphones, gestures or wearable comfort.
- **Research participants:** contribute interviews, photographs or recorded feedback and need control over how those materials are used.
- **Gallery staff and curators:** maintain the exhibition environment and may need to address disruption, interpretation or inappropriate content.
- **Artists and content contributors:** have interests in how their work is represented, credited and reused.
- **The project team and future maintainers:** are responsible for accurate claims, appropriate research handling and the behavior of the prototype they demonstrate.

### 1.3 Current Prototype Scope

The current mobile prototype includes a first-use guide, optional colour responses, skip actions, Quiet mode and a Vibration preview control. NFC scanning, team pairing and map locations remain simulated, and abstract visuals and other visitors' responses use prepared examples. Vibration is an on-screen preview, not physical haptic feedback. Firmware is available for Nano ESP32 RGB light control; this is distinct from a finished wearable with an integrated light strip or validated enclosure.

Submitted artwork colours, guide completion, feedback preferences and colour-studio settings can persist in the current browser through local storage. Sketch uploads and likes remain in page memory and reset on reload. Neither form of storage publishes contributions to other visitors. Online and device-hosted pages have separate browser origins and do not automatically synchronise their saved data.

These boundaries reduce some exposure within the demo, but local-only data is not a guarantee of privacy: saved responses may remain accessible to someone using the same browser. Research files, downloads, hosting logs and the physical demonstration require their own review. Implementation statements below describe available code, not independent verification of the final device, deployment or ethical effectiveness.

## 2. Privacy and Anonymity

Anonymous visitor traces are a design intention, not a guarantee that contributions cannot identify someone. A sketch or uploaded photograph may contain a face, name or recognisable detail. A visible wristband colour may also reveal a response to nearby people.

Design considerations:

- Avoid collecting names or personal details unless necessary.
- Explain what becomes visible, to whom, and whether it will be retained.
- Allow visitors to review a contribution before sharing it.
- Treat public sharing and private saving as separate choices.
- Provide a way to withdraw or remove a contribution if shared storage is introduced.

The current sketch interface supports an image preview and an Anonymous option. However, it defaults to “My profile”; this label does not represent a real authenticated account. Sketches and likes are temporary page state, while submitted artwork colours and some preferences persist locally. Visitors should understand this distinction, especially on a shared device. Neither the Anonymous label nor local-only storage should be described as complete privacy protection.

**Design principle:** Visitors should understand what they are sharing and who may see it.

## 3. Informed Consent and Voluntary Participation

Visitors should be able to enjoy the gallery without using Gallery Echoes. Some may welcome social discovery, while others may prefer a quiet, independent experience or may not want their response represented publicly.

Design considerations:

- Keep participation and contribution optional.
- Explain the purpose of the interaction before asking for a response.
- Let visitors stop, skip a contribution or return to browsing.
- Require a deliberate choice before content becomes public.
- Allow visitors to explore privately without being expected to respond to every artwork.

The frontend includes Personal/Together selection, a skippable first-use guide, Skip for now actions, optional Look Again prompts and access to illustrative responses without submitting an Echo. These provide ways to participate at different levels, but their clarity still needs unassisted-use testing. Together mode is a simulation, and local saving is not public sharing. Audience information, consent and removal mechanisms would need further development and testing before real shared contributions are enabled.

**Design principle:** Social participation should be an invitation, not a requirement.

## 4. Visual Interpretation and Possible AI Use

The current frontend uses prepared visual assets; it does not generate a new image through a live AI service. Earlier concept exploration considered transforming personal responses into abstract visuals. That direction should be distinguished from what the prototype currently implements.

An emotion label or visual composition is a form of expression, not an objective measurement of a visitor's inner state. Other visitors should not be encouraged to infer someone's identity, personality or true feelings from a colour.

Design considerations:

- Explain which outputs are previews and how an input affects the result.
- Present visual responses as interpretations rather than emotional facts.
- Avoid implying that all visitors attach the same meaning to a colour.
- Give visitors control over whether a visual is shared or kept private.

If AI generation is introduced later, explain its role and any transfer of visitor input to an external service before that transfer occurs. Review and rejection options, provider data handling and misleading outputs would then require further assessment.

**Design principle:** Visualisation should support personal expression without deciding what an artwork or emotion means.

## 5. Accessibility and Inclusion

Gallery visitors have different physical abilities, technical skills, language backgrounds and preferences. Dependence on colour, smartphones, palm positioning or wearable devices may exclude people or make participation uncomfortable.

Design considerations:

- Use clear language and readable text.
- Pair important colour cues with text or another understandable signal.
- Provide usable controls and support keyboard interaction.
- Consider alternatives to palm gestures or wearing a wristband.
- Allow reduced motion and avoid requiring digital participation to enjoy the artworks.

The frontend includes text labels alongside feeling colours, keyboard-oriented controls, reduced-motion styling and Quiet mode. The vibration-preview control affects the screen demonstration; it does not establish an accessible physical feedback alternative. These measures are not evidence that the experience is accessible to everyone. Evaluation with different access needs and review of contrast, target sizes, device connection and alternative interaction methods remain necessary.

**Design principle:** Technology should support different visitors rather than assuming everyone interacts in the same way.

## 6. Social Influence and Fair Representation

Visitor traces may influence which artworks people notice and how they interpret them. Like counts or prominently displayed contributions may suggest that some responses are more valuable or correct.

Design considerations:

- Let visitors form their own response before opening shared content.
- Distinguish visitor content from official gallery interpretation.
- Avoid rankings that make popularity the measure of a contribution's value.
- Preserve room for different responses and for non-participation.
- Consider how content selection and placement affect visibility.

The interface allows visitors to form a personal response before viewing illustrative perspectives, while also offering browsing without submission. This preserves a choice about timing, but its effect on interpretation has not been established. The sketch gallery still includes like counts, even though likes are session-local. The team should evaluate whether those counts support lightweight acknowledgement or create comparison, and consider hiding them if they undermine the intended experience.

A future shared service would also need a proportionate way to flag or remove harmful content. The frontend does not currently implement a moderation or reporting workflow.

**Design principle:** Gallery Echoes should support discovery without controlling visitors' interpretations.

## 7. Physical Gallery Experience and Safety

Interaction occurs in a shared physical setting. Phones, wearable lights and vibration can divert attention from artworks, movement and other visitors. Effects on non-users are relevant even if participants enjoy the interaction.

Design considerations:

- Keep interactions brief and easy to leave.
- Avoid continuous or intrusive prompts.
- Allow control over light and vibration where physical devices use them.
- Do not encourage touching artworks or crossing exhibition boundaries.
- Consider crowding, comfort and the need to keep attention on the surrounding space.

The wearable analysis identifies requests for softer light, control over interruptions and more comfortable forms or viewing angles. Current code includes brightness and light-power controls, Quiet mode and a Vibration preview switch; firmware provides RGB light and off commands for the Nano ESP32. Available controls do not establish that light diffusion, fit or gallery suitability have been validated. Vibration remains a screen simulation. The public online page also requires a deliberate handoff to the device-control page; opening that page does not confirm a successful connection or light change. The final setup needs observation of unassisted operation, comfort, attention and effects on nearby non-users.

**Design principle:** Digital features should enhance the gallery experience without creating new distractions or safety risks.

## 8. Research Ethics and User Testing

Research participants should understand the activity, the information being collected, and how their contribution may be used. Participation in testing, agreement to recording, and permission for public publication are separate matters.

Research considerations:

- Explain the research purpose and allow participants to stop without pressure.
- Obtain appropriate consent before recording or collecting identifiable material.
- Check the scope of permission before publishing quotations, transcripts, photographs or recordings.
- Remove identifying details from shared evidence and retain only what is necessary.
- Keep identifiable originals under controlled access rather than using the public repository as their default storage location.
- Explain any withdrawal limits, including the difficulty of recovering copies after public release.
- Follow applicable university requirements for the activity.

Some records document agreement to recording. That alone does not establish permission to publish a transcript or image on GitHub. Consent scope, anonymisation and any identifiable details must be checked before making research materials public; this page does not certify that the check has already been completed.

The [wearable interview analysis](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Evaluation/Interview%20for%20Wearable%20User%20Testing/Gallery_Echoes_Wearable_User_Testing_Interview_Analysis.md) now provides a document-based synthesis of records 01–07. Its source identifiers do not independently verify participant identities or sample size. Material excluded pending provenance verification must remain separate from empirical findings. A new analysis of existing records is not a new user test or evidence that later changes have resolved the reported concerns.

**Design principle:** Participants should understand how their contributions will be collected, used and presented.

## 9. Ethical Risks, Responses and Current Status

The table applies the framework to concrete situations. “Present in frontend” describes code behavior, not proof that the ethical risk has been resolved. Proposed responsibilities should be confirmed by the team and discussed with relevant stakeholders.

| Potential unethical situation and affected stakeholders | Response and proposed responsibility | Current status | Verification and residual risk |
|---|---|---|---|
| A visitor unintentionally exposes personal details through a sketch or image. | Team: provide preview, clear audience information, an explicit sharing choice and removal options. | Preview and Anonymous selection are present. Sketches are temporary page state; artwork Echo colours persist locally. Live public-sharing and removal controls are not implemented. | Ask users to explain who can see their contribution. Identifiable image content remains a risk even without a name. |
| A visitor feels obliged to share, match a group or respond to every artwork. | Team: preserve private browsing, optional contributions and clear ways to leave. | A skippable guide, skip actions, optional Look Again and browsing examples without submission are present. Together mode is simulated; unassisted understanding and freedom from pressure need testing. | Observe whether visitors can decline participation unassisted. Social expectations may still create pressure. |
| A colour or visual is mistaken for a true emotional assessment. | Team: explain the representation and distinguish prepared previews from generated output. | Prepared assets and preview wording are present; understanding has not been established. | Ask participants what an output means and how it relates to their input. Colour meanings may differ between visitors. |
| Colour cues, gestures or device requirements exclude a visitor. | Team: use multiple cues, accessible controls and alternative participation methods. | Text labels, keyboard-oriented controls, reduced-motion support and Quiet mode are present; physical feedback alternatives and broader accessibility are unverified. | Evaluate with varied access needs. A wearable or palm interaction may remain unsuitable for some visitors. |
| Like counts discourage contributions or promote one interpretation. | Team: keep social content optional and assess whether counts should be hidden. | Illustrative perspectives and session-local like counts are included. Browsing without contribution is available; social influence and comparison remain unresolved. | Compare users' responses with and without counts. Optional content may still influence attention or confidence. |
| Shared content is harmful, identifying or misrepresented as official interpretation. | Team: plan reporting/removal and distinguish visitor content; gallery staff: discuss responsibilities if deployed. | Visitor responses are prepared examples; live contribution sharing, reporting and moderation are not implemented. Gallery responsibilities for a deployed service are not yet agreed. | Review realistic content scenarios before enabling real sharing. No moderation approach can guarantee that all harm is prevented. |
| Light, vibration or screen attention disturbs other visitors. | Team: refine intensity and control; gallery staff: advise on suitability of the demonstration setting. | Brightness/power controls, Quiet mode and a vibration-preview switch are in code, with Nano ESP32 RGB-control firmware available. Vibration remains simulated; final-device suitability and effects on others remain unverified. | Evaluate comfort, attention and the ability to mute/stop. Consider non-users as well as participants. |
| Research evidence is published beyond the participant's permission. | Team: check consent scope, anonymise evidence and control access to identifiable originals. | Recording agreement appears in some notes; permission for public publication and the completeness of anonymisation require confirmation. | Review each intended public item. Copies and Git history may persist after publication. |

### 9.1 Responsibility and Limits

The team can control its interface wording, default choices, prototype claims, research uploads and demonstration practices. Gallery operating conditions, interpretation policies and responsibilities for a deployed service require discussion with the relevant staff and stakeholders.

Identifying a shared responsibility is not a reason to ignore a risk. Where a necessary safeguard or agreement is absent, the team should narrow the demonstration, use clearly labelled sample content, or explain the unresolved limitation rather than imply that the safeguard exists.

### 9.2 Review Through Evaluation

The wearable analysis retains contrasting preferences: some accounts value palm interaction or Look Again, while another prefers a phone and does not want to revisit an artwork. These differences support optional pathways rather than a mandatory sequence. Existing skip, preview and quiet controls address parts of these concerns, but they do not establish the outcome of a retest.

Further evaluation of the identified final version should check whether visitors can:

- distinguish local saving, prepared examples and any actual public contribution;
- understand what a visual represents;
- decline, skip, mute previews or stop light interaction without assistance;
- use the interaction without relying only on colour;
- return attention to the artwork and surrounding space;
- identify which parts of the demonstration are simulated.

The ethical assessment should be updated when testing changes the design, when real shared storage or AI is added, and before public release of research material. Findings should include disagreements and unresolved concerns rather than only favourable reactions.

## 10. Conclusion

Gallery Echoes aims to give visitors more opportunities to express, discover and connect without reducing their choice or taking attention away from the artworks.

Applying the Ethical Disclaimer method makes that intention more concrete: it identifies who may be affected, what could go wrong, what the team can take responsibility for, and what remains unresolved. Optional interaction, clear representation and inclusive controls are useful starting points. The current interface controls and available RGB firmware provide partial responses to these concerns. Their effectiveness still needs evaluation on the final setup, and real shared contributions or additional physical features would introduce further responsibilities.

## References and Project Evidence

- [Repository frontend source](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Protoytpe/src/App.jsx) and [wristband preview source](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Protoytpe/src/Wristband.jsx).
- [Prototype scope and usage instructions](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Protoytpe/README.md).
- [Wearable testing records](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/tree/main/Evaluation/Interview%20for%20Wearable%20User%20Testing).
- [Prototype evaluation](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/wiki/08---Prototype-Evaluation) and [design changes](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/wiki/10---Design-Changes).
- [Wearable interview analysis](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Evaluation/Interview%20for%20Wearable%20User%20Testing/Gallery_Echoes_Wearable_User_Testing_Interview_Analysis.md).
- [RGB firmware and setup instructions](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/tree/main/Protoytpe/firmware).
- [Current functional and physical scope](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/wiki/11---Functional-and-Physical-Prototype-Progress) and [remaining limitations](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/wiki/12---Challenges-and-Limitations).
