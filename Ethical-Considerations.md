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

The repository frontend simulates wristband interaction, NFC scanning, team pairing and map locations. Abstract visuals use prepared image assets. Sketch uploads and likes are held in the current page session; the application code does not implement shared server storage for those contributions.

These limits reduce some exposure within the frontend demo, but they do not establish that a deployed service is anonymous or secure. Research files, browser downloads, hosting logs and any separate physical prototype require their own review. Implementation statements below refer to the repository code, not an independently verified hardware installation or deployment.

## 2. Privacy and Anonymity

Anonymous visitor traces are a design intention, not a guarantee that contributions cannot identify someone. A sketch or uploaded photograph may contain a face, name or recognisable detail. A visible wristband colour may also reveal a response to nearby people.

Design considerations:

- Avoid collecting names or personal details unless necessary.
- Explain what becomes visible, to whom, and whether it will be retained.
- Allow visitors to review a contribution before sharing it.
- Treat public sharing and private saving as separate choices.
- Provide a way to withdraw or remove a contribution if shared storage is introduced.

The current sketch interface supports an image preview and an Anonymous option. However, it defaults to “My profile”; this label does not represent a real authenticated account. Neither the option nor local-only storage should be described as complete privacy protection.

**Design principle:** Visitors should understand what they are sharing and who may see it.

## 3. Informed Consent and Voluntary Participation

Visitors should be able to enjoy the gallery without using Gallery Echoes. Some may welcome social discovery, while others may prefer a quiet, independent experience or may not want their response represented publicly.

Design considerations:

- Keep participation and contribution optional.
- Explain the purpose of the interaction before asking for a response.
- Let visitors stop, skip a contribution or return to browsing.
- Require a deliberate choice before content becomes public.
- Allow visitors to explore privately without being expected to respond to every artwork.

Personal/Together selection and browsing without uploading a sketch are represented in the frontend. A complete audience explanation, consent flow and removal mechanism for real shared contributions remain to be developed and tested.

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

The frontend includes text labels alongside feeling colours, keyboard-oriented controls and reduced-motion styling. These are implementation measures, not evidence that the experience is accessible to everyone. Evaluation with different access needs and review of contrast, target sizes and alternative interaction methods remain necessary.

**Design principle:** Technology should support different visitors rather than assuming everyone interacts in the same way.

## 6. Social Influence and Fair Representation

Visitor traces may influence which artworks people notice and how they interpret them. Like counts or prominently displayed contributions may suggest that some responses are more valuable or correct.

Design considerations:

- Let visitors form their own response before opening shared content.
- Distinguish visitor content from official gallery interpretation.
- Avoid rankings that make popularity the measure of a contribution's value.
- Preserve room for different responses and for non-participation.
- Consider how content selection and placement affect visibility.

The current sketch gallery includes like counts, so social pressure has not been eliminated. The team should evaluate whether those counts support lightweight acknowledgement or create comparison, and consider hiding them if they undermine the intended experience.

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

The wearable interview records include requests for softer light and control over vibration. These findings support further refinement, but do not show that suitable controls have already been implemented. Physical-device behavior and compatibility with a gallery setting still require demonstration and evaluation.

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

**Design principle:** Participants should understand how their contributions will be collected, used and presented.

## 9. Ethical Risks, Responses and Current Status

The table applies the framework to concrete situations. “Present in frontend” describes code behavior, not proof that the ethical risk has been resolved. Proposed responsibilities should be confirmed by the team and discussed with relevant stakeholders.

