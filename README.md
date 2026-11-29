# SPECTER — Embedded Audio Player & PCB Integration

## Overview

SPECTER is an embedded audio player project involving custom PCB hardware design, component integration, PCB fabrication data preparation, and embedded audio playback functionality.

The hardware design and PCB work are my contribution to this project. The firmware is derived from the Soundpod / Neutrino-1 project and is not claimed as original software.

## Hardware & System Components

- DFPlayer Mini audio playback module
- SH1106 OLED display (128 × 64)
- Three-button user interface
- EEPROM-based configuration persistence
- Audio control and file navigation
- Custom PCB fabrication outputs

## PCB & Manufacturing

The repository contains PCB manufacturing outputs, including:

- Gerber copper layers
- Solder mask layers
- Silkscreen layers
- Board outline
- Drill files
- Drill drawing
- Manufacturing-related testing data

The original editable schematic and PCB layout source are not currently included.

## Embedded Functionality

The inherited firmware includes:

- Audio playback control
- Volume adjustment
- Equalizer selection
- File navigation
- Shuffle functionality
- OLED user interface
- Button-based control
- EEPROM configuration storage

Firmware attribution and licensing must be respected.

## Project Evidence

The Media directory contains photographs, a screenshot, and a project demonstration video.

## Documentation

Component documentation and supporting files are located in the Documentation directory.

## Firmware Attribution

The firmware is derived from the Soundpod / Neutrino-1 project.

The inherited software is not presented as original work. Original software authorship and licensing terms must be respected.

## My Contribution

- PCB design and hardware integration
- PCB fabrication data preparation
- Hardware component integration
- Project documentation and hardware evidence collection

Specific design details and hardware validation results will be documented as they are verified.

## Limitations

- Editable PCB schematic and layout files are currently unavailable in this repository.
- Battery monitoring functionality is not validated.
- Hardware validation results are not yet documented.
- Firmware functionality is inherited and requires appropriate attribution.

## Repository Structure

```text
SPECTER_Embedded_Audio_Player/
├── Documentation/
├── Firmware_Attribution/
├── Media/
├── PCB_Fabrication/
└── README.md
