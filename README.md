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

[8085 OS v1.0.a8080](8085%20OS%20v1.0.a8080) is an 8085 assembly-language prototype for a ROM-resident, polling-based operating system. On reset it disables interrupts, initializes the stack and TMS9918A, uploads its character patterns, clears the display, draws a desktop, and polls the keyboard for input.

#### Display and input

- The OS targets a 40-column by 24-row text display. Its source configures the TMS9918A name table at VRAM `0x0800` and pattern table at `0x0000`, and includes glyph data for character codes `0x20` through `0x7F`.
- Text routines provide character and string output, cursor advancement, line breaks, row-string rendering with space padding, and screen scrolling. The source assumes keyboard bytes are already available from the peripheral; the OS itself does not implement serial reception or debounce.
- I/O ports are `0x00` for TMS9918A data, `0x40` for TMS9918A control, and `0x01` for keyboard input. The desktop expects arrow-up `0x1C`, arrow-down `0x1D`, and Enter `0x0D`; BASIC line input also handles Escape `0x1B` and Backspace `0x08`.

#### Desktop and Settings

The text desktop presents BASIC and Settings choices. Arrow keys move the selection and Enter launches the selected application. Settings lets the user choose foreground or background color and adjust it with the arrow keys; Enter writes the selected colors to TMS9918A register R7, and Escape returns to the desktop.

#### Integer BASIC

The BASIC application provides an interactive prompt and line buffer. Input is uppercased for lowercase letters, supports Backspace, terminates on Enter, and exits to the desktop on Escape. The source declares 16-bit integer variables `A`–`Z` and advertises these statements: `LET`, `PRINT`, `INPUT`, `IF/THEN`, `GOTO`, `GOSUB`, `RETURN`, `FOR/NEXT`, `END`, `REM`, `NEW`, `LIST`, `RUN`, and `CLS`. It also advertises arithmetic and relational operators plus `ABS()` and `RND()`.

These are source-documented goals, not a claim that the interpreter is feature-complete. BASIC program storage, line lookup and deletion are unfinished; expression arithmetic and variable parsing have incomplete paths; and control-flow and signed comparisons need further testing. In particular, `LIST`, `RUN`, `GOTO`, and `GOSUB` depend on the unfinished numbered-line storage and search routines. The `>` equality check has been corrected, but the complete 16-bit signed comparison behavior is not verified.

#### Declared OS memory layout

The OS source declares the following RAM use. This is the assembly's layout, not a verified runtime map; notably, the downward-growing stack starts at `0x9000`, immediately adjacent to the BASIC program area's upper boundary, so stack writes can collide with program data.

| Address range | Declared use |
| --- | --- |
| `0x8000` onward | OS state, cursor, colors, application state, and BASIC temporaries |
| `0x8100–0x813F` | 64-byte scroll buffer |
| `0x8140–0x815F` | BASIC `FOR` loop stack |
| `0x8160–0x816F` | BASIC `GOSUB` stack |
| `0x81C0–0x81FF` | 64-byte BASIC input buffer |
| `0x8200–0x8233` | 26 two-byte BASIC variables, `A`–`Z` |
| `0x8300–0x8FFF` | Reserved BASIC program area (`0x0D00` bytes); its storage routines are incomplete |
| `0x9000` | Declared CPU stack top; stack grows downward |

The source header's prose memory map does not exactly match these `ORG`/`DS` declarations. Its ROM region comments are also not confirmed by an assembler listing: executable code and data placement have not been assembled and checked for overlap.

#### Recent assembly fixes

The current local OS source changes preserve the row counter during `WRITE_ROW_STR` address calculation, preserve BASIC's input count across character echo and enforce the line limit using that count, clear the stored input length when Escape is pressed, initialize the integer parser's accumulator before parsing, and check equality before taking the `IF >` branch. These fixes address specific control-flow/input defects; they do not complete the BASIC interpreter or constitute an assembled or hardware-tested release.

### Keyboard-to-screen test

[keyboard to screen test code.a8080](keyboard%20to%20screen%20test%20code.a8080) is a separate example intended to poll the Peripheral 1 keyboard buffer and display characters through the TMS9918A. The peripheral accepts serial keyboard input, converts it to ASCII, and stores character data in a buffer for the computer to read. The test source uses VDP data/control ports `0x00`/`0x40` and keyboard port `0x01`; it handles printable characters, carriage return/line feed, line wrapping, and scrolling. A non-terminating obsolete row-multiplication block was removed so character placement uses the following bounded row-times-40 loop. This source change has not been assembled or hardware-tested, and the scrolling path still needs validation.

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
- **Firmware completeness:** The OS source contains explicitly incomplete BASIC program-storage/search/delete and expression-evaluation paths. The keyboard test's obsolete `PC_ROWMUL` infinite loop has been removed, but the row-addressing and scrolling behavior still need assembly/runtime validation. Review and test these routines before relying on the advertised functionality.
- **Missing project support files:** Add KiCad project settings and a documented symbol-library strategy if needed, a bill of materials, connector pinout tables, a memory decode truth table, serial-keyboard protocol details, assembly build instructions, and recorded ERC/DRC and firmware test results.