| Potential unethical situation and affected stakeholders | Response and proposed responsibility | Current status | Verification and residual risk |
|---|---|---|---|
| A visitor unintentionally exposes personal details through a sketch or image. | Team: provide preview, clear audience information, an explicit sharing choice and removal options. | Preview and Anonymous selection are present in frontend; complete public-sharing and removal controls are not implemented. | Ask users to explain who can see their contribution. Identifiable image content remains a risk even without a name. |
| A visitor feels obliged to share, match a group or respond to every artwork. | Team: preserve private browsing, optional contributions and clear ways to leave. | Personal/Together choice and browsing without sketch upload are represented; the effectiveness of these choices needs testing. | Observe whether visitors can decline participation unassisted. Social expectations may still create pressure. |
| A colour or visual is mistaken for a true emotional assessment. | Team: explain the representation and distinguish prepared previews from generated output. | Prepared assets and preview wording are present; understanding has not been established. | Ask participants what an output means and how it relates to their input. Colour meanings may differ between visitors. |
| Colour cues, gestures or device requirements exclude a visitor. | Team: use multiple cues, accessible controls and alternative participation methods. | Text labels, keyboard-oriented controls and reduced-motion support are present; broader accessibility is unverified. | Evaluate with varied access needs. A wearable or palm interaction may remain unsuitable for some visitors. |
| Like counts discourage contributions or promote one interpretation. | Team: keep social content optional and assess whether counts should be hidden. | Likes are included; their social effects are unresolved. | Compare users' responses with and without counts. Optional content may still influence attention or confidence. |
| Shared content is harmful, identifying or misrepresented as official interpretation. | Team: plan reporting/removal and distinguish visitor content; gallery staff: discuss responsibilities if deployed. | Reporting and moderation are not implemented; gallery responsibilities are not yet agreed. | Review realistic content scenarios before enabling real sharing. No moderation approach can guarantee that all harm is prevented. |
| Light, vibration or screen attention disturbs other visitors. | Team: refine intensity and control; gallery staff: advise on suitability of the demonstration setting. | Frontend hardware behavior is simulated; physical controls and gallery suitability are unverified. | Evaluate comfort, attention and the ability to mute/stop. Consider non-users as well as participants. |
| Research evidence is published beyond the participant's permission. | Team: check consent scope, anonymise evidence and control access to identifiable originals. | Recording agreement appears in some notes; permission for public publication and the completeness of anonymisation require confirmation. | Review each intended public item. Copies and Git history may persist after publication. |

### 9.1 Responsibility and Limits

The team can control its interface wording, default choices, prototype claims, research uploads and demonstration practices. Gallery operating conditions, interpretation policies and responsibilities for a deployed service require discussion with the relevant staff and stakeholders.

Identifying a shared responsibility is not a reason to ignore a risk. Where a necessary safeguard or agreement is absent, the team should narrow the demonstration, use clearly labelled sample content, or explain the unresolved limitation rather than imply that the safeguard exists.

### 9.2 Review Through Evaluation

Further evaluation should check whether visitors can:

- distinguish private actions from public contribution;
- understand what a visual represents;
- decline, skip or stop without assistance;
- use the interaction without relying only on colour;
- return attention to the artwork and surrounding space;
- identify which parts of the demonstration are simulated.

The ethical assessment should be updated when testing changes the design, when real shared storage or AI is added, and before public release of research material. Findings should include disagreements and unresolved concerns rather than only favourable reactions.

## 10. Conclusion

Gallery Echoes aims to give visitors more opportunities to express, discover and connect without reducing their choice or taking attention away from the artworks.

Applying the Ethical Disclaimer method makes that intention more concrete: it identifies who may be affected, what could go wrong, what the team can take responsibility for, and what remains unresolved. Optional interaction, clear representation and inclusive controls are useful starting points. Their effectiveness still needs to be evaluated, and future shared or physical systems will introduce responsibilities beyond those demonstrated by the current frontend.

## References and Project Evidence

- [Repository frontend source](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Prototype_functional/src/App.jsx) and [wristband preview source](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Prototype_functional/src/Wristband.jsx).
- [Prototype scope and usage instructions](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Prototype_functional/README.md).
- [Wearable testing records](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/tree/main/Evaluation/Interview%20for%20Wearable%20User%20Testing).
- [Prototype evaluation](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/wiki/08---Prototype-Evaluation) and [design changes](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/wiki/10---Design-Changes).


