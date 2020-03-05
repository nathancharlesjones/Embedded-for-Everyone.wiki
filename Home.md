# Welcome
The Embedded-for-Everyone git repository is a collection of resources for the hobbyists, students, teachers, and makers who want to develop professional-grade embedded systems but who lack the resources of a commercial enterprise. If you're tired of "printf" debugging or of projects whose cost is dominated by a $10-20 development board, or if you're interested in working with industry-relevant embedded systems, then this is the spot for you.

It's assumed that the reader is familiar with embedded systems development and has already built a few projects using an introductory platform such as [Arduino](https://www.arduino.cc/), [Circuit Playground](https://learn.adafruit.com/introducing-circuit-playground/overview), or [micro:bit](https://microbit.org/). If, however, you've never built an embedded system in your life, then I do recommend starting by building a few projects with one of those "$10-20 development boards". Preferably one that comes in a kit or, at least, with a published book that has something like "getting started" or "beginning" in the title. Once you know how to write, compile, and download a basic program; how to wire up a basic circuit on a breadboard; and how to use peripherals like GPIO, UART, SPI, or I2C, then come back here.

# Learning Objectives
Building "professional-grade embedded systems" requires three broad skill sets, which guide the organization of this repository:
1. Getting to "Blinky" with a new microcontroller (MCU)
2. Developing application code for (and debugging) that MCU
3. Building a custom prototype on a breadboard or PCB and connecting it to the rest of the device

The rest of this site is organized so as to impart the things I've learned about each of these basic steps.

# Highlights
- 10 recommended ways to advance from an educational MCU to an industry-relevant MCU
- 10 hobbyist-friendly development platforms for less than $8
- How to create your own MCU breakout boards
- 10 best libraries to quickly develop application code

# Site Map
1. [Getting to "Blinky" with a new MCU](https://github.com/nathancharlesjones/Embedded-for-Everyone/wiki/Getting-to-%22Blinky%22-with-a-new-MCU)
   - Recommended paths
   - Hobbyist friendly and industry-relevant MCUs
   - Introduction to an embedded developer's HW/SW tools
   - Compatible toolchains
   - Getting Started Guides
        - PIC16/PIC18/dsPIC33
        - MSP430
        - XMC1100
        - LPC845
        - STM32G0
        - ESP8266
2. Developing application code / Debug?
   - Using ETL
   - Using libopencm3
   - Unit tests?
   - Version control?
   - Other libraries?
   - Debug tools: RTT, SWV, Semi-hosting, UART, AD2, uC/Probe, Segger System Viewer
   - General debugging tips
3. Building custom PCBs / devices
   - PCB design: Find a good book
   - Ordering and using the prototyping boards
   - Ordering and using the breakout boards
   - PCB assembly services
   - Sourcing parts and avoiding counterfeits
   - How to search for parts on Digikey
   - Interconnects
   - PCBs
        - STM32G0 breakout board
        - Prototyping boards
             - Breadboard + panelized
             - Stripboard + panelized
4. Resources
   - Electronics Cookbook
   - MCU-specific
   - Making Embedded Systems
5. Subscription notification
   - asdf