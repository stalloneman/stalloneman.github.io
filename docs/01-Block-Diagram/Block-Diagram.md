---
title: Individual Block Diagram
tags:
  - block-diagram
---

## Overview

This block diagram is the hub of RadioLink, Team 105's hub-and-spoke design. A PIC18F57Q43 Curiosity Nano sits at the center. The 9 V input is regulated to 5 V by an LM7805CT. An MCP1700-3302E/TO makes 3.3 V from that rail for the EastRising ER-OLED0.96-1.3W. I2C between the microcontroller and the display is level-shifted with 2N7000 MOSFETs. A debug LED is driven from RA2, and the debug button SW1 is read on RF4.

Three UART ports connect the hub to the other boards. Each link is 5 V and uses an RX/TX pair:

- Connector 1: RX on RC3, TX on RC2
- Connector 2: RX on RF1, TX on RF0
- Connector 3: RX on RA4, TX on RA3

The microphone board and the button and temperature board send data in. The hub shows that information on the OLED, which is navigated with board 2's buttons, and it sends the microphone signal out to the speaker board.

## Block Diagram

![Team 105 hub block diagram](Individual Sultan Team 105 Block Diagram.drawio.png)

**Figure 1:** Hub block diagram for RadioLink.

## How the blocks meet the product requirements

RadioLink's goal is a portable device that can be used where cellular service and the internet are not available, with its own screen instead of a phone or laptop. Team 105 chose that standalone shape, Concept 1, over a module that borrows another device's display. This diagram is only the hub, which is the board those other subsystems connect to.

The PIC18F57Q43 is the controller on this board. It drives the screen and the three UART links, which is the hub-and-spoke arrangement the team used so that communication, input, and the speaker could be separate boards.

The ER-OLED0.96-1.3W is the built-in screen from product requirement 1.1. On the finished hub it displayed operating status. The 2N7000 level shifters are what let that 3.3 V screen share an I2C bus with the 5 V controller.

The LM7805CT and the MCP1700 are this board's own regulators, from the 9 V input down to 5 V and then to 3.3 V. Each subsystem was planned to regulate its own supply, and these two blocks are that supply for the hub.

The three UART connectors are the spokes. They are the electrical paths to the microphone board, the button board, and the speaker board. The diagram shows that those paths are on this board. The debug LED on RA2 is a local indicator for the hub itself. The controls a user would press stay on board 2.

## Resources

The exported block diagram is available as a [*ZIP archive*](Hub-Block-Diagram-Source.zip).
