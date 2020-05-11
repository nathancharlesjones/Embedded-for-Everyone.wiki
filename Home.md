![](https://github.com/nathancharlesjones/Embedded-for-Everyone/blob/master/Supporting-documents/Yo%2C%20PNG.png)

The Embedded-for-Everyone git repository is a collection of resources for the hobbyists, students, teachers, and makers who want to develop professional-grade embedded systems but who lack the resources of a commercial enterprise. If you're tired of "printf" debugging or of projects whose cost is dominated by a $10-20 development board, or if you're interested in working with industry-relevant embedded systems, then this is the spot for you.

> “I was taught to endure labor, to want little, and to do things myself.” –Marcus Aurelius<sup>1</sup>

It's assumed that the reader is familiar with embedded systems development and has already built a few projects using an introductory platform such as [Arduino](https://www.arduino.cc/), [Circuit Playground](https://learn.adafruit.com/introducing-circuit-playground/overview), or [micro:bit](https://microbit.org/). If, however, you've never built an embedded system in your life, then I do recommend starting by building a few projects with one of those "$10-20 development boards". Preferably one that comes in a kit or, at least, with a published book that has something like "getting started" or "beginning" in the title. Once you know how to write, compile, and download a basic program; how to wire up a basic circuit on a breadboard; and how to use peripherals like GPIO, UART, SPI, or I2C, then come back here.

Special thanks to my advisor, Professor Alexander Dean of North Carolina State University, for his guidance, counsel, and patience. Also to my wife and son for their love and support and for putting up with me this whole time.

# If you've found this wiki after following a link on a PCB...
More information about each PCB can be found at their respective git repositories:

## [STM32F030F4P6 breakout board](https://github.com/nathancharlesjones/STM32F030F4P6-breakout-board.git)
![](https://github.com/nathancharlesjones/STM32F030F4P6-breakout-board/blob/master/STM32F030F4P6_PCB.png)

## [STM32G0 breakout board](https://github.com/nathancharlesjones/STM32G0-Breakout-Boards.git)
![](https://github.com/nathancharlesjones/STM32G0-Breakout-Boards/blob/master/STM32G031J6M6_PCB.png)

## [Breadboard, single](https://github.com/nathancharlesjones/Breadboard-single.git)
![](https://github.com/nathancharlesjones/Breadboard-single/blob/master/Breadboard-Single_PCB.png)

## [Breadboard, panelized](https://github.com/nathancharlesjones/Breadboard-panelized.git)
IMAGE UNDER CONSTRUCTION

## [Stripboard, single](https://github.com/nathancharlesjones/Stripboard-single.git)
![](https://github.com/nathancharlesjones/Stripboard-single/blob/master/Stripboard-Single_PCB.png)

## [Stripboard, panelized](https://github.com/nathancharlesjones/Stripboard-panelized.git)
IMAGE UNDER CONSTRUCTION

# Learning Objectives
Building "professional-grade embedded systems" requires three broad skill sets, which guide the organization of this repository:
1. Getting to "Blinky" with a new microcontroller (MCU)
2. Developing application code for (and debugging) an MCU
3. Building a circuit on a PCB and connecting it to the rest of the embedded device

The rest of this site is organized so as to impart the things I've learned about each of these broad steps.

# Highlights
- [The easiest MCU to start with when advancing beyond an educational platform](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/1.-Getting-to-%22Blinky%22-with-a-new-MCU#recommendations-for-moving-beyond-an-educational-platform)
- [24+ hobbyist-friendly MCUs and development platforms for less than $8](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/1.-Getting-to-%22Blinky%22-with-a-new-MCU#1-dip)
- [How to set up the toolchains for, and blink an LED with, 6 MCUs that cost $6.12 or less](https://github.com/nathancharlesjones/Embedded-for-Everyone/tree/master/Getting-Started-Guides)
    - Instructions for using 11 different toolchains
    - 14 starter projects
- The [9 best debugging tips](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/2.-Developing-application-code-for-(and-debugging)-an-MCU#general-debugging-tips) and the [4 best debugging tools](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/2.-Developing-application-code-for-(and-debugging)-an-MCU#debugging-tools-and-techniques) to quickly locate errant bugs
- [How to create custom MCU breakout boards for less than $4](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/3.-Building-a-circuit-on-a-PCB-and-connecting-it-to-the-rest-of-the-embedded-device#ordering-an-assembled-pcb), like:
    - this [STM32F0 breakout board](https://github.com/nathancharlesjones/STM32F030F4P6-breakout-board.git) for ~$3.00 from JLCPCB or
    - this [STM32G0 breakout board](https://github.com/nathancharlesjones/STM32G0-Breakout-Boards.git) for ~$3.30 (also from JLCPCB).
- [4 custom stripboards and breadboard-style protoboards for ~$0.50 apiece](https://github.com/nathancharlesjones/Embedded-for-Everyone/tree/master/Printed-Circuit-Boards/Prototyping-PCBs)

# Site Map
1. [Getting to "Blinky" with a new MCU](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/1.-Getting-to-%22Blinky%22-with-a-new-MCU)
   - [Step 1: Understand the Parts of an Embedded Toolchain](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/1.-Getting-to-%22Blinky%22-with-a-new-MCU#step-1-understand-the-parts-of-an-embedded-toolchain)
   - [Step 2: Pick a New MCU](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/1.-Getting-to-%22Blinky%22-with-a-new-MCU#step-2-pick-a-new-mcu)
      - [DIP](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/1.-Getting-to-%22Blinky%22-with-a-new-MCU#1-dip)
      - [MCU breakout/development boards](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/1.-Getting-to-%22Blinky%22-with-a-new-MCU#2-mcu-breakoutdevelopment-boards)
      - [SOIC/PLCC/SDIP](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/1.-Getting-to-%22Blinky%22-with-a-new-MCU#3-soicplccsdip)
      - [All other device packages](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/1.-Getting-to-%22Blinky%22-with-a-new-MCU#4-all-other-device-packages)
   - [Step 3: Find a "Getting Started" Guide](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/1.-Getting-to-%22Blinky%22-with-a-new-MCU#step-3-find-a-getting-started-guide)
      - [Getting Started with the PIC16/PIC18/dsPIC33](https://github.com/nathancharlesjones/Getting-Started-with-the-PIC16-PIC18-dsPIC33/tree/master)
      - [Getting Started with the MSP430](https://github.com/nathancharlesjones/Getting-Started-with-the-MSP430/tree/master)
      - [Getting Started with the XMC2GO (XMC1100)](https://github.com/nathancharlesjones/Getting-Started-with-the-XMC2GO-XMC1100/tree/master)
      - [Getting Started with the LPC845](https://github.com/nathancharlesjones/Getting-Started-with-the-LPC845-BRK/tree/master)
      - [Getting Started with the STM32G0](https://github.com/nathancharlesjones/Getting-Started-with-the-STM32G031J6/tree/master)
   - [Recommendations for Moving Beyond an Educational Platform](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/1.-Getting-to-%22Blinky%22-with-a-new-MCU#recommendations-for-moving-beyond-an-educational-platform)
2. [Developing application code for (and debugging) an MCU](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/2.-Developing-application-code-for-(and-debugging)-an-MCU)
   - [Software development kits (SDKs)](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/2.-Developing-application-code-for-(and-debugging)-an-MCU#software-development-kits-sdks)
      - [Finding Start-up Code and a HAL](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/2.-Developing-application-code-for-(and-debugging)-an-MCU#finding-start-up-code-and-a-hal)
      - [Finding Middleware and Drivers](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/2.-Developing-application-code-for-(and-debugging)-an-MCU#finding-middleware-and-drivers)
      - [A Short List of Useful SDKs](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/2.-Developing-application-code-for-(and-debugging)-an-MCU#a-short-list-of-useful-sdks)
      - [Using an SDK](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/2.-Developing-application-code-for-(and-debugging)-an-MCU#using-an-sdk)
   - [Software architectures and design patterns](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/2.-Developing-application-code-for-(and-debugging)-an-MCU#software-architectures-and-design-patterns)
   - [General Debugging Tips](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/2.-Developing-application-code-for-(and-debugging)-an-MCU#general-debugging-tips)
   - [Debugging Tools and Techniques](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/2.-Developing-application-code-for-(and-debugging)-an-MCU#debugging-tools-and-techniques)
      - [Multimeter](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/2.-Developing-application-code-for-(and-debugging)-an-MCU#multimeter)
      - [Debug adapter](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/2.-Developing-application-code-for-(and-debugging)-an-MCU#debug-adapter)
      - [Multi-function Instrument](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/2.-Developing-application-code-for-(and-debugging)-an-MCU#multi-function-instrument)
      - [USB-to-UART bridge or Multi-protocol Adapter](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/2.-Developing-application-code-for-(and-debugging)-an-MCU#usb-to-uart-bridge-or-multi-protocol-adapter)
3. [Building a circuit on a PCB and connecting it to the rest of the embedded device](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/3.-Building-a-circuit-on-a-PCB-and-connecting-it-to-the-rest-of-the-embedded-device)
   - [Step 1: Find the right parts](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/3.-Building-a-circuit-on-a-PCB-and-connecting-it-to-the-rest-of-the-embedded-device#step-1-find-the-right-parts)
     - [Sourcing parts and avoiding counterfeits](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/3.-Building-a-circuit-on-a-PCB-and-connecting-it-to-the-rest-of-the-embedded-device#sourcing-parts-and-avoiding-counterfeits)
     - [Tips when searching for parts](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/3.-Building-a-circuit-on-a-PCB-and-connecting-it-to-the-rest-of-the-embedded-device#tips-when-searching-for-parts)
   - [Step 2: Build the circuit on a breadboard](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/3.-Building-a-circuit-on-a-PCB-and-connecting-it-to-the-rest-of-the-embedded-device#step-2-build-the-circuit-on-a-breadboard)
   - [Step 3: Lay out the PCB or get a protoboard](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/3.-Building-a-circuit-on-a-PCB-and-connecting-it-to-the-rest-of-the-embedded-device#step-3-lay-out-the-pcb-or-get-a-protoboard)
     - [Custom stripboard and breadboard-style protoboards](https://github.com/nathancharlesjones/Embedded-for-Everyone/tree/master/Printed-Circuit-Boards/Prototyping-PCBs)
   - [Step 4: Order the PCB](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/3.-Building-a-circuit-on-a-PCB-and-connecting-it-to-the-rest-of-the-embedded-device#step-4-order-the-pcb)
     - [Custom STM32F0 breakout board for ~$3.00 from JLCPCB](https://github.com/nathancharlesjones/STM32F030F4P6-breakout-board.git)
     - [Custom STM32G0 breakout board for ~$3.30 from JLCPCB](https://github.com/nathancharlesjones/STM32G0-Breakout-Boards.git)
   - [Step 5: Assemble the PCB](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/3.-Building-a-circuit-on-a-PCB-and-connecting-it-to-the-rest-of-the-embedded-device#step-5-assemble-the-pcb)
4. [Resources](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/4.-Resources)

![](https://github.com/nathancharlesjones/Embedded-for-Everyone/blob/master/Supporting-documents/Contact%20the%20Artist%2C%20PNG.png)

# Notes
1. ["The Art of Manliness - Manvotionals: Timeless Wisdom and Advice on Living the 7 Manly Virtues", by Brett and Kate McKay](https://www.amazon.com/Art-Manliness-Manvotionals-Timeless-Virtues/dp/1440312001/ref=sr_1_1?keywords=manvotionals&qid=1583937242&sr=8-1)