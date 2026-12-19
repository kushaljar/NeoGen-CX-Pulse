# NeoGen CX Pulse

<p align="center"><img src="neogen-logo.png" alt="NeoGen logo" width="260"></p>

**DIY guitar multi-effects processor and integrated practice amplifier**  
Designed and built from scratch by Kushal Jar.  
**Project status:** Hardware prototype in development; digital effects and full system testing are pending.

NeoGen CX Pulse brings a guitar input, a physical control panel, an onboard speaker system and a Raspberry Pi-based digital effects platform into a single custom-built cabinet. This repository records the engineering work, from bare plywood to the current mechanical prototype and the evolving circuit and software designs.

<p align="center"><img src="06-handle.jpg" alt="Physical NeoGen CX Pulse cabinet prototype after handle installation" width="720"></p>
<p align="center"><em>Actual enclosure prototype — the control-panel opening is still exposed.</em></p>

## Contents

- [Project objectives](#project-objectives)
- [Build log — from raw materials to prototype](#build-log--from-raw-materials-to-prototype)
- [Mechanical design and CAD](#mechanical-design-and-cad)
- [Electronics and audio architecture](#electronics-and-audio-architecture)
- [Control panel and industrial design](#control-panel-and-industrial-design)
- [Development roadmap](#development-roadmap)
- [Repository reference files](#repository-reference-files)

## Project objectives

- Create a standalone guitar-practice amplifier with an integrated speaker cabinet.
- Combine analog audio amplification and planned digital audio processing.
- Provide direct hands-on operation through a physical control panel, display, encoder and buttons.
- Design a custom enclosure and manufacture its panels with reproducible drawings and CAD files.
- Document the physical build, circuit revisions and remaining validation work openly rather than presenting an unfinished prototype as a completed product.

## Build log — from raw materials to prototype

These are the original photographs from the construction process, not generated concept images. They are ordered using the original project photo labels.

### 01 — Raw plywood and material preparation

<p align="center"><img src="01-plywood.jpg" alt="Raw marine plywood sheet before cabinet construction" width="720"></p>

The enclosure started with a sheet of plywood. The cabinet layout established the positions of the main speaker openings, the smaller openings and the top control-panel cutout. The original [plywood cutting layout](cabinet-layout-plywood.pdf) records the mechanical planning stage.

### 02 — Cabinet cutting and assembly

<p align="center"><img src="02-cabinet.jpg" alt="Assembled unfinished plywood cabinet with speaker holes and a rectangular top opening" width="720"></p>

The wooden panels were cut and assembled to form the cabinet. The front baffle has a large central driver opening, several smaller circular openings and a rectangular cutout in the top for the control-panel assembly. The photograph documents the unfinished shell prior to applying the outer covering.

### 03 — Front grille fabrication

<p align="center"><img src="03-grille.jpg" alt="Woven grille fabric stretched across the removable front frame" width="560"></p>

The front grille was prepared with woven fabric stretched over the rectangular frame. This provides the visual front of the amplifier and covers the speaker array; acoustic transparency and mechanical protection still require testing.

### 04 — Tolex-style exterior covering

<p align="center"><img src="04-tolex.jpg" alt="Cabinet with dark exterior covering and beige grille cloth fitted" width="720"></p>

The cabinet exterior received a dark covering, contrasting with the natural-coloured woven grille. The top control opening remained accessible so that the control-panel hardware could be installed later.

### 05 — Speaker and connection-terminal installation

<p align="center"><img src="05-speakers.jpg" alt="Open cabinet showing a central woofer, side speakers, electronic modules, cooling fan and provisional wiring" width="720"></p>

The prototype progressed to internal installation of the speaker units, connection hardware, amplifier modules, cooling hardware and provisional wiring. The open rear gives access for component placement and subsequent integration. This is evidence of physical assembly, not confirmation that the entire amplifier has passed electrical or audio testing.

### 06 — Handle installation and cabinet finishing

<p align="center"><img src="06-handle.jpg" alt="Cabinet fitted with two carry handles and metal corner protectors" width="720"></p>

Two carry handles and metal corner protectors were fitted to the cabinet. The outer enclosure has taken shape, but the rectangular top opening remains to be completed with the designed control-panel assembly.

## Mechanical design and CAD

The cabinet and control interface were developed alongside the physical build. The CAD model visualizes the intended assembled configuration; it is distinct from the real prototype above.

<p align="center"><img src="cabinet-design.png" alt="CAD concept of the complete cabinet with grille, handles and recessed control panel" width="680"></p>

### Top control-panel model

<p align="center"><img src="top-panel-isometric.png" alt="Isometric view of the top panel CAD model" width="720"></p>

| Top | Underside |
|---|---|
| <img src="cad-top.png" alt="Top orthographic view" width="420"> | <img src="cad-bottom.png" alt="Bottom orthographic view" width="420"> |
| **Front** | **Side** |
| <img src="cad-front.png" alt="Front orthographic view" width="420"> | <img src="cad-side.png" alt="Side orthographic view" width="420"> |

<p align="center"><img src="cad-section.png" alt="Cross-section view of the top control-panel model" width="720"></p>
<p align="center"><em>Cross-section for reviewing the panel thickness, geometry and clearances.</em></p>

Available manufacturing-related design files:

- [Plywood cabinet layout](cabinet-layout-plywood.pdf)
- [2D panel layout](panel-layout-2d.pdf)
- [3MF top panel model](CX_PULSE_TOP_PANEL.3mf) and [STL mesh](CX_PULSE_TOP_PANEL.stl)
- [CAD generation scripts](CX_PULSE_scripts.zip)
- [Editable Affinity panel artwork](top-panel-editable.af) and [final printable panel drawing](top-panel-final.pdf)

Verify all dimensions, mounting points, component clearances and print tolerances against the actual cabinet before fabrication.

## Electronics and audio architecture

The original design combines guitar audio conditioning, an amplifier and loudspeaker system, and a Raspberry Pi control/processing platform. The design is evolving; the exact digital audio interface and final routing are not yet validated.

```mermaid
flowchart LR
    G["Guitar input"] --> P["Input conditioning / preamp"]
    P --> A["Planned ADC / audio interface"]
    A --> DSP["Raspberry Pi — planned DSP effects"]
    DSP --> D["Planned DAC / audio interface"]
    D --> T["Tone / output stage"]
    T --> AMP["Class-D amplifier"]
    AMP --> S["Speaker system"]
    CTRL["OLED, rotary encoder, buttons"] -.-> DSP
```

*Conceptual target architecture, not a verified schematic or wiring instruction.*

### Component groups

| Subsystem | Recorded design or component |
|---|---|
| Computing | Raspberry Pi 3B (project design), SD-card storage |
| User interface | OLED display, KY-040 rotary encoder, push buttons |
| Audio input | 6.35 mm instrument connection and preamplifier / tone-control development |
| Amplification | TPA3116D2-based Class-D amplifier listed in the material inventory |
| Speakers | Central woofer, two side speakers and tweeters listed in the inventory; final load and crossover configuration require validation |
| Power | Amplifier and computing supply provisions; final electrical design and protection require review |
| Cooling | Fans and enclosure ventilation provisions |
| Enclosure | Plywood cabinet, woven grille, dark exterior finish, handles and metal corner protection |

See the [material list](material-list.csv) for the original parts inventory, including procurement notes. It is a working inventory, not a final verified bill of materials.

### Circuit design

<p align="center"><img src="circuit-preview.png" alt="NeoGen CX Pulse circuit design preview" width="850"></p>

[Open the full-resolution circuit design (SVG)](circuit-design.svg).

The circuit artwork records the project design stage. Before powering or finalizing the assembly, review signal routing, grounding, output-load compatibility, power isolation and thermal management with appropriate test equipment and safe electrical practices.

## Control panel and industrial design

The physical control interface was developed through editable vector artwork, printable layouts and a 3D panel model. The top panel is the planned point of interaction for tone controls, effects navigation and audio connections.

### Front and rear artwork

| Front panel | Back panel |
|---|---|
| <img src="front-art.png" alt="Front panel design artwork" width="420"> | <img src="back-art.png" alt="Back panel design artwork" width="420"> |

### Top-panel artwork

<p align="center"><img src="top-art.png" alt="Final top-panel graphic layout" width="850"></p>

[Front panel PDF](front-panel.pdf) · [Back panel PDF](back-panel.pdf) · [Top panel PDF](top-panel-final.pdf) · [Panel design PDF](panel-design.pdf) · [Product brochure](product-brochure.pdf)

## Development roadmap

| Milestone | Status |
|---|---|
| Raw plywood cabinet and enclosure assembly | Documented in build photographs |
| Front grille, exterior covering and carry handles | Documented in build photographs |
| Internal speaker and connection hardware placement | Prototype assembly documented |
| Panel layout and enclosure CAD | Design files and visual views available |
| Initial circuit design | Artwork available; validation pending |
| Final control panel fabrication and fit | Pending confirmation |
| Digital audio interface, Raspberry Pi integration and firmware | In development |
| Guitar effects and preset/interface implementation | Planned |
| Full electrical, audio, enclosure and thermal testing | Pending |

### Planned digital effects

- Overdrive and distortion
- Chorus and modulation
- Delay and reverb
- Equalization
- Guitar tuner
- Amplifier and cabinet simulation

These are intended software features, not claims of implemented functionality. No tested firmware release or measured performance specifications are currently published.

### Next engineering checks

1. Confirm actual hardware and final connector/panel dimensions.
2. Complete mechanical fit checks and verify the speaker and grille assemblies.
3. Validate the electrical design, protected power distribution, amplifier load configuration and cooling.
4. Implement and test the audio processing pipeline and physical controls.
5. Measure noise, latency, frequency response, output behaviour and thermal stability under controlled conditions.
6. Record revisions, test results and the finished prototype in this repository.

## Repository reference files

| File | Purpose |
|---|---|
| [Build photographs 01–06](#build-log--from-raw-materials-to-prototype) | Real construction progress from raw plywood through handle installation |
| [Cabinet layout](cabinet-layout-plywood.pdf) | Mechanical fabrication drawing |
| [3MF model](CX_PULSE_TOP_PANEL.3mf) / [STL model](CX_PULSE_TOP_PANEL.stl) | Top-panel geometry |
| [CAD scripts](CX_PULSE_scripts.zip) | CAD development assets |
| [Circuit artwork](circuit-design.svg) | Electrical design reference |
| [Material inventory](material-list.csv) | Recorded component list |
| [Panel artwork](top-panel-editable.af) / [Printable PDF](top-panel-final.pdf) | Control-panel graphic design |
| [Brochure](product-brochure.pdf) | Project presentation material |

---

**NeoGen CX Pulse — an independent, continuously evolving hardware and audio-engineering project.**  
This repository documents the development process; it is not a finished commercial product or a validated construction specification.
