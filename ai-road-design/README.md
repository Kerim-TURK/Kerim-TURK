# AI-assisted road design in Civil 3D

[![AI-assisted road design in Civil 3D walkthrough - click to play](media/overview.jpg)](https://cdn.jsdelivr.net/gh/Kerim-TURK/Kerim-TURK@6dd583c053e0a50ff464398dcc6833622b5aa48c/media/ai-road-design.mp4)

*Two-minute walkthrough with narration. Click the image to play.*

A 2.2 km dual carriageway concept, drafted by AI, approved by an engineer at every step. Prototype, work in progress.

## The question

Can AI do real highway design work using real terrain and standards? This concept tests how much the assistant can draft in Civil 3D and where the engineer must make the call.

## Six approval gates

| Gate | What the AI drafted | What the engineer decided |
|---|---|---|
| Site | A 5 m LiDAR digital terrain model (DTM) and constraints from OpenStreetMap | Approved the terrain and constraints for the concept study. |
| Corridors | Five options scored on length, earthworks and buildings within 50 m | Selected Option 1 for detailed concept design. |
| Alignment | A 2,223 m alignment with 720 m curve radii, 100 m clothoids and deflections of 24.94° and 22.80° | Approved the horizontal geometry for profile design. |
| Profile | Three vertical curves controlled by three crossings, with a maximum grade of 3.72% against a 4% limit | Approved the profile and the levels at the three crossings. |
| Check | FP-CHECK returned **17 PASS / 0 FAIL** against DMRB CD 109 and referred horizontal stopping sight distance (SSD) on curves to the engineer | Ran a 3D visibility check and widened the central reserve by 4.4 m. |
| Sections & earthworks | 88 sections, about 40,000 m³ of cut, 302,000 m³ of fill and 270,000 m³ of imported fill | Assessed a steeper value-engineering profile that reduces fill by about 17 %. |

## Results

![General arrangement drawing of the dual carriageway](media/ga_sheet.png)

*General arrangement sheet for the selected corridor.*

![Long section showing the design profile and existing ground](media/long_section.png)

*Long section with three vertical curves and a maximum grade of 3.72%.*

![FP-CHECK results table](media/fp_check.png)

*FP-CHECK results against DMRB CD 109.*

![Crop of a Civil 3D cross-section sheet](media/cross_sections.png)

*Cross-section sheet excerpt from the 88 sections generated in Civil 3D.*

![Mass-haul chart for the proposed carriageway](media/earthworks.png)

*Mass-haul chart for the concept earthworks, with about 270,000 m³ of imported fill.*

## Deliverables

- [Drawing set (PDF)](deliverables/ML-01_Drawing_Set_P01.pdf)
- [Design report (PDF)](deliverables/ML-01_Design_Report_P01.pdf)

## Built with

Civil 3D 2027 (.NET API), Claude Opus 5.5 connected to Civil 3D, the FP-CHECK Python rules engine and Remotion for the video. Open data from Environment Agency LiDAR and © OpenStreetMap contributors.

The Civil 3D connection is built on the open-source [civil3d-mcp](https://github.com/barbosaihan/civil3d-mcp) (MIT) and extended for this project.

## About the code

The tool chain is a private prototype and its source is not published. Happy to show a live demo or discuss the approach.

[kerimturk@windowslive.com](mailto:kerimturk@windowslive.com) · [LinkedIn](https://www.linkedin.com/in/kerimturk/)

## Disclaimer

Concept design for demonstration. Synthetic project and location name; not client work and not affiliated with any employer.

---

[← Back to profile](https://github.com/Kerim-TURK)
