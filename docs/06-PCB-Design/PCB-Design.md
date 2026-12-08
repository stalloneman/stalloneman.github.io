---
title: PCB Design
---

## Overview

This page is the printed circuit board for the RadioLink hub, Team 105. The layout follows the hub schematic: 9 V in, 5 V and 3.3 V regulation, the PIC18F57Q43 Curiosity Nano, the ER-OLED0.96-1.3W on an ER-CON30HT-1 ZIF, three UART connectors to the other boards, and the debug LED and button. The name **Sultan Haidar Ali** is on the front copper.

Front copper is red. Back copper is blue. Both images are the exported top and bottom layers of the current KiCad layout.

![Hub PCB front copper](PCB-Front.png)

**Figure 1:** Front (top) copper of the hub PCB.

![Hub PCB back copper](PCB-Back.png)

**Figure 2:** Back (bottom) copper of the hub PCB.

## Fabricated board

These are the bare boards, before parts were soldered.

![Bare hub PCB, front](PCB-Bare-Front.jpg)

**Figure 3:** Bare hub PCB, front. The silkscreen places the Curiosity Nano, the display connector, the three UART sockets, and the regulators.

![Bare hub PCB, back](PCB-Bare-Back.jpg)

**Figure 4:** Bare hub PCB, back.

![Display connector on the bare board](PCB-Bare-ZIF.jpg)

**Figure 5:** The ER-CON30HT-1 at U1 on the bare board.

## Assembled board

![Assembled hub PCB](PCB-Assembled.jpg)

**Figure 6:** Finished hub, after soldering. The Curiosity Nano, the OLED on its flex, the LM7805CT, and the MCP1700 are installed.

![Assembled hub PCB running](PCB-Assembled-Running.jpg)

**Figure 7:** The same board powered. The OLED is showing a status message, and the debug LED is on.

![Assembled hub PCB, back](PCB-Assembled-Back.jpg)

**Figure 8:** Back of the finished hub, after soldering.

## Resources

High-resolution PDFs of the same layers:

- [Front copper PDF](PCB-Front.pdf)
- [Back copper PDF](PCB-Back.pdf)

The full KiCad project, including custom symbols, libraries, and footprints, is available as a [*ZIP archive*](RadioLink-Hub-KiCad-Project.zip).

Gerber and drill files for manufacturing are available as a [*separate ZIP archive*](RadioLink-Hub-Gerbers.zip).
