# Retro8085-Computer

A custom 8-bit computer project built around the Intel 8085AH microprocessor. The project includes a main computer board, a plug-in video-card design based on the Texas Instruments TMS9918A, and 8085 assembly-language firmware.

> The specifications below describe the design as documented in the repository. The hardware and firmware have not been independently validated here; see [Open design questions and validation notes](#open-design-questions-and-validation-notes).

## Project specifications

- **Processor:** Intel 8085AH.
- **Memory:** 64 KB RAM and 64 KB ROM in separate memory spaces. Each space uses two 32 KB chips; the CPU's address line A15 selects the chip within the requested space. U6 (28C16) decodes CPU signals to produce memory chip-select signals. The 8085 has a 16-bit address bus, so the ROM-versus-RAM selection and A15 chip selection are distinct parts of the decode.
- **Peripheral expansion:** Two peripheral ports intended to expose both processor buses and all processor control inputs and outputs.
- **Video expansion:** A graphics card intended to connect directly to the main board and receive +5 V and ground through its connector. The TMS9918A-based card is specified as having 16 KB of VRAM.

## Hardware

### Main computer board

The main-board schematic and PCB are [8085 computer.kicad_sch](8085%20computer.kicad_sch) and [8085 computer.kicad_pcb](8085%20computer.kicad_pcb). The schematic includes an 8085AH, 28C256 ROM devices, CY62256 SRAM devices, a 28C16 (U6) used as a memory decoder, 74-series logic, two expansion connectors, and the direct video-card connector. The expansion connectors are intended to provide access to the processor buses and control signals.

### TMS9918A graphics card

The graphics-card schematic and PCB are [9918 Graphics Card.kicad_sch](9918%20Graphics%20Card.kicad_sch) and [9918 Graphics Card.kicad_pcb](9918%20Graphics%20Card.kicad_pcb). The design includes a TMS9918A video display processor, SRAM for video memory, logic for the host interface, a 10.738635 MHz crystal, and a video-output stage. The project specification describes the card as having 16 KB of VRAM; confirm the implemented capacity and address wiring against the schematic before relying on that figure.

## Firmware

### RetroOS-8085

[8085 OS v1.0.a8080](8085%20OS%20v1.0.a8080) is an 8085 assembly source file for an intended text-mode desktop operating system. Its comments describe a 40-column by 24-row TMS9918A display, a desktop with BASIC and Settings applications, and a BASIC interpreter with 16-bit integer variables A–Z.

The BASIC feature list in the source advertises `LET`, `PRINT`, `INPUT`, `IF/THEN`, `GOTO`, `GOSUB`, `RETURN`, `FOR/NEXT`, `END`, `REM`, `NEW`, `LIST`, `RUN`, and `CLS`; arithmetic and comparisons; and `ABS()` and `RND()`. These are intended features documented in the source, not a claim that every command is complete or tested.

### Keyboard-to-screen test

[keyboard to screen test code.a8080](keyboard%20to%20screen%20test%20code.a8080) is a separate example intended to poll a keyboard buffer on Peripheral 1 and display characters through the TMS9918A. The peripheral accepts serial keyboard input, converts it to ASCII, and stores the character data in a buffer for the computer to read. The source comments specify VDP data and control ports `0x00` and `0x40`, keyboard input port `0x01`, printable-character output, carriage-return/line-feed handling, line wrapping, and scrolling.

## Repository contents

| File | Description |
| --- | --- |
| [8085 computer.kicad_sch](8085%20computer.kicad_sch) | Main computer schematic |
| [8085 computer.kicad_pcb](8085%20computer.kicad_pcb) | Main computer PCB layout |
| [9918 Graphics Card.kicad_sch](9918%20Graphics%20Card.kicad_sch) | TMS9918A graphics-card schematic |
| [9918 Graphics Card.kicad_pcb](9918%20Graphics%20Card.kicad_pcb) | TMS9918A graphics-card PCB layout |
| [8085 OS v1.0.a8080](8085%20OS%20v1.0.a8080) | Operating-system and BASIC assembly source |
| [keyboard to screen test code.a8080](keyboard%20to%20screen%20test%20code.a8080) | Keyboard-input and video-output test assembly source |
| [New_Library.kicad_sym](New_Library.kicad_sym) | KiCad symbol-library file; currently contains no symbol definitions |

## Build and validation status

The repository does not currently include KiCad project files, assembly/build instructions, a declared assembler version, generated ROM images, or an automated test procedure. The assembly sources use the `.a8080` extension; select an assembler compatible with the source syntax and document its version and exact build steps before treating the firmware as reproducible.

The source comments describe intended behavior, but they are not test results. Run KiCad electrical-rule and design-rule checks, verify the connector pinouts and memory decoding, and test firmware on a simulator or assembled hardware before considering the designs validated.

## Open design questions and validation notes

- **Memory map:** The owner clarifies that ROM and RAM are separate spaces selected by CPU signals, each made from two 32 KB chips selected by A15, with U6 decoding chip selects. Document the complete truth table (CPU signals and address inputs to each chip select) and make sure the firmware's ROM/RAM address comments explain how this selection works. Confirm that U6's programmed contents match the schematic and the intended decode.
- **Video-card connector:** The owner confirms that the card plugs directly into the main board and is powered by connector +5 V and ground. However, the current PCB files appear inconsistent with that intent: the host marks connector pins 17 and 18 as +5 V and GND, while the graphics card leaves those pins unconnected; pins 13–16 are unconnected on the host but used on the card. Reconcile the pin numbering and copper/net assignments on both boards, then check the connector footprint orientation and mating before applying power.
- **Firmware completeness:** The OS source contains explicitly incomplete BASIC program-storage/search/delete and expression-evaluation paths. The keyboard test's `PC_ROWMUL` routine also appears to loop without decrementing its row counter. Review and test these routines before relying on the advertised functionality.
- **Missing project support files:** Add KiCad project settings and a documented symbol-library strategy if needed, a bill of materials, connector pinout tables, a memory decode truth table, serial-keyboard protocol details, assembly build instructions, and recorded ERC/DRC and firmware test results.
