# SPECTER — Embedded Audio Player & PCB Integration

## Overview

SPECTER is an embedded audio player project centered around PCB design, hardware integration, fabrication preparation, and an embedded audio playback system.

The project integrates an audio playback module, OLED display, push-button interface, and supporting hardware into a compact embedded system.

My contribution focuses on PCB and hardware design, hardware integration, fabrication documentation, and project documentation. The firmware is derived from the Soundpod / Neutrino-1 project and is not claimed as original software.

## Hardware System

- DFPlayer Mini audio playback module
- SH1106 OLED display (128 × 64)
- Three-button user interface
- Audio playback and file navigation
- Volume and equalizer control
- EEPROM-based configuration storage
- Custom PCB design and fabrication preparation

## PCB Fabrication

The repository includes PCB manufacturing outputs:

- Top and bottom copper layers
- Top and bottom solder mask layers
- Top and bottom silkscreen layers
- Top and bottom paste mask layers
- Board outline
- Drill files
- Drill drawing
- Manufacturing documentation
- Flying probe testing data

Editable schematic and PCB layout source files are not currently included.

## Firmware Functionality

The inherited firmware includes:

- Audio playback control
- Volume adjustment
- Equalizer selection
- File navigation
- Shuffle functionality
- OLED interface
- Button-based controls
- EEPROM configuration storage

## My Contribution

- PCB design and hardware integration
- PCB fabrication data preparation
- Hardware component integration
- Project documentation
- Collection and organization of hardware evidence

## Project Evidence

The `Media/` directory contains project photographs and a demonstration video.

## Limitations

- Editable schematic and PCB layout source files are not included.
- Battery monitoring functionality has not been validated.
- Detailed hardware validation results are not yet documented.
- Firmware is inherited and is not presented as original software.

## Repository Structure

```text
SPECTER_Embedded_Audio_Player/
├── Media/
│   ├── Project photographs
│   └── Demonstration video
├── PCB_Fabrication/
│   ├── Gerber files
│   ├── Drill files
│   ├── Board outline
│   └── Manufacturing data
└── README.md
Firmware Attribution
The firmware is derived from the Soundpod / Neutrino-1 project.

This repository documents my hardware and PCB-related contribution. Original firmware authorship and applicable licensing terms are respected.
