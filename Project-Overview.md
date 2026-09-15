# Project Overview: Embedded Linux Smart Robot Controller

## Goals and Motivation
This project extends a previous Arduino-based obstacle-avoiding robot (with 
Bluetooth and voice control) into a full embedded Linux system running on a 
BeagleBone Black. The goal is to replace the microcontroller-only logic with 
a custom Buildroot Linux image that handles sensor input, motor control, and 
wireless command processing through user-space applications and kernel 
drivers, demonstrating a complete embedded Linux development workflow.

[DIAGRAM: Block diagram showing BeagleBone Black, ultrasonic sensor, motor 
driver, Bluetooth module, and the Linux application layers communicating 
with each]

## Build System
Buildroot

## Hardware Platform
BeagleBone Black (officially supported Buildroot platform — no additional 
board support files needed)

## Open Source Projects Used
- BlueZ (Bluetooth stack) — for Bluetooth command reception
- (List any additional libraries, e.g. WiringBBB/libpruio for GPIO/PWM, if used)
- Links: https://www.bluez.org/

## Previous Assignment Content Reused
Buildroot base image configuration, cross-toolchain setup, and kernel 
build steps from earlier course assignments will be reused as the 
foundation for this project's root filesystem and kernel.

## Course Content Covered
- Cross-compilation and toolchain setup
- Buildroot image customization (BusyBox, custom packages)
- Kernel configuration and device driver basics
- Inter-process communication for sensor/motor control application

## New Content Not Yet Covered
- Bluetooth (BlueZ) integration for wireless command input
- PWM-based motor control via BeagleBone GPIO/PWM subsystem
- (Optional) Simple systemd service to auto-start the robot control app on boot

## Source Code Organization
- This repository (aeld-final-project) hosts the Buildroot configuration 
  and root filesystem overlay.
- A second repository, `aeld-robot-app`, will hold the C application 
  source code for sensor reading, motor control, and Bluetooth command 
  parsing.

## Project Links
- Buildroot repo: [this repository]
- Application source repo: [link once created]
- GitHub Projects board: [link once created]

## Schedule
See [Schedule](Schedule) page.