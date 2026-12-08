---
title: Hardware V2.0
---

The hub circuit does not need a second revision. On the finished board, 9 V comes in through the fuse, the LM7805CT makes 5 V for the PIC18F57Q43 Curiosity Nano, and the MCP1700 makes 3.3 V for the ER-OLED0.96-1.3W. The display showed a status message, and the debug LED turned on. The 2N7000 level shifters and the three UART connectors are the same circuit that was drawn. What a second version should change is the placement of those parts.

Team 105 chose Concept 1, a standalone portable device with its own screen, rather than Concept 2, which borrowed a phone or laptop display. Product requirement 1.1 is that built-in screen, and requirement 1.3 asks for something compact enough to carry. This board is the hub that holds the screen and the controller, so the outline and the part placement are part of meeting that choice. The first PCB gets the circuit onto a board, and then leaves three layout problems.

The LM7805CT sits in the corner beside the Curiosity Nano and blocks the Nano's USB-C port. That port is how this prototype is programmed. USB-C is also the connection in product requirement 1.7. On the assembled board the regulator body and the barrel jack crowd the connector, so a cable has to be worked in beside the TO-220 package. A second layout would move U4 off that edge, or set it back from the Nano, so the USB-C connector is open.

The OLED does not sit on the board. The ER-CON30HT-1 is near the top edge, and the module hangs past the outline, held by the flex. A screen supported only by that cable is a poor fit for a device that is meant to be carried. A second layout would place the ZIF far enough inboard that the whole module rests on the board.

The rest of the board is mostly empty. The Nano, the three UART sockets, and the display connector occupy one region, and the passives are spread across the other. That open area does not add a function. Once the regulator is clear of the USB-C port and the display is fully supported, the same schematic can be packed into a smaller outline. That smaller board is the change that would bring this hub in line with the portable standalone device the team selected.
