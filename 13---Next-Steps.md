# 13 - Next Steps

The next stage is to consolidate the final prototype, verify its demonstration boundaries and complete the submission documentation. Existing implementation should be distinguished from work that remains untested or incomplete.

## Completed work and available implementation

The following items are already available and should no longer be listed as missing:

- A document-based thematic analysis of wearable interview records 01–07, including contrasting feedback and design implications.
- Firmware source and setup instructions for Nano ESP32 colour control.
- A mobile frontend with 24 screen routes, onboarding, colour responses, optional social browsing and a colour studio.
- Skip options, an expandable Look Again prompt, quiet mode and vibration-preview controls.
- A public Netlify prototype and a poster PDF.
- An updated design narrative connecting the existing research framework, requirements, evaluations and design changes, with direct evidence links and prototype illustrations.

These items establish available materials and implementation. They do not establish that every feature has passed physical testing or user evaluation.

Evidence:

- [Wearable interview analysis](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Evaluation/Interview%20for%20Wearable%20User%20Testing/Gallery_Echoes_Wearable_User_Testing_Interview_Analysis.md)
- [Prototype source and instructions](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/tree/main/Protoytpe)
- [Public prototype](https://gallery-echoes-mobile.netlify.app/)
- [Poster](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/DECO3500-Poster.pdf)

## Priorities before final submission

The proposed ownership below follows previously documented responsibilities. Confirm assignments and maintain actual task status in GitHub Projects.

| Task | Proposed owner | Completion criterion |
|---|---|---|
| Confirm the final prototype version | Mingjie Xi and Yifan Song | Identify the deployed frontend, matching source directory and firmware actually installed on the demonstration device. Link these consistently from the README and Wiki. |
| Verify the physical interaction | Yifan Song and Chunyi Zhang | Record the final setup and check colour selection, brightness, light-off behaviour and the return-to-gallery workflow. Separate observed results from unresolved issues. |
| Demonstrate the core multi-user experience | Team, with technical coordination by Mingjie Xi | Show how one visitor encounters another visitor’s contribution. Identify actual and simulated interactions, and document any remaining limitation in the core social experience. |
| Confirm evaluation provenance and version mapping | Yuanhui Wang and Yifan Song, with the original interviewers | Check source records, participant identifiers and tested versions. Separate user evaluations from internal checks, and exclude simulated or unverified material from empirical findings. |
| Maintain consistency after final verification | Yuanhui Wang and Benxuan Wang | The current narrative now links theory, requirements, evaluations, design changes and implementation limits. Add the actual final-version checks and any verified test metadata when available, then update the affected overview, limitations and ethics sections. |
| Improve repository portability | Mingjie Xi | Replace machine-specific links, clarify setup steps, organise version labels and remove unnecessary dependency or cache files while preserving files required to run the prototype. |
| Finalise exhibition evidence and links | Benxuan Wang and Yuanhui Wang, with all members | Link the final poster and available promotional material from the main page and process overview. Record actual exhibition feedback where available and ensure the pitch matches the demonstrated scope. |
| Complete the final export and submission | Team; submission owner to be confirmed | Export the Design Process Overview and Ethical Considerations pages together, check the PDF and confirm submission of the repository URL and required file. |

### Verify the final demonstration

Verification should focus on the version actually used, rather than every historical prototype.

A short walkthrough should check whether someone outside the team can:

1. Understand the colour-response concept without a team explanation.
2. Submit or skip a response and continue exploring.
3. Distinguish personal colour, illustrative visitor content and genuinely shared contributions.
4. Follow the physical-device connection and return steps.
5. Use the available light and feedback controls.

Record the date, device, software version, assistance required and observed outcome. If a check or retest is not completed, retain it as a limitation rather than describing the feature as validated.

### Complete the documentation

The process overview now explains the major changes, their evidence and the learning from the available records. Its framework, illustrations and evaluation links are in place. Complete the remaining factual inputs from original material: verified prototype versions and dates, the relationship between records and participants, and observed outcomes from the final demonstration.

The final narrative should distinguish:

- Research findings from design interpretations.
- Proposed changes from implemented changes.
- Software implementation from physical verification.
- User preferences from measured outcomes.
- Simulated content from actual multi-user interaction.

Update the root README after the main content is consistent. Preserve the team charter and add prominent links to the final prototype, usage instructions, Wiki, poster and submission materials.

### Export and submit

Combine the Design Process Overview and Ethical Considerations pages into the required PDF using the naming pattern:

`TeamName_3DesignPrototype.pdf`

Check that images, tables and references remain readable after export. Confirm that staff can access the repository and Wiki, and submit the required repository URL and PDF through Blackboard by the deadline stated in the assignment brief.

## Future development beyond the current submission

Further development should be guided by evidence rather than adding features solely to increase scope.

Potential directions include:

- Comparing wrist, palm, pendant or attached-tag forms for comfort and visibility.
- Evaluating softer light and natural viewing angles during longer visits.
- Exploring physical haptics only if they add value beyond visual feedback.
- Testing accessibility and effects on nearby visitors who do not use the system.
- Extending persistent sharing, contribution removal and moderation if the concept develops into a deployed service.

These directions are separate from the immediate requirement to demonstrate the core social interaction meaningfully.

## Task tracking

Use [GitHub Projects](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/projects) to track remaining tasks, confirmed owners, status and supporting evidence.

As checked on 26 October 2026, no project is linked to the repository. The latest dated entry in [[Internal Stand-up Records]] is 15 October 2026. Link the actual task board if one is maintained elsewhere, and add later decisions or outcomes only where original records are available. Earlier action items record plans, not automatic evidence of completion.

Update [[Internal Stand-up Records]] with actual decisions and outcomes. Move tasks to completed only when their completion criteria are met, and link the resulting artefact or verification record.

Related pages:

- [[02 - Design Process Overview]]
- [[10 - Design Changes]]
- [[11 - Functional and Physical Prototype Progress]]
- [[12 - Challenges and Limitations]]
- [[Ethical Considerations]]
- [[Team Contributions]]