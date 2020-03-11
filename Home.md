> “I was taught to endure labor, to want little, and to do things myself.” –Marcus Aurelius<sup>1</sup>

# Welcome
The Embedded-for-Everyone git repository is a collection of resources for the hobbyists, students, teachers, and makers who want to develop professional-grade embedded systems but who lack the resources of a commercial enterprise. If you're tired of "printf" debugging or of projects whose cost is dominated by a $10-20 development board, or if you're interested in working with industry-relevant embedded systems, then this is the spot for you.

It's assumed that the reader is familiar with embedded systems development and has already built a few projects using an introductory platform such as [Arduino](https://www.arduino.cc/), [Circuit Playground](https://learn.adafruit.com/introducing-circuit-playground/overview), or [micro:bit](https://microbit.org/). If, however, you've never built an embedded system in your life, then I do recommend starting by building a few projects with one of those "$10-20 development boards". Preferably one that comes in a kit or, at least, with a published book that has something like "getting started" or "beginning" in the title. Once you know how to write, compile, and download a basic program; how to wire up a basic circuit on a breadboard; and how to use peripherals like GPIO, UART, SPI, or I2C, then come back here.

# If you've found this wiki after following a link on a PCB...
More information about each PCB can be found at their respective git repositories:

## [STM32F030F4P6 breakout board](https://github.com/nathancharlesjones/STM32F030F4P6-breakout-board.git)
![](https://github.com/nathancharlesjones/Embedded-for-Everyone/blob/master/Supporting-documents/Embedded-toolchain-full.png)

## [STM32G0 breakout board](https://github.com/nathancharlesjones/STM32G0-Breakout-Boards.git)

## [Breadboard, single](https://github.com/nathancharlesjones/Breadboard-single.git)
![](https://github.com/nathancharlesjones/Embedded-for-Everyone/blob/master/Supporting-documents/Embedded-toolchain-full.png)

## [Breadboard, panelized](https://github.com/nathancharlesjones/Breadboard-panelized.git)
![](https://github.com/nathancharlesjones/Embedded-for-Everyone/blob/master/Supporting-documents/Embedded-toolchain-full.png)

## [Stripboard, single](https://github.com/nathancharlesjones/Stripboard-single.git)
![](https://github.com/nathancharlesjones/Embedded-for-Everyone/blob/master/Supporting-documents/Embedded-toolchain-full.png)

## [Stripboard, panelized](https://github.com/nathancharlesjones/Stripboard-panelized.git)
![](https://github.com/nathancharlesjones/Embedded-for-Everyone/blob/master/Supporting-documents/Embedded-toolchain-full.png)

# Learning Objectives
Building "professional-grade embedded systems" requires three broad skill sets, which guide the organization of this repository:
1. Getting to "Blinky" with a new microcontroller (MCU)
2. Developing application code for (and debugging) an MCU
3. Building a circuit on a PCB and connecting it to the rest of the embedded device

The rest of this site is organized so as to impart the things I've learned about each of these basic steps.

# Highlights
- [The 5 best MCUs to start with when advancing beyond an educational platform](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/1.-Getting-to-%22Blinky%22-with-a-new-MCU#recommendations-for-moving-beyond-an-educational-platform)
- [24+ hobbyist-friendly MCUs and development platforms for less than $8](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/1.-Getting-to-%22Blinky%22-with-a-new-MCU#step-2-pick-a-new-mcu)
- [How to create custom MCU breakout boards for less than $4](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/3.-Building-a-circuit-on-a-PCB-and-connecting-it-to-the-rest-of-the-embedded-device#ordering-an-assembled-pcb)
- The NUM best libraries to quickly develop application code
- The NUM best debugging tools and strategies to quickly locate errant bugs

# Site Map
1. [Getting to "Blinky" with a new MCU](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/1.-Getting-to-%22Blinky%22-with-a-new-MCU)
   - [Step 1: Understand the Parts of an Embedded Toolchain](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/1.-Getting-to-%22Blinky%22-with-a-new-MCU#step-1-understand-the-parts-of-an-embedded-toolchain)
   - [Step 2: Pick a New MCU](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/1.-Getting-to-%22Blinky%22-with-a-new-MCU#step-2-pick-a-new-mcu)
   - [Step 3: Find a "Getting Started" Guide](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/1.-Getting-to-%22Blinky%22-with-a-new-MCU#step-3-find-a-getting-started-guide)
        - [Getting Started with the PIC16/PIC18/dsPIC33](https://github.com/nathancharlesjones/Embedded-for-Everyone/blob/master/Getting-Started-Guides/PIC16-PIC18-dsPIC33/Getting%20Started%20with%20the%20PIC16_PIC18_dsPIC33.pdf)
        - [Getting Started with the MSP430](https://github.com/nathancharlesjones/Embedded-for-Everyone/blob/master/Getting-Started-Guides/MSP430/Getting%20Started%20with%20the%20MSP430.pdf)
        - [Getting Started with the XMC2GO (XMC1100)](https://github.com/nathancharlesjones/Embedded-for-Everyone/blob/master/Getting-Started-Guides/XMC2GO_XMC1100/Getting%20Started%20with%20the%20XMC2GO%20(XMC1100).pdf)
        - [Getting Started with the LPC845]()
        - [Getting Started with the STM32G0](https://github.com/nathancharlesjones/Embedded-for-Everyone/blob/master/Getting-Started-Guides/STM32G031J6/Getting%20Started%20with%20the%20STM32G031J6.pdf)
        - [Getting Started with the ESP8266]()
   - [Recommendations for Moving Beyond an Educational Platform](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/1.-Getting-to-%22Blinky%22-with-a-new-MCU#recommendations-for-moving-beyond-an-educational-platform)
2. [Developing application code for (and debugging) an MCU](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/2.-Developing-application-code-for-(and-debugging)-an-MCU)
   - Software development kits (SDKs)
     - Finding and using a hardware abstraction layer (HAL)
     - Finding and using other SDKs
   - Debugging tools
     - Multimeter
     - Debug adapter
       - Breakpoints, watchpoints, memory inspection
       - Semi-hosting, RTT, SWO
     - UART (i.e. "printf" debugging)
     - Oscilloscope
     - Logic analyzer
       - "Bit twiddling"
     - uC/Probe
     - Segger System Viewer
     - Digilent Analog Discovery 2
   - General debugging tips
3. [Building a custom prototype on a breadboard or PCB and connecting it to the rest of the device](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/3.-Building-a-circuit-on-a-PCB-and-connecting-it-to-the-rest-of-the-embedded-device)
   - [Step 1: Find the right parts](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/3.-Building-a-circuit-on-a-PCB-and-connecting-it-to-the-rest-of-the-embedded-device#step-1-find-the-right-parts)
     - [Sourcing parts and avoiding counterfeits](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/3.-Building-a-circuit-on-a-PCB-and-connecting-it-to-the-rest-of-the-embedded-device#sourcing-parts-and-avoiding-counterfeits)
     - [Tips when searching for parts](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/3.-Building-a-circuit-on-a-PCB-and-connecting-it-to-the-rest-of-the-embedded-device#tips-when-searching-for-parts)
   - [Step 2: Build the circuit on a breadboard](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/3.-Building-a-circuit-on-a-PCB-and-connecting-it-to-the-rest-of-the-embedded-device#step-2-build-the-circuit-on-a-breadboard)
   - [Step 3: Lay out the PCB or get a protoboard](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/3.-Building-a-circuit-on-a-PCB-and-connecting-it-to-the-rest-of-the-embedded-device#step-3-lay-out-the-pcb-or-get-a-protoboard)
     - [Custom stripboard and breadboard-style protoboard](https://github.com/nathancharlesjones/Embedded-for-Everyone/tree/master/Printed-Circuit-Boards/Prototyping-PCBs)
   - [Step 4: Order the PCB](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/3.-Building-a-circuit-on-a-PCB-and-connecting-it-to-the-rest-of-the-embedded-device#step-4-order-the-pcb)
     - [Custom STM32F0 breakout board for ~$3.00 from JLCPCB](https://github.com/nathancharlesjones/Embedded-for-Everyone/tree/master/Printed-Circuit-Boards/Breakout-boards/STM32F030F4P6-Breakout-Boards)
     - [Custom STM32G0 breakout board for ~$3.30 from JLCPCB](https://github.com/nathancharlesjones/Embedded-for-Everyone/tree/master/Printed-Circuit-Boards/Breakout-boards/STM32G0-Breakout-Boards)
   - [Step 5: Assemble the PCB](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/3.-Building-a-circuit-on-a-PCB-and-connecting-it-to-the-rest-of-the-embedded-device#step-5-assemble-the-pcb)
4. [Resources](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/4.-Resources)

# Notes
1. ["The Art of Manliness - Manvotionals: Timeless Wisdom and Advice on Living the 7 Manly Virtues", by Brett and Kate McKay](https://www.amazon.com/Art-Manliness-Manvotionals-Timeless-Virtues/dp/1440312001/ref=sr_1_1?keywords=manvotionals&qid=1583937242&sr=8-1)