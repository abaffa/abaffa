# Baffa Retrocomputing & Emulation Projects

**Exploring computer history through hardware reconstruction, software emulation, and computer architecture.**

[![Website](https://img.shields.io/badge/Website-Baffa%20Homebrew%20Projects-blue)](https://computers.baffa.tec.br/)


## About

Welcome to my collection of retrocomputing, homebrew computer, and software emulation projects.

This collection brings together hardware and software projects dedicated to the study, reconstruction, preservation, and emulation of historical computer systems and video game consoles, as well as the development of custom computer architectures.

The projects are part of a broader educational initiative that explores computer architecture from the ground up, combining digital electronics, historical schematics, processor design, microprogramming, assembly language, operating systems, and software emulation.

Rather than focusing exclusively on reproducing the behavior of historical machines, these projects aim to understand how computers work internally — from individual logic circuits and processor instructions to complete computer systems.

The main hardware projects, schematics, and technical documentation can be found at:

**[Baffa Homebrew Projects — computers.baffa.tec.br](https://computers.baffa.tec.br/)**

---

## Project Objectives

- Preserve and document historical computer architectures.
- Reconstruct classic computers and video game consoles.
- Develop software emulators for historical and custom architectures.
- Explore processor design, instruction sets, and microprogramming.
- Investigate memory organization, peripheral interfaces, and hardware communication.
- Develop tools for managing historical storage formats and operating systems.
- Connect physical hardware implementations with software-based experimentation.
- Provide educational resources for students, researchers, developers, and retrocomputing enthusiasts.

---

## Software Repositories

The software collection is organized into architectural families, computer systems, virtual machines, video game consoles, and development tools.

### 1. Classic Systems and Virtual Machines

Projects dedicated to early personal computing systems and interpreted virtual architectures.

| Project | Description |
|---|---|
| [CHIP-8 Emulator](https://github.com/abaffa/chip8_emulator) | Emulator for the CHIP-8 interpreted virtual machine, exploring its instruction set, graphics, timers, and input mechanisms. |
| [ZX80 Emulator](https://github.com/abaffa/zx80_emulator) | Software emulation of the Sinclair ZX80, one of the pioneering affordable home computers based on the Z80 processor. |

These projects provide an introduction to emulator development, instruction decoding, memory organization, graphics generation, and historical computing environments.

### 2. Baffa-1 — Homebrew CPU and Minicomputer

The Baffa-1 is a homebrew processor and minicomputer project implemented using 74-series digital logic, based on the SOL-1 architecture originally developed by Paulo de Tarco Constantino Junior.

The project explores computer architecture at a fundamental level, including processor organization, microprogrammed control units, instruction execution, memory interfaces, and system software.

Its software ecosystem provides complementary tools for experimenting with the architecture without requiring the physical computer.

| Project | Description |
|---|---|
| [Baffa-1 Emulator](https://github.com/abaffa/baffa-1_emulator) | Software emulator of the Baffa-1 processor and minicomputer architecture. |
| [Baffa-1 Microcode Editor](https://github.com/abaffa/baffa-1_mce) | Development tool for creating, editing, and studying the microprograms that control the Baffa-1 processor. |
| [Baffa-1 Disk Manager](https://github.com/abaffa/baffa-1_disk_manager) | Utility for managing disk images and storage associated with the Baffa-1 computing environment. |

**Hardware project:** [Baffa-1 Homebrew CPU Minicomputer](https://baffa-1.baffasoft.com.br/)

**Original architectural reference:** [SOL-1 Homebrew Computer](http://sol-1.org/)

### 3. Z80 and CP/M

The Zilog Z80 played a fundamental role in the development of personal computing, embedded systems, and early operating systems.

These projects explore the Z80 architecture and the CP/M operating environment, including processor emulation and historical disk image management.

| Project | Description |
|---|---|
| [Z80 CP/M Emulator](https://github.com/abaffa/z80cpm_emulator) | Z80-based emulation environment focused on running and studying CP/M software. |
| [CP/M Disk Manager](https://github.com/abaffa/cpm_disk_manager) | Utility for working with CP/M disk images and their associated file systems. |

These repositories complement the physical Z80 and CP/M computers developed within the Baffa Homebrew Projects initiative.

### 4. Baffa-2 — Modular Homebrew Computer

The Baffa-2 is a modular Z80-based homebrew computer platform that explores different hardware configurations, peripheral interfaces, and historical computer architectures.

The platform provides a foundation for experimenting with classic computer designs and developing new hardware configurations inspired by historical systems.

| Project | Description |
|---|---|
| [Baffa-2 Emulator](https://github.com/abaffa/baffa-2_emulator) | Software emulation project associated with the Baffa-2 modular computer architecture. |

Related hardware projects include:

- [Baffa-2 Modular Computer](https://baffa-2.baffa.tec.br/)
- [Baffa-2+ CP/M Computer](https://baffa-2p.baffa.tec.br/)
- [Baffa-2 ZX81 Computer](https://zx81.baffa.tec.br/)
- [Baffa-2 MSX1 Computer](https://msx1.baffa.tec.br/)
- [Baffa-2 MSX2+ Computer](https://msx2p.baffa.tec.br/)

### 5. MOS 6502 Architecture

The MOS Technology 6502 is one of the most influential processors in the history of personal computing and video games.

This family of projects explores the processor itself and several historical systems derived from its architecture, connecting reusable processor emulation with complete computer and console implementations.

| Project | Description |
|---|---|
| [6502 Emulator](https://github.com/abaffa/6502_emulator) | Processor emulation project dedicated to the MOS 6502 architecture and its instruction set. |
| [Atari 2600 Emulator](https://github.com/abaffa/atari2600_emulator) | Emulator of the Atari 2600 video game console, exploring the 6507 processor and the console's specialized hardware. |
| [Baffa-6502 Apple-1 Emulator](https://github.com/abaffa/baffa_6502_apple1_emulator) | Software emulation of the Apple-1 computer and its associated Baffa-6502 hardware project. |
| [BaffaNES Emulator](https://github.com/abaffa/baffanes_emulator) | Nintendo Entertainment System emulator featuring the Ricoh 2A03 processor architecture, graphics, audio, controllers, and cartridge memory mapping. |

The BaffaNES emulator evolved from the Atari 2600 emulation project, adapting its 6502 processor core to the NES architecture.

Related hardware projects include the Baffa-6502 platform, Baffatari 2600, Apple-1 reconstruction, and BaffaNES console.

### 6. Apple II

The Apple II represents a major milestone in the history of personal computing, combining an accessible processor architecture with expandable hardware and an extensive software ecosystem.

| Project | Description |
|---|---|
| [Apple II Emulator](https://github.com/abaffa/appleII_emulator) | Software emulation project dedicated to the Apple II computer family. |

This repository complements the Apple II hardware reconstruction initiative and the development of compatible expansion boards.

**Hardware project:** [Baffa-6502 Apple II Computer](https://apple2.baffa.tec.br/)

---

### Main Project Portal

**[Baffa Homebrew Projects](https://computers.baffa.tec.br/)**

The central website brings together hardware projects, circuit boards, technical documentation, historical references, and related resources.

### Dedicated Project Websites

| Project | Description | Website |
|---|---|---|
| Baffa-1 | Custom CPU and homebrew minicomputer | [Visit project](https://baffa-1.baffasoft.com.br/) |
| Baffa-2 | Modular Z80 homebrew computer | [Visit project](https://baffa-2.baffa.tec.br/) |
| Baffa-2+ | Integrated Z80 and CP/M computer | [Visit project](https://baffa-2p.baffa.tec.br/) |
| Baffa-2 ZX81 | Sinclair ZX81 hardware reconstruction | [Visit project](https://zx81.baffa.tec.br/) |
| Baffa-2 MSX1 | MSX1-compatible computer project | [Visit project](https://msx1.baffa.tec.br/) |
| Baffa-2 MSX2+ | MSX2+-compatible computer project | [Visit project](https://msx2p.baffa.tec.br/) |
| Baffa-6502 Apple-1 | Apple-1 hardware reconstruction | [Visit project](https://apple1.baffa.tec.br/) |
| Baffa-6502 Apple II | Apple II hardware reconstruction | [Visit project](https://apple2.baffa.tec.br/) |

---

## Historical Project Websites

The following websites represent earlier stages of the Baffa retrocomputing initiative.

They are retained as historical references to the evolution of the projects, their original documentation, and earlier hardware implementations.

| Historical Project | Original Website |
|---|---|
| Baffa-1 | [baffa-1.baffasoft.com.br](https://baffa-1.baffasoft.com.br/) |
| Baffa-2 | [baffa-2.baffasoft.com.br](https://baffa-2.baffasoft.com.br/) |
| ZX80 / ZX81 | [zx80.baffasoft.com.br](https://zx80.baffasoft.com.br/) |
| Baffatari | [baffaatari.baffasoft.com.br](https://baffaatari.baffasoft.com.br/) |
| Baffa-6502 | [baffa-6502.baffasoft.com.br](https://baffa-6502.baffasoft.com.br/) |
| Apple-1 | [apple1.baffasoft.com.br](https://apple1.baffasoft.com.br/) |
| Apple II | [apple2.baffasoft.com.br](https://apple2.baffasoft.com.br/) |
| BaffaVision | [baffavision.baffasoft.com.br](https://baffavision.baffasoft.com.br/) |
| Baffa-X | [baffa-x.baffasoft.com.br](https://baffa-x.baffasoft.com.br/) |

For the consolidated hardware project collection, please refer to the [Baffa Homebrew Projects portal](https://computers.baffa.tec.br/).

---

## Licensing

Each repository contains its own licensing information.

Please consult the corresponding `LICENSE` file and project documentation before using, modifying, or redistributing source code or hardware design files.

Third-party firmware, ROM images, software, documentation, and other materials may be subject to their respective copyright and licensing terms.

All historical computer, processor, and video game console names belong to their respective owners.

These projects are independent educational and technical initiatives and are not affiliated with the original manufacturers.

---

## Acknowledgments

These projects build upon the knowledge and contributions of the international retrocomputing, homebrew computing, and software emulation communities.

Special acknowledgment goes to the original computer designers, hardware engineers, software developers, and enthusiasts who continue to document, preserve, and share the history of computing.

The Baffa-1 project also acknowledges Paulo de Tarco Constantino Junior for the original SOL-1 architecture.

---

## About the Author

**Prof. Dr. Augusto C. E. Baffa**

Computer scientist, researcher, professor, and retrocomputing enthusiast.

Department of Informatics — Pontifical Catholic University of Rio de Janeiro (PUC-Rio), Brazil.

These projects reflect a long-standing interest in computer architecture, digital electronics, systems programming, historical computing platforms, and the educational potential of reconstructing computers from their fundamental components.

- **GitHub:** [github.com/abaffa](https://github.com/abaffa)
- **Hardware projects:** [computers.baffa.tec.br](https://computers.baffa.tec.br/)

---

*Understanding the computers of the past by rebuilding them, emulating them, and exploring how they work.*

**Baffa Retrocomputing & Emulation Projects**

*Computer Architecture · Homebrew Computing · Hardware Reconstruction · Software Emulation · Digital Preservation*
