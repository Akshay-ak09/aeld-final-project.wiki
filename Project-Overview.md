# Project Overview: Embedded Linux Smart Robot Controller

## Goals and Motivation
This project extends a previous Arduino-based obstacle-avoiding robot (with 
Bluetooth and voice control) into a full embedded Linux system running on a 
BeagleBone Black. The goal is to replace the microcontroller-only logic with 
a custom Buildroot Linux image that handles sensor input, motor control, and 
wireless command processing through user-space applications and kernel 
drivers, demonstrating a complete embedded Linux development workflow.

<img width="2720" height="1680" alt="robot_hardware_diagram" src="https://github.com/user-attachments/assets/bc03dbe2-e21c-4627-a32d-79d9deb3c580" />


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
- Buildroot repo: [aeld-final-project](https://github.com/Akshay-ak09/aeld-final-project)
- Application source repo: [aeld-robot-app](https://github.com/Akshay-ak09/aeld-robot-app)
- GitHub Projects board: []https://github.com/users/Akshay-ak09/projects/1/views/1?system_template=team_planning

## Schedule
See [Schedule](Schedule) page.