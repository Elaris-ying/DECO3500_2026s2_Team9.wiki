# Design Process Overview

## 1. Project Overview

**Gallery Echoes** is an interactive gallery experience designed to support personal reflection and low-pressure social connection.

Our main goal is to help visitors discover different perspectives, express their own responses to artworks, and connect with other visitors without requiring direct conversation.

The design follows one key principle:

> Technology should support the gallery experience without taking attention away from the artworks.

## 2. Overall Design Process

Our project follows a research-informed and iterative design process.

```text
Research Methods
       ↓
Data Analysis
       ↓
Themes and User Needs
       ↓
Insights
       ↓
Design Opportunities
       ↓
Concept Development
       ↓
Feature Requirements
       ↓
Prototype Design and Iteration
```

The process is divided into two main stages:

- **Process 1 — Research to Concept:** Understanding gallery visitors and developing the initial Gallery Echoes concept.
- **Process 2 — Design Development:** Exploring interaction methods, checking design decisions against research evidence, and developing prototype directions.

---

## 3. Process 1 — Research to Concept

### 3.1 Research Methods

We used three research methods to understand gallery experiences from different perspectives:

- **Literature Research:** Reviewed previous studies about museum experiences, social interaction, and interactive technologies.
- **Culture Probe:** Collected visitors' preferences and responses through a physical, sticker-based activity.
- **Interviews:** Explored visitors' experiences, behaviours, social interactions, and challenges in more detail.

These methods helped us understand both general patterns and individual experiences.

[[View Research Methods](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Process_1/ResearchMethod.md)](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Process_1/ResearchMethod.md)

### 3.2 Data Analysis and Synthesis

We analysed the research data to identify common patterns and important differences.

Our analysis included:

1. Reviewing and organising research data.
2. Coding interview responses.
3. Grouping related codes into themes.
4. Identifying user needs.
5. Comparing findings across interviews, literature, and the culture probe.
6. Developing insights and design opportunities.

This helped us connect our design decisions to research rather than relying only on personal assumptions.

[[View Interview Analysis](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/analysis/Interview_Analysis.md)](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/analysis/Interview_Analysis.md)

[[View Cross-Source Synthesis](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/analysis/Triangulation_Cross_Source_Synthesis.md)](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/analysis/Triangulation_Cross_Source_Synthesis.md)

### 3.3 Key Research Insights

Our research highlighted several important needs:

- Visitors want social connection without losing control of their own pace.
- The physical space and gallery environment affect the visitor experience.
- Visitors need useful information without feeling overloaded.
- Active participation can support engagement, but some visitors may feel uncomfortable.
- Technology should support visitors rather than distract them from artworks.

These findings guided our design direction towards optional, lightweight, and visitor-controlled interaction.

[[View Insights and Design Opportunities](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Process_1/Insights_Opportunities.md)](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Process_1/Insights_Opportunities.md)

### 3.4 Concept Development

Based on the research findings, we developed **Gallery Echoes**.

The main interaction concept is:

```text
View an Artwork
       ↓
Capture a Personal Response
       ↓
Create an Abstract Visual Footprint
       ↓
Leave an Anonymous Visitor Trace
       ↓
Other Visitors Discover Different Perspectives
       ↓
Save Meaningful Items in My Collection
```

This design allows personal experiences to become shared content without requiring visitors to communicate directly.

Additional features, such as a Gallery Map, support independent exploration and navigation.

[[View Concept Development](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Process_1/Concept_Development.md)](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Process_1/Concept_Development.md)

### 3.5 Feature Requirements

We connected proposed features to research evidence and considered their importance, feasibility, and possible limitations.

Some features were selected for the prototype, while others were not implemented because of technical requirements, project scope, or possible negative effects on the gallery experience.

For example, personalised route recommendations and extensive artwork information were considered but not included in the current prototype scope.

[[View Feature Requirements](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Process_1/Feature_Requirements.md)](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Process_1/Feature_Requirements.md)

---

## 4. Process 2 — Design Development

### 4.1 Research-Informed Design Decisions

In Process 2, we reviewed the research findings and examined how each proposed interaction could address visitor needs.

We distinguished between:

- **Directly Supported Features:** Features with clear connections to research findings.
- **Derived Design Choices:** Specific technologies or interaction methods proposed by the team to address research findings.

For example, research supports lightweight interaction and reduced screen distraction, but it does not directly require NFC or wearable technology.

This distinction helped us avoid treating every design idea as a proven user requirement.

[[View Design Process and Conclusions](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Process_2/Gallery_Echoes_Design_Process.md)](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Process_2/Gallery_Echoes_Design_Process.md)

### 4.2 Interaction Design Exploration

We explored different ways to make Gallery Echoes part of the physical gallery experience.

These explorations included mobile interaction, NFC-based access, and wearable concepts.

One proposed wearable direction uses subtle cues and temporary palm-based interaction to support personal expression and shared visitor traces.

These approaches were explored to understand how digital interaction could remain lightweight and return visitors' attention to physical artworks.

[[View Immersive Interaction Analysis](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Process_2/Gallery%20Echoes%20Immersive%20Analysis.md)](https://github.com/Elaris-ying/DECO3500_2026s2_Team9/blob/main/Process_2/Gallery%20Echoes%20Immersive%20Analysis.md)

### 4.3 Prototyping and Iteration

Our prototyping approach focuses on exploring specific design questions rather than building a complete technical system immediately.

Important questions include:

- Can visitors understand how to create and discover an Echo?
- Do shared visitor traces encourage curiosity and reflection?
- Does the interaction distract visitors from physical artworks?
- Can visitors choose when and how to participate?
- Are the proposed interaction methods practical within the gallery environment?

Low-fidelity representations and simulated interactions can help investigate these questions before more complex implementation.

Prototype findings can then inform changes to the interaction flow, interface, and feature scope.

---

## 5. Key Design Principles

Across both stages, our design decisions follow five principles:

| Principle | Design Meaning |
|---|---|
| **Visitor Autonomy** | Visitors can choose their own pace and level of participation. |
| **Low-Pressure Social Connection** | Social interaction does not require direct conversation. |
| **Physical-First Experience** | Artworks and the gallery remain the main focus. |
| **Research-Informed Decisions** | Features should have clear reasons supported by evidence. |
| **Lightweight Technology** | Digital interaction should be short, optional, and easy to understand. |

## 6. Summary

The development of Gallery Echoes shows how research findings can be translated into design opportunities, interaction concepts, and prototype directions.

Our process moves from understanding visitors' real experiences to identifying problems, exploring solutions, and evaluating design decisions.

The main goal remains consistent throughout the project:

**To help visitors notice, reflect, and connect with others while maintaining a quiet, personal, and meaningful gallery experience.**