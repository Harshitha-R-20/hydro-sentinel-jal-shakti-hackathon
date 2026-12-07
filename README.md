# Hydro-Sentinel | Energy-Autonomous River Monitoring Concept

**A collaborative water-engineering concept combining a self-powered floating sensor platform, proposed self-cleaning mechanisms and a simulated monitoring dashboard.**

**Project context:** Water Innovation Hackathon 2026 (IWMI) · Earlier proposal: National Jal Shakti Hackathon 2025, Project ID 4809  
**Portfolio contributor:** Harshitha R — Civil Engineering & Field Deployment  
**Discipline:** Water resources · Civil engineering · IoT systems design · Concept development

> **Project maturity: Concept and digital demonstration.** The provided materials contain design drawings, a Blender model, calculations/estimates and a web dashboard description. They do **not** establish a built, field-deployed buoy or independently verified sensor measurements.

## The problem

River monitoring can be constrained by unreliable field power, sensor fouling and the operational difficulty of inspecting remote stations. The Hydro-Sentinel concept explores an anchored buoy that could capture basic river conditions on a recurring schedule while reducing manual inspection requirements.

The two hackathon presentations contain some broad national statistics and economic impact estimates without traceable primary references. This portfolio does not present those figures as independently validated evidence.

## Proposed solution

| System | Design proposal | Purpose |
|---|---|---|
| Floating body | Modular three-hull PVC/HDPE trimaran with anchors | Stable platform for instruments in a flowing river |
| Energy | Modified Savonius water turbine, generator, backup solar and battery | Explore on-site power generation |
| Anti-fouling | Magnetic coupling and mechanical wiper | Reduce cleaning-related sensor downtime |
| Sensors | Temperature, pH, turbidity, water level; other parameters considered | Capture water-condition indicators |
| Control | ESP32 and power-management electronics | Coordinate sensor sampling |
| Communication | GSM/GPRS concept with cloud platform | Upload measurements and issue alerts |
| Visualization | Web dashboard demonstration | Explore station status, trends and alerts |

### Concept architecture

```mermaid
flowchart TD
    A[River current] --> B[Hydro turbine / generator]
    C[Solar panel] --> D[Battery / power management]
    B --> D
    D --> E[ESP32 and sensor suite]
    F[River conditions] --> E
    E --> G[GSM/GPRS telemetry - proposed]
    G --> H[Cloud dashboard - simulated demonstration]
    H --> I[Status views, trends and alerts]
    J[Magnetic coupling and wiper] -. proposed cleaning mechanism .-> E
```

The flow is a **design architecture**, not a deployed production system.

## Digital demonstration

**[Open the dashboard demo supplied with the project](https://jal-setu-flow.vercel.app/)**

The accompanying prototype document describes a web interface built with HTML, CSS and JavaScript and hosted on Vercel. It describes simulated values, station views, status indicators, trend exploration, alerts and admin/viewer roles. The demo URL was supplied by the project materials; live availability and source-code ownership have **not** been independently verified. No IoT telemetry integration is demonstrated by the uploaded files.

## Engineering study

**Power feasibility (design assumption):** The slides estimate **0.8 W** hydro generation and **0.5 W** intermittent monitoring consumption. At face value that represents a nominal **0.3 W margin**, before accounting for variable flow, charging, transmission spikes, conversion losses and motorized cleaning. This is a preliminary budget, **not a measured continuous-power result**.

**Stability (design target):** A wide-stance trimaran and anchoring scheme were chosen to explore river stability. The slides reference **GM > 1.5 m** and flows up to **2.5 m/s**, but no buoyancy/stability calculation sheet, CFD report or tank-test data was provided to establish those values experimentally.

**Cleaning (design concept):** A magnetically coupled mechanical wiper is proposed to reduce sensor biofouling. Claims such as **95% cleaning efficiency**, zero maintenance and leak-proof operation require physical validation and should not be reported as measured results.

**Cost:** Presentations include more than one prototype cost scope (components, sensors and proposed total system). Published prices should be treated as **planning estimates**, not verified quotes or achieved manufacturing costs.

## What I contributed

The earlier Jal Shakti project submission identifies **Harshitha R — Civil & Field Deployment**. My portfolio focus is the civil-engineering and environmental application: buoy placement, anchoring and river-condition considerations, feasibility framing and cross-disciplinary technical presentation. The rest of the project is credited to the collaboration; the uploaded materials do not establish individual authorship for each illustration or dashboard feature.

## Evidence and deliverables

- 2025 **Jal Shakti Hackathon** proposal presentation (Project ID 4809), containing problem framing and initial design architecture.
- 2026 **Water Innovation Hackathon (IWMI)** slide deck with the revised proposal, concept sketches, Blender representations and deployment roadmap.
- Three-page design-evolution document with handwritten sketches and 3D renders.
- Prototype document identifying a **simulated monitoring dashboard** link and described front-end functionality.

**Original team slides, sketches and the college submission are not redistributed here.** The source files include collaborators' identities, contact details and institutional branding; seek team approval and verify ownership before making those assets public. This repository contains original explanatory documentation only.

See [Technical design notes](documentation/TECHNICAL_DESIGN.md) and [Evidence, collaboration and limitations](documentation/EVIDENCE_AND_LIMITATIONS.md).

## Development roadmap (proposed)

1. **Concept engineering:** Check flotation, hydrostatic stability, anchoring loads, energy budget and component compatibility.
2. **Bench prototype:** Integrate power generation, batteries, sensors and control electronics; verify safety and waterproofing.
3. **Tank/controlled-flow trials:** Test generation at different velocities, cleaning performance and buoy stability.
4. **Field pilot:** Compare sensor readings with calibrated reference instruments and record uptime, fouling and transmission failures.
5. **Scale assessment:** Update costing from tested prototypes and evaluate maintenance and deployment requirements.

These stages are future work and are **not claimed as completed**.

## Repository contents

```text
README.md
documentation/
  TECHNICAL_DESIGN.md
  EVIDENCE_AND_LIMITATIONS.md
  PROJECT_PRESENTATIONS.md
.gitignore
```

## Collaboration and credit

Hydro-Sentinel was developed as a **collaborative hackathon project** by an interdisciplinary team. The 2025 and 2026 submissions had different contributor lists. For precise contributor names and roles, consult the original team presentations privately; this repository does not republish personal contact details or student identifiers.

**This is a research/proposal showcase, not a deployed monitoring service or public-sector endorsement.** References to hackathon organizers and institutional logos in source material do not imply their approval or sponsorship of this GitHub repository.
