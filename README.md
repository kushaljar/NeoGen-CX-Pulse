# NeoGen CX Pulse

![NeoGen](neogen-logo.png)

**Status:** Hardware prototype and design development in progress.

NeoGen CX Pulse is a Raspberry Pi 3B-based multi-effects guitar processor and compact practice amplifier. The goal is to combine hands-on audio controls, integrated speaker output and digital effects in a custom-built cabinet.

## Hardware and design

- Raspberry Pi 3B, OLED display, rotary encoder and push-button controls
- Audio preamplifier, tone-control section and stereo speaker output
- Custom front and rear panels, enclosure and cooling fans

## Planned software features

Overdrive, chorus, delay, reverb, equalization, tuner, and amp/cabinet simulation. These are planned features, not completed or validated implementations.

## Project files

| File | Contents |
| --- | --- |
| [Complete project source archive](NeoGen-CX-Pulse-source.zip) | Existing project snapshot, including editable brochure designs, circuit documentation, component references, panel SVG/PDF files and all build-progress photos |
| [Circuit design](circuit-design.svg)  /  [Preview](circuit-preview.png) | Circuit artwork for review |
| [2D panel layout](panel-layout-2d.pdf)  /  [Panel design](panel-design.pdf) | Panel artwork and controls |
| [Front panel](front-panel.pdf)  /  [Back panel](back-panel.pdf) | Mechanical panel documentation |
| [Product brochure](product-brochure.pdf) | Product presentation material |

## Mechanical CAD and manufacturing

![Top panel isometric view](top-panel-isometric.png)

- [FreeCAD editable model](CX_PULSE_TOP_PANEL.FCStd)
- [3MF](CX_PULSE_TOP_PANEL.3mf)  /  [STL](CX_PULSE_TOP_PANEL.stl)  /  [STEP archive](CX_PULSE_STEP.zip)
- [DXF layout](top-panel.dxf)  /  [Affinity editable artwork](top-panel-editable.af)  /  [Final panel PDF](top-panel-final.pdf)
- [CAD generation scripts and geometry](CX_PULSE_scripts.zip)
- [Plywood cabinet layout](cabinet-layout-plywood.pdf)  /  [Material list](material-list.csv)

CAD files document the current design; fabrication tolerances and fit require verification before manufacturing.

## Build progress

![Cabinet build](cabinet-build.jpg)

The project includes cabinet assembly and panel design work. Remaining work includes confirming audio-hardware selection, validating circuit and thermal performance, integrating the Raspberry Pi software, and testing the planned effects.

## Development notes

This is a working engineering project rather than a finished commercial product. No firmware release or validated performance figures are included yet. The source archive preserves the existing local project layout. 3D top-panel files are provided separately in their editable and exchange formats.

